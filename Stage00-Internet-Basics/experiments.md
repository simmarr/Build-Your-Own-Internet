TASK 1
ipconfig

Windows IP Configuration


Wireless LAN adapter Local Area Connection* 9:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Wireless LAN adapter Local Area Connection* 10:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . :
   IPv4 Address. . . . . . . . . . . : 192.168.1.6
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.1.1

Ethernet adapter Bluetooth Network Connection:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

   1. my ipv4 address is 192.168.1.6
   2. my default gateay is 192.168.1.1

TASK2
ping google.com

Pinging google.com [142.250.122.100] with 32 bytes of data:
Reply from 142.250.122.100: bytes=32 time=16ms TTL=116
Reply from 142.250.122.100: bytes=32 time=15ms TTL=116
Reply from 142.250.122.100: bytes=32 time=15ms TTL=116
Reply from 142.250.122.100: bytes=32 time=15ms TTL=116

Ping statistics for 142.250.122.100:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 15ms, Maximum = 16ms, Average = 15ms
    
    1. IP address used is 142.250.122.100
    2. average latency is 15ms

TASK 3
nslookup google.com

Server:  gpon.net
Address:  192.168.1.1

Non-authoritative answer:
Name:    google.com
Addresses:  2404:6800:4013:813::8a
          2404:6800:4013:813::66
          2404:6800:4013:813::71
          2404:6800:4013:813::65
          142.250.118.102
          142.250.118.138
          142.250.118.100
          142.250.118.113
          142.250.118.101
          142.250.118.139

    1. IP addresses returned are     
          142.250.118.102
          142.250.118.138
          142.250.118.100
          142.250.118.113
          142.250.118.101
          142.250.118.139

    2.returning multiple addresses might be because google wants to be safe that it should keep many addresses that if one fails there is another.

 TASK 4
 tracert google.com

 Tracing route to google.com [192.178.177.100]
over a maximum of 30 hops:

  1     1 ms     1 ms     1 ms  gpon.net [192.168.1.1]
  2     4 ms     3 ms     3 ms  100.96.0.1
  3     4 ms     4 ms     3 ms  192.168.201.84 [192.168.201.84]
  4     3 ms     3 ms     3 ms  121.23.41.103.netplus.co.in [103.41.23.121]
  5     4 ms     3 ms     3 ms  aes-static-125.34.144.59.airtel.in [59.144.34.125]
  6     5 ms     5 ms     7 ms  aes-static-125.34.144.59.airtel.in [59.144.34.125]
  7    11 ms    10 ms    11 ms  116.119.121.45
  8    77 ms    77 ms    84 ms  142.250.161.56
  9     *       13 ms    13 ms  142.251.76.107
 10    14 ms    15 ms    13 ms  216.239.62.180
 11    14 ms    13 ms    13 ms  192.178.86.77
 12    16 ms    16 ms    15 ms  142.251.194.140
 13     *        *        *     Request timed out.
 14     *        *        *     Request timed out.
 15     *        *        *     Request timed out.
 16     *        *        *     Request timed out.
 17     *        *        *     Request timed out.
 18     *        *        *     Request timed out.
 19    16 ms    14 ms    15 ms  lcdelw-in-f100.1e100.net [192.178.177.100]

 1. it took 19 hops to reach ggole server
 2. because routers are respomsible for finding the path ,hence packt moves from a router to router

TASK 5
arp -a
Interface: 192.168.1.6 --- 0xb
  Internet Address      Physical Address      Type
  192.168.1.1           d4-b7-09-e0-0f-2a     dynamic
  192.168.1.255         ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static

  1. these addresses might be of the computers i am connected to 
  2.ip address and mac address are related that mac is physical address which is static while ip is dynamic

TASK 6
netstat -ano
