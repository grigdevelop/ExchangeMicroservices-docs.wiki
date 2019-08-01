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
_data format_
```
{
	"message": "some message",
	"type": "[Trace/Debug/Informatioin/Warning/Error/Critical/None]"
}
```

#### Order book snapshot on subscribing
```
 connection.on("orderBookSnapshot", function (snapshot) {
                
 });
```

#### Order book updates
```
connection.on("orderBookUpdate", function (updates) {
                        
});
```

### How to subscribe 
```
connection.invoke("SubscribeForUpdates", ['USDT/ETH']).catch(function (err) {
                    
});
```

## Start/Stop a Connection

```
 connection.start().then(function () {
       console.log("socket connected");              
 })
```

```
connection.stop();
```