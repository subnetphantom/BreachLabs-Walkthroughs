I began ssh into the machine: 

```bash
ssh ghost11@204.168.229.209 -p 2222
```

Password: `Str1ngs_R3v34l`

![[Pasted image 20260617201856.png]]

`ls`:
![[Pasted image 20260617202015.png|288]]

Unwrap it `tar -xf data.wrapped`

![[Pasted image 20260617202900.png]]

decompress with bz2: `bzip2 -d core.txt.gzip.bz2`

![[Pasted image 20260617203231.png]]

decompress with gzip: `bzip2 -d core.txt.gzip` and `cat core.txt` 

![[Pasted image 20260617203306.png]]

Flag: `Unwr4pp3d_Thr33`