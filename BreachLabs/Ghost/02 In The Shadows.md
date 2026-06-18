I began ssh into the machine: 

```bash
ssh ghost2@204.168.229.209 -p 2222
```

Password: `D4shIsN0tAFl4g`
![[Pasted image 20260616185456.png]]
`ls` shows me 

![[Pasted image 20260616185659.png]]

lets read those two files

![[Pasted image 20260616192100.png]]

`ls -a investigation` shows a hidden folder '.leads' containing three other files
.source_alpha
.source_beta
.source_omega
![[Pasted image 20260616190337.png]]

alpha and beta contain hashes and omega has the Flag

![[Pasted image 20260616190412.png]]
Flag: `H1dd3nInSh4dow`


