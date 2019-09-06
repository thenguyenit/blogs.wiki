Nếu bạn thích một kiến trúc mà có thể giúp đẩy nhanh tốc độ phát triển phần mềm, Micro-Service là một lựa chọn đúng, nhưng bạn biết với bất cứ sự chọn lựa nào, chúng ta cũng phải cân đo đong đếm giữa lợi ích và rủi ro để đi đến mục đích mà bạn muốn đạt được. Và lưu ý không phải ứng dụng nào sử dụng kiến trúc Microservice cũng thành công, và có được một kiến trúc Microservice thành công cũng không phải dễ, nó phức tạp hơn kiến trúc truyền thống vì thế đòi hỏi nhiều mồ hôi và kỷ luật hơn để thiết kế, xây dựng và vận hành.

Nhưng có được một kiến trúc Microservice tốt, chắc chắn sẽ giúp tăng tốc được tốc độ phát triển sản phần mềm và hỗ trợ việc scaling tốt hơn.

## Microservice 

Bạn tưởng tượng bạn đang làm việc với một ứng dụng mà số lượng các module, library và code base là khổng lồ, team members lên đến một trung đội (20-40 lính) tất cả chúng kết nối một cách chặt chẽ ở kiến trúc Monolithic. Và đây là những điều mà ai cũng có thể đoán được bạn sẽ gặp:
* Khi mà lượng code base và số tính năng quá lớn sẽ dẫn đến việc phát triển thêm tính năng sẽ chậm hơn.
* Người cũ ra đi, người mới đến, điều này diễn ra một thời gian dài sẽ để lại cho ứng dụng rất nhiều kết nối vô hình hơn.
* Thời gian deployment hay downtime sẽ cao hơn. Nếu là một ứng dụng đòi hỏi zero downtime như e-commerce, tốc độ phát triển nhanh, việc deploy cho từng feature mới và đảm bảo những version cũ vẫn hoạt động, nó là một bài toán khó cho monolith.
* Khi công nghệ đang sử dụng có phần ì ạch và cần thay máu.
* Rất khó khăn trong việc scale vì việc scale giống như là clone application ra thành nhiều instances.

Và đôi khi điều chúng ta cần là:
* Tăng tốc độ phát triển sản phẩm lên.
* Tách ra nhiều team và mỗi team phát triển và vận hành những feature là độc lập hay ít phụ thuộc.
* Scaling theo từng service.
* Cần sử dụng những công nghệ mới.

Microservice ra đời dựa trên ý tưởng giải quyết những vấn đề gặp phải của một ứng dụng lớn, phức tạp và cần scale tốt. Biết ưu điểm là nhiều vậy nhưng nhược điểm của kiến trúc này cũng nhiều không kém, để bắt tay vào thiết kế một kiến trúc microservice nên nhớ cần tham khảo qua những người dẫn đường như [Gartner](https://www.gartner.com/smarterwithgartner/4-steps-to-design-microservices-for-agile-architecture/) chẳng hạn nhé!.

# Application architecture

### Monolithic architecture

Kiến trúc mà một ứng dụng đóng gói thành 1 sau đó kết hợp với những service khác như MySQL Database, Nginx.

**Ưu điểm** của kiến trúc này là đơn giản, dễ phát triển và dễ deploy

### Microservice architecture

![](https://github.com/thenguyenit/blogs/raw/master/images/Microservice-infrastructure.png)

Là kiến trúc mà một ứng dụng được tách ra thành nhiều service sao cho những service này được deploy và scale một cách độc lập.

**Ưu điểm:**
* Nếu xem mỗi service là một product nhỏ thì điều này sẽ dễ dàng tìm hiểu ứng dụng cho người mới hơn
* Service đơn giản điều này sẽ giúp phát triển thêm tính năng một cách nhanh chóng hơn
* Chia ra nhiều nhóm nhỏ để tập trung làm việc với từng nhóm service, điều này sẽ giúp việc quản lý tốt hơn
* Tận dụng những điểm mạnh của những công nghệ mới để nâng cấp hoặc có thể thay máu hoàn toàn.
* Việc testing trên những service nhỏ sẽ tiết kiệm hơn so với việc testing trên một ứng dụng lớn và phức tạp 
* Dễ tích hợp CI/CD và containerization trong việc deployment

Một việc rất quan trọng sau khi quyết định chọn kiến trúc Microservice là tách service, việc tách service rất dễ sai một li đi một xị bởi những vấn đề liên quan gặp phải sau này.

#### 4 bước để bắt tay vào thiết kế một ứng dụng microservice thành công được Gartner tổng quan lại:

1. Xác định chiến lược để quản lý những thành phần phụ thuộc trong hệ thống
2. Liên tục xác định và tách nhỏ service.
3. Thiết kế những service với những sợi dây kết nối lỏng lẻo.
4. Quản lý life-cycle của những service.

#### Tách ứng dụng thành những service như thế nào?

* Tạo ra những kết nối lỏng lẻo giữa những service với nhau. 
* Mỗi service sẽ mang tính đóng gói, kết nối chặt chẽ và là một tập những tính năng liên quan với nhau.
* Những service có thể tự test độc lập với nhau được.
* Một team có thể đảm nhiệm một hoặc nhiều service những team-size khoảng 1 tiểu đội (6-10 lính) là vừa.

# Microservice Application Pattern

* **The Database per Service:** mỗi service sẽ có một database của riêng mình để chắc chắn rằng việc kết nối giữa các service là nhỏ nhất. Tránh tối thiểu việc dùng chung shared database, mỗi database phải có service owner, nếu một collection hay một table được owner bởi nhiều service thì nên xem những thuộc tính nào thuộc quyền quản lý của service nào.

* **API Gateway pattern:** là nơi trung chuyển tất cả các request từ client đến những service tương ứng.

* **Protocol:** là giao thức dùng để giao tiếp giữa các services với nhau, 2 giao thức phổ biến là RESTful và gRPC

* **Testing:** bao gồm Service Component Test và Service Integration Test 

* **Service deployment:** Việc deploy các service cũng rất đa dạng, có thể là single service per host hoặc multiple service per host hay service instance per container with Kubernetes hay Serverless.

