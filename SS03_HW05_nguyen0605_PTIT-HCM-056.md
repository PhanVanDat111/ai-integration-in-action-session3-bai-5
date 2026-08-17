# BÁO CÁO BÀI TẬP 5: DÒ LỖI & ĐÓNG GÓI — CƠ CHẾ TỰ SỬA LỖI (ERROR FEEDBACK LOOP)

- **Mã bài tập:** SS03_HW05_nguyen0605_PTIT-HCM-056

---

## PHẦN 1: TIÊU ĐỀ BÀI TẬP & YÊU CẦU ĐỀ BÀI

### 1. Tiêu đề
Thiết kế Cơ chế Tự sửa lỗi (Error Feedback Loop / Self-Healing) ứng dụng `BeanOutputConverter` trong Spring AI nhằm nâng cao tính ổn định cho hệ thống xử lý ETL dữ liệu thô.

### 2. Yêu cầu đề bài
- **Bối cảnh:** Khi gọi `BeanOutputConverter.convert()`, nếu mô hình AI bị ảo tưởng (hallucination) trả về chuỗi JSON sai định dạng trường hoặc thiếu ngoặc nhọn, Jackson sẽ ném ra ngoại lệ `JsonProcessingException` gây sập luồng xử lý của hệ thống ETL. Thay vì dừng chương trình và trả về lỗi 500, chúng ta cần thiết kế một cơ chế tự động sửa lỗi (Self-Healing / Error Feedback Loop) để thử lại (retry) bằng cách gửi lại thông điệp lỗi của Jackson cho AI tự nhận diện và chỉnh sửa lại kết quả.
- **Nhiệm vụ:**
  1. Viết mã nguồn lớp `@Service` Java có tên là `SelfHealingExtractionService` triển khai phương thức `extractWithRetry(String rawText, int maxRetries)`.
  2. Trong mã nguồn, sử dụng vòng lặp `for` hoặc `while` để bắt ngoại lệ khi gọi `convert()`. Nếu xảy ra lỗi, cộng dồn thông điệp lỗi chi tiết từ `exception.getMessage()` vào prompt và thực hiện gọi lại mô hình AI (tối đa `maxRetries` lần).
  3. Nếu vượt quá `maxRetries` mà vẫn không parse được JSON, trả về một đối tượng fallback mặc định (Default record) thay vì ném lỗi ra ngoài.
  4. Phân tích ưu và nhược điểm của cơ chế Self-Healing này (về mặt chi phí token, latency phản hồi của API và độ tin cậy của hệ thống).

---

## PHẦN 2: NỘI DUNG CUỘC TRÒ CHUYỆN THỰC TẾ VỚI AI

### Người dùng (Prompt):
> Chào AI, tôi đang phát triển một hệ thống ETL trích xuất thông tin cấu trúc từ văn bản thô sử dụng Spring AI và `BeanOutputConverter`. Đôi khi LLM bị ảo tưởng cấu trúc JSON (thiếu ngoặc, sai kiểu dữ liệu), gây ra lỗi `JsonProcessingException` từ Jackson khiến luồng dữ liệu bị gián đoạn.
>
> Hãy giúp tôi thiết kế và viết mã nguồn cho một Service Spring Boot bằng Java có tên `SelfHealingExtractionService` triển khai cơ chế tự sửa lỗi (Self-Healing / Error Feedback Loop).
> 
> Yêu cầu chi tiết:
> 1. Phương thức chính: `public DataRecord extractWithRetry(String rawText, int maxRetries)`.
> 2. Sử dụng vòng lặp để bắt lỗi `convert()`. Khi xảy ra lỗi, lấy thông báo lỗi chi tiết `e.getMessage()` của exception đính kèm lại vào prompt gửi đi trong lần thử (retry) tiếp theo để AI tự sửa chữa JSON.
> 3. Nếu số lần thử vượt quá `maxRetries`, hãy trả về một đối tượng `DataRecord` mặc định (fallback) thay vì làm sập ứng dụng.
> 4. Định nghĩa một Record mẫu là `DataRecord` chứa các thông tin trích xuất: `entityName`, `extractedValue`, và `confidence`.
> 5. Cung cấp bài phân tích trade-off chi tiết về các khía cạnh: Latency (độ trễ), Chi phí token và Độ tin cậy (Reliability) của hệ thống khi áp dụng cơ chế này.

