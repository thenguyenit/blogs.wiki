## Creation
* Factory
* Singleton
* Pool

### Factory

**Mục đích** : Factory Pattern sẽ giúp thiết kế một Class với mục đích đơn giản hoá việc khởi tạo một Object (nếu việc khởi tạo một Object phức tạp) hoặc có thể cấu hình được Object cần khởi tạo là gì.

Hay một lợi ích khác trong ví dụ trong ứng dụng của bạn có thiết kế 2 loại Logger đó là FileLogger và DatabaseLogger, và 2 loại Logger này sẽ cùng chung 1 interface là Logger. Với tuỳ vào từng nhu cầu cụ thể thì sẽ sử dụng những loại Logger tương ứng.

Và Factory Pattern sẽ giúp bạn tổ chức nó tốt hơn

#### Abstract Factory

```php
class LoggerFactory {

    public static function createLogger($logger_type)
    {
        //If $logger_type == file => Create a new instance type of FileLogger
        //If $logger_type == database => Create a new instance type of DatabaseLogger
    }
}
```

#### Factory Method Pattern

Factory Method Pattern sẽ áp dụng chữ D trong SOLID principle (Dependency Inversion), có nghĩa là LoggerFactory một High Level Object thì không nên phụ thuộc vào Low Level Object là FileLogger, DatabaseLogger

Giải pháp ở đây là nên tạo thêm một Interface LoggerFactoryInterface, còn việc khởi tạo sẽ được thể hiện ở từng 

```php
interface LoggerFactory {
    public static function createLogger()
}

class FileLoggerFactory implements LoggerFactory {
    public static function createLogger() 
    {
        return new FileLogger($this->path);
    }
}

class DatabaseLoggerFactory implements LoggerFactory {
    public static function createLogger() 
    {
        return new DatabaseLogger($this->dbConnection);
    }
}
```

### Singleton 

**Mục đích**: của Singleton là giúp bạn thiết kế một Class mà nó đảm bảo Class đó chỉ được khởi tạo một lần duy nhất trong toàn bộ request life cycle của web application.

Nó thường được sử dụng để thiết kế cho việc lưu trữ Global configuration, Database connection, Cache connection,...


### Pool

**Mục đích**: Object Pool Pattern sẽ giúp thiết kế một object mới mục đích tạo ra một Pool để giới hạn lại việc tạo hay cấp phát mới Object thay vì thực hiện việc tạo mới và Destroy Object theo nhu cầu. Sau khi Object được khởi tạo thực thi xong nhiệm vụ của mình sẽ được Destroy thì hệ thống mới tạo thêm một Object mới.

Nó thật sự hữu ích trong việc khởi tạo những Object trên những Server có một giới hạn về resource như CPU, RAM, hay những Object mà cần rất nhiều RAM và CPU để xử lý. Nên chúng ta không thể cấp phát vô chừng mực theo nhu cầu được mà chỉ có một giới hạn nhất định tại một thời điểm.

Ví dụ một bài toán về Database connection: vì bạn có một Database server và nó chỉ có thể phục vụ tốt cho khoảng 100 connections cùng lúc thôi, vậy làm sao để giới hạn việc tạo mới DB connection khi thỉnh thoảng số lượng request cao hơn 100.

```php
class WorkerPool {
    private occupiedWorkers;
    private freeWorkes;

    public function get()
    public function dispose($worker)
}
```

## Front Controller 

## Observer

## MVC, HMVC 