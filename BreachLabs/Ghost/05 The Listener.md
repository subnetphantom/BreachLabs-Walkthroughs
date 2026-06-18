I began ssh into the machine: 

```bash
ssh ghost5@204.168.229.209 -p 2222
```

Password: `Gr3p_F1nds_Truth`
![[Pasted image 20260616192221.png]]

`ls` shows me a README

The README says there is a service running and i need to use netcat and/or curl to find it. 
![[Pasted image 20260616192308.png]]
Ran
```bash
nmap -p- localhost
```
this revealed all the ports on this machine. 

![[Pasted image 20260616192342.png]]

I then ran 
```bash
nc localhost [port]
```
selecting all the ports one at a time 


port 30100 sent a messages, said to connect to port 30101 and the auth token was `GHOST`

![[Pasted image 20260616192522.png]]

Ran 
```bash
nc localhost 30101 
```
It asked for Authenticate. Which took an input. when I input `GHOST`

![[Pasted image 20260616192557.png]]
I was then returned with the flag: `P0rts_N3v3r_L13`