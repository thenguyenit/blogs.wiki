Việc chọn lựa database phù hợp cho một ứng dụng là rất quan trọng, nó quyết định tới hiệu năng của ứng dụng, chi phí và đặt biệt là khả năng mở rộng. Và cũng không lạ khi nhiều người chọn giải pháp đánh đổi là thực hiện việc migrate khi ứng dụng grow up.

NoSQL và SQL đều có những ưu nhược điểm riêng, vì thế việc chọn đúng database cho từng ứng dụng hay nhỏ hơn là cho từng service sẽ là bài toán cần cân nhắc khi bắt tay vào xây dựng một ứng dụng.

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

# Relational Database and Non Relational Database

# Transactions

# Indexes

# Streams

# Storage Engine 

# Data Modesl

# Replication 

# Sharding

