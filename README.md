# Mô hình mạng an toàn với pfSense, Suricata, OpenVPN và Splunk

![Logo](https://github.com/Hoang17072004/MyFireWall/blob/main/20522.jpg?raw=true)

Repository này lưu trữ tài liệu và cấu hình tham khảo cho mô hình giám sát an ninh mạng triển khai trong lab VMware. Mô hình kết hợp firewall, IDS, VPN, bảo vệ ở máy chủ và thu thập log tập trung; đây là đồ án học tập, không phải cấu hình sẵn sàng cho môi trường production.

## Mục tiêu

- Dùng pfSense làm firewall/gateway để phân tách mạng và kiểm soát lưu lượng.
- Dùng Suricata phát hiện hoạt động bất thường và xuất sự kiện EVE JSON.
- Dùng OpenVPN cung cấp truy cập từ xa có kiểm soát vào mạng lab.
- Bổ sung iptables trên máy Linux; NFLOG và ulogd2 ghi nhận sự kiện tại host.
- Tập trung log firewall/Suricata, máy chủ web và Linux về Splunk để tìm kiếm, phân tích và tạo cảnh báo cơ bản.

## Kiến trúc

```mermaid
flowchart LR
    Test["Máy kiểm thử trong lab"] --> FW["pfSense<br/>Firewall / Gateway"]
    FW --> IDS["Suricata<br/>IDS"]
    IDS --> HOST["Kali Linux<br/>Flask API + iptables"]
    HOST --> LOG["NFLOG / ulogd2<br/>và log hệ thống"]
    IDS --> SIEM["Splunk<br/>Thu thập và phân tích"]
    LOG --> SIEM
    VPN["VPN Client"] -->|OpenVPN| FW
    FW --> LAN["Mạng LAN nội bộ"]
```

pfSense kiểm soát luồng mạng; Suricata theo dõi lưu lượng đi qua interface được cấu hình; iptables cung cấp phát hiện và chặn có chọn lọc tại host. Log từ Suricata, iptables, hệ điều hành và Flask được chuyển về Splunk để đối chiếu.

## Thành phần lab

| Thành phần | Vai trò |
| --- | --- |
| pfSense | Firewall, gateway, phân đoạn mạng và OpenVPN |
| Suricata | IDS chạy trên pfSense; IPS/Block Offender chỉ được thử nghiệm minh họa |
| Kali Linux | Flask Web/API, log source và host-based firewall |
| iptables + NFLOG + ulogd2 | Ghi nhận và xử lý chọn lọc lưu lượng bất thường trên host |
| Splunk trên Windows | Tập trung, tìm kiếm và phân tích log |
| Máy kiểm thử | Tạo lưu lượng kiểm thử trong môi trường lab được ủy quyền |
| VPN Client | Truy cập từ xa vào tài nguyên được firewall cho phép |

Địa chỉ IP và subnet trong báo cáo chỉ là cấu hình tham khảo cho lab VMware; cần thay bằng địa chỉ phù hợp với môi trường triển khai của bạn.

## Kiểm thử được mô tả trong báo cáo

Báo cáo ghi nhận các kịch bản gồm lưu lượng bình thường, DDoS, web brute-force, SSH brute-force, TCP flags bất thường và web attack; đồng thời kiểm tra port scanning và truy cập từ xa qua VPN. Kết quả được đánh giá qua chính sách firewall, cảnh báo Suricata, log iptables/NFLOG và dữ liệu được nhận trên Splunk.

Các cảnh báo/rule là dấu hiệu cần điều tra, không tự chứng minh một cuộc tấn công đã thành công. Chỉ thực hiện kiểm thử trên hệ thống của bạn hoặc môi trường được cho phép.

## Nội dung repository

- [`Bao_cao_de_tai_pfSense_Suricata_OpenVPN_SplunkFinal.pdf`](Bao_cao_de_tai_pfSense_Suricata_OpenVPN_SplunkFinal.pdf) — báo cáo đầy đủ.
- [`Bao_cao_de_tai_pfSense_Suricata_OpenVPN_SplunkFinalShortSubmit.pdf`](Bao_cao_de_tai_pfSense_Suricata_OpenVPN_SplunkFinalShortSubmit.pdf) — bản báo cáo ngắn.
- [`pfsense_suricata_custom_fixed.rules`](pfsense_suricata_custom_fixed.rules) — rule Suricata tùy chỉnh; cần kiểm tra tương thích phiên bản và chạy IDS/alert-only trước khi cân nhắc chặn.
- [`iptablesclaude.txt`](iptablesclaude.txt) — cấu hình iptables/NFLOG dạng script tham khảo. Script có thao tác xóa rule hiện có và đặt policy mặc định; không chạy trực tiếp trên máy đang hoạt động. Hãy đọc, sao lưu cấu hình và thử trong VM cô lập trước.
- `pfSense-UDP4-1194-vpnuser-config.ovpn` — cấu hình client VPN hiện được lưu trong repository.

## Lưu ý bảo mật quan trọng

File `.ovpn` hiện có chứa private key và chứng thư client nhúng bên trong, vì vậy hãy xem thông tin xác thực đó là đã bị lộ. **Không sử dụng hoặc chia sẻ file này**: hãy thu hồi chứng thư/client tương ứng trên pfSense, tạo credential mới và tránh commit private key hay cấu hình VPN cá nhân lên repository công khai.

Mô hình hiện được kiểm thử trong lab ảo hóa quy mô nhỏ. Suricata chủ yếu chạy ở chế độ IDS; Splunk mới có thu thập, parsing và cảnh báo cơ bản, chưa có đầy đủ dashboard, correlation search hay quy trình ứng phó sự cố. Cần cập nhật rule, kiểm tra false positive, bảo vệ tài khoản quản trị và kiểm soát lưu trữ log trước khi cân nhắc áp dụng thực tế.
