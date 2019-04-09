**gRPC** là một RPC platform được phát triển bởi Google nhằm tối ưu hoá và tăng tốc việc giao tiếp giữa các service với nhau trong kiến trúc microservice. 

**gRPC** dùng Protocal Buffer để tối ưu kích thước request và response data, RPC để đơn giản hoá trong việc tạo ra các giao tiếp giữa các service với nhau, HTTP/2 để tăng tốc truyền/nhận.

## Bóc tách từng thành phần trong gRPC ra để hiểu nó tối ưu được những gì?
* **RPC**: là từ viết tắc của Remote Procedure Call, nó được xây dựng với ý tưởng là đơn giản hoá việc giao tiếp giữa những service với nhau, thay vì những service giao tiếp theo kiểu RESTful API thì giờ chỉ đơn giản là gọi hàm như những object nói chuyện với nhau. Việc phân tán các service là chuyện của tương lai không dính liếu đến việc code.

* *Protocal Buffer*:

* *HTTP/2*:

* *simple example gRPC*