I began ssh into the machine: 

```bash
ssh ghost9@204.168.229.209 -p 2222
```

Password: `Pr0c_T3lls_4ll`

![[Pasted image 20260617195920.png]]

`ls`: 
![[Pasted image 20260617195958.png]]

Lets see what is read able in this bin by running `strings signal.bin`
![[Pasted image 20260617200457.png]]
looking through this we were able to locate the flag: `N01s3_Fl00r

![[Pasted image 20260617200533.png]]

Flag: `N01s3_Fl00r`