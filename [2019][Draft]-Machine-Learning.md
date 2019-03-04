# Machine Learning là gì?
Để hiểu theo cách cơ bản nhất, Machine Learning là cách chúng ta mô hình hoá những dữ liệu bằng máy tính.

Machine learning có 2 bước chính:
* Xây dựng mối tương quan giữa các biến số bằng mô hình thống kê
* Từ đó dùng mô hình thống kê để tiên đoán cho các quần thể khác

Còn trong văn hoá của việc phân tích dữ liệu cũng vậy: người ta dùng mô hình thống kê để mô tả mối tương quan của dữ liệu hay dùng mô hình để tiên lượng và phân loại dữ liệu.

Dữ liệu là thứ chúng ta có được khi chúng ta thực hiện việc đo đạc từ thực tế hay từ thí nghiệm, nghiên cứu. Dữ liệu về cơ bản dưới góc nhìn của toán học được mô tả thành 2 biết X, Y. Trong đó X là những giá trị phụ thuộc, Y là những giá trị kết quả.

Từ X và Y chúng ta sẽ mô hình hoá mối liên quan giữa X và Y hay tìm ra một phương trình để thể hiện môi tương quan này. 

Dựa vào phân loại của X và Y, người ta nhóm cách loại mô hình của Machine Learning thành:

* Nếu dữ liệu có Y và Y là biến liên tục thì nó thuộc nhóm Supervised Learning Regression
* Nếu dữ liệu có Y và Y là biến phân nhóm thì nó thuộc nhóm Supervised Learning Classification
* Nếu dữ liệu không có Y nhưng tiên đoán Y là biến liên tục thì nó thuộc nhóm Unsupervised Learning Dimensionality Reduction
* Nếu dữ liệu không có Y nhưng tiên đoán Y là biến phân nhóm thì nó thuộc nhóm Unsupervised Learning Clustering

## Supervised Learning (học có giám sát)

Hiểu theo một cách khác, nếu chúng ta có một tập dữ liệu trong đó đã có Data(X) và Label(Y), từ cặp dữ liệu bao gồm Data, Label này ta sẽ cho máy tính học, và sau khi học xong, chúng ta đưa một Data mới cho máy tính và máy tính sẽ tiên đoán Label cho Data này.
Thuật toán của Supervised Learning thường được chia làm 2 loại:
1. Classification
Nghĩa là các Label được chia ra thành một số hữu hạn nhóm

2. Regression
Nếu label không được chia thành các nhóm mà là một giá trị cụ thể.
Ví dụ: một căn nhà rộng xm2 , có y phòng ngủ và cách trung tâm thành phố z km sẽ có giá là bao nhiêu?

Dưới gốc nhìn của toán học, từ bộ Data, Label có sẵn và dựa vào toán học ta tìm được một phương trình để mô tả bộ Data, Label này, từ đó ta dựa vào phương trình này để tìm ra Label cho những Data mới.

Ví dụ ta có bộ Data (chiều cao) và Label (cân nặng) của một người được thể hiện dưới dạng không gian 2 chiều:
![](https://github.com/thenguyenit/blogs/blob/master/images/Figure_1.png?raw=true)

Và điều ta cần là tìm ra model hay phương trình để mô tả bộ Data, Label này, đó là đường kẻ màu đỏ phía dưới:
![](https://github.com/thenguyenit/blogs/blob/master/images/Figure_2.png?raw=true)

Ta cùng xem qua thuật toán Hồi Quy Tuyến Tính xem có thể áp dụng cho trường hợp này không?

## Thuật toán đơn giản nhất Linear Regression(Hồi Quy Tuyến Tính) cho Supervise Learning.

**Mục tiêu của mô hình Hồi Quy Tuyến Tính:**
* Tìm ra một phương trình để mô tả mối liên quan giữa những biến tiên lượng và kết quả (outcome variable)
* Điều chỉnh các yếu tố nhiễu 
* Tiên lượng 

**Ý tưởng:**
Y - biến phụ thuộc (response variable, dependent variable...). Y là biến liên tục 
X - biến độc lập (predictor variable, independent variable...) X có thể là biến liên tục hoặc biến phân nhóm 

Y = α + βX

Trong đó:

α là giá trị ban đầu

β là slope / gradient, là độ dốc của một đường thẳng, 

và có công thức: gradient = (y2 - y1) / (x2 - x1)

![](https://github.com/thenguyenit/blogs/blob/master/images/slope.png?raw=true)

## Thuật toán đơn giản thứ nhì K-Means Clustering cho UnSupervised Learning.
Trong UnSupervised Learning, chúng ta sẽ không biết giá trị Y và mục đích của K-Means Clustering là phân dữ liệu thành các cụm sao cho mỗi cụm có một tính chất giống nhau. Chúng ta cần xác định số lượng cụm cần phân chia.

![](https://github.com/thenguyenit/blogs/blob/master/images/k-means-clustering.png?raw=true)

Dưới góc nhìn của toán học K-Means Clustering dùng để tìm ra những điểm màu vàng sao cho khoảng cách giữa các điểm màu xanh lá cây đến hình điểm màu vàng hình tròn, các điểm màu xanh dương đến điểm màu vàng hình tam giác và các điểm màu đỏ đến điểm màu vàng hình vuông là nhỏ nhất.

Ví dụ thực tế: Ta có một bộ dữ liệu hình ảnh về chữ số viết tay, và bài toán của chúng ta là phân biệt các chữ số viết tay ấy.
Bài toán thoả điều kiện của K-Means Clustering là có X mà chưa có Y và Y sẽ được phân ra làm các cụm.

Và K-Means Clustering sẽ chạy các bước như sau: 
Đề bài: Ta có dữ liệu đầu vào X, và chúng ta muôn phân ra số lượng cluster là K.
Phép toán:
1. Chọn K điểm bất kỳ làm các điểm Center màu vàng.
2. Đo khoảng cách của tất cả các điểm đến tất cả các điểm Center từ đó phân các điểm ra từng cluster sao cho khoảng cách đến các điểm center point là gần nhất.
3. Cập nhật các điểm Center cho từng Cluster bằng cách tính trung bình cộng khoản cách của tất cả các điểm thuộc vào từng Cluster
4. Quay lại bước 2. Nếu bước 2 không có thay đổi thì dừng thuật toán
