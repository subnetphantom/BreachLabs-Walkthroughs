I began ssh into the machine: 

```bash
ssh ghost8@204.168.229.209 -p 2222
```

Password: `D3c0d3_0r_D13`
![[Pasted image 20260616193946.png]]
`ls` shows me nothing. 

I get a note to look into /proc 

![[Pasted image 20260616194457.png]]

`ps -eLf` shows this: 

![[Pasted image 20260617192356.png]]

This is ghost8 so I'm only currently interested in that user. PIDs that have the UID of ghost8, I will run this command on: `cat <PID>/environ | tr '\0' '\n'` this will list all the environmental variables and also pretty print them line by line. i have to go line pid by pid. I did try `ls | cat $(grep '^[0-9]')/environ | tr '\0' '\n'` but was met with a long wait. 

![[Pasted image 20260617195754.png]]

The flag: `Pr0c_T3lls_4ll`
