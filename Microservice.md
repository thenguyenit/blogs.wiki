Bạn tưởng tượng bạn đang làm việc với một ứng dụng mà số lượng các module, library và code base là khổng lồ, team members lên đến một trung đội (20-40 lính) tất cả chúng kết nối một cách chặt chẽ ở kiến trúc Monolithic. Và đây là những điều mà ai cũng có thể đoán được bạn sẽ gặp:
* Khi mà lượng code base và số tính năng quá lớn sẽ dẫn đến việc phát triển thêm tính năng sẽ rất chậm chạp.
* Người cũ ra đi, người mới đến, điều này diễn ra một thời gian dài sẽ để lại cho ứng dụng rất nhiều kết nối vô hình hơn.
* Thời gian deployment hay downtime sẽ cao hơn 
* Khi công nghệ đang sử dụng có phần ì ạch và cần thay máu
* Rất khó khăn trong việc scale 

Microservice ra đời dựa trên ý tưởng giải quyết những vấn đề gặp phải của một ứng dụng lớn, phức tạp và cần scale tốt.

# Application architecture

### Monolithic architecture

Kiến trúc mà một ứng dụng đóng gói thành 1 sau đó kết hợp với những service khác như MySQL Database, Nginx.

**Ưu điểm** của kiến trúc này là đơn giản, dễ phát triển và dễ deploy

### Microservice architecture

![](https://github.com/thenguyenit/blogs/raw/master/images/Microservice-infrastructure.png)

Kiến trúc mà một ứng dụng được tách ra thành nhiều service nhỏ phục vụ cho những mục đích business khác nhau.

**Ưu điểm:**
* Nếu xem mỗi service là một product nhỏ thì điều này sẽ dễ dàng tìm hiểu ứng dụng cho người mới hơn
* Service đơn giản điều này sẽ giúp phát triển thêm tính năng một cách nhanh chóng hơn
* Chia ra nhiều nhóm nhỏ để tập trung làm việc với từng nhóm service, điều này sẽ giúp việc quản lý tốt hơn
* Tận dụng những điểm mạnh của những công nghệ mới để nâng cấp hoặc có thể thay máu hoàn toàn.
* Việc testing trên những service nhỏ sẽ tiết kiệm hơn so với việc testing trên một ứng dụng lớn và phức tạp 
* Dễ tích hợp CI/CD và containerization trong việc deployment

Một việc rất quan trọng sau khi quyết định chọn kiến trúc Microservice là tách service, việc tách service rất dễ sai một li đi một xị bởi những vấn đề liên quan gặp phải sau này.

#### Tách ứng dụng thành những service như thế nào?

* Tạo ra những kết nối lỏng lẻo giữa những service với nhau. 
* Mỗi service sẽ mang tính đóng gói, kết nối chặt chẽ và là một tập những tính năng liên quan với nhau.
* Những service có thể tự test độc lập với nhau được.
* Một team có thể đảm nhiệm một hoặc nhiều service những team-size khoảng 1 tiểu đội (6-10 lính) là vừa.

# Microservice Application pattern

* **The Database per Service:** mỗi service sẽ có một database của riêng mình để chắc chắn rằng việc kết nối giữa các service là nhỏ nhất. Nhưng một giải pháp cũng được sử dụng rất nhiều đó là shared database.

* **API Gateway pattern:** là nơi trung chuyển tất cả các request từ client đến những service tương ứng.

* **Protocol:** là giao thức dùng để giao tiếp giữa các services với nhau, 2 giao thức phổ biến là RESTful và gRPC

* **Testing:** bao gồm Service Component Test và Service Integration Test 

* **Service deployment:** Việc deploy các service cũng rất đa dạng, có thể là single service per host hoặc multiple service per host hay service instance per container with Kubernetes hay Serverless.

# Infrastructure 
Service mesh 