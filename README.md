Phần 1 - Phân tích logic
Câu lệnh UPDATE không tác động được vào CSDL vì:

Thiếu @Modifying: Trong Spring Data JPA, các câu lệnh thay đổi dữ liệu (INSERT, UPDATE, DELETE) bắt buộc phải có annotation này để báo cho Hibernate biết đây không phải là một câu lệnh SELECT.

Thiếu Transaction: Các thao tác thay đổi dữ liệu yêu cầu một Transaction (Giao dịch). Nếu không có @Transactional, các thay đổi sẽ không được commit xuống DB.
