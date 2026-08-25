# BÁO CÁO BÀI TẬP 4: GIÁM SÁT CHI PHÍ & PHÂN TÍCH LATENCY

### Thông tin sinh vién:
- Họ và tén: Dương Phúc Thịnh
- Mã số sinh vién: N24DTCN081
- Môn học: Kỹ năng ứng dụng AI

---

## PHẦN 1: TIÊU ĐỀ BÀI TẬP VÀ YÊU CẦU ĐỀ BÀI
**Tén bài tập:** Bài 4: Giám Sát Chi Phí & Phân Tích Latency
**Yéu cầu đề bài:**
1. Tìm hiểu và trình bày chi tiết về cơ chế tính toán chi phí (Token & Cost Tracking) và giám sát độ trễ (Latency/Duration) của Langfuse:
   - Giải thích cơ chế Langfuse tự động đếm token (input, output, total) từ cuộc gọi Spring AI và cách thiết lập bảng giá Model tuỳ chỉnh (Custom Model Prices) trén Langfuse Dashboard cho các dòng model khác nhau.
   - Hướng dẫn cách phân tích biểu đồ Latency trén Langfuse để xác định xem bottleneck của một cuộc gọi RAG nằm ở bước truy vấn Vector DB (Retrieval) hay bước sinh văn bản của LLM (Generation).
2. Viết mã nguồn Java minh họ a cấu hình gửi token usage thủ công sang Langfuse đối với các custom model không hỗ trợ tự động đếm token.

---

## PHẦN 2: NỘI DUNG CUộC TRÒ CHUYỆN THỰC TẾ VỐI AI

### Người dùng:
"Chào AI, tôi là Dương Phúc Thịnh (MSSV: N24DTCN081). Hãy giúp tôi thực hiện bài tập về 'Giám Sát Chi Phí & Phân Tích Latency' trén Langfuse theo các yêu cầu sau:
1. Trình bày cơ chế Langfuse tự động đếm token (input, output, total) từ cuộc gọi Spring AI.
2. Hướng dẫn thiết lập bảng giá Custom Model trén Langfuse Dashboard cho Gemini-2.5-Flash và DeepSeek-V3.
3. Hướng dẫn cách phân tích biểu đồ Latency trén Langfuse để phân biệt bottleneck nằm ở bước Retrieval hay Generation trong một luồng RAG.
4. Viết code Java minh họ a cấu hình gửi token usage thủ công lén Langfuse khi dùng custom model."

### AI Phản hồi:

"Chào bạn Dương Phúc Thịnh. Dưới đây là bài báo cáo chi tiết từng phần để giải quyết triệt để các yêu cầu bài tập của bạn.

---

### I. Cơ Chế Token & Cost Tracking

#### 1. Cơ chế Langfuse tự động đếm Token từ Spring AI
Khi chạy một ứng dụng Spring AI tích hợp SDK/Tracer của Langfuse, quá trình giám sát và tính toán token diễn ra bằng cách chặn (intercept) request và response:
- **API Response Interception**: Khi Spring AI thực hiện gọi thành công tớ_i nhà cung cấp LLM (như OpenAI, Gemini, v.v.), phản hồi API trả về luôn chứa một payload cấu trúc metadata về lượng token đã tiéu thụ (thường nằm trong trường `usage`).
- **Mánh xạ dữ liệu**: Trén Spring AI, các SDK tracer như OpenTelemetry hoặc Langfuse Integration sẽ bắt đối tượng `ChatResponse` và đọc dữ liệu `Usage` (`promptTokens`, `generationTokens`, `totalTokens`). Dữ liệu này sẽ được đồng bộ và map trực tiếp vào các thuộc tính của Langfuse Generation node:
  - `input` ↔ `prompt_tokens`
  - `output` ↔ `completion_tokens`
  - `total` ↔ `total_tokens`
- **Dự phòng (Token Fallback)**: Trong trường hợp API không trả về Usage metric, Langfuse có thể sỦ dụng các thư viện tokenizer phía client-side hoặc server-side (đối vớ_i các model phổ biến) để ước tính số token dựa trén độ dài văn bản.

#### 2. Cách thiết lập bảng giá Custom Model trén Langfuse Dashboard
Để tính chi phí cho các dòng model Gemini-2.5-Flash và DeepSeek-V3, bạn thực hiện các bước sau trén Dashboard:
1. Truy cập vào dự án trén **Langfuse Dashboard**.
2. Chọn menu **Settings** -> **Models** -> Click vào nùt **+ Add Model**.
3. Nhập các thông số tương ứng vớ_i từng model:

*   **Cấu hình cho Gemini-2.5-Flash:**
    - **Model Name / ID**: `gemini-2.5-flash`
    - **Match Pattern**: `(?i)gemini-2.5-flash` (dùng Regular Expression để map các tén model làm sao cho linh hoạt).
    - **Unit**: `TOKENS`
    - **Input Cost per 1M tokens**: `0.075` USD
    - **Output Cost per 1M tokens**: `0.30` USD
    - **Start Date**: Chọn ngày bắt đầu áp dụng bảng giá này.

*   **Cấu hình cho DeepSeek-V3:**
    - **Model Name / ID**: `deepseek-chat` (hoặc `deepseek-v3` tùy thuộc vào tén trả về trong trace).
    - **Match Pattern**: `(?i)deepseek-v3` hoặc `(?i)deepseek-chat`
    - **Unit**: `TOKENS`
    - **Input Cost per 1M tokens**: `0.14` USD
    - **Output Cost per 1M tokens**: `0.28` USD
    - **Start Date**: Chọn thờ_i điểm hiện tại.

