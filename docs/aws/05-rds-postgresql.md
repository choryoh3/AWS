# 05. RDS for PostgreSQL（データベース）

## 0. なぜ RDS を使うか

このアプリは、ユーザー情報・セッション・認証コードを PostgreSQL に保存します（`packages/db` の Drizzle スキーマ）。

PostgreSQL を EC2 に自分で入れることもできますが、次のような作業を**自分で**やる必要があります。

- OS とデータベースのパッチ更新
- バックアップの取得と、復元の手順
- ディスクの容量管理、障害時の切り替え

**RDS（Relational Database Service）は、これらの一部を AWS が代わりに行う**マネージドサービスです。初心者は RDS から始めるのが安全です。

## 1. 公式ドキュメント

- RDS for PostgreSQL の概要: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html
- DB インスタンスの一時停止: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_StopInstance.html
- DB インスタンスへの接続: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToPostgreSQLInstance.html
- 自動バックアップ: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html
- DB インスタンスの削除: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html

## 2. 基本の概念

| 用語                                | 意味                                                               | なぜ大事か                                                 |
| ----------------------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------- |
| **DB インスタンス**                 | RDS の DB 1 台                                                     | 料金とサイズの単位                                         |
| **エンジン**                        | データベースの種類（PostgreSQL）                                   | アプリの Drizzle と合わせる（本ガイドは PostgreSQL 16 系） |
| **エンドポイント**                  | DB への接続先の名前（例: `xxxx.ap-southeast-2.rds.amazonaws.com`） | アプリが、この名前に接続する                               |
| **ポート**                          | PostgreSQL の既定は **5432**                                       | セキュリティグループで、この番号だけを許可する             |
| **DB サブネットグループ**           | DB を置いてよいサブネットの一覧（02 章で作成）                     | 公開しないサブネットに DB を置くため                       |
| **パブリックアクセス**              | インターネットから直接つなげるかどうか                             | **本ガイドでは「なし」**                                   |
| **自動バックアップ**                | 毎日の自動バックアップと、保持期間（日数）                         | 誤削除・障害から戻すため                                   |
| **スナップショット**                | ある時点の、手動の保存コピー                                       | 大きな変更の前に取る                                       |
| **削除保護（Deletion protection）** | 誤って削除されるのを防ぐスイッチ                                   | コンソールで作ると、既定で有効になる（公式の記載）         |
| **マスターユーザー**                | DB の最高権限のユーザー                                            | アプリでは使わない（後述）                                 |
| **Multi-AZ**                        | 別の AZ に待機用の DB を置く、冗長化の構成                         | 本番向け。学習では**料金が倍近くなる**ため使わない         |

## 3. 設計の考え方（なぜこの構成か）

```
[インターネット]
     ✕ 直接は届かない（パブリックアクセス「なし」）
          │
[VPC] login-app-vpc
   ├─ public-a：EC2 アプリサーバー（sg-app）… Next.js が動く。管理は SSM で入る
   │        │ 5432（sg-db は sg-app からだけ許可）
   └─ private-a：RDS（sg-db）　※ private-b は、サブネットグループの要件のための空のサブネット
```

- **DB を非公開に置く**: 外から攻撃されない。
- **アプリサーバーだけが 5432 で入れる**: 02 章のセキュリティグループで、送信元を「アプリサーバーの SG」に限定する。
- **アプリから DB へ**: アプリは VPC の中の EC2 で動くので、そのまま RDS のエンドポイントにつながる（08 章）。
- **管理者から DB へ**: SSM のポート転送、またはアプリサーバーの中の `psql`（手順 C）。

## 4. 手順 A：RDS を作る（コンソール）

