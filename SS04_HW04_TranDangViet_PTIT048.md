# BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

## Đáp án lựa chọn: B

## Giải thích

Phương án B là lựa chọn tối ưu nhất vì cung cấp phản hồi cụ thể về nguyên nhân của vấn đề, chỉ rõ độ phức tạp thuật toán hiện tại và đặt ra các ràng buộc kỹ thuật rõ ràng cho AI. Prompt này yêu cầu AI sử dụng Quy hoạch động (Dynamic Programming) thông qua Tabulation hoặc Memoization để giảm độ phức tạp thời gian từ O(2ⁿ) xuống O(N), đồng thời giữ nguyên kiểu dữ liệu trả về là `long`.

Đây là một ví dụ điển hình của kỹ thuật Iterative Prompting. Sau khi nhận được kết quả chưa tối ưu từ AI ở vòng đầu tiên, người dùng phân tích hạn chế của lời giải và cung cấp phản hồi chi tiết để định hướng AI tạo ra lời giải phù hợp hơn trong vòng lặp tiếp theo.

## Phân tích phương án A

Prompt A chỉ nói rằng chương trình chạy chậm và yêu cầu viết lại bằng thuật toán tối ưu hơn. Tuy nhiên, prompt này không chỉ rõ nguyên nhân gây chậm, không yêu cầu sử dụng kỹ thuật nào và không đưa ra mục tiêu về độ phức tạp thuật toán. AI có thể lựa chọn nhiều hướng tối ưu khác nhau nhưng chưa chắc đạt được yêu cầu O(N).

## Phân tích phương án C

Prompt C tập trung vào Java Stream API và xử lý song song (parallel), nhưng điều này không giải quyết được gốc rễ của vấn đề là thuật toán đệ quy có độ phức tạp O(2ⁿ). Việc chạy song song một thuật toán kém hiệu quả vẫn có thể tiêu tốn rất nhiều tài nguyên hệ thống và không đảm bảo hiệu năng tốt khi n lớn. Vì vậy đây không phải hướng tối ưu phù hợp cho bài toán Fibonacci.
