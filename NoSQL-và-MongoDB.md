Việc chọn lựa database phù hợp cho một ứng dụng là rất quan trọng, nó quyết định tới hiệu năng của ứng dụng, chi phí và đặt biệt là khả năng mở rộng. Và cũng không lạ khi nhiều người chọn giải pháp đánh đổi là thực hiện việc migrate khi ứng dụng grow up.

NoSQL và SQL đều có những ưu nhược điểm riêng, vì thế việc chọn đúng database cho từng ứng dụng hay nhỏ hơn là cho từng service sẽ là bài toán cần cân nhắc khi bắt tay vào xây dựng một ứng dụng.

# Vài điều cần xem xét khi chọn lựa database:

1. Performance
Nếu bạn xây dựng một ứng dụng cần xử lý và lưu trữ hàng ngàn rows per second thì RDBMS vẫn có thể cân được (chưa tính tới việc dùng bảng Enterprise) Nhưng NoSQL lại có thể cân với lượng request cả triệu writes per second. Và về cơ bản NoSQL sẽ scale tốt hơn với một chi phí thấp hơn.

2. Dung lượng
Vận tốc * Thời gian = Quãng đường / Dung lượng lưu trữ
Hãy thử tính xem tốc độ tăng trưởng dữ liệu của bạn như thế nào. Nhưng lưu ý NoSQL được thiết kế theo hướng scale-out nên chi phí sẽ rẻ hơn RDBMS.

3. Đa dạng dữ liệu
Ứng dụng dữ liệu của bạn lưu trữ theo kiểu gì? Có tồn tại kiểu semi-unstructured hay unstructured không? Nếu có thì NoSQL là một lựa chọn tốt hơn.

4. Latency 
Là khoảng thời gian giữa việc ghi dữ liệu xuống database và thời gian đọc nó để make a decision. Nếu latency cho phép khoảng vài seconds thì in memory SQL và NoSQL có thể làm được.

# What is NoSQL?

NoSQL được phát triển dựa trên khó khăn mà nhiều ứng dụng ngày nay gặp phải, đó có thể là:
* Những ứng dụng có cấu trúc dữ liệu thường xuyên thay đổi hay thậm chí là những dữ liệu bán cấu trúc hoặc không có cấu trúc.
* Những ứng dụng siêu lớn và deliver cho cả thế giới sử dụng, và họ cần đến high performance và khả năng mở rộng cực lớn.

Và việc thiết kế của Relational Database chưa đáp ứng tốt như mong muốn của những ứng dụng ngày nay hoặc không giải quyết tốt bài toán scale mà những ứng dụng ngày nay gặp phải, và NoSQL được sinh ra như vậy.

## Ưu điểm lớn nhất của NoSQL là Dynamic Schemas

Relational Database bắt buộc Schema phải được định hình trước khi add data. NoSQL databases cho phép việc add data mà ko cần define schema trước.

Điều này rất thích hợp trong việc lưu trữ những dữ liệu không có cấu trúc hoặc dữ liệu dạng document 
```json
{
  id: 123,
  name: "Johnny Nguyen",
  address: {
    {
       street: "101 ABC street",
       city: "HoChiMinh",
       countryCode: "VI",
    },
    {
       street: "10 DEF street",
       city: "Richardson",
       countryCode: "US",
    },
  },
}
```

# MongoDB

Nếu ứng dụng hoặc service của bạn có data structure theo hướng document, có lượng request lớn (hàng triệu writes per second) và cần improve performance hay cần scale out trong tương lai với chi phí thấp thì NoSQL và MongoDB là một lựa chọn không tồi.

# Transactions

MongoDB 3.2 đã hỗ trợ transaction trên 1 document và đến version 4.0 đã hỗ trợ transaction trên multi-document.

```php
// Start a session.
session = db.getMongo().startSession( { readPreference: { mode: "primary" } } );

employeesCollection = session.getDatabase("hr").employees;
eventsCollection = session.getDatabase("reporting").events;

// Start a transaction
session.startTransaction( { readConcern: { level: "snapshot" }, writeConcern: { w: "majority" } } );

// Operations inside the transaction
try {
   employeesCollection.updateOne( { employee: 3 }, { $set: { status: "Inactive" } } );
   eventsCollection.insertOne( { employee: 3, status: { new: "Inactive", old: "Active" } } );
} catch (error) {
   // Abort transaction on error
   session.abortTransaction();
   throw error;
}

// Commit the transaction using write concern set at transaction start
session.commitTransaction();

session.endSession();
```

# Replication 

Replication là cách mà chúng ta copy dữ liệu từ master ra thành nhiều server khác, cách này thường dùng để backup ở nhiều location để phòng trường hợp thảm hoạ, hay đường dùng trong việc giảm tải việc đọc vào master server, và việc read hay reporting sẽ sử dụng slave server.

# Sharding

Sharding là phương pháp phân tán dữ liệu ra nhiều server

Với những ứng dụng có một lượng data rất lớn việc lưu trữ ở một server sẽ khó khăn và tốn nhiều chi phí.

Có 2 phương pháp để scale khi data phát triển là vertical scaling và horizontal scaling

Vertical scaling là scale theo chiều dọc, nó có nghĩa là bạn sẽ thêm ổ cứng, thêm RAM, CPU.

Horizontal scaling là scale theo chiều ngang, nó có nghĩa là bạn chỉ cần thêm server vào khi cần.

MongoDB hỗ trợ việc sharding theo horizontal scaling, và việc này giúp ứng dụng scale dễ hơn, và nếu bạn có tiền nữa thì có thể sử dụng service Mongo Atlas, nó hỗ trợ rất tốt trong việc sharding cluster.

**Reference**
* [SQL to MongoDB Mapping](https://docs.mongodb.com/manual/reference/sql-comparison/)

