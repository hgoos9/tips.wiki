### 특정 domain 의 인증서 만료기간 확인 하는 방법

```
goos@goosMacBookPro ~ $ echo | openssl s_client -connect alpha-inner-develop.kokoon.cloud:443 -servername alpha-inner-develop.kokoon.cloud 2>/dev/null | openssl x509 -noout -enddate | cut -d= -f2
May  7 09:11:37 2025 GMT
goos@goosMacBookPro ~ $
```