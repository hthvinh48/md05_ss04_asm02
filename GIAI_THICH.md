# Giải thích cơ chế healthcheck và volume

## Vấn đề
- `depends_on` dạng danh sách chỉ đợi container được *khởi động*, không đợi dịch vụ bên trong
  *sẵn sàng*. PostgreSQL cần vài giây khởi tạo nên backend kết nối sớm sẽ crash.
- Dữ liệu trong container là tạm thời, `docker compose down` xóa container nên mất dữ liệu.

## Healthcheck
- postgres: `pg_isready -U admin -d storex_db` trả về mã 0 khi DB chấp nhận kết nối.
- redis: `redis-cli ping` trả về PONG khi Redis sẵn sàng.
- interval: chu kỳ kiểm tra; timeout: thời gian chờ mỗi lần; retries: số lần thất bại liên tiếp
  trước khi bị coi là unhealthy; start_period: thời gian khởi động ban đầu (lỗi trong giai đoạn
  này chưa bị tính).

## depends_on với condition: service_healthy
- Backend chỉ được tạo/khởi động khi postgres và redis đạt trạng thái healthy.

## Volume
- Named volume `postgres-data` mount vào /var/lib/postgresql/data, do Docker quản lý.
- `docker compose down` chỉ xóa container và network, volume vẫn còn. Dữ liệu chỉ mất khi dùng
  `down -v`.