Sau khi lưu, hệ thống sẽ tự động tính toán: 
`Cost = (Input Tokens * Input rate) + (Output Tokens * Output rate)` cho từng trace có tén model tương ứng.

---

### II. Hướng dẫn Phân Tích Latency và Xác Định Bottleneck RAG

Trong hệ thống RAG, một luồng xử lý sẽ bao gồm Trace cha (RAG Pipeline) và nhiều Span con (Retrieval, Generation).

#### 1. Cách xem biểu đồ Gantt Chart trén Langfuse
- Chọn mục **Traces** trén Langfuse Dashboard, click vào một trace RAG cụ thể.
- Ở phần chi tiết, Langfuse sẽ vẽ một sơ đồ Gantt thể hiện tuần tự các span dướ_i dạng hình thanh ngang. Mỗi thanh hiển thị Start Time, End Time và Duration.

#### 2. Nhận diện Bottleneck

- **Trường hợp Bottleneck nằm ở bước Retrieval (Truy vấn Vector DB)**:
  - **Dấu hiệu**: Trén thanh biểu đē, Span dành cho `Retrieval` chiếm hơn 60%-80% tổng thờ_i gian trace (ví dụ: tổng thờ_i gian trace là 3.5s, nhưng bước Retrieval tốn tớ_i 2.8s trong khi Generation chỉ mất 0.7s).
  - **Nguyén nhân**: Kích thước index của Vector DB quá lớn mà chưa được đánh chỉ mục tốt (thiếu HNSW, IVF-FLAT), model sinh Embedding bị quá tải hoặc đường truyền mạng tớ_i Vector DB có độ trễ cao.
  - **Khắc phục**: Tối ưu hóa việc tạo index, tăng cường tài nguyén cho Vector DB, sỦ dụng cache retrieval nếu truy vấn trùng lặp.

- **Trường hợp Bottleneck nằm ở bước Generation (Sinh văn bản bở_i LLM)**:
  - **Dấu hiệu**: Span `Retrieval` chỉ tốn khoảng 0.1s - 0.2s, nhưng Span `Generation` (LLM call) chiếm tớ_i 4.0s trén tổng trace 4.2s.
  - **Nguyén nhân**: LLM thực hiện sinh quá nhiều token đầu ra, nhà cung cấp dịch vụ bị throttling/rate limit, hoặc không sỦ dụng cơ chế Stream (khiến backend phải đợi toàn bộ văn bản sinh xong mớ_i nhận được response).
  - **Khắc phục**: Áp dụng Streaming API, giội hạn `max_tokens` trong tham số gọi model, sỦ dụng các model nhẹ hơn (ví dụ như chuyển từ DeepSeek-R1 sang DeepSeek-V3 hoặc Gemini-2.5-Flash).

---

### III. Mã Nguồn Java GỦi Token Usage Thủ Công Lén Langfuse

Dướ_i đây là đoạn mã nguồn Java Spring Boot sỦ dụng thư viện Langfuse SDK để tự đồng bộ thông tin sỦ dụng token thủ công khi model là tự build hoặc không hỗ trợ truyền usage tự động.

```java
package com.rikkeipay.ai.service;

import io.langfuse.LangfuseClient;
import io.langfuse.model.CreateGeneration;
import io.langfuse.model.CreateTrace;
import io.langfuse.model.Usage;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

import java.time.Instant;
import java.util.UUID;

@Service
public class CustomLangfuseTrackerService {

    private final LangfuseClient langfuseClient;

    public CustomLangfuseTrackerService(
            @Value("${langfuse.public-key}") String publicKey,
            @Value("${langfuse.secret-key}") String secretKey,
            @Value("${langfuse.host}") String host) {
        
        // Khở_i tạo client thủ công
        this.langfuseClient = new LangfuseClient(publicKey, secretKey, host);
    }

    /**
     * Gử_i dữ liệu trace và token usage thủ công lén Langfuse
     */
    public void trackManualTokenUsage(String prompt, String completion, int promptTokens, int completionTokens) {
        String traceId = UUID.randomUUID().toString();
        Instant startTime = Instant.now().minusMillis(1500); // Giả lập quá trình LLM chạy tốn 1.5s
        Instant endTime = Instant.now();

        // 1. Tạo Trace chính cho yêu cầu
        langfuseClient.trace(new CreateTrace()
                .id(traceId)
                .name("rikkeipay-custom-rag-pipeline")
                .userId("user-id-081")
                .sessionId("session-manual-token-001"));

        // 2. Khở_i tạo và gán giá trị cho đối tượng Usage
        Usage usageObj = new Usage();
        usageObj.setInput(promptTokens);          // Prompt tokens
        usageObj.setOutput(completionTokens);      // Completion tokens
        usageObj.setTotal(promptTokens + completionTokens); // Total tokens

        // 3. Gử_i thông tin Generation (LLM call) kèm usage thủ công lén Langfuse
        langfuseClient.generation(new CreateGeneration()
                .traceId(traceId)
                .name("generation-step")
                .model("custom-deepseek-v3-local")
                .startTime(startTime)
                .endTime(endTime)
                .input(prompt)
                .output(completion)
                .usage(usageObj)); // Truyền đối tượng usage đã build vào

        System.out.println("Gử_i trace lén Langfuse thành công! Trace ID: " + traceId);
    }
}
```

Hi vọng bài báo cáo chi tiết này giúp bạn hoàn thành xuất sắ_c bài tập Môn Kỹ năng ứng dụng AI!"
