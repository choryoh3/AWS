# 08. アプリを EC2 に載せて公開する（Next.js + HTTPS）

## 0. この章でやること

01〜06 章で作った土台（VPC・EC2・RDS・SES）の上に、**アプリ（このリポジトリの `apps/web`）を載せて、HTTPS で公開**します。

```
ユーザー ──https(443)──▶ Caddy（HTTPS の終端・証明書の自動取得）
                            │ http（サーバー内だけ）127.0.0.1:3000
                            ▼
                         Next.js（systemd で常時起動）
                            │ 5432（TLS）                │ 587（STARTTLS）
                            ▼                            ▼
                         RDS（private-a）               SES
```

**なぜこの形か**: 部品が少なく、簡易版の対応サービス（EC2・RDS・SES・Secrets Manager・SSM）だけで完結する。秘密の値は、**ファイルに置かず、起動のたびに Secrets Manager から読む。**

## 1. 先に済ませておくこと

| 済ませること                                                        | 章  |
| ------------------------------------------------------------------- | --- |
| アカウント・MFA・予算                                               | 01  |
| VPC・`sg-app`・`sg-db`・DB サブネットグループ                       | 02  |
| EC2 `login-app-server`（Elastic IP・IAM ロール付き）に SSM で入れる | 03  |
| RDS `login-app-db`、`app_user` の作成、TLS 用の CA ファイルの配置   | 05  |
| SES の送信元ドメインが Verified、SMTP 認証情報を作成済み            | 06  |
| **独自ドメイン**を持っている（HTTPS の証明書と、SES の検証に必要）  | —   |

> **ドメインを持っていない場合**: 先に取得する（Route 53 でも、他のサービスでもよい）。ドメインが無いと、HTTPS の証明書が取れず、SES の本番利用も難しい。簡易版では、Route 53 の**ドメイン購入は 24 時間に 1 つまで**、費用が利用上限に収まらないと買えない（01 章）。

## 2. 公開前に決めておくこと

### 2.1 誰でも登録できる設定のままにしないか（`AUTH_ALLOW_SIGNUP`）

| 設定    | 動き                                                                         | 向いている場合                   | リスク                                                                                   |
| ------- | ---------------------------------------------------------------------------- | -------------------------------- | ---------------------------------------------------------------------------------------- |
| `false` | 登録済みのメールにだけ、コードを送る                                         | 利用者が決まっている（社内など） | 小さい。**ユーザーを DB に自分で登録する手間**がある                                     |
| `true`  | **誰のメールアドレスにも**、初回ログイン時に、コードを送ってアカウントを作る | 一般公開のサービス               | **他人のアドレスに、勝手にコードを送らせる悪用**。苦情が増えると、SES の送信が止められる |

- **迷ったら `false` で始める。**
- `true` にするなら、送信回数の制限（レート制限）を確認する。Better Auth の制限の仕組みと保存先は、公式ドキュメントで確認する（1 台構成なら、メモリ保存でも効く）。
- 06 章の本番アクセス申請の説明にも、この方針を書く。

### 2.2 アプリ側の設定で、コードを変えずに済むもの

| 項目                 | 方法                                                               |
| -------------------- | ------------------------------------------------------------------ |
| DB の TLS            | 環境変数 `PGSSLMODE=verify-full` と `NODE_EXTRA_CA_CERTS`（05 章） |
| バウンス・苦情の通知 | SES の ID の「既定の設定セット」を割り当てる（06 章 9.3）          |

> **アプリ（このリポジトリ）に、手を入れなくてよい。** ただし、`apps/web/.env.example` の SES の例が `ap-northeast-1` になっている。このガイドは `ap-southeast-2`（簡易版の日本の割り当て）なので、本番の値は、06 章のとおり自分のリージョンに合わせる。

## 3. 手順 A：ドメインを、サーバーの Elastic IP に向ける

1. **Route 53（または、ドメインを管理している DNS）** で、アプリのホスト名（例: `app.example.com`）の **A レコード**を作る。値は、03 章で付けた **Elastic IP**。
2. 反映の確認（手元の PC で）:

```bash
nslookup app.example.com
```

3. Elastic IP が表示されれば OK。

