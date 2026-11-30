# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · Terraform (`./aws/lab.sh deploy-tf v1`) |
| Tên lab và Region | `day16-buingochung-03770-tf` · `ap-southeast-2` |
| Release, provider và model | `v1` · `deepseek` · `deepseek-chat` |
| Image digest | `sha256:d34afa616c20d2e5f75db024888c62aec2315501cca05783fbd9e7b773eb8925` |

## Deploy và kiểm chứng API

Terraform xác nhận:

```text
Deployed v1 (sha256:d34afa616c20d2e5f75db024888c62aec2315501cca05783fbd9e7b773eb8925). Run aws/lab.sh endpoint to get the task URL.
```

Endpoint đã chạy trên ECS Fargate trong lúc kiểm tra. Smoke test trả `status: ok`, đúng release, provider và model, kèm phản hồi chatbot:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "deepseek-chat", "provider": "deepseek", "request_id": "8369af06a43f4b288f9ddff70902899a", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot lên cloud gồm những bước nào?\n\n**Trên AWS:**\n- Build Docker image và đẩy lên **ECR** (nơi lưu image)\n- **ECS** điều phối service, chạy trên **Fargate** (compute)\n- Log được gửi về **CloudWatch**\n\n**Trên Google Cloud:**\n- Đẩy image lên **Artifact Registry**\n- **Cloud Run** phục vụ container\n- Log được gửi về **Cloud Logging**\n\n**Xử lý secrets (áp dụng cho cả hai):**\n- Truyền credentials vào lúc container khởi động\n- Không để giá trị bí mật nằm trong image hay trong log của ứng dụng"}
```

## Đối chiếu log

CloudWatch ghi nhận cùng request và release:

```text
chat_ok request_id=8369af06a43f4b288f9ddff70902899a version=v1 latency_ms=2275 tool_calls=3
```

Bằng chứng:

- [Khởi động ứng dụng và health checks](../evidence/aws-terraform/01-startup-healthchecks.png)
- [Request thành công và dòng chat_ok](../evidence/aws-terraform/02-chat-ok-verification.png)

## Danh tính, đường request và secret

- **Deploy:** AWS CLI profile `day16`, phiên assume role `AccountFullAccessRole`; danh tính này tạo và quản lý hạ tầng Terraform.
- **Runtime:** ECS task execution role của lab kéo image từ ECR, ghi log vào CloudWatch và đọc parameter lúc khởi động. Task không gắn application task role riêng.
- **Đường request:** Máy học viên gọi endpoint công khai của ECS task qua TCP 8080; FastAPI xử lý `/healthz`, `/version` và `/chat`. Chat agent gọi DeepSeek qua HTTPS và dùng tool tra cứu ghi chú Day 16. Kết quả `/chat` trả `request_id`; ứng dụng ghi `chat_ok` cùng ID đó vào CloudWatch.
- **Secret:** API key được lưu dưới dạng SSM Parameter Store `SecureString`, sau đó ECS inject vào biến `LLM_API_KEY` lúc container khởi động. Giá trị key không nằm trong image hoặc log ứng dụng.

## Dọn tài nguyên

Đã chạy `./aws/lab.sh destroy-tf` cho lab `day16-buingochung-03770-tf`. Terraform báo `Destroy complete! Resources: 18 destroyed.` và script xác nhận `cleanup_ok lab=day16-buingochung-03770-tf`.

## Phần tự chọn hoặc lỗi còn gặp

Không thực hiện L4 phát hành `v2` rồi quay lui về `v1`; đây là phần tự chọn. Trong quá trình setup trên Windows/Git Bash đã gặp lỗi chuyển đổi đường dẫn và Docker credential helper; đã sửa tương thích trong checkout để hoàn tất luồng AWS Terraform. Không còn tài nguyên AWS của lượt lab.
