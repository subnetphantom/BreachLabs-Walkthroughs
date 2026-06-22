I began ssh into the machine: 

```bash
ssh ghost8@204.168.229.209 -p 2222
```

Password: `N01s3_Fl00r`

![[Pasted image 20260617200655.png]]

`ls`:
![[Pasted image 20260617201342.png]]
data.txt is a lot of random characters, but we got a hint saying it was doubles and only one line is not repeated. so lets sort it.. `sort -f data.txt` we get content like this: 

![[Pasted image 20260617201540.png]]

now we need to find what is unique in this output. Pipe it into uniq to handle it for us. 
`sort -f data.txt | uniq -ui`
this gives us the flag. 

![[Pasted image 20260617201738.png]]

Flag: `Str1ngs_R3v34l`