## 4. 手順 B：秘密の値を、Secrets Manager に入れる

**なぜ**: パスワードやキーを、サーバー上のファイルに置かないため。アプリは、**起動のたびに**ここから読む。

### 4.1 入れる値

シークレット名: `login-app/app`。形式は **JSON（キーと値、すべて文字列）**。

| キー                  | 値の例・作り方                                                     | 秘密か   |
| --------------------- | ------------------------------------------------------------------ | -------- |
| `DATABASE_URL`        | `postgres://app_user:<パスワード>@<RDS のエンドポイント>:5432/app` | **はい** |
| `PGSSLMODE`           | `verify-full`                                                      | いいえ   |
| `NODE_EXTRA_CA_CERTS` | `/opt/login-app/certs/global-bundle.pem`                           | いいえ   |
| `BETTER_AUTH_SECRET`  | `openssl rand -base64 32` で作る（32 文字以上）                    | **はい** |
| `BETTER_AUTH_URL`     | `https://app.example.com`（公開 URL）                              | いいえ   |
| `NEXT_PUBLIC_APP_URL` | `https://app.example.com`（同じ）                                  | いいえ   |
| `AUTH_ALLOW_SIGNUP`   | `false`（2.1 で決めた値）                                          | いいえ   |
| `SMTP_HOST`           | `email-smtp.ap-southeast-2.amazonaws.com`（自分のリージョン）      | いいえ   |
| `SMTP_PORT`           | `587`                                                              | いいえ   |
| `SMTP_SECURE`         | `false`                                                            | いいえ   |
| `SMTP_USER`           | 06 章で保存した SMTP ユーザー名                                    | **はい** |
| `SMTP_PASS`           | 06 章で保存した SMTP パスワード                                    | **はい** |
| `MAIL_FROM`           | `Login <no-reply@example.com>`（検証済みドメインのアドレス）       | いいえ   |

**値の決まり**

- **`$`・バッククォート（`` ` ``）・改行を、値に含めない。** 起動スクリプトが壊れる。
- `DATABASE_URL` のパスワードは、**英数字だけ**（05 章）。
- **値は、画面や履歴に残さない。** チャットやスクリーンショットに貼らない。

### 4.2 作り方（コンソール）

1. **Secrets Manager → Store a new secret**。
2. Secret type: **Other type of secret**。**Plaintext** タブに、JSON を貼る。
3. 暗号化キー: 既定（`aws/secretsmanager`）のまま。
4. Secret name: `login-app/app`。タグ: `Project=login-app`。
5. ローテーション: **設定しない**（手動で管理する。07 章）。
6. 保存。**詳細画面の ARN をメモする**（次の手順で使う）。

## 5. 手順 C：EC2 に、「このシークレットだけ読める」権限を足す

03 章で作ったロール `login-app-server-role` に、**インラインポリシー**を足します。

1. **IAM → Roles → `login-app-server-role` → Permissions → Add permissions → Create inline policy → JSON**。
2. 次を貼る（`<ACCOUNT_ID>` は AWS Settings の Overview で確認した値）。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:ap-southeast-2:<ACCOUNT_ID>:secret:login-app/app-*"
    }
  ]
}
```

3. 名前: `read-login-app-secret`。作成。

> `-*` は、ARN の末尾に付くランダムな 6 文字に合わせるため。**他のシークレットは読めない。**

## 6. 手順 D：サーバーに、実行環境を用意する

SSM でサーバーに入って実行します（03 章）。

### 6.1 Node.js と pnpm

```bash
# Node.js 22 以上が必要（package.json の engines）
sudo dnf search nodejs22
sudo dnf install -y nodejs22        # 検索結果に合わせて名前を変える
node --version                      # v22 以上であること

# pnpm（package.json の packageManager と同じ版を入れる）
sudo npm install -g pnpm@10.28.0
pnpm --version
```

### 6.2 スワップ（メモリの余裕。ビルドの途中で落ちるのを防ぐ）

```bash
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -m
```

### 6.3 アプリ専用のユーザーと置き場所

