I began ssh into the machine: 

```bash
ssh ghost4@204.168.229.209 -p 2222
```

Password: `P3rm1ss10ns_M4tt3r`
![[Pasted image 20260616190812.png]]
`ls` shows me the vault, 
![[Pasted image 20260616190858.png]]


I took a look at the first few 
![[Pasted image 20260616191806.png]]

i found that they started with status. so i wanted to see which ones were different. I got a list and printed them out and found the flag. 
```
cat $(grep -L "STATUS" *)
```
![[Pasted image 20260616191904.png]]
another way: Inside the vault i run `ls -la` and I look by hand at the files that had different sizes. I found the Flag in `records_0444`

The Flag: `Gr3p_F1nds_Truth`
