# Coolify VPS Kurulumu

Bu fork, projenin Coolify üzerinden VPS ortamında çalıştırılabilmesi için bazı değişiklikler içerir.

## Yapılan Değişiklikler
#### docker-compose.yaml içerisinde temporal-ui portu, olası port çakışmalarını önlemek için 8080 yerine 8081 olarak değiştirildi.
#### docker-compose.yaml içerisinde MAIN_URL, FRONTEND_URL, NEXT_PUBLIC_BACKEND_URL, JWT_SECRET, EMAIL_PROVIDER, RESEND_API_KEY, EMAIL_FROM_NAME, EMAIL_FROM_ADDRESS değerleri variables olarak değiştirildi.
#### docker-compose.yaml içerisinde ChatGPT plugins ve Custom MCP için configs: - source: postiz_nginx_config target: /etc/nginx/nginx.conf ve POSTIZ MCP OAUTH FIX(postiz_nginx_config için nginx.conf override) değişiklikleri uygulandı.

## Coolify Yapılandırması
Coolify, dynamicconfig klasörünü otomatik oluşturmasına rağmen development-sql.yaml dosyasını oluşturmayabilir.

### Bu durumda dosyayı manuel olarak oluşturun (değerler için fork'u kontrol et):
```
cat > /data/coolify/applications/{application_id}/dynamicconfig/development-sql.yaml <<'EOF'
limit.maxIDLength:
  - value: 255
    constraints: {}
EOF
```

{application_id} alanını kendi Coolify uygulama ID'niz ile değiştirin.

Dosyayı oluşturduktan sonra Coolify üzerinden uygulamayı yeniden deploy edin.

---

## Watch the Tutorial for docker-compose install:
[https://m.youtube.com/watch?v=A6CjAmJOWvA&t=5s](https://m.youtube.com/watch?v=A6CjAmJOWvA&t=5s)

## Warning
If you are upgrading from Postiz old version, please make sure you update your docker compose, you can read more here:
https://docs.postiz.com/installation/migration

### Configuration uses environment variables

The docker containers for Postiz are entirely configured with environment variables.

- **Option A** - environment variables in your `docker-compose.yml` file
- **Option B** - environment variables in a `postiz.env` file mounted in `/config` for the Postiz container only
- **Option C** - environment variables in a `.env` file next to your `docker-compose.yml` file (not recommended).

... or a mixture of the above options!

There is a [configuration reference](https://docs.postiz.com/configuration/reference) page with a list
of configuration settings.

Setup:
```
git clone https://github.com/gitroomhq/postiz-docker-compose
```

Then run:
```
docker compose up
```

Wait for it to load:

Open your website on https://localhost:4007
