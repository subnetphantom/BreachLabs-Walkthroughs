[SSH] Into the machine with the provided credentials . Using my Kali Linux machine. 

Command: 
```bash
ssh ghost0@204.168.229.209 -p 2222
```

I was given the password `ghost0`

Once connected, I began to look around the directories for clues. I found a README. 
![[Pasted image 20260616184526.png|467]]

`ls`
![[Pasted image 20260616184628.png]]
I moved into /workspace and there was a "notes.txt" and another directory. 
Notes.txt said: 

![[Pasted image 20260616184835.png]]
`ls archive/`
![[Pasted image 20260616184928.png]]
/Archives held "credentials"
```bash
cat credentials > W3lc0m3T0Gh0st
```
![[Pasted image 20260616184928.png]]

The flag is: `W3lc0m3T0Gh0st`

