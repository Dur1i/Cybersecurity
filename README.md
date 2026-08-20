# 🛡️ An Ninh Mạng - Kỹ Thuật Tấn Công Ứng Dụng Web & Giải Pháp Phòng Chống

## 📖 Giới thiệu tổng quan
Dự án này là đồ án môn học **An Ninh Mạng (Cybersecurity)**, nghiên cứu chuyên sâu về các kỹ thuật tấn công phổ biến nhắm vào ứng dụng Web (Web Application Attacks) và đề xuất các giải pháp phòng thủ hiệu quả ở phía Server và Client.

Thông qua việc giả lập và tấn công thực tế vào các môi trường lỗ hổng (như DVWA) và một số website mục tiêu demo, dự án làm rõ nguyên nhân, hậu quả và cách thức hacker thao túng hệ thống, từ đó củng cố kỹ năng bảo mật ứng dụng (Application Security).

**Thành viên thực hiện:**
- Ngô Quốc Cường
- Lương Hoàng Thông
- Bùi Trung Kiên

## 🎯 Mục tiêu dự án
1. Tìm hiểu lý thuyết cốt lõi về 3 lỗ hổng Web nghiêm trọng: **XSS**, **Command Injection (CMDi)**, và **SQL Injection (SQLi)**.
2. Thực nghiệm tấn công (Exploitation) trực tiếp vào các mục tiêu web để chứng minh mức độ nguy hiểm của các lỗ hổng.
3. Nghiên cứu phương pháp bypass các cấp độ bảo mật (Low, Medium, High).
4. Xây dựng các quy tắc lập trình an toàn (Secure Coding) và đề xuất phương pháp phòng thủ ở mức mạng và hệ điều hành.

## ⚔️ Chi tiết Thực nghiệm Tấn công (Attack Scenarios)

### 1. Lỗ hổng Cross-Site Scripting (XSS)
- **Kịch bản:** Chèn mã JavaScript (`<script>alert('Hacked')</script>`) vào URL hoặc form nhập liệu của một website thương mại điện tử / sàn giao dịch.
- **Kết quả:** Trình duyệt của nạn nhân thực thi mã độc. Nhóm đã chứng minh khả năng đánh cắp Cookie/Session ID và đẩy Cookie này về một **Discord Webhook** do kẻ tấn công kiểm soát. Qua đó, kẻ tấn công dễ dàng cướp phiên làm việc (Session Hijacking) mà không cần mật khẩu.

### 2. Lỗ hổng Command Injection (CMDi)
- **Kịch bản:** Tấn công ứng dụng **DVWA (Damn Vulnerable Web Application)** ở 3 mức độ bảo mật: Low, Medium, High.
- **Kỹ thuật Bypass:** 
  - *Mức Medium:* Kẻ tấn công dùng dấu ống `|` hoặc `||` để bypass các ký tự `&&` và `;` bị chặn trong Blacklist.
  - *Mức High:* Tận dụng sơ hở trong Regex (khoảng trắng sau ký tự `|`) để tiếp tục nối lệnh bash.
- **Kết quả:** Kẻ tấn công gọi Shell tương tác (Reverse Shell) về máy chủ Kali Linux bằng công cụ `netcat` (`nc -lnvp`), chiếm quyền điều khiển hoàn toàn máy chủ hệ thống.

### 3. Lỗ hổng SQL Injection (SQLi)
- **Kịch bản:** Tấn công một trang web thương mại/bán máy móc thông qua phương pháp **UNION-based SQL Injection**.
- **Kết quả:** 
  - Xác định số cột bằng lệnh `ORDER BY`.
  - Khai thác lỗ hổng bằng câu lệnh `UNION SELECT ALL` kết hợp hàm `GROUP_CONCAT` và `UNHEX(HEX(...))` để bypass kiểm duyệt.
  - Trích xuất thành công toàn bộ dữ liệu từ `INFORMATION_SCHEMA`, sau đó đọc bảng `tbl_user` để lấy thông tin đăng nhập của Admin.

## 🛡️ Giải pháp Phòng thủ Đề xuất (Defensive Measures)
- **Chống XSS:** 
  - Đặt cờ `HttpOnly` và `Secure` cho Session Cookies.
  - Escape mã hóa các ký tự điều khiển HTML ( `<, >, &, ", '` ) ở đầu ra.
  - Sử dụng các Framework có cơ chế Auto-escaping (React, Angular).
- **Chống Command Injection:** 
  - Không bao giờ gọi trực tiếp các lệnh hệ điều hành (như `system()`, `exec()`) bằng dữ liệu từ người dùng.
  - Validate và Filter (Whitelist) nghiêm ngặt dữ liệu đầu vào.
  - Giới hạn đặc quyền (Least Privilege) của Web Server User, áp dụng Sandbox hoặc Docker Container để cô lập môi trường.
- **Chống SQL Injection:**
  - Sử dụng **Prepared Statements (Parameterized Queries)** trong mọi tình huống tương tác với CSDL thay cho việc ghép chuỗi SQL động.
  - Triển khai **WAF (Web Application Firewall)** để chặn các chuỗi truy vấn độc hại (`UNION`, `SELECT`).

***

*Dự án mang tính chất học thuật (Educational Purpose), mô phỏng tư duy của Hacker (Offensive Security) nhằm mục đích cải thiện hàng rào phòng thủ (Defensive Security).*
