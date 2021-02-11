# Welcome to some unofficial Starlink technical documentation!

This is a collection of information gathered while playing with and learning about our new best friend, Dishy! This is specifically focused on technical architecture. The plan is to break this page up into smaller pages as we flesh out the core of the content. 

## FAQ

A great place to start is the [official FAQ](https://www.starlink.com/faq) and [/r/Starlink FAQ](https://www.reddit.com/r/Starlink/wiki/faq). 

### What is Dishy?

Dishy is the starlink dish! Dishy has servos to automatically point themselves to the correct area of space. Dishy uses the 100ft long "black cable".

### What is the router?

Starlink includes Dishy, a wifi router and a PoE injector. In its out of the box configuration, all you need to do is plug in the PoE injector and Dishy will automatically orient itself and setup Wifi.  The router is connected to the PoE injector with the "white cable". 

## GPRC info

Dishy and the router expose GRPC interfaces, 192.168.100.1:9200 and 192.168.1.1:9000 respectively. They share the same GRPC client, but they they do not both implement all the functions. For example, the router implements GetPing(), but Dishy does not. 

## Networking info

You can use Dishy without the provided wifi router. For example, you could plug your "white cable" directly into your laptop's ethernet and get a public IP address using DHCP. Dishy still has its own IP, at 192.168.100.1. You can confirm this by temporarily setting your laptop's ethernet port to 192.168.100.2/24 and you'll be able to still reach the 192.168.100.1 status page. 

### Using your own router

If you want to use your own router, simply plug the white cable into the WAN port of your router. 

If you would still like to still be able to access the Starlink status page on 192.168.100.1, you will be need to do a little additional configuration and it will likely require a slightly more advanced router than the normal home wifi setup. 

#### pfSense

There is a [reddit thread](https://www.reddit.com/r/Starlink/comments/jvgbt3/starlink_with_pfsense/) on how to use pfSense to do this. 

#### OPNSense

User [/u/rmuck](https://www.reddit.com/r/Starlink/comments/jvgbt3/starlink_with_pfsense/gcqpxve?utm_source=share&utm_medium=web2x&context=3) outlines the following steps for OPNSense:

OPNSense (version 20.7.4) Router Settings to use StarLink app without StarLink Router.

* Create Virtual IP
  * Interfaces\Virtual IPs\Settings -> Add
    * Type: IP Alias
    * Virtual IP Address: 192.168.100.2/24
    * Interface: Your “WAN” interface
* Create Outbound NAT (Might have to change Mode to “Manual” or Hybrid outbound NAT rule generation)
  * Firewall\NAT\Outbound -> Add
    * Interface: Your “WAN” interface
    * Source address: Internal Network NET
    * Destination address: “Single Host or Network” 192.168.100.1/32
    * Translation/Target: “192.168.100.2()”
* Reboot OPNSense

#### EdgeOS / Ubiquity

These are example entries in `/config/config.boot` that make the following assumptions:

* WAN port is eth4
* You local network is 192.168.1.1/24

```
interfaces {
...
    pseudo-ethernet peth4 {
        address 192.168.100.2/24
        description "access to dishy"
        link eth4
    }
}
service {
...
    nat {
    ...
        rule 5009 {
            description dishy
            destination {
                address 192.168.100.0/24
                group {
                }
            }
            log disable
            outbound-interface peth4
            outside-address {
            }
            protocol all
            source {
                address 192.168.1.0/24
                group {
                }
            }
            type masquerade
        }
    }
}

```
  

## Related Projects

* https://github.com/sparky8512/starlink-grpc-tools - Great info on GRPC
* https://github.com/ChuckTSI/BetterThanNothingWebInterface - Example implementation