1. **RDS → Databases → Create database**。
2. **Creation method**: **Standard create（標準作成）**（Easy create ではなく、設定が見える方法を選ぶ）。
3. **Engine**: **PostgreSQL**、**Engine Version**: **16.x**（最新の 16 系）。
4. **Templates（テンプレート）**: **Free tier**（表示されている場合）。表示されない場合は **Dev/Test**。**Production は選ばない。**
   - **なぜ**: Production の既定値は、Multi-AZ や大きなサイズになり、料金が高くなるため。小さな構成は、この手順で個別に決める。
   - **作成時に、無料プランの制限でエラーになったら**: 公式の無料プランのページには、インスタンスクラスやバックアップ期間の制限の記載は見つからなかった。拒否されたら、その項目（例: バックアップ保持を 1 日）に下げて作り、**有料プランにした後で、設定を戻す**。
5. **Settings（設定）**
   - DB instance identifier: `login-app-db`
   - Master username: `postgres`（既定のまま。アプリ用のユーザーは後で作る）
   - **Credentials management（認証情報の管理）**: **Managed in AWS Secrets Manager（Secrets Manager で管理）** を選ぶ。
     - **なぜ**: パスワードを人間が覚えたり、ファイルに書いたりしなくてよい。Secrets Manager が安全に保管し、必要な時だけ取り出せる。
     - 注意: Secrets Manager は、シークレットごとに料金がかかる（料金ページで確認）。
     - **注意（自動ローテーション）**: この方式のマスターパスワードは、**AWS が自動で定期的に作り直す**（既定の周期は公式の「Password management with Amazon RDS and AWS Secrets Manager」で確認）。そのため、**マスターパスワードを、アプリや設定ファイルに保存しない。** マスターは管理作業のときだけ、Secrets Manager から取り出して使う。アプリ用のパスワード（手順 D）は、別に自分で管理する。
6. **Instance configuration（インスタンス設定）**
   - DB instance class: **db.t4g.micro**（学習用の小さいサイズ。Burstable）
7. **Storage（ストレージ）**
   - Storage type: **gp3**
   - Allocated storage: **20 GiB**（最小に近い値）
   - **Enable storage autoscaling（ストレージの自動拡張）**: オン。**Maximum storage threshold（上限）は 50 GiB** などに決める。
     - **なぜ**: 上限を決めないと、データが増えた時に、気づかないうちにディスクと料金が増えるため。
8. **Availability and durability（可用性）**: **Do not create a standby instance（待機インスタンスを作らない）**（学習用）。
9. **Connectivity（接続）**
   - Compute resource: **Don't connect to an EC2 compute resource**（SG は自分で作った `sg-app` → `sg-db` の関係を使うため。自動設定に任せない）
   - VPC: **login-app-vpc**
   - DB subnet group: **db-subnets**（02 章で作成）
   - **Public access（パブリックアクセス）: No**
   - VPC security group: **既存の `sg-db` を選ぶ**（既定の SG は外す）
   - Availability Zone: 指定しなくてよい
   - Port: **5432**
10. **Database authentication（認証）**: **Password authentication（パスワード認証）**。
11. **Monitoring（監視）**: Enhanced monitoring と Performance Insights は**オフ**（学習では不要で、料金がかかる）。
12. **Additional configuration（追加設定）**
    - Initial database name: `app`（アプリの DB 名に合わせる）
    - **Backup（バックアップ）**: **Backup retention period: 7 日**（学習でも、7 日を推奨。短くするなら 1 日）
    - **Enable automated backups** を有効
    - **Maintenance window（メンテナンス時間）**: 日本の夜中（例: 日本時間 3〜4 時）。UTC 換算に注意。
    - **Deletion protection（削除保護）**: **オン**（誤削除を防ぐ）。後片付けの時に、オフにしてから消す。
    - **Encryption（暗号化）**: **有効**のまま（既定）。**作成後は変えられない。**
13. **Create database**。作成には数分〜十数分かかる。

**CLI（記録用・例）**

```bash
REGION=ap-southeast-2
aws rds create-db-instance \
  --db-instance-identifier login-app-db \
  --engine postgres --engine-version 16.4 \
  --db-instance-class db.t4g.micro \
  --allocated-storage 20 --storage-type gp3 \
  --max-allocated-storage 50 \
  --master-username postgres \
  --manage-master-user-password \
  --db-name app \
  --db-subnet-group-name db-subnets \
  --vpc-security-group-ids sg-xxxxxxxx \
  --no-publicly-accessible \
  --no-multi-az \
  --backup-retention-period 7 \
  --storage-encrypted \
  --copy-tags-to-snapshot \
  --deletion-protection \
  --region $REGION \
  --tags Key=Project,Value=login-app Key=Env,Value=production
```

