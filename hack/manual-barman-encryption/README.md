# Manual Barman Encryption Validation

## Build the sidecar image

```bash
task build-sidecar-image
```

This task starts/uses a local registry and publishes the image as:

`localhost:5000/sidecar-barman-cloud:testing`

## Prepare local restore directory

```bash
mkdir -p /tmp/barman-manual/restore
```

## Prepare encryption config

```bash
cp hack/manual-barman-encryption/client-encryption.example.json /tmp/barman-manual/client-encryption.json
```

```bash
openssl rand -base64 32
```

Replace `key256b64` in `/tmp/barman-manual/client-encryption.json` with that value.

## Export S3 settings on host

```bash
export AWS_ACCESS_KEY_ID="<your-access-key>"
export AWS_SECRET_ACCESS_KEY="<your-secret-key>"
export AWS_DEFAULT_REGION="eu-central-3"
export BARMAN_DESTINATION="s3://<bucket>"
export BARMAN_SERVER_NAME="manual-encryption-test"
export BARMAN_ENDPOINT_URL="https://s3.eu-central-3.ionoscloud.com"
export PGPASSWORD="postgres"
```

## Start test PostgreSQL

```bash
docker network create barman-manual || true

docker run -d --rm \
  --name pgtest \
  --network barman-manual \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=postgres \
  postgres:17
```

```bash
docker exec -e PGPASSWORD=postgres pgtest \
  psql -U postgres -d postgres -c \
  "create table if not exists encryption_test(msg text); insert into encryption_test values ('manual-test-2026-05-06');"
```

## Run backup manually (host command)

```bash
docker run --pull always --rm \
  --user 0:0 \
  --network barman-manual \
  --volumes-from pgtest \
  --entrypoint barman-cloud-backup \
  -e AWS_ACCESS_KEY_ID \
  -e AWS_SECRET_ACCESS_KEY \
  -e AWS_DEFAULT_REGION \
  -e PGPASSWORD \
  -e BARMAN_DESTINATION \
  -e BARMAN_SERVER_NAME \
  -e BARMAN_ENDPOINT_URL \
  -v /tmp/barman-manual/client-encryption.json:/etc/barman/client-encryption.json:ro \
  localhost:5000/sidecar-barman-cloud:testing \
  --cloud-provider aws-s3 \
  --endpoint-url "$BARMAN_ENDPOINT_URL" \
  --name manual-test \
  --client-encryption /etc/barman/client-encryption.json \
  -h pgtest -U postgres -d postgres \
  "$BARMAN_DESTINATION" \
  "$BARMAN_SERVER_NAME"
```

List backups:

```bash
docker run --pull always --rm \
  --entrypoint barman-cloud-backup-list \
  -e AWS_ACCESS_KEY_ID \
  -e AWS_SECRET_ACCESS_KEY \
  -e AWS_DEFAULT_REGION \
  -e BARMAN_DESTINATION \
  -e BARMAN_SERVER_NAME \
  -e BARMAN_ENDPOINT_URL \
  localhost:5000/sidecar-barman-cloud:testing \
  --cloud-provider aws-s3 \
  --endpoint-url "$BARMAN_ENDPOINT_URL" \
  "$BARMAN_DESTINATION" \
  "$BARMAN_SERVER_NAME"
```

```bash
export BACKUP_ID="<backup-id>"
```

## Full Postgres reset before restore

```bash
docker rm -f pgrestore pgtest 2>/dev/null || true
rm -rf /tmp/barman-manual/restore
mkdir -p /tmp/barman-manual/restore
```

## Run restore manually (host command)

```bash
docker run --pull always --rm \
  --user 0:0 \
  --entrypoint barman-cloud-restore \
  -e AWS_ACCESS_KEY_ID \
  -e AWS_SECRET_ACCESS_KEY \
  -e AWS_DEFAULT_REGION \
  -e BARMAN_DESTINATION \
  -e BARMAN_SERVER_NAME \
  -e BARMAN_ENDPOINT_URL \
  -v /tmp/barman-manual/restore:/restore \
  -v /tmp/barman-manual/client-encryption.json:/etc/barman/client-encryption.json:ro \
  localhost:5000/sidecar-barman-cloud:testing \
  --cloud-provider aws-s3 \
  --endpoint-url "$BARMAN_ENDPOINT_URL" \
  --client-encryption /etc/barman/client-encryption.json \
  "$BARMAN_DESTINATION" \
  "$BARMAN_SERVER_NAME" \
  "$BACKUP_ID" \
  /restore
```

After restore, bring up PostgreSQL from `/tmp/barman-manual/restore` and verify that
`select * from encryption_test;`
returns the inserted test row.