```bash
# ログインできない、アプリ専用のユーザー
sudo useradd --system --home-dir /opt/login-app --shell /sbin/nologin loginapp
sudo mkdir -p /opt/login-app
sudo chown loginapp:loginapp /opt/login-app
# 05 章で置いた CA ファイル（/opt/login-app/certs）が無ければ、05 章 手順 C を先に行う
ls -l /opt/login-app/certs/global-bundle.pem
```

### 6.4 秘密の値を読み込むスクリプト

`/usr/local/bin/login-app-load-env` を作ります（`sudo nano` などで、次の内容を貼る）。

```bash
#!/bin/bash
# Secrets Manager の値を、メモリ上のファイル（/run）に書き出す。ディスクには残さない。
set -euo pipefail

SECRET_ID="login-app/app"
REGION="ap-southeast-2"

install -d -m 750 -o root -g loginapp /run/login-app
umask 027
aws secretsmanager get-secret-value --secret-id "$SECRET_ID" --region "$REGION" \
  --query SecretString --output text \
  | jq -r 'to_entries[] | "\(.key)=\(.value | tostring | @json)"' \
  > /run/login-app/env.tmp
chown root:loginapp /run/login-app/env.tmp
chmod 640 /run/login-app/env.tmp
mv /run/login-app/env.tmp /run/login-app/env
```

```bash
sudo chmod 755 /usr/local/bin/login-app-load-env
sudo /usr/local/bin/login-app-load-env && echo OK
# ↓ キー名だけを表示して確認する（値は表示しない）
sudo cut -d= -f1 /run/login-app/env
```

- `AccessDenied` と出たら、手順 C のポリシーのリソース（ARN）が違う。
- **`/run/login-app/env` の中身を、画面に表示しない。**

## 7. 手順 E：アプリを入れて、ビルドする

```bash
# コードを取得する（リポジトリが非公開なら、読み取り専用の「デプロイキー」を使う。下の注意を参照）
sudo -H -u loginapp git clone https://github.com/<オーナー>/<リポジトリ>.git /opt/login-app/app

# 秘密の値を読み込み、依存を入れてビルドする
sudo /usr/local/bin/login-app-load-env
sudo -H -u loginapp bash -c 'set -a; . /run/login-app/env; set +a; \
  cd /opt/login-app/app && pnpm install --frozen-lockfile && pnpm --filter @app/web build'
```

- **ビルドにも、秘密の値の環境変数が必要。** アプリが、起動時に環境変数を検証するため（`getEnv`）。上の `. /run/login-app/env` が、その役目。
- `pnpm install` が「ビルドスクリプトを無視した」と警告したら、プロジェクトの方針（`pnpm approve-builds` など）に従う。
- ビルドは数分かかる。途中で `Killed` と出たら、メモリ不足。スワップ（6.2）を確認する。

> **非公開リポジトリの場合**: GitHub の「Deploy keys」（読み取り専用）を、サーバーで作った鍵で登録する。**個人のトークンを、サーバーに置かない。** 手順は GitHub の公式ドキュメントを参照。

## 8. 手順 F：DB にテーブルを作る（マイグレーション）

**先に、手動スナップショットを取る**（RDS → Actions → Take snapshot。名前: `login-app-db-before-migration-<日付>`）。

```bash
sudo /usr/local/bin/login-app-load-env
sudo -H -u loginapp bash -c 'set -a; . /run/login-app/env; set +a; \
  cd /opt/login-app/app && pnpm --filter @app/db db:migrate'
```

- 成功したら、`psql`（05 章 手順 C）で、テーブルができたことを確認する（`\dt`）。
- **権限のエラー**（`permission denied for database` など）が出たら、05 章 手順 D の `GRANT CREATE ON DATABASE app TO app_user;` を確認する。
- **TLS のエラー**（`self-signed certificate`、`no encryption`）が出たら、05 章 の「TLS の設定」を確認する（`PGSSLMODE` と `NODE_EXTRA_CA_CERTS` がシークレットに入っているか）。

## 9. 手順 G：アプリを、サービスとして起動する

`/etc/systemd/system/login-app.service` を作ります。

