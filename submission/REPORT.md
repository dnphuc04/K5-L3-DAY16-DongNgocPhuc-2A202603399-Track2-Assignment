# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Phuc Dong · 2A202603399 |
| Cloud và cách triển khai | AWS CLI, CloudFormation và ECS Fargate |
| Tên lab và Region | `day16-2a202603399` · Sydney (`ap-southeast-2`) |
| Release, provider và model | `v1` · `openai` · `gpt-4.1-mini` |
| Image digest | `sha256:95d591e7885aad967f38f1d6e80206aac775f5ce5360b9156a7f0d83bde7ac18` |

## Deploy và kiểm chứng API

CloudFormation cập nhật stack thành công. ECS báo một task đang chạy và dịch vụ đạt trạng thái ổn định.

```text
Deployed v1 (sha256:95d591e7885aad967f38f1d6e80206aac775f5ce5360b9156a7f0d83bde7ac18). Run aws/lab.sh endpoint to get the task URL.
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "29fddab95c42490399787fc490f0bfe3", "reply": "Theo ghi chú Day 16 về AWS, triển khai chatbot trên cloud gồm các bước chính: Đưa image chatbot lên ECR để lưu trữ, dùng ECS để lên lịch dịch vụ, Fargate cung cấp máy chủ tính toán cho dịch vụ, và CloudWatch để nhận log từ chatbot. Nếu bạn cần hướng dẫn cụ thể cho GCP hoặc về secret, tôi có thể giúp nhé!"}
```

## Đối chiếu log

Log CloudWatch có cùng `request_id` với `DAY16_SMOKE`. Release là `v1`, độ trễ là 5.167 giây và có một lần gọi tool.

```text
INFO:     chat_ok request_id=29fddab95c42490399787fc490f0bfe3 version=v1 latency_ms=5167 tool_calls=1
```

## Danh tính, đường request và secret

Phiên tạm thời của `AccountFullAccessRole` qua AWS CLI profile `day16` triển khai hạ tầng. Khi task khởi động, ECS dùng task execution role để kéo image từ ECR, đọc đúng secret trong AWS Secrets Manager và chuyển log đến CloudWatch. ECS đưa key vào container dưới tên `LLM_API_KEY`.

Request đi từ máy local đến public IPv4 của task qua security group cho phép TCP 8080 từ IPv4 `/32` của máy gọi. Container xử lý `/chat` và gọi OpenAI qua HTTPS.

## Dọn tài nguyên

Đã chạy `./aws/lab.sh destroy` cho lab `day16-2a202603399` và nhận xác nhận:

```text
cleanup_ok lab=day16-2a202603399
```

Đã lên lịch xóa secret riêng bằng `aws secretsmanager delete-secret` trong
Region `ap-southeast-2`. AWS trả về:

```json
{
    "Name": "day16/day16-2a202603399/llm-api-key/openai",
    "DeletionDate": "2026-12-30T17:45:08.071000+07:00"
}
```

## Phần tự chọn hoặc lỗi đã xử lý

Lần đầu, kết nối từ máy local đến cổng 8080 bị timeout dù health check nội bộ trả 200. Sau khi đổi mạng và cập nhật CIDR của stack, lệnh `verify` thành công với cùng release và image digest.