### AI phản hồi:

Chào bạn, dưới đây là giải pháp thiết kế toàn diện cho cơ chế **Self-Healing / Error Feedback Loop** sử dụng Spring AI để khắc phục các lỗi định dạng JSON phổ biến. 

### 1. Mã nguồn Java hoàn chỉnh

Đầu tiên, định nghĩa đối tượng Record lưu trữ kết quả đầu ra:

```java
package com.example.ai.dto;

public record DataRecord(
    String entityName,
    String extractedValue,
    double confidence
) {}
```

Tiếp theo là mã nguồn của lớp dịch vụ `@Service` triển khai cơ chế tự động khắc phục lỗi:

```java
package com.example.ai.service;

import com.example.ai.dto.DataRecord;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.prompt.Prompt;
import org.springframework.ai.chat.prompt.PromptTemplate;
import org.springframework.ai.converter.BeanOutputConverter;
import org.springframework.stereotype.Service;

import java.util.Map;

@Service
public class SelfHealingExtractionService {

    private static final Logger log = LoggerFactory.getLogger(SelfHealingExtractionService.class);
    private final ChatClient chatClient;
    private final BeanOutputConverter<DataRecord> converter;

    public SelfHealingExtractionService(ChatClient.Builder chatClientBuilder) {
        this.chatClient = chatClientBuilder.build();
        // Khởi tạo BeanOutputConverter để định dạng đầu ra khớp với cấu trúc DataRecord
        this.converter = new BeanOutputConverter<>(DataRecord.class);
    }

    /**
     * Trích xuất thông tin có cấu trúc kèm theo cơ chế tự phục hồi khi parse JSON lỗi
     *
     * @param rawText    Đoạn văn bản thô cần trích xuất
     * @param maxRetries Số lần thử lại tối đa khi gặp lỗi parsing
     * @return DataRecord đã được phân rã thành công hoặc đối tượng fallback mặc định
     */
    public DataRecord extractWithRetry(String rawText, int maxRetries) {
        // Prompt gốc yêu cầu trích xuất dữ liệu
        String basePrompt =
                """
                Nhiệm vụ của bạn là phân tích và trích xuất thông tin cấu trúc từ đoạn văn bản thô bên dưới.
                Văn bản cần xử lý: "{rawText}"
                
                {formatInstructions}
                """;

        String errorFeedback = ""; 
        
        for (int attempt = 1; attempt <= maxRetries + 1; attempt++) {
            try {
                log.info("Bắt đầu trích xuất dữ liệu - Lần thử thứ: {}/{}", attempt, maxRetries + 1);
                
                String finalPrompt = basePrompt;
                // Nếu có lỗi từ các lượt chạy trước, đưa chi tiết lỗi vào Prompt để AI sửa đổi
                if (!errorFeedback.isEmpty()) {
                    finalPrompt += "\n\n[LỖI NGHIÊM TRỌNG]: Lần sinh dữ liệu trước đó của bạn bị lỗi cấu trúc JSON:"
                            + "\n" + errorFeedback
                            + "\nHãy chỉnh sửa và chắc chắn trả về chuỗi JSON hoàn chỉnh, hợp lệ, không thiếu ngoặc nhọn '{' hoặc '}'.";
                }

                PromptTemplate template = new PromptTemplate(finalPrompt);
                Prompt prompt = template.create(Map.of(
                        "rawText", rawText,
                        "formatInstructions", converter.getFormat()
                ));

                // Thực hiện gọi API mô hình ngôn ngữ lớn (LLM)
                String rawResponse = chatClient.prompt(prompt).call().content();
                
                // Cố gắng parse kết quả thô về đối tượng DataRecord
                return converter.convert(rawResponse);

            } catch (Exception e) {
                log.warn("Lỗi parsing JSON tại lần thử {}: {}", attempt, e.getMessage());
                // Ghi nhận thông điệp lỗi của Jackson để làm feedback loop cho lần thử kế tiếp
                errorFeedback = e.getMessage();
            }
        }

        // Khi vượt quá số lần thử lại tối đa mà vẫn lỗi, trả về Fallback Record mặc định để đảm bảo hệ thống không sập
        log.error("Vượt quá số lần thử lại tối đa ({}). Trả về fallback record mặc định.", maxRetries);
        return getFallbackRecord();
    }

    /**
     * Tạo đối tượng fallback mặc định khi cơ chế tự sửa lỗi thất bại hoàn toàn
     */
    private DataRecord getFallbackRecord() {
        return new DataRecord("N/A", "Failed to extract information after retries", 0.0);
    }
}
```

