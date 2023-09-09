# RIP Protocol

##  Connections:
3 routers
3 switches
2 end devices per network

![image](https://github.com/giridharan-6701/RIP_Protocol_packet_tracer/assets/94190302/da8b93da-64a4-4c98-b915-96a644ebe12c)

## 1. Use RIP protocol to enable the communications between all the systems

![image](https://github.com/giridharan-6701/RIP_Protocol_packet_tracer/assets/94190302/e442c8f1-524b-4dbb-9465-a1e02f78deab)

After Configuring the Dynamic Routing using RIP Protocol in each router with the above-specified network address, we will able to send packets from any device and from any network.

![image](https://github.com/giridharan-6701/RIP_Protocol_packet_tracer/assets/94190302/9c10476d-8bc6-4e90-86a1-fe939da348cb)

## 2. Use ACL to Block the traffic from one whole network (A) to an individual host (B1) in the other network(B). Except for the individual host(B1), other hosts (B2) from that network(B) should receive the traffic from the same source network(A). 

In our case whole network A denotes 192.168.1.0 to an individual hose B1 denotes PC1 192.168.2.11 in the other network B which is 192.168.2.0. To write the ACL for the above question, Open Router0 CLI and type the following command:

enable
configure terminal 
access-list 105 deny ip 192.168.1.0 0.0.0.255 host 192.168.2.11
access-list 105 permit ip any any
interface se0/1/0
ip access-group 105 out

The Above Commands will satisfy the ACL condition mentioned in the question, We can see the result below

![image](https://github.com/giridharan-6701/RIP_Protocol_packet_tracer/assets/94190302/7231cd38-9802-4f28-bffa-673fd2795217)

## 3. Configure telnet connection on any one of the routers. After this configuration, all systems should be able to take telnet of that router. 

We are configuring telnet in router0.

![image](https://github.com/giridharan-6701/RIP_Protocol_packet_tracer/assets/94190302/ad4f0c94-426e-4095-8f93-3295d240b482)

After Configurating the above telnet configuration in the Router0, All systems is able to connect telnet of the Router0

192.168.1.0 Network Connecting Telent to Router0(192.168.1.1):

![image](https://github.com/giridharan-6701/RIP_Protocol_packet_tracer/assets/94190302/5927e576-d9db-4732-b257-1d09d9f86020)

192.168.2.0 Network Connecting Telent to Router0(192.168.1.1):

![image](https://github.com/giridharan-6701/RIP_Protocol_packet_tracer/assets/94190302/f36dc564-78b2-49df-b2f1-a935015deb8a)

192.168.3.0 Network Connecting Telent to Router0(192.168.1.1):

![image](https://github.com/giridharan-6701/RIP_Protocol_packet_tracer/assets/94190302/b31ecd31-84aa-42ed-9fbc-a3472bd694fb)

## 4. Create an ACL rule to block any one network from accessing only the telnet protocol of that router. But all other devices from other networks should be able to take telnet after this rule. 

We are writing ACL to block 192.168.3.0 Network from accessing only the telnet protocol. 

![image](https://github.com/giridharan-6701/RIP_Protocol_packet_tracer/assets/94190302/9c7880e6-e068-41c3-a3d8-ff1a9e20319a)

Telnet Connection in Network 192.168.1.0 

![image](https://github.com/giridharan-6701/RIP_Protocol_packet_tracer/assets/94190302/ee308d9d-32e7-448a-94e8-6e4548f446e0)

Telnet Connection in Network 192.168.2.0

![image](https://github.com/giridharan-6701/RIP_Protocol_packet_tracer/assets/94190302/60c49114-a5c6-4e61-80c3-6fbea2ca1588)

Telnet Connection in Network 192.168.3.0

![image](https://github.com/giridharan-6701/RIP_Protocol_packet_tracer/assets/94190302/69339bb1-ccfb-4ec6-b9f8-0cdc1a1f2f9d)
