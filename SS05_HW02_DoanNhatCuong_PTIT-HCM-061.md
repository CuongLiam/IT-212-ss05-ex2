# BÀI 2: Tối ưu Prompt (Kỹ thuật Multiple Options, Trade-offs và Phân tích Giả định)

## 1. Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một Software Architect (Kiến trúc sư phần mềm) chuyên về hệ thống phân tán. Tôi đang xây dựng một Notification Service bằng Spring Boot để gửi thông báo qua email và SMS cho 1 triệu người dùng khi có sự kiện khuyến mãi. 

Yêu cầu hiện tại: Hệ thống cần xử lý gửi thông báo bất đồng bộ (Asynchronous) vì gọi API đồng bộ trực tiếp sẽ gây Timeout và nghẽn hệ thống.

Nhiệm vụ của bạn:
1. Đề xuất ít nhất 3 phương án kiến trúc khác nhau để giải quyết bài toán này trong hệ thống Spring Boot (Ví dụ: @Async với ThreadPool, Message Queue như RabbitMQ/Kafka, Event-driven architecture, v.v.).
2. Lập một bảng so sánh Trade-offs (ưu điểm, nhược điểm, độ phức tạp triển khai, khả năng mở rộng) của các phương án trên.
3. Phân tích giả định (What-if scenario): Nếu tải hệ thống tăng đột biến lên 5 triệu requests/phút vào ngày Black Friday, phương án nào sẽ có nguy cơ bị sập (Out of Memory/Crash) và phương án nào sẽ trụ vững? Giải thích lý do.
4. Dựa trên phân tích, hãy đưa ra giải pháp khuyên dùng nhất cho hệ thống Production và viết một đoạn code mẫu cấu hình cơ bản cho giải pháp đó bằng Java.
```

## 2. Bảng so sánh và Code sinh ra bởi AI

### Bảng so sánh Trade-offs các phương án

| Tiêu chí | Phương án 1: Spring `@Async` + ThreadPool | Phương án 2: Message Queue (RabbitMQ) | Phương án 3: Streaming Platform (Apache Kafka) |
| :--- | :--- | :--- | :--- |
| **Mô tả** | Dùng multi-threading nội bộ của JVM để xử lý background | Đẩy message vào hàng đợi độc lập (Broker), worker lấy ra xử lý | Ghi message vào log phân tán, các consumer đọc theo offset |
| **Ưu điểm** | Triển khai cực kỳ nhanh, không cần cài đặt thêm infrastructure | Đảm bảo không mất dữ liệu, hỗ trợ retry, dead-letter queue, chịu tải tốt | Throughput cực lớn, khả năng lưu trữ message lâu dài, scale ngang tuyệt vời |
| **Nhược điểm** | Rủi ro OutOfMemoryError nếu queue nội bộ đầy, mất dữ liệu khi app crash | Phải quản lý thêm thành phần hạ tầng (RabbitMQ Server), có độ trễ network | Quá phức tạp cho hệ thống nhỏ, tốn tài nguyên quản lý Zookeeper/KRaft |
| **Độ phức tạp** | Rất Thấp | Trung Bình | Cao |
| **Khả năng mở rộng**| Hạn chế trong một Node (Vertical Scale) | Scale tốt bằng cách thêm Worker Nodes | Scale cực tốt bằng cách thêm Partition và Consumer Group |

### Phân tích giả định (What-if) với 5 triệu req/phút
- **Spring `@Async`**: Chắc chắn sẽ bị sập (Crash/OOM). Lý do là vì số lượng request quá lớn sẽ đổ vào BlockingQueue nội bộ của ThreadPool. Nếu giới hạn queue size thì request bị reject, nếu không giới hạn thì tràn RAM.
- **RabbitMQ**: Có thể trụ vững nhưng sẽ có hiện tượng ứ đọng hàng đợi (queue buildup). Nếu không cấu hình đủ bộ nhớ hoặc số lượng worker không theo kịp lượng publish, có thể làm chậm Broker.
- **Kafka**: Sẽ trụ vững tốt nhất. Kafka sinh ra để xử lý log với throughput hàng triệu record/giây thông qua cơ chế Zero-copy và lưu trực tiếp xuống disk tuần tự.

### Code mẫu cấu hình Message Queue (RabbitMQ) khuyên dùng

```java
import org.springframework.amqp.core.Queue;
import org.springframework.amqp.rabbit.connection.ConnectionFactory;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.amqp.support.converter.Jackson2JsonMessageConverter;
import org.springframework.amqp.support.converter.MessageConverter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RabbitMQConfig {

    public static final String NOTIFICATION_QUEUE = "notification_queue";

    @Bean
    public Queue notificationQueue() {
        return new Queue(NOTIFICATION_QUEUE, true); // durable = true
    }

    @Bean
    public MessageConverter jsonMessageConverter() {
        return new Jackson2JsonMessageConverter();
    }

    @Bean
    public RabbitTemplate rabbitTemplate(ConnectionFactory connectionFactory) {
        RabbitTemplate template = new RabbitTemplate(connectionFactory);
        template.setMessageConverter(jsonMessageConverter());
        return template;
    }
}
```
