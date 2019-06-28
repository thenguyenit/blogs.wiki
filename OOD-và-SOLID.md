OOP và những thuộc tính của nó đã quá quen thuộc trong những buổi phỏng vấn, nhưng việc thiết kế ứng dụng và tổ chức các class, function như thế nào cho hợp lý và dễ dàng maintenant là cả một câu chuyện dài. Object Oriented Design (OOD) nói chung và nguyên SOLID sẽ giúp chúng ta tổ chức Class một cách hợp lý hơn.

Một trong những mô hình cho việc thiết kế Class mà mình may mắn đọc được là [Clean Architecture](https://github.com/thenguyenit/blogs/wiki/Clean-Architecture) hay cụ thể hơn trong thiết kế từng Class là nguyên tắc SOLID sẽ giúp engineer tư duy tốt hơn trong việc tổ chức Class.

SOLID là từ viết tắt của:

* Single Responsibility
* Open Closed
* Liskov substitution
* Interface segregation 
* Dependency Inversion 

## Open Closed

> Software entities such as Classes, Modules, Functions, etc should be OPEN to extension, but CLOSED for modification.

## Liskov substitution 

> Functions that use pointer or references to base classes must be able to use object of derived classes without knowing it.


## Dependency Inversion

> High level modules should not depend upon low level modules. both should depend upon abstractions
> Abstraction should not depend upon details. Details should depend upon abstraction.

## Interface segregation

> Clients should not be forced to depend upon interfaces that they do not use

Nguyên lý này sẽ giúp thiết kế Interface sẽ được chia nhỏ ra tránh việc thiết kế một Interface với quá nhiều thứ, khi quá nhiều thứ sẽ dẫn đến những Class implements Interface này có những function không dùng đến

## Single Responsibility

> There should never be more than one reason for a class to change

Class nên thiết kế đơn giản và nó nên đảm nhiệm một nhiệm vụ duy nhất, không bao gồm nhiều thứ.