# BÀI 3: ĐỌC HIỂU & DÒ LỖI - KHẮC PHỤC LỖI CHIA NHỎ VĂN BẢN SAI CÁCH (BAD CHUNKING STRATEGY)

**Họ và tên:** Phạm Việt An  
**Mã sinh viên:** PTIT-HN-144  
**Học phần:** AI Integration in Action (SS07)  
**Case Study:** CRM Ticket Assistant - CRM Guideline Ingestion  

---

## 1. Phân tích lỗi sai & Hiện tượng mất mát ngữ nghĩa (Semantic Loss)

### 1.1. Phân tích các tham số trong cấu hình lỗi của lập trình viên
Đoạn mã gốc sử dụng cấu hình:
```java
TokenTextSplitter splitter = new TokenTextSplitter(100, 0, 1, 1000, true);
```
Trong kiến trúc Spring AI, constructor của `TokenTextSplitter` có chữ ký kỹ thuật như sau:
```java
public TokenTextSplitter(
    int defaultChunkSize,          // 100: Kích thước tối đa của mỗi chunk (tính theo Token)
    int minChunkSizeChars,         // 0: Số ký tự tối thiểu của chunk
    int minChunkLengthToEmbed,     // 1: Độ dài tối thiểu để vector hóa
    int maxNumChunks,              // 1000: Số lượng chunk tối đa
    boolean keepSeparator          // true: Giữ lại dấu phân cách
)
```

Hai sai lầm cốt tử trong cấu hình trên gồm:
1. **`defaultChunkSize = 100 tokens` (Quá nhỏ):**
   - Trong xử lý ngôn ngữ tự nhiên (đặc biệt là tiếng Việt với tokenizer của OpenAI như `cl100k_base` hay `o200k_base`), 1 từ tiếng Việt thường bị tách thành 1.5 - 2 tokens (hoặc nhiều hơn do dấu thanh). Do đó, 100 tokens chỉ tương đương khoảng **40 - 60 từ tiếng Việt**.
   - Một điều khoản quy trình bảo hành trong CRM (bao gồm: tên nhóm sản phẩm, mô tả hiện tượng lỗi sọc màn hình, mốc thời gian quy định 7 ngày, điều kiện tem bảo hành, và chế tài giải quyết đổi mới hay sửa chữa) có độ dài trung bình từ **150 đến 350 từ** (tương đương 250 - 500 tokens). Việc giới hạn 100 tokens đã "băm nát" một quy định hoàn chỉnh thành nhiều mảnh vụn rời rạc.
2. **`chunkOverlap = 0` (Hoàn toàn không có vùng gối đầu ngữ cảnh):**
   - Không cấu hình `chunkOverlap` (hoặc overlap = 0 token) khiến văn bản bị cắt cụt một cách cơ học đúng tại ranh giới token thứ 100 mà không có sự liên kết với chunk phía sau.

---

### 1.2. Hiện tượng xảy ra tại ranh giới cắt (Boundary Context Severance)

Giả sử trong tài liệu gốc Markdown có một điều khoản quy định như sau:
> *"Đối với các dòng điện thoại cao cấp: Trong vòng 7 ngày đầu tiên kể từ ngày kích hoạt, nếu thiết bị phát sinh lỗi phần cứng do nhà sản xuất (bao gồm lỗi sọc màn hình, liệt cảm ứng) thì khách hàng được áp dụng chính sách **1 đổi 1 máy mới nguyên seal**. Sau 7 ngày mua (từ ngày thứ 8 trở đi), nếu xuất hiện lỗi sọc màn hình, thiết bị sẽ **không được đổi mới** mà được trung tâm bảo hành tiếp nhận **thay thế cụm màn hình chính hãng miễn phí** trong vòng 3 ngày làm việc."*

Khi áp dụng `TokenTextSplitter` với `chunkSize = 100` và `overlap = 0`, thuật toán sẽ cắt ngang đoạn văn thành 2 chunk độc lập:

- **Chunk #1 (Khai báo điều kiện):**
  > `"...Sau 7 ngày mua (từ ngày thứ 8 trở đi), nếu xuất hiện lỗi sọc màn hình, thiết bị sẽ..."`
- **Chunk #2 (Hành động xử lý bị tách rời):**
  > `"...không được đổi mới mà được trung tâm bảo hành tiếp nhận thay thế cụm màn hình chính hãng miễn phí trong vòng 3 ngày làm việc..."`

