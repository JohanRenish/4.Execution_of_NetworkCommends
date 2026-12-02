# 4.Execution_of_NetworkCommands
## AIM :Use of Network commands in Real Time environment
## Software : Command Prompt And Network Protocol Analyzer
## Procedure: To do this EXPERIMENT- follows these steps:
<BR>
In this EXPERIMENT- students have to understand basic networking commands e.g cpdump, netstat, ifconfig, nslookup ,traceroute and also Capture ping and traceroute PDUs using a network protocol analyzer 
<BR>
All commands related to Network configuration which includes how to switch to privilege mode
<BR>
and normal mode and how to configure router interface and how to save this configuration to
<BR>
flash memory or permanent memory.
<BR>
This commands includes
<BR>
• Configuring the Router commands
<BR>
• General Commands to configure network
<BR>
• Privileged Mode commands of a router 
<BR>
• Router Processes & Statistics
<BR>
• IP Commands
<BR>
• Other IP Commands e.g. show ip route etc.
<BR>

## Developed by
### Name :Johan Renish A
### Reg no :212225040159

## Output
```bash
Windows PowerShell 5.1
Copyright (C) Microsoft Corporation. All rights reserved.

1.PS C:\Users\acer> ipconfig

Windows IP Configuration


Ethernet adapter Ethernet 2:

   Connection-specific DNS Suffix  . :
   Link-local IPv6 Address . . . . . : fe80::f404:92ba:fbf6:2370%5
   IPv4 Address. . . . . . . . . . . : 192.168.56.1
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . :

Unknown adapter Local Area Connection:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Wireless LAN adapter Local Area Connection* 1:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Wireless LAN adapter Local Area Connection* 2:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . : saveetha.in
   IPv6 Address. . . . . . . . . . . : 2403:8600:c090:42:0:400:1c6:f0ba
   Link-local IPv6 Address . . . . . : fe80::b536:ed4a:3574:1556%3
   Autoconfiguration IPv4 Address. . : 169.254.103.87
   Subnet Mask . . . . . . . . . . . : 255.255.0.0
   Default Gateway . . . . . . . . . : fe80::eedd:24ff:fe3d:ced5%3

Ethernet adapter Ethernet:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :
2.PS C:\Users\acer> ping google.com

Pinging google.com [2404:6800:4007:815::200e] with 32 bytes of data:
Reply from 2404:6800:4007:815::200e: time=8ms
Reply from 2404:6800:4007:815::200e: time=17ms
Reply from 2404:6800:4007:815::200e: time=15ms
Reply from 2404:6800:4007:815::200e: time=14ms

Ping statistics for 2404:6800:4007:815::200e:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 8ms, Maximum = 17ms, Average = 13ms
3.PS C:\Users\acer> tracert google.com

Tracing route to google.com [2404:6800:4007:815::200e]
over a maximum of 30 hops:

  1    37 ms     2 ms     3 ms  2403:8600:c090:42::1
  2     *        *        *     Request timed out.
  3     *        *        *     Request timed out.
  4     *        *        *     Request timed out.
  5     *        *        *     Request timed out.
  6    30 ms    20 ms    12 ms  maa05s14-in-x0e.1e100.net [2404:6800:4007:815::200e]

Trace complete.
4.PS C:\Users\acer> nslookup wikipedia.org
Server:  UnKnown
Address:  2403:8600:c090:42:a000::200

Non-authoritative answer:
Name:    wikipedia.org
Addresses:  2001:df2:e500:ed1a::1
          103.102.166.224

5.PS C:\Users\acer> netstat -ano

Active Connections

  Proto  Local Address          Foreign Address        State           PID
  TCP    0.0.0.0:80             0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:135            0.0.0.0:0              LISTENING       2036
  TCP    0.0.0.0:445            0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:5040           0.0.0.0:0              LISTENING       8604
  TCP    0.0.0.0:49664          0.0.0.0:0              LISTENING       1736
  TCP    0.0.0.0:49665          0.0.0.0:0              LISTENING       1560
  TCP    0.0.0.0:49666          0.0.0.0:0              LISTENING       2664
  TCP    0.0.0.0:49667          0.0.0.0:0              LISTENING       3712
  TCP    0.0.0.0:49668          0.0.0.0:0              LISTENING       4480
  TCP    0.0.0.0:49672          0.0.0.0:0              LISTENING       1680
  TCP    0.0.0.0:58995          0.0.0.0:0              LISTENING       5068
  TCP    0.0.0.0:59634          0.0.0.0:0              LISTENING       14804
  TCP    0.0.0.0:60000          0.0.0.0:0              LISTENING       1708
  TCP    127.0.0.1:4343         0.0.0.0:0              LISTENING       4984
  TCP    127.0.0.1:4449         0.0.0.0:0              LISTENING       4992
  TCP    127.0.0.1:5141         0.0.0.0:0              LISTENING       5212
  TCP    127.0.0.1:5141         127.0.0.1:64710        ESTABLISHED     5212
  TCP    127.0.0.1:15152        0.0.0.0:0              LISTENING       8240
  TCP    127.0.0.1:19443        0.0.0.0:0              LISTENING       4708
  TCP    127.0.0.1:35783        0.0.0.0:0              LISTENING       17460
  TCP    127.0.0.1:46753        0.0.0.0:0              LISTENING       4892
  TCP    127.0.0.1:46760        0.0.0.0:0              LISTENING       4892
  TCP    127.0.0.1:46934        0.0.0.0:0              LISTENING       20852
  TCP    127.0.0.1:46935        0.0.0.0:0              LISTENING       20852
  TCP    127.0.0.1:46935        127.0.0.1:60297        ESTABLISHED     20852
  TCP    127.0.0.1:46936        0.0.0.0:0              LISTENING       10396
  TCP    127.0.0.1:46936        127.0.0.1:49682        ESTABLISHED     10396
  TCP    127.0.0.1:46937        0.0.0.0:0              LISTENING       10396
  TCP    127.0.0.1:46937        127.0.0.1:49685        ESTABLISHED     10396
  TCP    127.0.0.1:49669        127.0.0.1:49670        ESTABLISHED     4976
  TCP    127.0.0.1:49670        127.0.0.1:49669        ESTABLISHED     4976
  TCP    127.0.0.1:49674        127.0.0.1:49675        ESTABLISHED     4892
  TCP    127.0.0.1:49675        127.0.0.1:49674        ESTABLISHED     4892
  TCP    127.0.0.1:49676        127.0.0.1:49677        ESTABLISHED     10396
  TCP    127.0.0.1:49677        127.0.0.1:49676        ESTABLISHED     10396
  TCP    127.0.0.1:49678        127.0.0.1:49679        ESTABLISHED     10396
  TCP    127.0.0.1:49679        127.0.0.1:49678        ESTABLISHED     10396
  TCP    127.0.0.1:49680        127.0.0.1:49681        ESTABLISHED     11684
  TCP    127.0.0.1:49681        127.0.0.1:49680        ESTABLISHED     11684
  TCP    127.0.0.1:49682        127.0.0.1:46936        ESTABLISHED     11684
  TCP    127.0.0.1:49683        127.0.0.1:49684        ESTABLISHED     11684
  TCP    127.0.0.1:49684        127.0.0.1:49683        ESTABLISHED     11684
  TCP    127.0.0.1:49685        127.0.0.1:46937        ESTABLISHED     11684
  TCP    127.0.0.1:51779        0.0.0.0:0              LISTENING       4976
  TCP    127.0.0.1:51780        0.0.0.0:0              LISTENING       4976
  TCP    127.0.0.1:51781        0.0.0.0:0              LISTENING       4976
  TCP    127.0.0.1:51782        0.0.0.0:0              LISTENING       4976
  TCP    127.0.0.1:52951        0.0.0.0:0              LISTENING       12424
  TCP    127.0.0.1:52951        127.0.0.1:52952        ESTABLISHED     12424
  TCP    127.0.0.1:52952        127.0.0.1:52951        ESTABLISHED     14916
  TCP    127.0.0.1:52953        0.0.0.0:0              LISTENING       12424
  TCP    127.0.0.1:53812        127.0.0.1:58995        ESTABLISHED     5416
  TCP    127.0.0.1:57404        0.0.0.0:0              LISTENING       5456
  TCP    127.0.0.1:58949        0.0.0.0:0              LISTENING       14916
  TCP    127.0.0.1:58995        127.0.0.1:53812        ESTABLISHED     5068
  TCP    127.0.0.1:58995        127.0.0.1:61499        ESTABLISHED     5068
  TCP    127.0.0.1:60144        0.0.0.0:0              LISTENING       11404
  TCP    127.0.0.1:60291        127.0.0.1:60292        ESTABLISHED     20852
  TCP    127.0.0.1:60292        127.0.0.1:60291        ESTABLISHED     20852
  TCP    127.0.0.1:60293        127.0.0.1:60294        ESTABLISHED     20852
  TCP    127.0.0.1:60294        127.0.0.1:60293        ESTABLISHED     20852
  TCP    127.0.0.1:60295        127.0.0.1:60296        ESTABLISHED     23120
  TCP    127.0.0.1:60296        127.0.0.1:60295        ESTABLISHED     23120
  TCP    127.0.0.1:60297        127.0.0.1:46935        ESTABLISHED     23120
  TCP    127.0.0.1:61499        127.0.0.1:58995        ESTABLISHED     16968
  TCP    127.0.0.1:64710        127.0.0.1:5141         ESTABLISHED     18016
  TCP    169.254.103.87:139     0.0.0.0:0              LISTENING       4
  TCP    192.168.56.1:139       0.0.0.0:0              LISTENING       4
  TCP    [::]:80                [::]:0                 LISTENING       4
  TCP    [::]:135               [::]:0                 LISTENING       2036
  TCP    [::]:445               [::]:0                 LISTENING       4
  TCP    [::]:49664             [::]:0                 LISTENING       1736
  TCP    [::]:49665             [::]:0                 LISTENING       1560
  TCP    [::]:49666             [::]:0                 LISTENING       2664
  TCP    [::]:49667             [::]:0                 LISTENING       3712
  TCP    [::]:49668             [::]:0                 LISTENING       4480
  TCP    [::]:49672             [::]:0                 LISTENING       1680
  TCP    [::]:58995             [::]:0                 LISTENING       5068
  TCP    [::1]:35783            [::]:0                 LISTENING       17460
  TCP    [::1]:42050            [::]:0                 LISTENING       26032
  TCP    [::1]:57736            [::]:0                 LISTENING       12424
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:49198  [2606:4700:4408::ac40:9bd1]:443  ESTABLISHED     21264
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:49409  [2603:1040:a06:6::1]:443  ESTABLISHED     6020
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:49688  [64:ff9b::8c52:7019]:443  ESTABLISHED     11772
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:49741  [2606:50c0:8002::215]:443  ESTABLISHED     11772
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:49965  [2404:6800:4009:824::2003]:443  ESTABLISHED     11772
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:49966  [64:ff9b::8795:ad45]:443  ESTABLISHED     16304
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:49967  [64:ff9b::8795:ad45]:443  ESTABLISHED     16304
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:49968  [2001:4860:4845:400::]:443  ESTABLISHED     18892
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:50067  [2404:6800:4007:800::2003]:80  ESTABLISHED     5116
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:50068  [2606:4700:7::1fd]:80  ESTABLISHED     5116
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:50069  [2606:4700:4408::ac40:9bd1]:443  TIME_WAIT       0
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:50070  [2606:4700:4408::ac40:9bd1]:443  ESTABLISHED     21596
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:50742  [2001:4860:482d:7700::]:443  TIME_WAIT       0
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:50763  [2404:6800:4007:804::200a]:443  TIME_WAIT       0
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:50823  [2404:6800:4007:83b::200e]:443  TIME_WAIT       0
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:51378  [64:ff9b::6812:7c6c]:443  ESTABLISHED     18140
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:51775  [2603:1040:f02:e::152]:443  ESTABLISHED     19372
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:52346  [2603:1046:c06:c74::2]:443  TIME_WAIT       0
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:52347  [64:ff9b::14be:9227]:443  TIME_WAIT       0
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:52373  [2606:4700:440b::6812:2715]:443  ESTABLISHED     19696
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:52512  [2404:6800:4003:c05::bc]:443  ESTABLISHED     11772
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:52535  [2603:1040:f02:e::152]:443  ESTABLISHED     18208
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:52560  [2606:50c0:8003::154]:443  ESTABLISHED     11772
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:52794  [2001:4860:4841:400::]:443  ESTABLISHED     11772
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:53447  [2001:4860:482a:7800::]:443  TIME_WAIT       0
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:53482  [2001:4860:4844:400::]:443  ESTABLISHED     11772
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:54254  [2403:8600:c090:42:a000::300]:443  ESTABLISHED     11772
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:54897  [2001:4860:4828:700::]:443  TIME_WAIT       0
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:56041  [64:ff9b::8c52:7019]:443  ESTABLISHED     11772
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:56065  [2606:4700:4402::6812:25e4]:443  ESTABLISHED     19696
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:56575  [2404:6800:4007:804::200a]:443  TIME_WAIT       0
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:57209  [2403:8600:c090:42:a000::300]:443  ESTABLISHED     11772
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:57480  [2606:4700:4408::ac40:9bd1]:443  ESTABLISHED     19696
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:57672  [2606:4700:4408::ac40:9bd1]:443  ESTABLISHED     19696
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:58725  [2404:6800:4002:829::2003]:443  ESTABLISHED     11772
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:59179  [2600:1901:0:47fc::]:443  ESTABLISHED     19696
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:59180  [2600:140f:6::17c7:459b]:80  TIME_WAIT       0
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:59812  [2606:4700:440b::6812:2715]:443  ESTABLISHED     19696
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:60288  [2603:1040:a06:3::13]:443  ESTABLISHED     10664
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:60290  [2606:4700:4408::ac40:9bd1]:443  TIME_WAIT       0
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:62432  [2404:6800:4007:817::200e]:443  ESTABLISHED     11772
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:63069  [2606:4700:440b::6812:2715]:443  ESTABLISHED     19696
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:63124  [64:ff9b::399b:8d7a]:443  TIME_WAIT       0
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:63921  [2404:6800:4002:829::2003]:443  ESTABLISHED     11772
  TCP    [2403:8600:c090:42:0:400:1c6:f0ba]:64335  [64:ff9b::8c52:7016]:443  ESTABLISHED     11772
  UDP    0.0.0.0:5050           *:*                                    8604
  UDP    0.0.0.0:5353           *:*                                    19732
  UDP    0.0.0.0:5353           *:*                                    15980
  UDP    0.0.0.0:5353           *:*                                    19732
  UDP    0.0.0.0:5353           *:*                                    22580
  UDP    0.0.0.0:5353           *:*                                    19732
  UDP    0.0.0.0:5353           *:*                                    19732
  UDP    0.0.0.0:5353           *:*                                    15980
  UDP    0.0.0.0:5353           *:*                                    19732
  UDP    0.0.0.0:5353           *:*                                    19732
  UDP    0.0.0.0:5353           *:*                                    15980
  UDP    0.0.0.0:5353           *:*                                    19732
  UDP    0.0.0.0:5353           *:*                                    22580
  UDP    0.0.0.0:5353           *:*                                    15980
  UDP    0.0.0.0:5353           *:*                                    2592
  UDP    0.0.0.0:5353           *:*                                    19732
  UDP    0.0.0.0:5353           *:*                                    22580
  UDP    0.0.0.0:5353           *:*                                    22580
  UDP    0.0.0.0:5355           *:*                                    2592
  UDP    0.0.0.0:50080          *:*                                    19372
  UDP    0.0.0.0:50417          *:*                                    5416
  UDP    0.0.0.0:55692          *:*                                    2592
  UDP    0.0.0.0:57789          *:*                                    2592
  UDP    0.0.0.0:64709          *:*                                    2592
  UDP    127.0.0.1:1900         *:*                                    5236
  UDP    127.0.0.1:50416        *:*                                    5416
  UDP    127.0.0.1:54187        *:*                                    5236
  UDP    127.0.0.1:63328        127.0.0.1:63328                        5312
  UDP    169.254.103.87:137     *:*                                    4
  UDP    169.254.103.87:138     *:*                                    4
  UDP    169.254.103.87:1900    *:*                                    5236
  UDP    169.254.103.87:54186   *:*                                    5236
  UDP    192.168.56.1:137       *:*                                    4
  UDP    192.168.56.1:138       *:*                                    4
  UDP    192.168.56.1:1900      *:*                                    5236
  UDP    192.168.56.1:54185     *:*                                    5236
  UDP    [::]:5353              *:*                                    15980
  UDP    [::]:5353              *:*                                    2592
  UDP    [::]:5353              *:*                                    19732
  UDP    [::]:5353              *:*                                    19732
  UDP    [::]:5353              *:*                                    15980
  UDP    [::]:5353              *:*                                    22580
  UDP    [::]:5353              *:*                                    19732
  UDP    [::]:5353              *:*                                    19732
  UDP    [::]:5353              *:*                                    22580
  UDP    [::]:5355              *:*                                    2592
  UDP    [::]:50080             *:*                                    19372
  UDP    [::]:55692             *:*                                    2592
  UDP    [::]:57789             *:*                                    2592
  UDP    [::]:64709             *:*                                    2592
  UDP    [::1]:1900             *:*                                    5236
  UDP    [::1]:54184            *:*                                    5236
  UDP    [fe80::b536:ed4a:3574:1556%3]:1900  *:*                                    5236
  UDP    [fe80::b536:ed4a:3574:1556%3]:54183  *:*                                    5236
  UDP    [fe80::f404:92ba:fbf6:2370%5]:1900  *:*                                    5236
  UDP    [fe80::f404:92ba:fbf6:2370%5]:54182  *:*                                    5236
6.PS C:\Users\acer> arp -a

Interface: 169.254.103.87 --- 0x3
  Internet Address      Physical Address      Type
  169.254.10.244        3c-0a-f3-f7-11-2b     dynamic
  169.254.13.199        28-2e-89-c5-ea-ce     dynamic
  169.254.13.246        9a-95-c0-f0-30-e2     dynamic
  169.254.15.7          b8-f7-75-b1-d5-f5     dynamic
  169.254.15.133        28-95-29-61-b9-17     dynamic
  169.254.21.90         fc-6d-77-6b-77-9a     dynamic
  169.254.45.90         14-ac-60-4a-39-f1     dynamic
  169.254.51.214        e0-2e-0b-79-b2-c4     dynamic
  169.254.52.8          88-d8-2e-da-14-43     dynamic
  169.254.72.179        b8-f7-75-af-db-06     dynamic
  169.254.77.114        68-34-21-98-47-02     dynamic
  169.254.78.158        94-bb-43-e1-4c-de     dynamic
  169.254.89.246        fc-6d-77-8b-ad-49     dynamic
  169.254.102.217       fc-6d-77-6e-52-53     dynamic
  169.254.103.132       88-d8-2e-da-02-78     dynamic
  169.254.106.88        04-e8-b9-92-78-63     dynamic
  169.254.122.11        c0-a8-10-8a-26-09     dynamic
  169.254.133.32        64-6c-80-21-43-0f     dynamic
  169.254.139.181       fc-6d-77-6c-0e-da     dynamic
  169.254.147.166       c8-5e-a9-44-f6-ce     dynamic
  169.254.155.181       d0-39-57-eb-40-27     dynamic
  169.254.156.106       fc-6d-77-99-ca-b9     dynamic
  169.254.161.9         fc-6d-77-9d-25-a1     dynamic
  169.254.172.5         fc-6d-77-8b-98-c2     dynamic
  169.254.177.59        40-ec-99-8c-8d-77     dynamic
  169.254.179.156       88-d8-2e-da-04-03     dynamic
  169.254.182.227       24-b2-b9-1f-4f-d1     dynamic
  169.254.183.158       10-ff-e0-0e-eb-5e     dynamic
  169.254.188.254       fc-6d-77-6d-aa-6f     dynamic
  169.254.191.181       56-df-ec-09-be-c9     dynamic
  169.254.194.41        e6-6f-15-cf-1b-e0     dynamic
  169.254.218.198       98-fe-3e-0a-f2-30     dynamic
  169.254.219.149       88-d8-2e-da-08-1d     dynamic
  169.254.219.204       28-95-29-61-c7-72     dynamic
  169.254.219.255       fc-6d-77-9a-02-40     dynamic
  169.254.230.6         fc-6d-77-8a-9b-43     dynamic
  169.254.231.147       e0-2e-0b-7c-ff-2e     dynamic
  169.254.250.106       e0-2e-0b-7b-86-c6     dynamic
  169.254.251.152       28-95-29-61-c7-cc     dynamic
  169.254.253.139       e0-2e-0b-7c-b1-f9     dynamic
  169.254.255.255       ff-ff-ff-ff-ff-ff     static
  224.0.0.2             01-00-5e-00-00-02     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static

Interface: 192.168.56.1 --- 0x5
  Internet Address      Physical Address      Type
  192.168.56.255        ff-ff-ff-ff-ff-ff     static
  224.0.0.2             01-00-5e-00-00-02     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
  230.0.0.1             01-00-5e-00-00-01     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
7.PS C:\Users\acer> route print
===========================================================================
Interface List
  5...0a 00 27 00 00 05 ......VirtualBox Host-Only Ethernet Adapter
 13...00 ff 5f 68 5b 0d ......TAP-Windows Adapter V9
 19...fc 6d 77 6b d6 50 ......Microsoft Wi-Fi Direct Virtual Adapter
 14...fe 6d 77 6b d6 4f ......Microsoft Wi-Fi Direct Virtual Adapter #2
  3...fc 6d 77 6b d6 4f ......Intel(R) Wi-Fi 6E AX211 160MHz
 11...74 d4 dd d0 ca af ......Realtek PCIe GbE Family Controller
  1...........................Software Loopback Interface 1
===========================================================================

IPv4 Route Table
===========================================================================
Active Routes:
Network Destination        Netmask          Gateway       Interface  Metric
        127.0.0.0        255.0.0.0         On-link         127.0.0.1    331
        127.0.0.1  255.255.255.255         On-link         127.0.0.1    331
  127.255.255.255  255.255.255.255         On-link         127.0.0.1    331
      169.254.0.0      255.255.0.0         On-link    169.254.103.87    286
   169.254.103.87  255.255.255.255         On-link    169.254.103.87    286
  169.254.255.255  255.255.255.255         On-link    169.254.103.87    286
     192.168.56.0    255.255.255.0         On-link      192.168.56.1    281
     192.168.56.1  255.255.255.255         On-link      192.168.56.1    281
   192.168.56.255  255.255.255.255         On-link      192.168.56.1    281
        224.0.0.0        240.0.0.0         On-link         127.0.0.1    331
        224.0.0.0        240.0.0.0         On-link      192.168.56.1    281
        224.0.0.0        240.0.0.0         On-link    169.254.103.87    286
  255.255.255.255  255.255.255.255         On-link         127.0.0.1    331
  255.255.255.255  255.255.255.255         On-link      192.168.56.1    281
  255.255.255.255  255.255.255.255         On-link    169.254.103.87    286
===========================================================================
Persistent Routes:
  None

IPv6 Route Table
===========================================================================
Active Routes:
 If Metric Network Destination      Gateway
  3    286 ::/0                     fe80::eedd:24ff:fe3d:ced5
  1    331 ::1/128                  On-link
  3    286 2403:8600:c090:42::/84   On-link
  3    286 2403:8600:c090:42:0:400:1c6:f0ba/128
                                    On-link
  5    281 fe80::/64                On-link
  3    286 fe80::/64                On-link
  3    286 fe80::b536:ed4a:3574:1556/128
                                    On-link
  5    281 fe80::f404:92ba:fbf6:2370/128
                                    On-link
  1    331 ff00::/8                 On-link
  5    281 ff00::/8                 On-link
  3    286 ff00::/8                 On-link
===========================================================================
Persistent Routes:
  None
8.PS C:\Users\acer> hostname
TMP215-75-G2
9.PS C:\Users\acer> getmac

Physical Address    Transport Name
=================== ==========================================================
FC-6D-77-6B-D6-4F   \Device\Tcpip_{05DFA269-CEFB-4295-ADCE-7123750CCF35}
74-D4-DD-D0-CA-AF   Media disconnected
0A-00-27-00-00-05   \Device\Tcpip_{0B491C5E-D987-4AF1-9D0F-5B5E4BED021D}
00-FF-5F-68-5B-0D   Media disconnected
10.PS C:\Users\acer> systeminfo

Host Name:                     TMP215-75-G2
OS Name:                       Microsoft Windows 11 Home Single Language
OS Version:                    10.0.26300 N/A Build 26300
OS Manufacturer:               Microsoft Corporation
OS Configuration:              Standalone Workstation
OS Build Type:                 Multiprocessor Free
Registered Owner:              acer
Registered Organization:       N/A
Product ID:                    00342-42784-66315-AAOEM
Original Install Date:         01-09-2025, 15:21:05
System Boot Time:              02-12-2026, 13:34:02
System Manufacturer:           Acer
System Model:                  TravelMate P215-75-G2-TCO
System Type:                   x64-based PC
Processor(s):                  1 Processor(s) Installed.
                               [01]: Intel64 Family 6 Model 170 Stepping 4 GenuineIntel ~1200 Mhz
BIOS Version:                  INSYDE Corp. V1.05tt01a, 01-09-2025
Windows Directory:             C:\Windows
System Directory:              C:\Windows\system32
Boot Device:                   \Device\HarddiskVolume1
System Locale:                 en-us;English (United States)
Input Locale:                  00004009
Time Zone:                     (UTC+05:30) Chennai, Kolkata, Mumbai, New Delhi
Total Physical Memory:         15,869 MB
Available Physical Memory:     3,682 MB
Virtual Memory: Max Size:      18,557 MB
Virtual Memory: Available:     1,920 MB
Virtual Memory: In Use:        16,637 MB
Page File Location(s):         C:\pagefile.sys
Domain:                        WORKGROUP
Logon Server:                  \\TMP215-75-G2
Hotfix(s):                     5 Hotfix(s) Installed.
                               [01]: KB5127694
                               [02]: KB5054156
                               [03]: KB5121794
                               [04]: KB5132061
                               [05]: KB5132688
Network Card(s):               4 NIC(s) Installed.
                               [01]: Intel(R) Wi-Fi 6E AX211 160MHz
                                     Connection Name: Wi-Fi
                                     DHCP Enabled:    Yes
                                     DHCP Server:     255.255.255.255
                                     IP address(es)
                                     [01]: 169.254.103.87
                                     [02]: fe80::b536:ed4a:3574:1556
                                     [03]: 2403:8600:c090:42:0:400:1c6:f0ba
                               [02]: Realtek PCIe GbE Family Controller
                                     Connection Name: Ethernet
                                     Status:          Media disconnected
                               [03]: VirtualBox Host-Only Ethernet Adapter
                                     Connection Name: Ethernet 2
                                     DHCP Enabled:    No
                                     IP address(es)
                                     [01]: 192.168.56.1
                                     [02]: fe80::f404:92ba:fbf6:2370
                               [04]: TAP-Windows Adapter V9
                                     Connection Name: Local Area Connection
                                     Status:          Media disconnected
Virtualization-based security: Status: Running
                               Required Security Properties:
                                     Base Virtualization Support
                               Available Security Properties:
                                     Base Virtualization Support
                                     Secure Boot
                                     DMA Protection
                                     UEFI Code Readonly
                                     SMM Security Mitigations 1.0
                                     Mode Based Execution Control
                                     APIC Virtualization
                               Services Configured:
                                     Hypervisor enforced Code Integrity
                               Services Running:
                                     Hypervisor enforced Code Integrity
                               App Control for Business policy: Enforced
                               App Control for Business user mode policy: Off
                               Security Features Enabled:
Hyper-V Requirements:          A hypervisor has been detected. Features required for Hyper-V will not be displayed.
PS C:\Users\acer>
```

## Result
Thus Execution of Network commands Performed 
