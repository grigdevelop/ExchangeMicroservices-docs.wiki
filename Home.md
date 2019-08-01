Welcome to the ExchangeMicroservices-docs wiki!

### Setup Connection 
```
var connection = new signalR.HubConnectionBuilder().withUrl("/[exchangeName]").build();
```

### Handle messages
#### Notifications from server
```
connection.on("notify", function (notification) {
});
```
data format
```
{
	"message": "some message",
	"type": "[Trace/Debug/Informatioin/Warning/Error/Critical/None]"
}
```
