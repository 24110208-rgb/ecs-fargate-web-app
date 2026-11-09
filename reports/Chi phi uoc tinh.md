# FINAL COST RECORD – ECS FARGATE WEB APP

## 1. Thông tin chung

| Thông tin | Nội dung |
|---|---|
| Tên đề tài | Container hóa ứng dụng web và triển khai lên Amazon ECS Fargate |
| Người thực hiện | Đỗ Lê Gia Hân |
| MSSV | 24110208 |
| Nền tảng | Amazon Web Services (AWS) |
| AWS Region | US East (N. Virginia) – `us-east-1` |
| Công cụ ước tính | AWS Pricing Calculator |
| Ngày xuất báo cáo | 09/11/2026 |
| Loại ghi nhận | Ước tính chi phí cuối cùng của đề tài |

## 2. Tổng quan chi phí

Kết quả được xuất từ AWS Pricing Calculator:

| Khoản mục | Chi phí |
|---|---:|
| Total Upfront Cost | 0.00 USD |
| Total Monthly Cost | 16.65 USD |
| Total 12 Months Cost | 199.80 USD |

**Tổng chi phí ước tính: 16.65 USD/tháng.**

Lưu ý: Đây là kết quả ước tính theo cấu hình và mức sử dụng được nhập vào AWS Pricing Calculator, không phải số tiền thực tế đã thanh toán hoặc hóa đơn AWS của dự án.

## 3. Chi tiết chi phí theo dịch vụ

Tất cả dịch vụ được cấu hình tại Region `US East (N. Virginia)`.

| STT | Dịch vụ AWS | Cấu hình chính | Chi phí/tháng |
|---:|---|---|---:|
| 1 | AWS Fargate | Linux, x86; 0.25 vCPU; 0.5 GB RAM; 8 task/tháng; trung bình 1 giờ/task; 20 GB ephemeral storage | 0.10 USD |
| 2 | Elastic Load Balancing | 1 Application Load Balancer (ALB) | 16.44 USD |
| 3 | Amazon Elastic Container Registry (ECR) | Dung lượng lưu trữ ước tính 0.1 GB/tháng | 0.01 USD |
| 4 | Amazon CloudWatch | 0.005 GB log ingestion; 1 dashboard; 1 Standard Resolution Alarm Metric | 0.10 USD |
| 5 | Amazon Simple Storage Service (S3) | S3 Standard: 0 GB/tháng | 0.00 USD |
| | **Tổng cộng** | | **16.65 USD** |

## 4. Cơ sở và giả định ước tính

### 4.1. Amazon ECS Fargate

Cấu hình ước tính sử dụng Linux/x86, 0.25 vCPU và 0.5 GB RAM, tương ứng với cấu hình task definition của dự án.

AWS Pricing Calculator được nhập:
- Số lượng task: 8 task/tháng.
- Thời gian chạy trung bình: 1 giờ/task.
- Ephemeral storage: 20 GB.

Mức 0.10 USD/tháng là kết quả của kịch bản giả định 8 task, mỗi task chạy trung bình 1 giờ. Đây không phải thời gian chạy thực tế được đo và tổng hợp từ ECS.

### 4.2. Elastic Load Balancing

Dự án sử dụng 1 Application Load Balancer để tiếp nhận HTTP traffic và phân phối yêu cầu đến các ECS Fargate task thông qua Target Group.

Chi phí ước tính: **16.44 USD/tháng**.

Mức này dựa trên giả định ALB hoạt động liên tục trong một tháng tiêu chuẩn của Pricing Calculator. Thời gian hoạt động thực tế của ALB trong quá trình thực hiện đề tài có thể khác với giả định này.

### 4.3. Amazon Elastic Container Registry

Dự án sử dụng Amazon ECR để lưu trữ Docker images phục vụ triển khai ứng dụng.

Dung lượng nhập vào AWS Pricing Calculator: **0.1 GB/tháng**.

Đây là giá trị ước tính phục vụ tính toán chi phí, không phải số liệu đo dung lượng lưu trữ thực tế của toàn bộ repository tại thời điểm xuất báo cáo.

