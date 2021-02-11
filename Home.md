# Welcome to some unofficial Starlink documentation!

This is a collection of information gathered while playing with and learning about our new best friend, Dishy! 

## FAQ

A great place to start is the [official FAQ](https://www.starlink.com/faq).

### What is Dishy?

Dishy is the starlink dish! Dishy has servos to automatically point themselves to the correct area of space. 

### What is the router?

Starlink includes Dishy, a wifi router and a PoE injector. In its out of the box configuration, all you need to do is plug in the PoE injector and Dishy will automatically orient itself and setup Wifi.  

## GPRC info

Dishy and the router expose GRPC interfaces, 192.168.100.1:9200 and 192.168.1.1:9000 respectively. They share the same GRPC client, but they they do not both implement all the functions. For example, the router implements GetPing(), but Dishy does not. 

## Related Projects

* https://github.com/sparky8512/starlink-grpc-tools - Great info on GRPC
* https://github.com/ChuckTSI/BetterThanNothingWebInterface - Example implementation

