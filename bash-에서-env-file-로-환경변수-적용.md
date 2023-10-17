# bash 에서 env file 로 환경변수 적용

https://stackoverflow.com/questions/19331497/set-environment-variables-from-file-of-key-value-pairs

* /tmp/tmp.env 파일
```
STAGE=PROD
APP=SR_PREVIEW
```


```
env $(cat /tmp/tmp.env | xargs) node
```

```
env -S "$(cat /tmp/tmp.env)" node
```