```ini
[Unit]
Description=login-app (Next.js)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=loginapp
Group=loginapp
WorkingDirectory=/opt/login-app/app/apps/web
# 起動のたびに、Secrets Manager から読み直す（root 権限で実行する「+」）
ExecStartPre=+/usr/local/bin/login-app-load-env
EnvironmentFile=-/run/login-app/env
Environment=NODE_ENV=production
ExecStart=/opt/login-app/app/apps/web/node_modules/.bin/next start -p 3000 -H 127.0.0.1
Restart=always
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now login-app
sudo systemctl status login-app --no-pager
# サーバーの中から、アプリが応えるか確認する
curl -sI http://127.0.0.1:3000/ | head -5
```

- 起動しないとき: `sudo journalctl -u login-app -n 100 --no-pager`（**ログに秘密の値が出ていないか、見るたびに注意する**）。
- **`-H 127.0.0.1` で、サーバーの外から 3000 番に直接つながらないようにしている。** 外からは、必ず Caddy（HTTPS）を通る。

## 10. 手順 H：Caddy で HTTPS にする

Caddy は、証明書（Let's Encrypt）を**自動で取得・更新**してくれるウェブサーバーです。

### 10.1 インストール（公式の配布物を、署名ファイルで確認して入れる）

```bash
# 公式「https://github.com/caddyserver/caddy/releases」で、最新の安定版の番号を確認する
VERSION=2.x.y            # ← 確認した番号に置き換える（先頭の v は付けない）
cd "$(mktemp -d)"

curl -fsSLO "https://github.com/caddyserver/caddy/releases/download/v${VERSION}/caddy_${VERSION}_linux_amd64.tar.gz"
curl -fsSLO "https://github.com/caddyserver/caddy/releases/download/v${VERSION}/caddy_${VERSION}_checksums.txt"

# 改ざんされていないか確認する（OK と出ること）
sha512sum --ignore-missing -c "caddy_${VERSION}_checksums.txt"

tar xzf "caddy_${VERSION}_linux_amd64.tar.gz" caddy
sudo install -m 755 caddy /usr/local/bin/caddy
caddy version
```

> ファイル名が違って `curl` が失敗したら、Releases の **Assets** の一覧で名前を確認する。**パッケージの入れ方・署名の検証は、公式「Install」ページ（https://caddyserver.com/docs/install）に従う。**

### 10.2 ユーザー・設定・サービス

```bash
sudo groupadd --system caddy
sudo useradd --system --gid caddy --create-home --home-dir /var/lib/caddy \
  --shell /sbin/nologin caddy
sudo mkdir -p /etc/caddy
```

`/etc/caddy/Caddyfile`（`app.example.com` は自分のホスト名）:

```
{
	# 証明書の更新の知らせを受け取るメール（任意）
	email you@example.com
}

app.example.com {
	encode zstd gzip
	reverse_proxy 127.0.0.1:3000

	header {
		X-Content-Type-Options nosniff
		Referrer-Policy strict-origin-when-cross-origin
		-Server
	}
}
```

`/etc/systemd/system/caddy.service`（公式の例に沿った内容）:

```ini
[Unit]
Description=Caddy
Documentation=https://caddyserver.com/docs/
After=network.target network-online.target
Requires=network-online.target

[Service]
Type=notify
User=caddy
Group=caddy
ExecStart=/usr/local/bin/caddy run --environ --config /etc/caddy/Caddyfile
ExecReload=/usr/local/bin/caddy reload --config /etc/caddy/Caddyfile --force
TimeoutStopSec=5s
LimitNOFILE=1048576
PrivateTmp=true
ProtectSystem=full
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_BIND_SERVICE

[Install]
WantedBy=multi-user.target
```

```bash
sudo /usr/local/bin/caddy validate --config /etc/caddy/Caddyfile
sudo systemctl daemon-reload
sudo systemctl enable --now caddy
sudo journalctl -u caddy -n 50 --no-pager
```

- 初回は、証明書の取得に 1 分ほどかかる。ログに `certificate obtained successfully` が出れば成功。
- **失敗する主な原因**: ① DNS（手順 A）がまだ反映されていない ② `sg-app` で 80 / 443 が開いていない ③ ホスト名の綴り違い。

> **`Strict-Transport-Security`（HSTS）は、HTTPS が安定して動くことを確認してから**、`header` に追加する。先に付けると、間違いがあったときに、ブラウザが戻れなくなる。

