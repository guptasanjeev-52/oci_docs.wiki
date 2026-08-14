# ICMP Protocol::-
      ICMP is an OCI security list is used to control ICMP based network Traffic , such as PING and Network Error Messages ,
        by defining rules based on the source , Destination , ICMP type & ICMP code...

# ICMP :- (PING) command to check the protocol. it's a two way communication (for testing purpose only)
                     To check the connections..(Not most reliable in industry.)

 Port ::- Giving a Specific destination..(Network [port used for communications)
               such as 22 , 80 or 443.

               Http >> 80 >> Secure. ///  Https >> 443 >> Insecure.

Example::- When you run the PING command...

```
ping 0.0.0.0/0
```
If you receive an Echo Reply, it indicates that the destination is reachable and responding...

```
Client
  |
  | Ping (ICMP Echo Request)
  ↓
Internet
  |
  ↓
Internet Gateway
  |
  ↓
Security List
  |
  | ICMP Rule: Allow
  ↓
Compute Instance
  |
  | ICMP Echo Reply
  ↓
Security List
  |
  ↓
Internet Gateway
  |
  ↓
Client
  |
  ↓
Ping Successful ✅
```

```
Source     : 0.0.0.0/0
Protocol   : ICMP
ICMP Type  : 8 (Echo Request)
ICMP Code  : 0
```
# THANKYOU !