Chi phí ước tính: **0.01 USD/tháng**.

### 4.4. Amazon CloudWatch

Dự án sử dụng CloudWatch để theo dõi log và giám sát trạng thái các thành phần triển khai.

Các thông số nhập vào Pricing Calculator:
- Standard Logs Data Ingested: 0.005 GB.
- Expected Logs Data Scanned: 0 GB.
- Number of Dashboards: 1.
- Number of Standard Resolution Alarm Metrics: 1.
- Các chỉ số và API request khác được nhập bằng 0 theo cấu hình bản ước tính.

Giá trị 0.005 GB là giả định về lượng log ingestion, không phải số liệu ingestion thực tế đã được đo. Dung lượng log lưu trữ hiển thị tại CloudWatch trong quá trình triển khai không đồng nghĩa với tổng lượng log đã được ingest.

Chi phí ước tính: **0.10 USD/tháng**.

### 4.5. Amazon S3

Dự án đã tạo S3 bucket để phục vụ lưu trữ dữ liệu minh chứng. Bucket được cấu hình theo hướng private, bật Block Public Access và mã hóa phía máy chủ SSE-S3.

Trong bản ước tính, S3 Standard được nhập bằng 0 GB/tháng vì báo cáo triển khai không xác nhận dung lượng đối tượng thực tế đã tải lên bucket.

Chi phí ước tính: **0.00 USD/tháng** theo cấu hình này.

Nếu bucket có lưu trữ đối tượng hoặc phát sinh request thực tế, chi phí cần được tính lại theo mức sử dụng tương ứng.

## 5. Giới hạn của số liệu chi phí

AWS Pricing Calculator chỉ cung cấp số liệu ước tính dựa trên thông số đầu vào. Kết quả có thể khác với chi phí thực tế do:

- Thời gian hoạt động thực tế của ECS Fargate task và Application Load Balancer.
- Dung lượng Docker image thực tế được lưu trữ trên ECR.
- Lượng log thực tế được gửi và lưu trữ trong CloudWatch.
- Dung lượng dữ liệu và số lượng request phát sinh trên S3.
- Thuế, chính sách ưu đãi và các khoản điều chỉnh phí của AWS (nếu có).

Trong quá trình thực hiện đề tài, tài khoản AWS Learner Lab không có quyền truy cập đầy đủ vào Billing và Cost Allocation Tags ở cấp payer account. Vì vậy, nhóm không thể đối chiếu đầy đủ chi phí thực tế riêng cho từng dịch vụ của đề tài thông qua hóa đơn AWS.

Do giới hạn trên, báo cáo này sử dụng AWS Pricing Calculator để ghi nhận một kịch bản chi phí tham khảo, thay vì khẳng định đây là chi phí thực tế đã phát sinh.

## 6. Kết luận

Theo kết quả xuất ngày 09/11/2026 từ AWS Pricing Calculator, chi phí ước tính của đề tài **Container hóa ứng dụng web và triển khai lên Amazon ECS Fargate** là:

- **0.00 USD** chi phí ban đầu.
- **16.65 USD/tháng** chi phí định kỳ ước tính.
- **199.80 USD** tổng chi phí ước tính trong 12 tháng.

Trong đó, Elastic Load Balancing chiếm phần lớn chi phí ước tính do cấu hình một Application Load Balancer hoạt động liên tục trong tháng tiêu chuẩn.

Tài liệu này được bổ sung vào repository nhằm ghi nhận kết quả ước tính chi phí cuối cùng của đề tài và các giả định sử dụng trong quá trình tính toán.

## 7. Tài liệu minh chứng

- AWS Pricing Calculator – bản xuất ngày 09/11/2026: `Chi phi uoc tinh.pdf`.
- Repository dự án: https://github.com/24110208-rgb/ecs-fargate-web-app

---

**Ghi chú:** Các số liệu trong tài liệu cần được hiểu là ước tính theo cấu hình đầu vào, không thay thế hóa đơn hoặc báo cáo Billing thực tế từ AWS.