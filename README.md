# WiFi Password Cracker - Công cụ học tập bảo mật

⚠️ **CẢNH BÁO**: Công cụ này chỉ dành cho mục đích học tập và kiểm tra bảo mật hợp pháp trên các mạng bạn sở hữu hoặc có quyền kiểm tra.

## Mô tả

Đây là công cụ kiểm tra bảo mật WiFi bằng Python, sử dụng thư viện `pywifi` để:
- Quét các mạng WiFi xung quanh
- Thử các mật khẩu từ wordlist (ví dụ: rockyou.txt)
- Kiểm tra độ mạnh của mật khẩu WiFi

## Yêu cầu hệ thống

- Windows 10/11
- Python 3.7 trở lên
- Quyền Administrator

## Cài đặt

1. **Cài đặt các thư viện cần thiết:**

```powershell
pip install -r requirements.txt
```

2. **Tải file rockyou.txt wordlist:**

File rockyou.txt là một wordlist phổ biến cho pentesting. Bạn có thể tải từ:
- Kali Linux: `/usr/share/wordlists/rockyou.txt.gz`
- GitHub: Tìm kiếm "rockyou.txt wordlist"

Sau khi tải, giải nén và đặt trong cùng thư mục với `wifi_cracker.py`

## Sử dụng

**Chạy với quyền Administrator:**

```powershell
python wifi_cracker.py
```

### Các bước sử dụng:

1. Chương trình sẽ quét và hiển thị danh sách WiFi xung quanh
2. Chọn số thứ tự của mạng WiFi muốn kiểm tra
3. Nhập đường dẫn đến file wordlist (hoặc để trống dùng `rockyou.txt`)
4. Xác nhận để bắt đầu quá trình kiểm tra

## Tính năng

- ✅ Quét tự động các mạng WiFi
- ✅ Hiển thị thông tin chi tiết (SSID, tín hiệu, loại bảo mật)
- ✅ Kiểm tra mật khẩu từ wordlist
- ✅ Hiển thị tiến độ real-time
- ✅ Tự động kết nối khi tìm thấy mật khẩu đúng

## Lưu ý quan trọng

### ⚖️ Pháp lý
- **KHÔNG BAO GIỜ** sử dụng công cụ này trên mạng WiFi bạn không sở hữu hoặc không có quyền kiểm tra
- Truy cập trái phép vào mạng máy tính là vi phạm pháp luật
- Chỉ sử dụng cho mục đích:
  - Kiểm tra bảo mật mạng của bạn
  - Học tập về bảo mật mạng
  - Pentesting hợp pháp với sự cho phép

### 🔒 Bảo mật
- Đảm bảo mật khẩu WiFi của bạn đủ mạnh (>12 ký tự, kết hợp chữ, số, ký tự đặc biệt)
- Không sử dụng mật khẩu phổ biến có trong wordlist
- Cập nhật firmware router thường xuyên
- Sử dụng WPA3 nếu có thể

## Khắc phục sự cố

### Lỗi: "No module named 'pywifi'"
```powershell
pip install pywifi
```

### Lỗi: "Access Denied" hoặc không quét được WiFi
- Chạy PowerShell/CMD với quyền Administrator
- Kiểm tra WiFi adapter có bật không

### Chương trình chạy chậm
- Wordlist lớn (như rockyou.txt) có hàng triệu mật khẩu
- Mỗi lần thử mất vài giây để kết nối
- Quá trình có thể mất nhiều giờ/ngày

## Giới hạn

- Chỉ hoạt động với WPA/WPA2-PSK
- Không hỗ trợ WPA3 hoặc WPA-Enterprise
- Tốc độ phụ thuộc vào WiFi adapter và khoảng cách

## Miễn trừ trách nhiệm

Tác giả không chịu trách nhiệm về bất kỳ hành vi sử dụng bất hợp pháp nào của công cụ này. 
Người dùng hoàn toàn chịu trách nhiệm về việc sử dụng công cụ và phải tuân thủ pháp luật địa phương.

## License

Dự án này chỉ dành cho mục đích giáo dục.
