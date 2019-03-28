**Theo quan điểm cá nhân:** xuất phát điểm của một phần mềm thiếu an toàn đến từ việc thiếu hoặc bỏ qua phần security trong tài liệu mô tả phần mềm, kế đó là sự bất cẩn của engineer và việc bỏ qua bước security testing trước khi sản phẩm được đưa lên production. 

**Và cũng theo quan điểm cá nhân:** một cách để để giảm rủi ro về lỗi bảo mật cho sản phẩm thay vì đa số sẽ bị động xử lý lỗi bảo mật thì chúng ta nên chủ động trong việc phòng tránh, việc thường xuyên chia sẽ về bảo mật cho các thành viên từ manager, engineer và QA sẽ giúp nhắc nhớ vấn đề này khi làm việc.

## OWASP Top 10 Web Application Security Risks

Nói đến tổ chức về security không ai không nhắc đến **OWASP (Open Web Application Security Project)** , đây là một tổ chức phi lợi nhuận, những thành viên trong tổ chức là những tình nguyện viên và họ toàn là những tay cợm cán về security đến từ nhiều nơi trên thế giới, họ ở đây để chia sẽ những kinh nghiệm về sản phẩm của mình và cùng tay tạo nên OWASP.

### Sự dịch chuyển của công nghệ thông tin cũng sẽ ảnh hưởng đến danh sách Top 10 này hằng năm, với năm 2017 sẽ là:
* A1: Injection
* A2: Broken Authentication
* A3: Sensitive Data Exposure
* A4: XML Extenal Entities
* A5: Broken Access Control
* A6: Security Misconfiguration
* A7: Cross-Site-Scripting(XSS)
* A8: Inseure Deserialization
* A9: Using Components with Know Vulnerabilities
* A10: Insufficient Logging & Monitoring



References:
* [OWASP Top 10](https://www.owasp.org/images/7/72/OWASP_Top_10-2017_%28en%29.pdf.pdf)

## Tools
owasp zap
nikto
kali linux
ssllabs
