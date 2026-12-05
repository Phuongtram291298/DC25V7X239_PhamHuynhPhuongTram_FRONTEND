# contactbook-frontend

Frontend (Vue 3 + Vite) cho ứng dụng Quản lý danh bạ - CT449 buổi 3, 4.

## Chạy dự án

1. Chạy API server (buổi 1, 2) ở cổng 3000 (MongoDB phải đang chạy).
2. Trong thư mục này:

```
npm install
npm run dev
```

3. Mở http://localhost:3001/

Các yêu cầu `/api/...` được Vite proxy sang http://localhost:3000/ (xem `vite.config.js`).