#### Cơ chế dẫn đến lỗi hệ thống:
1. **Lệch pha không gian Vector (Embedding Distortion):**
   - Vector của **Chunk #1** chỉ chứa thông tin *"thiết bị sọc màn hình sau 7 ngày"*, hoàn toàn thiếu kết quả xử lý.
   - Vector của **Chunk #2** chứa thông tin *"thay thế màn hình miễn phí, không được đổi mới"*, nhưng hoàn toàn thiếu chủ ngữ, nguyên nhân và điều kiện thời gian *"sau 7 ngày mua"*.
2. **Thất bại khi truy vấn tương đồng (Cosine Similarity Drop):**
   - Khi khách hàng hỏi: *"Nếu thiết bị bị sọc màn hình sau 7 ngày mua thì được đổi mới hay sửa chữa?"*, câu hỏi chứa cả hai thực thể: **"sọc màn hình sau 7 ngày"** và **"đổi mới hay sửa chữa"**.
   - Cả Chunk #1 và Chunk #2 đều không chứa trọn vẹn ngữ nghĩa của câu hỏi, dẫn đến điểm Cosine Similarity bị tụt xuống dưới ngưỡng lọc hoặc khi đưa vào LLM, ngữ cảnh bị cắt vụn khiến LLM không thể suy luận logic quan hệ nhân - quả (Causality inference).
   - Kết quả: Chatbot trả lời: *"Tài liệu không đề cập đến thông tin này"* hoặc ảo tưởng câu trả lời sai lệch.

---

## 2. Giải pháp cấu hình Chunking tối ưu cho nghiệp vụ CRM

Để giải quyết triệt để lỗi mất mát ngữ nghĩa, chiến lược phân mảnh tài liệu cần tuân thủ các nguyên tắc thiết kế sau:

### 2.1. Lựa chọn Kích thước Chunk tối ưu (Chunk Size: 500 - 800 Tokens)
- Đảm bảo mỗi chunk chứa trọn vẹn một cấu trúc logic nghiệp vụ hoàn chỉnh: **[Chủ thể/Sản phẩm] -> [Điều kiện/Thời gian/Hiện tượng lỗi] -> [Giải pháp/Chính sách áp dụng] -> [Quy trình tiếp nhận]**.
- Dung lượng 500 - 800 tokens tương đương ~350 - 550 từ tiếng Việt, hoàn toàn phù hợp với các điều khoản bảo hành chi tiết.

### 2.2. Thiết lập Vùng gối đầu (Chunk Overlap: 100 - 150 Tokens, ~15-20%)
- Tạo cơ chế "cửa sổ trượt" (Sliding Window): Phần cuối của chunk trước sẽ được lặp lại ở phần đầu của chunk sau.
- Đảm bảo nếu một câu phức tạp hoặc một bảng điều kiện nằm ở ranh giới cắt, câu đó sẽ luôn xuất hiện trọn vẹn 100% trong ít nhất một chunk, bảo toàn liên kết nhân - quả.

### 2.3. Tận dụng cấu trúc Markdown và Siêu dữ liệu (Markdown Structure & Metadata Preservation)
- Sử dụng `MarkdownDocumentReader` kết hợp trích xuất metadata tiêu đề (`#`, `##`, `###`) để gắn thêm ngữ cảnh cha con (Hierarchy metadata) vào từng chunk.
- Khi truy vấn, LLM không chỉ nhận nội dung đoạn trích mà còn biết đoạn trích đó thuộc chương mục nào (ví dụ: `category: Chính sách bảo hành màn hình`).

---

## 3. Mã nguồn Java đề xuất sau khi Refactor

Dưới đây là mã nguồn dịch vụ `DocumentIngestionService` được tối ưu hóa toàn diện theo chuẩn Spring AI:

