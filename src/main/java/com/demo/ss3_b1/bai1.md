1. Web Service:
   - Khái niệm: Là hệ thống cho phép các ứng dụng khác nhau giao tiếp và trao đổi dữ liệu với nhau qua mạng (Internet), không phân biệt ngôn ngữ lập trình hay hệ điều hành.
   - Ví dụ: Ứng dụng Grab gọi Web Service của Google Maps để hiển thị bản đồ và định vị.
2. So sánh
   - SOAP:
     + Giao thức truyền tải: HTTP, SMTP, TCP, FTP,...
     + Định dạng dữ liệu chính: Chỉ XML
     + Trạng thái (stateful/stateless): Stateful hoặc Stateless	
     + Tính dễ dàng triển khai:Phức tạp, nhiều quy chuẩn nghiêm ngặt	
   - REST:
     + Giao thức truyền tải: Chủ yếu HTTP/HTTPS
     + Định dạng dữ liệu chính: XML, JSON, Text, HTML
     + Trạng thái (stateful/stateless): Hoàn toàn Stateless
     + Tính dễ dàng triển khai: Dễ dàng, linh hoạt và nhẹ nhàng
3. chuyển đổi
   <sinhvien>
      <maso>SV001</maso>
      <hoten>Nguyễn Văn A</hoten>
      <diem>8.5</diem>
      <diem>7.0</diem>
      <diem>9.0</diem>
   </sinhvien>
4. Nhẹ và nhanh hơn: JSON không dùng thẻ đóng/mở rườm rà nên kích thước file nhỏ hơn, tiết kiệm băng thông và truyền tải nhanh hơn.