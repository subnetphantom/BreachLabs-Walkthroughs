I began ssh into the machine: 

```bash
ssh ghost1@204.168.229.209 -p 2222
```

Password: `3nv_L34ks_3v3ryth1ng`
![[Pasted image 20260616193002.png]]
`ls` shows me `transmisson.dat`
cat `transmion.dat` does not show me anything useful but also looks to be a hash

I run 
```bash 
base64 -d transmission.dat
```
i do not get legible information
![[Pasted image 20260616193104.png]]
 Lets try a diffrent decoder because it has extra data in the cat. 
 ```
 xxd -r tansmission.dat
 ```

Instead I will try two layers of decoding.

```bash
xxd -r tansmission.dat | base64 -d
```

![[Pasted image 20260616193732.png]]
This presented me the flag: `D3c0d3_0r_D13`