> - `--engine-version` は、利用できる版の番号に置き換える（`aws rds describe-db-engine-versions --engine postgres --query 'DBEngineVersions[].EngineVersion'` で一覧を確認）。**`16.4` は例。** 16 系の最新を選ぶ。
> - **`--storage-encrypted` を付けないと、CLI で作った DB は暗号化されない**（コンソールは既定で暗号化）。必ず付ける。**作成後に、暗号化は変えられない。**
> - `--vpc-security-group-ids` は、02 章で作った `sg-db` の ID に置き換える。

## 5. 手順 B：接続先とパスワードを確認する

1. RDS → Databases → `login-app-db` を開く。
2. **Endpoint（エンドポイント）** をメモする（例: `login-app-db.xxxx.ap-southeast-2.rds.amazonaws.com`）。
3. **Port**: 5432。
4. パスワード: **Secrets Manager** に保存されている。Secrets Manager → 対象のシークレット → Retrieve secret value で、その場だけ確認する（**画面の表示は、作業が終わったら閉じる**）。

## 6. 手順 C：アプリサーバー経由で接続する

**まず、RDS の証明書（CA バンドル）を用意する。** RDS は TLS 接続が前提（PostgreSQL 15 以降の RDS は、暗号化なしの接続を既定で拒否する）で、RDS の証明書は、Node.js や OS の標準の信頼リストに入っていないことがある。

```bash
# アプリサーバーの中で（SSM で入る）
sudo mkdir -p /opt/login-app/certs
sudo curl -fsSL -o /opt/login-app/certs/global-bundle.pem \
  https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
sudo chmod 644 /opt/login-app/certs/global-bundle.pem
```

> 証明書の入手先は、公式「Using SSL/TLS to encrypt a connection to a DB instance」で確認する。ファイル名・場所が変わっていたら、公式の案内に従う。

**ルート 1: アプリサーバーに入って、その中で `psql` を使う（おすすめ。手順が少ない）**

```bash
# アプリサーバーの中で（03 章で psql を入れておく）
psql "host=login-app-db.xxxx.ap-southeast-2.rds.amazonaws.com port=5432 dbname=app user=postgres sslmode=verify-full sslrootcert=/opt/login-app/certs/global-bundle.pem"
# パスワードを聞かれる。Secrets Manager の値を、その場で貼る（履歴に残さない）
```

**なぜ `sslmode=verify-full` か**: 通信を暗号化し、**相手が本物の RDS かも確認する**ため。`require` は暗号化だけで、相手の確認をしない（psql の場合）。

**ルート 2: SSM のポート転送で、手元の PC から接続する**

```bash
# アプリサーバー（EC2）の ID と、RDS のエンドポイントを指定する
aws ssm start-session \
  --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["login-app-db.xxxx.ap-southeast-2.rds.amazonaws.com"],"portNumber":["5432"],"localPortNumber":["15432"]}' \
  --region ap-southeast-2
```

- このコマンドを実行したままにすると、手元の `localhost:15432` が、RDS につながる（手元の PC で、別の PostgreSQL が 5432 を使っていても競合しないよう、15432 にしている）。
- 別のターミナルで、`psql -h localhost -p 15432 -U postgres -d app` と入力して接続する。
- **手元の PC 経由の接続では、証明書の名前（ホスト名）が合わない**ため、`verify-full` は使えない。**管理作業だけに使い、アプリはこの方法を使わない。**

## 7. 手順 D：アプリ用のユーザーを作る（最小権限）

**なぜ**: 最高権限（マスターユーザー）をアプリに渡すと、万一の漏えいで DB 全体が乗っ取られるため。アプリ用には、必要な権限だけを持つユーザーを作ります。

**先に、パスワードを作る**（アプリサーバーの中で。画面に出る値をメモしない。直接 Secrets Manager に入れる。08 章で手順を説明する）

