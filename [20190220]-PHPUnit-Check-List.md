### Installation

Installing PHPUnit via composer in your project
```bash
composer require --dev phpunit/phpunit ^6.2
```

or update `composer.json` file
```json
{
    "require-dev": {
        "phpunit/phpunit": "^6.2"
    },
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    },
    "autoload-dev": {
        "psr-4": {
            "Tests\\": "tests/"
        }
    }
}
```

### Configuration 

PHPUnit will get the configuration on the `phpunit.xml` file, and this is a very simple example structure
```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit colors="true">
    <testsuites>
        <testsuite name="Application Test Suite">
            <directory>./tests/</directory>
        </testsuite>
    </testsuites>
</phpunit>
```
`<directory>./tests/</directory>` give PHPUnit to know the places we store test files

### Stupid example

```php
<?php
use PHPUnit\Framework\TestCase;

class StupidTest extends TestCase
{
    protected $stupidClass;

    public function setUp()
    {
        //To create the stack fixture
        $this->stupidClass = new StupidClass();
    }

    public function testStupidFunction()
    {
        $this->assertTrue(true, $this->stupidClass->isStupid());
    }

    public function tearDown()
    {
        //To remove the stack fixture
    }

```
The `setUp()` and `tearDown()` methods are run once for each test method of the test case class.


### Anotation

#### @dataProvider

A test method can accept arbitrary arguments. The arguments are provided by `additionDataProvider` method and If you wanna to call `additionDataProvider` for your test, you can use anotation `@dataProvider` *method name*.
```php
<?php
use PHPUnit\Framework\TestCase;

class StupidTest extends TestCase
{
    /**
     * @dataProvider additionDataProvider
     */
    public function testAdd($a, $b, $expected)
    {
        $this->assertEquals($expected, $a + $b);
    }

    public function additionDataProvider()
    {
        return [
            [0, 0, 0],
            [0, 1, 1],
            [1, 0, 1],
            [1, 1, 3]
        ];
    }
}
?>
```

#### @depends

Depends anotation will help you reduce the duplicate code inside the test methods. The return value of a method will be parametters of the method that use `@depends` anotation.

Example:
```php
<?php
use PHPUnit\Framework\TestCase;

class StupidTest extends TestCase
{
    public function testEmpty()
    {
        $stack = [];
        $this->assertEmpty($stack);

        return $stack;
    }

    /**
     * @depends testEmpty
     */
    public function testPush(array $stack)
    {
        array_push($stack, 'foo');
        $this->assertEquals('foo', $stack[count($stack)-1]);
        $this->assertNotEmpty($stack);

        return $stack;
    }

    /**
     * @depends testPush
     */
    public function testPop(array $stack)
    {
        $this->assertEquals('foo', array_pop($stack));
        $this->assertEmpty($stack);
    }
}
```

The return value of a first method *testEmpty* `$stack` will be a input/parametter of method *testPush* and a return value of method *testPush* `$stack` will be a input/parametter of method *testPop*

### Dependency Injection and Mock Object

Instead of you *new* a object inside a __construct or any function, you will pass a dependency object to the arguments of the methods. It's a basically to understand Dependency Injection.

**First way for a stupid example:**
```php
<?php

class A {
    public $googleAPI;
    public function __construct()
    {
        $this->googleAPI = new GoogleAPI();
    }

    public function exec($data)
    {
        $response = $this->googleAPI->send($data);
        
        if ($response['status'] == TIME_OUT) {
            //
        }
    }
}
``` 

**Second way for a stupid example:**
```php
<?php

class A {
    public $googleAPI;
    public function __construct(GoogleAPI $ggAPI)
    {
        $this->googleAPI = $ggAPI;
    }

    public function exec($data)
    {
        $response = $this->googleAPI->send($data);
        
        if ($response['status'] == TIME_OUT) {
            //
        }
    }
}
``` 

With a first way, you cannot think a way to test a case TIME OUT of Google API. But in a seconde way, you can Mock a Google API object and Stub function _send_ to return TIME_OUT status.

Test example:
```php
<?php
use PHPUnit\Framework\TestCase;

class StubTest extends TestCase
{
    public function testStub()
    {
        // Create a stub for the GoogleAPI class.
        $stub = $this->getMockBuilder('GoogleAPI')
                     ->disableOriginalConstructor()
                     ->getMock();

        // Configure the stub.
        $stub->method('send')
             ->willReturn(['status' => TIME_OUT]);

        // Calling $stub->send() will now return
        // ['status' => TIME_OUT].
        $this->assertEquals(['status' => TIME_OUT], $stub->send());
    }
}
?>
```

PHPUnit give we a lot of way to create a Mock object, there are some interesting and useful with me:

#### Stubbing a method call to return one of the arguments

```php
<?php
class StubTest extends TestCase
{
    public function testReturnArgumentStub()
    {
        // Create a stub for the SomeClass class.
        $stub = $this->createMock(SomeClass::class);

        // Configure the stub.
        $stub->method('doSomething')
             ->will($this->returnArgument(0));
```

#### Stubbing a method call to return a referenece to the sub object
```php
<?php
class StubTest extends TestCase
{
    public function testReturnSelf()
    {
        // Create a stub for the SomeClass class.
        $stub = $this->createMock(SomeClass::class);

        // Configure the stub.
        $stub->method('doSomething')
             ->will($this->returnSelf());
```

#### Stubbing a method call to return the value from a map
```php
<?php
use PHPUnit\Framework\TestCase;

class StubTest extends TestCase
{
    public function testReturnValueMapStub()
    {
        // Create a stub for the SomeClass class.
        $stub = $this->createMock(SomeClass::class);

        // Create a map of arguments to return values.
        $map = [
            ['a', 'b', 'c', 'd'],
            ['e', 'f', 'g', 'h']
        ];

        // Configure the stub.
        $stub->method('doSomething')
             ->will($this->returnValueMap($map));

        // $stub->doSomething() returns different values depending on
        // the provided arguments.
        $this->assertEquals('d', $stub->doSomething('a', 'b', 'c'));
        $this->assertEquals('h', $stub->doSomething('e', 'f', 'g'));
```

#### Stubbing a method call to return a value from a callback
```php
<?php
use PHPUnit\Framework\TestCase;

class StubTest extends TestCase
{
    public function testReturnCallbackStub()
    {
        // Create a stub for the SomeClass class.
        $stub = $this->createMock(SomeClass::class);

        // Configure the stub.
        $stub->method('doSomething')
             ->will($this->returnCallback('str_rot13'));

        // $stub->doSomething($argument) returns str_rot13($argument)
        $this->assertEquals('fbzrguvat', $stub->doSomething('something'));
```


### Code Coverage Report

My opinion, unit testing coverage should coverage 100% since the purpose of this gold to reduce a change risk about input/output of the method.

Add a filter tag into phpunit.xml
```xml
<filter>
        <whitelist addUncoveredFilesFromWhiteList="true">
            <directory suffix=".php">../../../app/code/*</directory>
            <exclude>
                <directory>../../../app/code/*/*/Test</directory>
            </exclude>
        </whitelist>
    </filter>
```

```
phpunit --coverage-html [coverage-output-path]
```

### Change Risk Analysis and Predictions (CRAP)

PHPUnit will evaluate the complexity and understanding of a function, If the code of the function has many `if/else` `switch/case` condition or `for/foreach` statement is CRAP value will high, else the code is simple to understand, the CRAP value will lower.
