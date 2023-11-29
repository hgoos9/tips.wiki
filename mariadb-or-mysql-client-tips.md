# mariadb or mysql client tips

## Vertical Format 으로 결과 보기.

* sql query 끝에 '\G' 를 붙여준다.

https://dev.mysql.com/doc/mysql-shell/8.2/en/mysql-shell-output-vertical.html

example)
```
MariaDB [sr_inner]> select * from sr_task where tid=UuidToBin('3f897fd0-89d1-11ee-b0d7-a591114794d4')\G;
```