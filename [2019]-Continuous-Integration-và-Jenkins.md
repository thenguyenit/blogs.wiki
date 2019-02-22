# Continuous Integration là gì?

Continuous Integration hay còn gọi là CI nghĩa là việc tích hợp liên tục, cụ thể hơn là sau khi developer commit code, CI server sẽ được trigger và pull code changes về sau đó thực hiện chạy Unit Test, Integration Test... Nếu mọi thứ tuyệt vời thì code sẽ được build và deploy lên Integration Env  phục vụ cho việc Testing.

Nói một xíu về Continuous Delivery hay còn gọi là CD, nó có nghĩa xa hơn một xíu so với CI, sau khi deploy lên Integration Env . Tuỳ vào mô hình phát triển phần mềm của từng tổ chức, nhưng cơ bản thì QA team sẽ manual/automation testing trên Integration Env. Nếu mọi thứ tuyệt vời thì code sẽ tiếp tục được build và deploy lên Staging Env phục vụ cho User Acceptance Test. Nếu mọi thứ tiếp tục tuyệt vời thì code sẽ tiếp tục được build và deploy lên Production Env.

![](https://docs.gitlab.com/ee/ci/img/cicd_pipeline_infograph.png)
# Lợi ích của Continuous Integration

**1. Tốc độ:** Việc bạn đưa sản phẩm đến tay người dùng một cách nhanh nhất sẽ làm tăng sự cạnh tranh của bạn đối với các đối thủ trên thị trường hay một cách nghĩ khác việc đưa sản phẩm nhanh đến tay khách hàng là nhanh chóng nhận được sự phản hồi từ khách hàng và từ đó chúng ta tiếp tục cải tiến sản phẩm.

**2. Giảm thời gian ở bước review code:** Nếu bạn đã trải qua thời review code giữa mọi người trong team và bạn nhận ra rằng phần lớn giá trị mang lại không như kì vọng, các thành viên có chút mâu thuẫn lẫn nhau. Tại sao chúng ta không để người review code đó được chạy tự động và gửi kết quả lại cho "bug maker"?

**3. Giảm thời gian deploy:** Nếu bạn là Developer hay QA, thì bạn cũng biết chúng ta đã phải tốn một khoảng lớn thời gian để build/deploy những release/fix bug phục vụ cho việc Testing. Tại sao chúng ta không thiết lập việc này sẽ chạy một cách tự động luôn?

# Những nhân tố cần có để dựng CI
* Source code version control (GIT)
* Jenkins 
* Testing server
* Integration testing env
![](https://raw.githubusercontent.com/thenguyenit/blogs/master/CI.png)
