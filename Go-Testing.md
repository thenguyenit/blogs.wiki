### What are test in unit test?

Message borned from:
1. Incoming: the message is received from the other object
2. Outgoing: the message is sent to the other object
3. Send to Sefl: the message is used to sent self

Message type:
1. Query: this function returns value but this not side-affected to another object.
2. Command: this function not return value but side-affected to another object such as DB or another object or self.
3. Query and Command 

### Rule to write unit test

Message		        |	Type: Query		        |	Type: Command
			|					|
Incoming		|	Assert: Result	                |	Assert: public side affect
			|					|
Sent to Self	        |					|
			|					|
Outgoing		|					|	Expect: to send


Test Incoming Query Messages by making assertions about what they send back
Test Incoming Command Messages by making assertions about direct public side-affect
Do not test private methods. Do not make assertions about their result. Do not expect to send them
Do not test outgoing query message. Do not make assertions about their result. Do not expect to send them
Expect to send outgoing command messages

Go Test:

```bash
go test ./..

go test ./... -cover -coverprofille=c.out

#Open cover tool
go tool cover -html=c.out  
```

Mockery:
```
mockery -I
```

CURL Cheat sheet

```bash
# -u user:pass # --user: Authentication
# -d data to POST
# -X Request
# -A <str>         # --user-agent
# -b name=val      # --cookie
# -b FILE          # --cookie
# -H "X-Foo: y"    # --header

curl -u foo:bar -d '{"value":"NTN"}' -H "Content-Type:application/json" -X POST http://localhost:8080/admin

# multipart file upload
curl -v -include --form key1=value1 --form upload=@localfilename URL

curl -X POST http://localhost:8080/upload \
  -F "file=@/Users/appleboy/test.zip" \
  -H "Content-Type: multipart/form-data"
```