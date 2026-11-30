# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Trương Hoàng Tùng - 2A202603651 |
| Cloud và cách triển khai | AWS · AWS CLI (`./aws/lab.sh deploy` / `destroy`, CloudFormation, ECR, ECS Fargate, CloudWatch Logs, Secrets Manager) |
| Tên lab và Region | `day16-tung-2a202603651` · `ap-southeast-2` |
| Release, provider và model | `v1` · `openai` · `gpt-5.4-mini` |
| Image digest | `sha256:d8c36ae0160ca82d4496cc01fcd1784684b99df7c0d5c38cb63d16f4c0220012` |

## Deploy và kiểm chứng API

- **Tạo secret (`./aws/lab.sh create-secret`, đã che Account ID):**

```text
arn:aws:secretsmanager:ap-southeast-2:<AWS_ACCOUNT_ID>:secret:day16/day16-tung-2a202603651/llm-api-key/openai-NxGRa4
```

- **Triển khai stack và dịch vụ ECS Fargate (`./aws/lab.sh deploy v1`):**

```text
Successfully created/updated stack - day16-tung-2a202603651
Deployed v1 (sha256:d8c36ae0160ca82d4496cc01fcd1784684b99df7c0d5c38cb63d16f4c0220012). Run aws/lab.sh endpoint to get the task URL.
```

