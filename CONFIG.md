# Vidsonet Backend - Configuration Guide

## 🔒 Cấu hình cho môi trường phát triển (Development)

### Bước 1: Tạo file cấu hình local

Tạo file `src/main/resources/application-local.yaml` với nội dung:

```yaml
spring:
  datasource:
    username: root
    password: your_database_password

  ai:
    openai:
      api-key: your_gemini_api_key

app:
  jwt:
    secret: "your_jwt_secret_at_least_256_bits"

paypal:
  client-id: "your_paypal_client_id"
  client-secret: "your_paypal_secret"
```

### Bước 2: Chạy với profile local

```powershell
.\mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=local
```

Hoặc trong IDE, thêm vào VM options:
```
-Dspring.profiles.active=local
```

---

## 🚀 Cấu hình cho Production (GitHub/Deploy)

### Với GitHub Actions:

Thêm Secrets vào GitHub repository:
1. Vào Settings → Secrets and variables → Actions
2. Thêm các secrets:
   - `DB_USERNAME`
   - `DB_PASSWORD`
   - `GEMINI_API_KEY`
   - `JWT_SECRET`
   - `PAYPAL_CLIENT_ID`
   - `PAYPAL_CLIENT_SECRET`

### Với Railway/Render/Heroku:

Thêm Environment Variables trong dashboard:
- `DB_USERNAME=root`
- `DB_PASSWORD=your_password`
- `GEMINI_API_KEY=your_key`
- `JWT_SECRET=your_secret`
- `PAYPAL_CLIENT_ID=your_id`
- `PAYPAL_CLIENT_SECRET=your_secret`

---

## 📝 Lưu ý

- ✅ `application.yaml` - Safe để push lên GitHub (chỉ chứa placeholders)
- ❌ `application-local.yaml` - **KHÔNG BAO GIỜ** push lên GitHub (đã được .gitignore)
- 🔐 Secrets thật được lưu trong GitHub Secrets hoặc Platform Environment Variables
