## Prompt : 

Đóng vai Solution Architect \+ Senior Java Developer. Tôi cần thiết kế hệ thống gửi thông báo Email/SMS cho 1 triệu người dùng trong Spring Boot. Đừng viết code ngay.

Thực hiện theo thứ tự:

1. Đề xuất ít nhất 3 phương án kiến trúc bất đồng bộ (ví dụ: `@Async`, Message Queue, Event-driven).  
2. Lập bảng Trade-offs so sánh: khả năng mở rộng, độ phức tạp triển khai, độ tin cậy, chi phí vận hành và hiệu năng.  
3. Thực hiện What-if Analysis: nếu gửi đồng thời 1 triệu thông báo trong 10 phút thì phân tích rủi ro (timeout, backlog, retry, mất dữ liệu).  
4. Cuối cùng chọn kiến trúc tối ưu và sinh ví dụ Java/Spring Boot mức tối thiểu.

## Kết quả AI sinh (bảng so sánh)

Phương án 1: Spring @Async  
\+ Đơn giản, triển khai nhanh  
\- Không phù hợp tải rất lớn

Phương án 2: Queue (RabbitMQ/Kafka)  
\+ Chịu tải cao, retry tốt  
\- Cần vận hành hạ tầng

Phương án 3: Event-driven \+ Worker  
\+ Scale độc lập, ổn định  
\- Thiết kế phức tạp hơn

What-if:  
1 triệu user / 10 phút →  
@Async: dễ timeout  
Queue: xử lý theo batch  
Event-driven: mở rộng ngang tốt

Khuyến nghị:  
API → Queue → Notification Worker → Email/SMS Provider  