- **Kiểm chứng API trên cloud (`./aws/lab.sh verify` gọi `/healthz`, `/version`, `/chat`):**

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-5.4-mini", "provider": "openai", "request_id": "2ec991cc8b734265857996f3d6ec6797", "reply": "Theo ghi chú Day 16 trên AWS, các bước triển khai chatbot trên cloud là:\n\n1. **Đóng gói ứng dụng thành Docker image**\n2. **Đẩy image lên ECR** để lưu trữ\n3. **Tạo service trên ECS** để quản lý và chạy ứng dụng\n4. **Dùng Fargate** để cấp compute, không cần quản lý server\n5. **Gửi logs sang CloudWatch** để theo dõi và debug\n\nTóm gọn: **ECR lưu image, ECS chạy service, Fargate cung cấp compute, CloudWatch nhận logs**."}
```

## Đối chiếu log

- **Log Group CloudWatch (`/ecs/day16-tung-2a202603651` qua `./aws/lab.sh logs`):**

```text
2026-11-30T10:15:08.349000+00:00 ecs/chatbot/be818d9837f5459f8d7b9186c1e8034e INFO:     agent_ready version=v1 provider=openai model=gpt-5.4-mini
2026-11-30T10:17:05.852000+00:00 ecs/chatbot/be818d9837f5459f8d7b9186c1e8034e INFO:     chat_ok request_id=2ec991cc8b734265857996f3d6ec6797 version=v1 latency_ms=6012 tool_calls=2
```

- **Kết quả đối chiếu:**
  - `request_id`: `2ec991cc8b734265857996f3d6ec6797` (khớp hoàn toàn giữa response `/chat` trong `DAY16_SMOKE` và dòng `chat_ok` trên CloudWatch Logs).
  - `version` (release): `v1`
  - `tool_calls`: `2` (`latency_ms=6012`)

## Danh tính, đường request và secret

- **Danh tính deploy vs. danh tính runtime:**
  - **Danh tính deploy:** IAM User `day16-cli` do học viên tự tạo trong tài khoản AWS cá nhân (gắn `AdministratorAccess`, xác thực qua AWS CLI profile; không dùng root user). Danh tính này thực hiện tạo secret trong Secrets Manager, triển khai/thu hồi CloudFormation stack, push image lên ECR và truy vấn log trên CloudWatch.
  - **Danh tính runtime:** IAM Role `TaskExecutionRole` do CloudFormation tạo cho dịch vụ `ecs-tasks.amazonaws.com` (giới hạn `aws:SourceAccount`). Role này chỉ có quyền kéo image từ ECR repository `day16-tung-2a202603651`, ghi log vào log group `/ecs/day16-tung-2a202603651` (`logs:CreateLogStream`, `logs:PutLogEvents`), và gọi `secretsmanager:GetSecretValue` trên đúng ARN secret đã tạo. Mã chatbot chỉ gọi HTTPS ra API LLM bên ngoài nên container không cần ECS Task Role.
- **Đường đi của request tới container:**
  - Request HTTP từ máy học viên gửi tới Public IPv4 của Fargate task ở cổng `8080` → đi qua Internet vào **Internet Gateway** của VPC (`10.16.0.0/16`) → vào **Public Subnet** (`10.16.1.0/24` hoặc `10.16.2.0/24`) → qua **Security Group (`ChatbotSecurityGroup`)** kiểm tra rule inbound TCP `8080` chỉ cho phép từ IPv4 `/32` của học viên (`STUDENT_CIDR`) → vào container `chatbot` lắng nghe trên cổng `8080`.
  - Khi chatbot gọi OpenAI API, traffic đi chiều outbound TCP `443` (HTTPS) tới `0.0.0.0/0` qua Internet Gateway.
- **Cách runtime nhận key:**
  - Key API được giữ trong file `.env` trên máy cá nhân (không đưa vào Docker image hay Git) và được đưa vào **AWS Secrets Manager** (`day16/day16-tung-2a202603651/llm-api-key/openai`) bằng lệnh `./aws/lab.sh create-secret`.
  - Lúc khởi động container, ECS sử dụng `TaskExecutionRole` để đọc giá trị từ ARN secret tương ứng và inject vào biến môi trường `LLM_API_KEY` thông qua mục `Secrets` của ECS Task Definition; key không nằm trong code, image hoặc log ứng dụng.

## Dọn tài nguyên

- **Tên lab và Region:** `day16-tung-2a202603651` · `ap-southeast-2`
- **Lệnh thu hồi stack (`./aws/lab.sh destroy`):**

```text
cleanup_ok lab=day16-tung-2a202603651
```

- **Lệnh xóa secret tự tạo (`aws secretsmanager delete-secret --region ap-southeast-2 --secret-id "arn:aws:secretsmanager:ap-southeast-2:<AWS_ACCOUNT_ID>:secret:day16/day16-tung-2a202603651/llm-api-key/openai-NxGRa4"`):**

```json
{
    "ARN": "arn:aws:secretsmanager:ap-southeast-2:<AWS_ACCOUNT_ID>:secret:day16/day16-tung-2a202603651/llm-api-key/openai-NxGRa4",
    "Name": "day16/day16-tung-2a202603651/llm-api-key/openai",
    "DeletionDate": "2026-12-30T17:38:33.516000+07:00"
}
```

## Phần tự chọn hoặc lỗi còn gặp

- **Thử phát hành và quay lui L4 (`v1 → v2 → v1`):**
  1. **Deploy `v2` (`./aws/lab.sh deploy v2`):**
     ```text
     Deployed v2 (sha256:d8c36ae0160ca82d4496cc01fcd1784684b99df7c0d5c38cb63d16f4c0220012). Run aws/lab.sh endpoint to get the task URL.
     ```
  2. **Verify `v2` (`./aws/lab.sh verify`):**
     ```text
     DAY16_SMOKE {"status": "ok", "version": "v2", "model": "gpt-5.4-mini", "provider": "openai", "request_id": "8136f2483e844066ac6b4ded267fed59", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước chính:\n\n1. **Đóng gói ứng dụng thành Docker image**\n2. **Đẩy image lên ECR**\n3. **Tạo ECS service để chạy container**\n4. **Dùng Fargate để cấp compute**\n5. **Cấu hình CloudWatch để nhận logs**\n\nNếu bạn muốn, mình có thể tóm tắt thành sơ đồ luồng triển khai rất ngắn gọn."}
     ```
  3. **Quay lui về `v1` (`./aws/lab.sh deploy v1`):** tái sử dụng đúng image digest của `v1`:
     ```text
     Deployed v1 (sha256:d8c36ae0160ca82d4496cc01fcd1784684b99df7c0d5c38cb63d16f4c0220012). Run aws/lab.sh endpoint to get the task URL.
     ```
  4. **Verify sau quay lui `v1` (`./aws/lab.sh verify`):**
     ```text
     DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-5.4-mini", "provider": "openai", "request_id": "92fe9b28c14549e7b8fa500ae2160f6b", "reply": "Theo ghi chú Day 16, quy trình triển khai chatbot trên cloud (AWS) gồm các bước chính:\n\n1. **Đóng gói ứng dụng thành Docker image**\n2. **Đẩy image lên ECR** để lưu trữ\n3. **Dùng ECS để chạy và quản lý service**\n4. **Chạy compute bằng Fargate**\n5. **Gửi log về CloudWatch** để theo dõi\n\nTóm gọn: **ECR lưu image → ECS chạy service → Fargate cấp compute → CloudWatch nhận logs**."}
     ```
- **Ghi chú lỗi đã gặp & xử lý:**
  - Lần chạy đầu bị rollback ở `Service` (`AccessDeniedException` khi `TaskExecutionRole` đọc secret) do biến tạm truyền ARN secret bị dư ký tự cuối; sau khi sửa đúng ARN và chạy lại `deploy v1`, dịch vụ khởi chạy thành công.
  - Ở lượt `verify` đầu tiên sau khi quay lui `v1`, kết nối trả về `URLError` do IP public máy thay đổi tạm thời so với rule `STUDENT_CIDR` (`203.205.17.217/32`); chạy lại `verify` khi IP khớp `203.205.17.217` đã thành công (`200 OK`).

