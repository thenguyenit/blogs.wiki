Bài này với mục đích ôn lại cơ bản về MySQL và một vài chú ý để tránh những trường hợp đáng tiếc và tận dụng sức mạnh vốn có khi dùng MySQL.

Note: bài này sẽ tìm kiếm trên MySQL phiên bản mới nhất khi viết blog: 8.0

> MySQL là một trong 4 DBMS phổ biến nhất hiện nay bao gồm Oracle, MySQL và PostgreSQL ([link](https://db-engines.com/en/ranking/relational+dbms))

## Trái tim của Database, Database Engine
Trong MySQL có nhiều loại Engine, nơi quy định cấu trúc, thuật toán lưu trữ dữ liệu, tìm kiếm, indexing, relationship...và các loại phổ biến như InnoDB, MyISAM, MEMORY, CSV, ARCHIVE, 

#### InnoDB
Với nhiều sự cái tiến lẫn nhiều ưu điểm của InnoDB, storage engine này đã được setup là default storage engine của MySQL và trong tương lai có thể thay thế hẳn luôn MyISAM.

**Ưu điểm nổi bật:**
* Hỗ trợ transactions (commit, rollback, crash-recovery)
* Row level locking thây vì Table locking như MyISAM
* Hỗ trợ tính toàn vẹn dữ liệu với Foreign key
* InnoDB sẽ sắp xếp lại dữ liệu để tối ưu việc queries dựa trên primary keys.
* Kể từ version 5.6, InnoDB cũng đã hỗ trợ fulltext indexes.

#### MyISAM
MyISAM là một storage engine cũ với cấu trúc đơn giản và được đánh giá là nhanh trong trường hợp **đọc** nhưng lại có nhược điểm là **Table Locking** nên việc INSERT, UPDATE, DELETE sẽ chậm hay không hỗ trợ **Foreign key, transactions**

#### MEMORY Storage Engine
MEMORY Storage Engine hay trước đây gọi là HEAP, loại engine này tạo ra với mục đích là chuyển nội dung của table này lên memory để tận dụng tốc độ.

#### Bởi nhiều ưu điểm của InnoDB, mình sẽ tìm hiểu thêm best practices khi dùng InnoDB
* Việc xác định primary key cho mỗi table nên dựa trên những cột nào thường xuyên queries nhất, bởi InnoDB nó sẽ index primary key.
* Để tối ưu khi sử dụng JOIN, nên define foreign keys cho những JOIN columns.
* Để tối ưu tốc độ ghi, chúng ta có thể turn off autocommit. Bởi mặc định sau mỗi câu query lệnh commit sẽ được thực hiện.

#### B-tree indexes và T-tree indexes 

#### Replication
 
