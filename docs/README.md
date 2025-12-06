# 環境準備

## ローカル開発環境

### 証明書の作成

```bash
openssl req -x509 -newkey rsa:4096 -nodes \
  -keyout docs/certs/localhost-key.pem \
  -out docs/certs/localhost.pem \
  -days 365 \
  -subj "/CN=localhost"
```

### hostファイルの編集
 
ローカルの `hosts` ファイルに以下エントリーを追加

```
127.0.0.1       wordpress.localhost
127.0.0.1       traefik.localhost
```

