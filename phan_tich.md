# Phân tích - Không dùng System.out.println() trên Production

## 1. Không lưu được lịch sử log lâu dài
- System.out.println() chỉ in ra console.
- Khi server restart hoặc deploy lại ứng dụng, toàn bộ log cũ sẽ mất.
- Khó kiểm tra lỗi xảy ra trước đó trên môi trường Production.

## 2. Không phân loại được mức độ log
- System.out.println() không có các level như:
  - INFO
  - WARN
  - ERROR
- Gây khó khăn khi giám sát hệ thống hoặc lọc log lỗi.

## 3. Không hỗ trợ debug chuyên nghiệp
- e.printStackTrace() in lỗi trực tiếp ra console rất rối.
- Không tích hợp tốt với các hệ thống logging như:
  - Logback
  - ELK
  - Splunk
- Khó truy vết nguyên nhân lỗi thực tế.