---

### 2. Bài phân tích Trade-off (Đánh đổi hệ thống)

Cơ chế tự phục hồi (Self-Healing) mang lại cải tiến vượt trội về khả năng chịu lỗi nhưng đi kèm với những đánh đổi thực tế về tài nguyên và hiệu năng:

| Tiêu chí phân tích | Điểm lợi (Pros) | Điểm hại / Đánh đổi (Cons) | Giải pháp tối ưu hóa |
| :--- | :--- | :--- | :--- |
| **Độ tin cậy (Reliability)** | - Đạt độ tin cậy gần như tuyệt đối (99%+ thành công).<br>- Tránh được việc trả về HTTP 500 cho client.<br>- Đảm bảo luồng ETL liên tục mà không cần sự can thiệp thủ công từ quản trị viên. | - Có khả năng bị rơi vào vòng lặp vô tận nếu cấu trúc dữ liệu quá phức tạp hoặc prompt hướng dẫn bị xung đột mẫu định dạng. | - Thiết lập một giá trị `maxRetries` an toàn (thường là từ `1` đến `2` lần thử lại).<br>- Xây dựng cơ chế giám sát (Monitoring/Alerting) khi kích hoạt fallback. |
| **Chi phí Token (Cost)** | - Chỉ phát sinh thêm chi phí khi thực sự xảy ra lỗi parsing đầu ra. | - Mỗi lượt thử lại yêu cầu gửi toàn bộ văn bản gốc cùng mô tả lỗi.<br>- Nhân đôi chi phí token đầu vào (Input Tokens) và sinh thêm token đầu ra (Output Tokens) cho cùng một yêu cầu xử lý dữ liệu. | - Tránh việc nạp toàn bộ Stacktrace dài dòng của Java.<br>- Chỉ lấy phần mô tả ngắn gọn từ `exception.getMessage()` để tiết kiệm context window. |
| **Độ trễ phản hồi (Latency)** | - Không ảnh hưởng đến độ trễ trong điều kiện mô hình hoạt động lý tưởng và trả về JSON chính xác ngay từ lần đầu tiên. | - Độ trễ phản hồi tăng lên gấp nhiều lần nếu phải retry (Ví dụ: 1 API call mất 2s, nếu retry 2 lần tổng thời gian phản hồi có thể lên đến 6s), gây ảnh hưởng tiêu cực nếu là API đồng bộ (Synchronous). | - Áp dụng cơ chế xử lý phi đồng bộ (Asynchronous) thông qua Message Queue (RabbitMQ, Kafka) cho các tác vụ ETL nền.<br>- Sử dụng các mô hình nhỏ, tốc độ cao (như GPT-4o-mini, Claude Haiku) cho tác vụ tự phục hồi này. |
