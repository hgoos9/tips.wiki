# bash 에서 env file 로 환경변수 적용

https://stackoverflow.com/questions/19331497/set-environment-variables-from-file-of-key-value-pairs

* /tmp/kokoon.env 파일
```
STAGE=PROD
APP=SR_PREVIEW
```


```
goos2@bm100 ~ $ env -S $(cat /tmp/kokoon.env) node
Welcome to Node.js v18.16.1.
Type ".help" for more information.
>
>
> process.env.APP
'SR_PREVIEW'
>
> process.env.STAGE
'PROD'
>
>
>
```

```
goos2@bm100 ~ $ env $(cat /tmp/kokoon.env | xargs) node
Welcome to Node.js v18.16.1.
Type ".help" for more information.
>
>
> process.env.APP
'SR_PREVIEW'
>
> process.env.STAGE
'PROD'
>
>
```
