# LXD と Docker Compose の間でデータを移行する

この手順では、kaikei-san の SQLite データベースを LXD コンテナと Docker Compose 環境の間で移行します。LXD 側が kaikei-san のホスト版（Alpine / Ubuntu / Debian に直接インストール）でも Docker Compose 版でも、同じ `scripts/backup.sh` でバックアップと復元ができます。

移行するのは貸し借りの記録が入ったデータベースです。Discord bot の `TOKEN`、`GUILD_ID`、`LOG_LEVEL` は移行先で別途設定してください。

## 移行時の注意

- 同じ `TOKEN` の bot を同時に起動しないでください。切り替え元の bot を停止してから、移行先を起動します。
- 復元すると移行先の現在のデータベースは置き換わります。復元スクリプトは実行前に移行先の DB をカレントディレクトリへ `kaikei-pre-restore-日時.db` として退避します。
- 移行元と移行先で、kaikei-san のバージョンを揃えてから移行してください。
- バックアップファイルには取引記録が含まれます。アクセスを制限した方法で転送し、移行完了後は不要なコピーを削除してください。

## 事前準備

移行先に kaikei-san をインストールし、`.env`（Docker Compose）または `/etc/kaikei-san/kaikei-san.env`（ホスト版）を設定します。移行先のバージョンを移行元と揃えてください。

Docker Compose 版では、`docker-compose.yaml` のあるリポジトリ内で `scripts/backup.sh` を実行します。ホスト版のインストーラは `/opt/kaikei-san` にソースを取得しますが、インストール後の構成によっては `scripts/backup.sh` が存在しません（`src/`、`requirements.txt`、`venv/` だけの構成など）。その場合は、インストール済みコミットと同じ版のスクリプトを `/tmp/backup.sh` へ取得し、そこから実行してください。

Alpine の LXD コンテナでは、まず導入コミットを確認します。

```sh
kaikei-san-ctl status
```

表示されたコミット ID を URL の `<コミットID>` に入れて取得します。

```sh
wget -O /tmp/backup.sh https://raw.githubusercontent.com/nllacc/kaikei-san/<コミットID>/scripts/backup.sh
chmod 700 /tmp/backup.sh
```

`backup.sh` は `/opt/kaikei-san/venv/bin/python` を使ってホスト版の DB を操作します。実行時のカレントディレクトリは `/opt/kaikei-san` にしてください。ホスト版の既定 DB パスは `/var/lib/kaikei-san/kaikei.db` です。

以下の例ではバックアップファイルを `kaikei-migration.db` とします。実際のパスに置き換えてください。パスに空白を含めないでください。

## LXD のホスト版から Docker Compose 版へ

### 1. LXD 内でバックアップを作成する

LXD コンテナ内で root として実行します。

```sh
cd /opt/kaikei-san
sh /tmp/backup.sh backup /tmp/kaikei-migration.db --mode native
```

バックアップファイルを LXD ホストへコピーします。

```sh
lxc file pull <コンテナ名>/tmp/kaikei-migration.db ./kaikei-migration.db
```

### 2. 移行元 bot を停止する

LXD コンテナ内で実行します。

```sh
# Ubuntu / Debian
systemctl stop kaikei-san

# Alpine を使っている場合はこちら
rc-service kaikei-san stop
```

### 3. Docker Compose 側へファイルを転送して復元する

バックアップを Docker Compose ホストへ安全な方法（たとえば `scp`）で転送し、Compose プロジェクトのディレクトリで実行します。

```sh
docker-compose up -d
sh scripts/backup.sh restore ./kaikei-migration.db --mode docker
```

スクリプトが DB の整合性を検証し、確認後に Compose サービスを一時停止して復元し、再起動します。対話確認を省略する場合は `--yes` を付けます。

## Docker Compose 版から LXD のホスト版へ

### 1. Docker Compose 内でバックアップを作成する

Compose プロジェクトのディレクトリで実行します。

```sh
sh scripts/backup.sh backup ./kaikei-migration.db --mode docker
```

### 2. 移行元 bot を停止する

```sh
docker-compose stop kaikeisan
```

### 3. LXD コンテナへファイルを転送して復元する

バックアップファイルを LXD ホストへ転送してから、LXD コンテナへコピーします。

```sh
lxc file push ./kaikei-migration.db <コンテナ名>/tmp/kaikei-migration.db
lxc exec <コンテナ名> -- sh -c 'cd /opt/kaikei-san && sh /tmp/backup.sh restore /tmp/kaikei-migration.db --mode native'
```

ホスト版の復元は root 権限が必要です。`lxc exec` は既定で root ですが、異なるユーザーを指定する場合は root で実行してください。スクリプトがサービスを一時停止して復元し、復元前に稼働していた場合は再起動します。

## Docker Compose 同士の移行

Docker Compose 側で作成したバックアップを移行先へ転送し、移行先の Compose プロジェクトディレクトリで次を実行します。

```sh
docker-compose up -d
sh scripts/backup.sh restore ./kaikei-migration.db --mode docker
```

移行元 Compose サービスは、バックアップ後に `docker-compose stop kaikeisan` で停止してください。

## 復元後の確認

移行先サービスが起動していること、ログにエラーがないことを確認します。

```sh
# Docker Compose
docker-compose logs --tail=100 kaikeisan

# Ubuntu / Debian のホスト版
systemctl status kaikei-san
journalctl -u kaikei-san -n 100

# Alpine のホスト版
rc-service kaikei-san status
tail -n 100 /var/log/messages
```

Discord で `/kaikei` と `/history` を実行し、記録が引き継がれていることを確認してください。問題があれば、復元前に自動作成された `kaikei-pre-restore-日時.db` を使って移行先を戻せます。

## オプション

構成は通常自動判別されます。両方の環境が同じホスト上にある場合や判別できない場合は、`--mode docker` または `--mode native` を指定します。確認プロンプトの省略には `--yes` を指定します。

```sh
sh scripts/backup.sh backup ./kaikei-migration.db --mode docker
sh scripts/backup.sh restore ./kaikei-migration.db --mode native --yes
```

ホスト版の既定 DB パスは `/var/lib/kaikei-san/kaikei.db` です。異なる場所を使う場合は `KAIKEI_DB_PATH` で指定できます。詳細は [README のバックアップ / 復元](../README.md#バックアップ--復元) を参照してください。
