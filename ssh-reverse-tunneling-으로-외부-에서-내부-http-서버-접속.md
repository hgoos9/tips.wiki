# ssh reverse tunneling 으로 외부 에서 내부 http 서버 접속

`|public-server(1.2.3.4:3000)| <-- |private-server1(reverse-tunneling : 192.168.0.1)| |private-server2(https-server : 192.168.0.2)|`

* private-server1 에서 public-server로 `ssh -NR 3000:192.168.0.2:443 user@1.2.3.4` reverse-tunneling 실행.

* public-server에서 `curl -k https://localhost:3000` 으로 접속하면, private-server2 로 접속하는것과 같은 효과를 가져옴.
