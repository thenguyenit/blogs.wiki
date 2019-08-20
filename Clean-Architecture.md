Cuộc sống luôn là một sự tình cờ!

Bài viết này mình viết lại cho sự tình cờ đó, mình may mắn đọc được một bài viết của bác Bob, Robert C. Martin, người viết ra cuốn sách rất nổi tiếng là Clean Code và tuyên ngôn Agile. [Link](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

![Clean Architecture](https://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg)

Lịch sử giống như một củ hành. Những điều bạn thấy ở hiện tại là bề mặt của củ hành, và sau khi bạn bóc tách lớp ngoài cùng thì lớp thứ hai sẽ giúp bạn hiểu cơ bản của những điều thường nhật, và lớp bên trong nữa sẽ giải thích cho những câu hỏi tại sao của những điều căn bản ở lớp thứ nhất...

Trong phần mềm cũng vậy, việc tách lớp sẽ giúp cho toàn bộ kiến trúc dễ quản lý và vận hành hơn.

Những yếu tố được xem là cốt lõi cho một kiến trúc hệ thống bao gồm:
1. Independent of Frameworks (Độc lập với framework): mỗi framework luôn có những điểm mạnh lẫn điểm yếu của nó, nên việc thiết kế hệ thống nên tránh việc phụ thuộc vào các thư viện của framework và nên việc xem framework như là một công cụ với mục địch tạo ra một ứng dụng nhanh hơn.
2. Testable: Việc thiết kế business rules có thể test được mà không cần đến UI, Database, Web-Server hoặc các yếu tố bên ngoài khác.
3. Independent of UI: Việc thay đổi giao diện sẽ xảy ra rất thường xuyên nhưng điều này không ảnh hưởng đến việc thay đổi business rules.
4. Independent of Database: cho dù ứng dụng của bạn có thể thay đổi từ MySql sang Mongo hay PostgreSQL thì business rules vẫn không bị ảnh hưởng
5. Independent of any external agency: cho dù thế giới bên ngoài có thay đổi như thế nào, đại loại như những libraries khác có thay đổi thì sẽ không ảnh hưởng đến business rules

## Dependency Rule

Những vòng tròn đồng tâm ở hình phía trên sẽ đại diện cho những vùng khác nhau của phần mềm. Những vòng tròn phía ngoài sẽ thể hiện cơ chế hoạt động, những vòng tròn bên trong sẽ thể hiện business rules.

Về cơ bản, quy tắc này nói rằng dù định dạng dữ liệu của vòng tròn ngoài cùng như thế nào thì sẽ không ảnh hưởng đến vòng tròn bên trong, hay việc thay đổi business rule ở vòng tròn bên trong cũng không ảnh hưởng đến việc hiển thị ở vòng tròn bên ngoài.

### Entity

Entity sẽ chứa những business rules. Một Entity có thể là một object với những methods căn bản hoặc là cấu trúc của object này **và miễn là nó có thể được sử dụng bởi nhiều ứng dụng khác nhau trong toàn bộ phần mềm.**

### Use Cases

Code trong layer này sẽ chứa những business rules cụ thể hơn Entity, nó chứa những Use Cases của ứng dụng và nó chịu trách nhiệm tương tác với Entity để tạo ra các Use Cases cụ thể

Việc thay đổi ở layer này sẽ không ảnh hưởng đến các Entity và layer này cũng sẽ không bị ảnh hưởng khi các layer bên ngoài như database, UI, Framework thay đổi.

### Interface Adapter

Adapter có nhiệm vụ chuyển (transfer) dữ liệu cho Use Cases và Entity một cách thuận tiện nhất cho cả chiều đến và đi. 

### Framework và Driver

Layer ngoài cùng là các thư viện của Framework và libraries. 

### Tóm lại 

Việc phân tách phần mềm ra thành các lớp với những dependency rules sẽ rất hữu ích khi bất kỳ bộ phận bên ngoài của hệ thống trở nên lỗi thời, chẳng hạn như cơ sở dữ liệu, hoặc web framework, bạn hoàn toàn có thể thay thế chúng với một effort tối thiểu.

Repo to practice: https://github.com/thenguyenit/go-clean-architecture