```bash
# 英数字だけの強いパスワードを作る（記号を含めない。接続文字列で壊れないようにするため）
openssl rand -hex 24
```

**次に、`psql` でマスターユーザーとして接続し、次を実行する**

```sql
-- パスワードは、ここに直接書かない（履歴やログに残るため）。作成後に、\password で設定する
CREATE ROLE app_user LOGIN;
\password app_user
-- ↑ 2 回聞かれる。上で作ったパスワードを貼る

-- アプリの DB に接続できるようにする
GRANT CONNECT ON DATABASE app TO app_user;

-- マイグレーションツール（drizzle-kit）は、管理用のスキーマ「drizzle」を作る。
-- そのため、DB への CREATE 権限が必要
GRANT CREATE ON DATABASE app TO app_user;

-- public スキーマで、テーブルの作成・読み書きを許す
GRANT USAGE, CREATE ON SCHEMA public TO app_user;
```

> **この構成の割り切り**: マイグレーション（テーブルの作成）も、アプリの実行も、`app_user` 1 つで行う。権限が広めになる。**小さな構成の間はこれでよい。** 利用者が増えたら、「マイグレーション用」と「実行用（読み書きだけ）」に分ける。

**パスワードの扱い**

- パスワードは、**Secrets Manager** に保存する（平文のファイルに書かない。08 章）。
- `DATABASE_URL` の形式: `postgres://app_user:<パスワード>@<エンドポイント>:5432/app`
  - **接続文字列に `sslmode=` を付けない。** 次の「TLS の設定」で、環境変数で指定する。
  - パスワードに記号が入ると、接続文字列が壊れる。**英数字だけ**にする（上の `openssl rand -hex 24`）。

### TLS（暗号化）の設定：アプリで接続できるようにする

RDS（PostgreSQL 15 以降）は、暗号化なしの接続を既定で拒否します。アプリ（`packages/db` は `pg` を使用）には、次の 2 つの環境変数で TLS を指定します。**コードは変えなくてよい**（`pg` が、環境変数 `PGSSLMODE` を読む）。

| 環境変数              | 値                                       | 意味                                                            |
| --------------------- | ---------------------------------------- | --------------------------------------------------------------- |
| `PGSSLMODE`           | `verify-full`                            | 暗号化し、相手が本物の RDS かも確認する                         |
| `NODE_EXTRA_CA_CERTS` | `/opt/login-app/certs/global-bundle.pem` | Node.js に、RDS の証明書を信頼させる（手順 C で置いたファイル） |

> **接続文字列に `?sslmode=require` を付ける方法は、使わない。** `pg` の現在の仕様では、`require` も `verify-full` と同じ厳しい確認になる（警告が出る）うえ、RDS の証明書を信頼させる設定が別に必要で、将来の版では意味が変わる予定。環境変数で指定するほうが、意図が分かりやすい。
>
> **接続できないとき**: `self-signed certificate in certificate chain` と出たら、`NODE_EXTRA_CA_CERTS` のパスが違う、または、アプリを再起動していない。`no pg_hba.conf entry ... no encryption` と出たら、`PGSSLMODE` が渡っていない。

**本番の考え方（参考）**: 接続数が増えたら RDS Proxy（接続の集約）を検討する。小さな構成では不要。

## 8. 手順 E：バックアップを確認する（自動バックアップ）

- RDS → 対象の DB → **Maintenance & backups（メンテナンスとバックアップ）** タブ。
- **Automated backups** が「有効」で、**Backup retention period** が 7 日になっていることを確認する。
- **なぜ**: 自動バックアップは、保持期間の中から任意の時点に**復元**できる。誤って消した時の最後の砦。

**手動スナップショットを取る（大きな変更の前に）**

- RDS → 対象の DB → **Actions → Take snapshot**。
- 名前: `login-app-db-before-<変更内容>-<日付>`（**マイグレーションの前には、必ず取る**。08 章）。