## 11. 手順 I：動作確認

1. ブラウザで `https://app.example.com/` を開く（鍵のマークが付くこと）。
2. ログイン画面で、**検証済みのメールアドレス**（SES のサンドボックス中は、検証済みの宛先だけ）を入力する。
3. 認証コードのメールが届くか、コードでログインできるか確認する。
4. 届かないとき: 06 章 11.3 のトラブルシューティング → `sudo journalctl -u login-app -n 100`。
5. `curl -I http://app.example.com/` が、`https://` に転送されること。
6. **外から 3000 番が閉じていること**: 手元の PC で `curl -m 5 http://<Elastic IP>:3000/` が、つながらない（タイムアウト）こと。

## 12. 更新（デプロイ）の手順

コードを更新するたびに、次の順で行います。**数分、サービスが止まります**（ビルド中に、動いているアプリのファイルが壊れるのを避けるため）。

```bash
# 1) DB の構造が変わる更新なら、先に RDS の手動スナップショットを取る（05 章）

# 2) 止める → 取得 → ビルド → マイグレーション → 起動
sudo systemctl stop login-app
sudo -H -u loginapp git -C /opt/login-app/app pull --ff-only
sudo /usr/local/bin/login-app-load-env
sudo -H -u loginapp bash -c 'set -a; . /run/login-app/env; set +a; \
  cd /opt/login-app/app && pnpm install --frozen-lockfile && pnpm --filter @app/web build && pnpm --filter @app/db db:migrate'
sudo systemctl start login-app

# 3) 確認
curl -sI http://127.0.0.1:3000/ | head -3
sudo journalctl -u login-app -n 30 --no-pager
```

**切り戻し**: 直前のコミットに戻し、同じ手順で、ビルドして起動する（`git checkout <前のコミット>`）。**DB の構造まで戻すときは**、スナップショットから復元する（05 章・07 章）。**前に進める更新（マイグレーション）は、自動では戻らない。**

**秘密の値を変えたとき**（SMTP パスワード、DB パスワードなど）: Secrets Manager を更新し、`sudo systemctl restart login-app`（起動のたびに読み直す）。

## 13. 運用のポイント

| 項目            | 方法                                                                               |
| --------------- | ---------------------------------------------------------------------------------- |
| ログ            | `sudo journalctl -u login-app`、`-u caddy`。**秘密の値が出ていないか注意**         |
| 自動再起動      | `Restart=always` で、落ちても再起動する。サーバー再起動後も、自動で立ち上がる      |
| 証明書          | Caddy が自動更新する。**DNS と 80/443 を変えない**                                 |
| 稼働の監視      | 外から `https://app.example.com/` を見張る仕組み（無料の外形監視など）を、検討する |
| OS・Node の更新 | 03 章 10.1。Node の更新は、テストしてから                                          |
| Caddy の更新    | 新しい版のバイナリに差し替えて再起動（公式の `caddy upgrade` も使える）            |

## 14. 後片付け（学習用のとき）

1. `sudo systemctl disable --now login-app caddy`（サーバーを消すなら不要）。
2. サーバーを Terminate、Elastic IP を解放（03 章）。
3. DNS の A レコードを消す。
4. Secrets Manager の `login-app/app` を削除する（**削除には猶予期間があり、その間も料金がかかる場合がある。** 公式で確認）。
5. IAM のインラインポリシーを消す。

## 15. 要確認

1. AL2023 の Node.js 22 のパッケージ名（`dnf search nodejs22`）。無い場合は、公式の Node.js の入れ方に従う
2. Caddy の最新版の番号と、アセットのファイル名（公式の Releases で確認）
3. `drizzle-kit migrate` が必要とする DB の権限（実行して確認。05 章 要確認 5）
4. Better Auth のレート制限の保存先と、既定値（公式で確認。`AUTH_ALLOW_SIGNUP=true` にする場合）
5. systemd の `EnvironmentFile` での、引用符・エスケープの扱い（`MAIL_FROM` のように空白と `<` を含む値で、アプリが正しく受け取れているか。ログイン画面でのメール送信で確認）
6. `t3.small` でのビルド時間とメモリ（足りなければ、一時的に大きなタイプにして、ビルド後に戻す）
