I began ssh into the machine: 

```bash
ssh ghost6@204.168.229.209 -p 2222
```

Password: `P0rts_N3v3r_L13`

![[Pasted image 20260616192653.png]]

`ls` showed me nothing. A hint told me about environment variables. 
Run `env`
![[Pasted image 20260616192744.png]]
To be able to reach all the base64 env variables I would do: 
```bash
echo "$RUNTIME_TOKEN" | base64 -d   
```

I decoded $API_DIGETST 
![[Pasted image 20260616192922.png]]
Flag: `3nv_L34ks_3v3ryth1ng`
