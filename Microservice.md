Nếu bạn thích một kiến trúc mà có thể giúp đẩy nhanh tốc độ phát triển phần mềm, Micro-Service là một lựa chọn đúng, nhưng bạn biết với bất cứ sự chọn lựa nào, chúng ta cũng phải cân đo đong đếm giữa lợi ích và rủi ro để đi đến mục đích mà bạn muốn đạt được. Và lưu ý không phải ứng dụng nào sử dụng kiến trúc Microservice cũng thành công, và có được một kiến trúc Microservice thành công cũng không phải dễ, nó phức tạp hơn kiến trúc truyền thống vì thế đòi hỏi nhiều mồ hôi và kỷ luật hơn để thiết kế, xây dựng và vận hành.

Nhưng có được một kiến trúc Microservice tốt, chắc chắn sẽ giúp tăng tốc được tốc độ phát triển sản phần mềm và hỗ trợ việc scaling tốt hơn.

Theo Gary Olliffe, chuyên gia nguyên cứu của Gartner:
>  “The superpowers of MSA can, in large part, be attributed to the benefits of loose coupling and decomposing systems into component services that can be developed, deployed and operated independently of each other,”

> Lợi ích của việc phân tách hệ thống và tạo ra những kết nỗi lỏng lẽo giữa cách services là có thể được deploy, develop và vận hành một cách độc lập lẫn nhau.

# Application architecture

### Monolithic architecture

Kiến trúc mà một ứng dụng đóng gói thành 1 sau đó kết hợp với những service khác như MySQL Database, Nginx.

**Ưu điểm** của kiến trúc này là đơn giản, dễ phát triển và dễ deploy

### Microservice architecture

![](https://github.com/thenguyenit/blogs/raw/master/images/Microservice-infrastructure.png)

Là kiến trúc mà một ứng dụng được tách ra thành nhiều service sao cho những service này được deploy và scale một cách độc lập.

Một việc rất quan trọng sau khi quyết định chọn kiến trúc Microservice là tách service, việc tách service rất dễ sai một li đi một xị bởi những vấn đề liên quan gặp phải sau này.

Đồng thời, việc Microservice hỗ trợ và quản trị sự thay đổi một cách nhanh chóng của ứng dụng, vì thế cần phải có một chiến lược để quản lý versioning ngay từ ban đầu
#### 4 bước để bắt tay vào thiết kế một ứng dụng microservice thành công được Gartner tổng quan lại:

1. Xác định chiến lược để quản lý những thành phần phụ thuộc trong hệ thống.
2. Liên tục xem xét và thực hiện tách service.
3. Thiết kế những service với những sợi dây kết nối lỏng lẻo.
4. Quản lý life-cycle của những service.

### 1. Xác định chiến lược để quản lý những thành phần phụ thuộc trong hệ thống.

Sử dụng Distributed configuration management: 
Thông tin cấu hình bao gồm topic names, queue names, database configuration, và rất nhiều biến môi trường khác nên được quản lý thay vì được câú hình trong .env file.

Sử dụng Service Discovery:
Các service sẽ liên lạc với nhau qua service name như Consul đang dùng, và Service Registry sẽ đãm nhiệm vai trò cho những service khác đăng ký sự tồn tại và sẵn sàng của mình, Registry cũng có thể là nơi chỉ điểm endpoint cho consumer.

### 2. Liên tục xem xét và thực hiện tách service.

### 3. Thiết kế những service với những sợi dây kết nối lỏng lẻo.

### 4. Quản lý life-cycle của những service.

## Tách ứng dụng thành những service như thế nào?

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



**Ưu điểm:**
* Service đơn giản, nhỏ điều này sẽ giúp việc phát triển thêm tính năng, testing nhanh chóng hơn.
* Nếu xem mỗi service là một product nhỏ thì điều này sẽ dễ dàng tìm hiểu hơn.
* Chia ra nhiều nhóm nhỏ để tập trung làm việc với từng nhóm service, điều này sẽ giúp việc quản lý tốt hơn.
* Tận dụng những điểm mạnh của những công nghệ mới để nâng cấp hoặc có thể thay máu hoàn toàn.
* Việc testing trên những service nhỏ sẽ tiết kiệm hơn so với việc testing trên một ứng dụng lớn và phức tạp 
* Dễ tích hợp CI/CD và containerization trong việc development và deployment.