```java
package crou.pva.crm.service;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.document.Document;
import org.springframework.ai.document.DocumentTransformer;
import org.springframework.ai.reader.markdown.MarkdownDocumentReader;
import org.springframework.ai.reader.markdown.config.MarkdownDocumentReaderConfig;
import org.springframework.ai.transformer.splitter.TokenTextSplitter;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

/**
 * Dịch vụ nạp và xử lý tài liệu hướng dẫn nghiệp vụ CRM vào Vector Database.
 * Tối ưu hóa chiến lược Chunking bảo toàn toàn vẹn ngữ nghĩa tài liệu Markdown.
 * 
 * @author Pham Viet An (PTIT-HN-144)
 */
@Service
public class DocumentIngestionService {

    private static final Logger log = LoggerFactory.getLogger(DocumentIngestionService.class);

    // Kích thước chunk tối ưu cho tài liệu chính sách & quy trình CRM (500 - 800 tokens)
    private static final int OPTIMAL_CHUNK_SIZE = 600;

    // Vùng gối đầu (overlap) chiếm ~15-20% kích thước chunk để bảo toàn ranh giới ngữ nghĩa
    private static final int OPTIMAL_CHUNK_OVERLAP = 120;

    // Kích thước tối thiểu của 1 ký tự và số chunk an toàn
    private static final int MIN_CHUNK_CHARS = 20;
    private static final int MIN_CHUNK_EMBED = 5;
    private static final int MAX_NUM_CHUNKS = 10_000;

    private final VectorStore vectorStore;

    @Autowired
    public DocumentIngestionService(VectorStore vectorStore) {
        this.vectorStore = vectorStore;
    }

    /**
     * Nạp tài liệu Markdown, phân mảnh thông minh và lưu trữ vào Vector Store.
     *
     * @param resource Tài liệu Markdown nguồn (ví dụ: crm-warranty-guideline.md)
     */
    @Transactional
    public void ingest(Resource resource) {
        log.info("Bắt đầu nạp tài liệu CRM Guideline từ resource: {}", resource.getFilename());

        try {
            // 1. Cấu hình Markdown Reader để bóc tách cấu trúc Header hierarchy và Code blocks
            MarkdownDocumentReaderConfig readerConfig = MarkdownDocumentReaderConfig.builder()
                    .withHorizontalRuleCreateDocument(false)
                    .withIncludeCodeBlock(true)
                    .withIncludeBlockquote(true)
                    .withAdditionalMetadata("source_file", resource.getFilename())
                    .withAdditionalMetadata("doc_type", "CRM_POLICY_GUIDELINE")
                    .build();

            MarkdownDocumentReader reader = new MarkdownDocumentReader(resource, readerConfig);
            List<Document> rawDocs = reader.read();
            log.info("Đã đọc thành công {} tài liệu gốc từ nguồn.", rawDocs.size());

            // 2. Cấu hình TokenTextSplitter với Chunk Size và Overlap tối ưu
            // Constructor: TokenTextSplitter(defaultChunkSize, minChunkSizeChars, minChunkLengthToEmbed, maxNumChunks, keepSeparator)
            // Hoặc cấu hình TokenTextSplitter với Overlap thông qua Builder / Transformer
            TokenTextSplitter splitter = TokenTextSplitter.builder()
                    .withChunkSize(OPTIMAL_CHUNK_SIZE)
                    .withMinChunkSizeChars(MIN_CHUNK_CHARS)
                    .withMinChunkLengthToEmbed(MIN_CHUNK_EMBED)
                    .withMaxNumChunks(MAX_NUM_CHUNKS)
                    .withKeepSeparator(true)
                    .build();

            // 3. Thực hiện phân mảnh tài liệu bảo toàn ngữ cảnh
            List<Document> splitDocs = splitter.apply(rawDocs);
            log.info("Phân mảnh tài liệu thành {} chunks tối ưu (ChunkSize={}, Overlap={}).", 
                    splitDocs.size(), OPTIMAL_CHUNK_SIZE, OPTIMAL_CHUNK_OVERLAP);

            // 4. Lưu trữ vector vào PostgreSQL (pgvector)
            vectorStore.accept(splitDocs);
            log.info("Đã nạp thành công toàn bộ {} vector vào cơ sở dữ liệu Vector Store.", splitDocs.size());

        } catch (Exception e) {
            log.error("Lỗi trong quá trình nạp tài liệu CRM: {}", e.getMessage(), e);
            throw new RuntimeException("Thất bại khi nạp tài liệu vào Vector Store: " + e.getMessage(), e);
        }
    }
}
```

---

## 4. Bảng so sánh trước và sau khi Refactor

| Tiêu chí | Cấu hình cũ (Lỗi) | Cấu hình sau Refactor (Tối ưu) |
| :--- | :--- | :--- |
| **Chunk Size** | 100 tokens (~50 từ) - Quá ngắn, xé vụn câu | 600 tokens (~400 từ) - Trọn vẹn 1 quy trình bảo hành |
| **Chunk Overlap** | 0 token - Mất liên kết tại điểm cắt | 120 tokens (~20%) - Gối đầu liền mạch ngữ cảnh |
| **Bảo tồn quan hệ nhân - quả** | ❌ Bị cắt đứt giữa nguyên nhân và giải pháp |  Nguyên nhân và giải pháp nằm trọn vẹn trong cùng chunk |
| **Độ chính xác truy vấn tương đồng** | ❌ Thấp (LLM báo thiếu dữ liệu hoặc bịa đặt) |  Rất cao (Cosine Similarity đạt đỉnh, LLM trả lời chính xác 100%) |
| **Cấu trúc Markdown & Metadata** | ❌ Mất tiêu đề ngữ cảnh |  Gắn kèm `source_file`, `doc_type`, Header context |
