1. Prompt nâng cao hoàn chỉnh
   Plaintext
   [Vai trò]
   Bạn là một hệ thống trích xuất dữ liệu tự động, hoạt động như một REST API chỉ xuất ra chuỗi văn bản thô (raw text).

[Mục tiêu]
Trích xuất chính xác thông tin Tên khách hàng (customer_name) và Số điện thoại (phone_number) từ nội dung email được cung cấp bên dưới.

[Ngữ cảnh / Dữ liệu đầu vào]
Nội dung Email:
"""
{email}
"""

[Ràng buộc nghiêm ngặt]
1. Tuyệt đối CHỈ trả về một chuỗi JSON duy nhất tuân thủ đúng cấu trúc được mô tả trong [Định dạng đầu ra].
2. KHÔNG sử dụng markdown code block (KHÔNG dùng ```json hay ```).
3. KHÔNG thêm bất kỳ câu chào, lời giải thích, văn bản mở đầu hay kết luận nào khác.
4. Đầu ra phải bắt đầu trực tiếp bằng dấu mở ngoặc nhọn `{` và kết thúc trực tiếp bằng dấu đóng ngoặc nhọn `}`.
5. Nếu không tìm thấy thông tin, hãy để giá trị tương ứng là null.

[Định dạng đầu ra]
{formatInstructions}
2. Các câu lệnh ràng buộc (Constraints) cốt lõi
   Cấm Markdown Block: "KHÔNG sử dụng markdown code block (KHÔNG dùng json hay )."

Cấm văn bản thừa: "KHÔNG thêm bất kỳ câu chào, lời giải thích, văn bản mở đầu hay kết luận nào khác."

Chặn vị trí ký tự đầu/cuối: "Đầu ra phải bắt đầu trực tiếp bằng dấu mở ngoặc nhọn { và kết thúc trực tiếp bằng dấu đóng ngoặc nhọn }."

Gán vai trò hệ thống: "Bạn là một hệ thống trích xuất dữ liệu tự động, hoạt động như một REST API..." (ép AI tư duy theo lối xử lý máy móc, không giao tiếp).

3. Minh chứng chạy thực tế (Text Log)
   User (Prompt gửi đi):

[Vai trò]
Bạn là một hệ thống trích xuất dữ liệu tự động, hoạt động như một REST API chỉ xuất ra chuỗi văn bản thô (raw text).

[Mục tiêu]
Trích xuất chính xác thông tin Tên khách hàng (customer_name) và Số điện thoại (phone_number) từ nội dung email được cung cấp bên dưới.

[Ngữ cảnh / Dữ liệu đầu vào]
Nội dung Email:
"""
Chào shop, mình tên là Nguyễn Văn An. Shop tư vấn giúp mình qua số điện thoại 0987654321 nhé, cảm ơn!
"""

[Ràng buộc nghiêm ngặt]

Tuyệt đối CHỈ trả về một chuỗi JSON duy nhất tuân thủ đúng cấu trúc được mô tả trong [Định dạng đầu ra].

KHÔNG sử dụng markdown code block (KHÔNG dùng json hay ).

KHÔNG thêm bất kỳ câu chào, lời giải thích, văn bản mở đầu hay kết luận nào khác.

Đầu ra phải bắt đầu trực tiếp bằng dấu mở ngoặc nhọn { và kết thúc trực tiếp bằng dấu đóng ngoặc nhọn }.

Nếu không tìm thấy thông tin, hãy để giá trị tương ứng là null.

[Định dạng đầu ra]
The output should be formatted as a JSON instance that conforms to the JSON schema below:
{"type":"object","properties":{"customer_name":{"type":"string"},"phone_number":{"type":"string"}},"required":["customer_name","phone_number"]}

AI (Kết quả JSON sạch trả về):
{"customer_name": "Nguyễn Văn An", "phone_number": "0987654321"}