**なぜ**: スナップショットは、自分の判断で「この時点」を残せるため。自動バックアップは保持期間を過ぎると消えるが、スナップショットは消すまで残る。

## 9. 手順 F：一時停止（Stop）と、その注意

- **Actions → Stop temporarily（一時停止）** で、DB を停止できる。
- **公式の記載**: 停止した DB は、**7 日後に自動で再開される**。
- **停止中も、ストレージの料金はかかる**。インスタンスの料金は止まる。
- 一時停止の時に、スナップショットを一緒に保存するか選べる。

**学習の使い方**

- 数日使わない時は、停止して料金を抑える。
- 7 日を過ぎると自動で起動するため、**「止めたまま忘れる」は避ける**。カレンダーに、再開の日を書いておく。

## 10. 手順 G：削除する（後片付け）

**順番が大事**

1. **削除保護をオフにする**: Modify → Deletion protection のチェックを外して、Apply immediately。
2. **Delete**: Actions → Delete。
3. **Create final snapshot（最後のスナップショット）**: 学習データを残したいなら、チェックを入れる。
4. 確認のため、`delete me` と入力して削除する。

**なぜ最後のスナップショットを取るか**: 削除後は、自動バックアップも消える。後で必要になった時に、スナップショットから戻せるように。

**CLI**

```bash
aws rds modify-db-instance --db-instance-identifier login-app-db \
  --no-deletion-protection --apply-immediately --region $REGION

aws rds delete-db-instance --db-instance-identifier login-app-db \
  --final-db-snapshot-identifier login-app-db-final-$(date +%Y%m%d) \
  --region $REGION
```

**後で確認すること**

- スナップショットが残っていれば、保存料金がかかる。不要なら削除する（RDS → Snapshots）。
- サブネットグループ・セキュリティグループは、DB を消した後で、02 章の手順で消せる。

## 11. 運用

### 11.1 毎週・毎月の確認

| 作業                                       | 頻度                                  | 理由                                                                           |
| ------------------------------------------ | ------------------------------------- | ------------------------------------------------------------------------------ |
| 自動バックアップが有効か                   | 毎月                                  | 復元できない状態を防ぐ                                                         |
| ストレージの使用量（Free storage space）   | 毎月                                  | 容量不足で DB が止まるのを防ぐ                                                 |
| CloudWatch の接続数・CPU                   | 毎月                                  | 異常な負荷に気づくため                                                         |
| マイナーアップデート（メンテナンス）の通知 | 通知が来たら                          | セキュリティ修正を取り込むため                                                 |
| `app_user` のパスワードの変更              | 年 1 回、または漏えいの疑いがあるとき | 古いパスワードの悪用を防ぐ（マスターは AWS が自動で変更。手順 A の注意を参照） |

### 11.2 CloudWatch アラーム（例）

- **FreeStorageSpace** が 2 GiB 以下になったら通知（容量不足の予兆）。
- **CPUUtilization** が 80% を 15 分以上続いたら通知。
- **DatabaseConnections** が想定より多ければ通知（アプリの接続漏れの予兆）。

### 11.3 復元の練習（月 1 回が理想）

1. スナップショットから、**別の名前で**新しい DB を作る（Restore snapshot）。
2. 接続して、データが読めるかを確認する。
3. 練習用の DB は、確認後に削除する。

**なぜ**: バックアップは「復元できて初めて意味がある」。練習しておけば、本番の事故の時に慌てない。

## 12. 要確認

1. 簡易版で RDS の作成（db.t4g.micro・Standard create・Managed master credentials）が、すべて使えるか
2. マスターパスワードの自動ローテーションの周期（公式「Password management with Amazon RDS and AWS Secrets Manager」で確認）
3. PostgreSQL 16 の利用可能な版番号（`describe-db-engine-versions` で確認）
4. RDS の証明書バンドルの入手先と、ファイル名（公式「Using SSL/TLS to encrypt a connection to a DB instance」で確認）
5. `drizzle-kit migrate` が `GRANT CREATE ON DATABASE` を必要とするか（08 章の手順で、実際に実行して確認する。権限エラーが出たら、この GRANT が足りない）
