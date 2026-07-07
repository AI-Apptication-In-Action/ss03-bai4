# BÀI TẬP: PHÂN TÍCH & LỰA CHỌN (KỸ THUẬT PROMPT LẶP VÀ TỐI ƯU - ITERATIVE PROMPTING)

## 1. Đáp án lựa chọn
**Phương án C** thể hiện đúng nhất quy trình và tư duy **Iterative Prompting** (Prompt lặp và tối ưu).

---

## 2. Phân tích chi tiết tại sao Phương án C tối ưu nhất
Phương án C tuân thủ chặt chẽ nguyên lý cốt lõi của quy trình **Iterative Prompting**, đó là một vòng lặp tương tác có định hướng bao gồm ba bước liên tục: **Đánh giá (Evaluate) -> Nhận diện lỗi/Khe hở thông tin (Identify Gap) -> Tinh chỉnh (Refine)**.

```mermaid
graph TD
    A[Đánh giá kết quả từ AI] --> B[Nhận diện điểm chưa tối ưu]
    B --> C[Tinh chỉnh & Phản hồi bổ sung chỉ dẫn]
    C --> D[AI cải thiện kết quả]
    D --> A
```

### 2.1. Đánh giá (Evaluate)
*   Lập trình viên chạy thử hoặc đọc hiểu đoạn mã do AI sinh ra ở lượt chat đầu tiên và nhận thấy thuật toán kiểm tra số nguyên tố duyệt từ $2$ đến $n-1$ hoạt động đúng về mặt logic nhưng gặp vấn đề lớn về hiệu năng (Độ phức tạp thời gian là $O(n)$).

### 2.2. Nhận diện lỗi / Khe hở thông tin (Identify Gap)
*   Xác định rõ ràng "khe hở" dẫn đến việc code chạy chậm: Vòng lặp `for` chạy đến quá giới hạn cần thiết ($n-1$). Về mặt toán học, chỉ cần kiểm tra các ước số tới căn bậc hai của $n$ ($\sqrt{n}$) là đủ kết luận.

### 2.3. Tinh chỉnh / Đưa chỉ dẫn bổ sung (Refine)
*   **Giữ nguyên phiên chat cũ:** Đây là hành động quan trọng nhất để **tận dụng bộ nhớ ngữ cảnh (Context Memory)** của AI. AI đã hiểu cấu trúc lớp, tên hàm và mục tiêu kiểm tra số nguyên tố từ lượt chat trước.
*   **Cung cấp phản hồi mang tính xây dựng:** Lập trình viên không chỉ chê "code chậm" một cách mơ hồ, mà chỉ rõ nguyên nhân (chạy đến $n-1$) và đưa ra giải pháp cụ thể (chạy đến $\sqrt{n}$ để tối ưu độ phức tạp xuống $O(\sqrt{n})$).
*   AI sẽ ngay lập tức nắm bắt được sự điều chỉnh này để sửa đúng vị trí cần tối ưu mà không thay đổi cấu trúc mã nguồn tốt hiện có.

---

## 3. Tại sao các phương án khác không mang lại hiệu quả thực tế

### 3.1. Phương án A (Bỏ cuộc và tự viết lại code tối ưu bằng tay)
*   **Lý do không hiệu quả:** Đây là tư duy từ bỏ, đi ngược lại mục đích sử dụng AI để gia tăng năng suất làm việc. 
*   **Hệ quả:** Người dùng phải mất thêm thời gian tự gõ và kiểm thử code từ đầu. Trong thực tế, AI hoàn toàn có thể viết ra thuật toán tối ưu ngay lập tức nếu được cung cấp thêm một dòng chỉ dẫn kỹ thuật đơn giản. Từ bỏ quá sớm làm giảm đáng kể giá trị hỗ trợ của các công cụ Generative AI trong công việc hàng ngày.

### 3.2. Phương án B (Mở phiên chat mới, viết hoa một số từ trong prompt cũ)
*   **Lý do không hiệu quả:** 
    *   **Mất ngữ cảnh (Context Loss):** Việc mở phiên chat mới làm AI quên hoàn toàn những gì đã trao đổi trước đó. AI sẽ phải xử lý yêu cầu lại từ đầu.
    *   **Thiếu thông tin bổ sung:** Việc chỉ viết hoa một số từ (ví dụ: viết hoa chữ "TỐI ƯU") không cung cấp thêm bất kỳ giải pháp kỹ thuật mới nào cho AI. AI hoạt động dựa trên xác suất từ ngữ, nên nếu prompt cũ không có thêm ràng buộc toán học hay thuật toán ($\sqrt{n}$), khả năng cao AI vẫn sẽ sinh ra thuật toán duyệt $2$ đến $n-1$ tương tự như trước.
*   **Hệ quả:** Tốn thời gian lặp đi lặp lại một hành động vô nghĩa mà kết quả nhận được hầu như không thay đổi, gây ức chế cho lập trình viên.
