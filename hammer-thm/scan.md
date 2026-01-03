
`rustscan -a hammer.thm --ulimit 5000 -- -sV -sC`

![alt text](image-1.png)

&rarr; open port `22`, `1337`

access `http://hammer.thm:1337`

`reset_password.php`
req
![alt text](image-2.png)

res
![alt text](image-3.png)

guess web-content folder start with `hmr` or `hrm`

&rarr; run `ffuf`:

![alt text](image-4.png)
![alt text](image-5.png)
![alt text](image-6.png)

&rarr; valid mail: tester@hammer.thm

cannot try otp more than 6 times
![alt text](image-7.png)
&rarr; try to change `X-Forwarded-For`, it works






