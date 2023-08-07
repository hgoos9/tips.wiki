# nodejs 난독화(uglify)


https://github.com/srod/node-minify

* 난독화 후 실행시 에러가 안나게 하려면, 필요한 모든 파일을 원본과 똑같은 디렉토리 구조로 하나씩 minify 하여 만들어야 한다.


```javascript

async function main() {


await minify({ compressor: uglifyjs, input: 'index.js', output: 'pack/index.js' });
await minify({ compressor: uglifyjs, input: 'app.js', output: 'pack/app.js' });
await minify({ compressor: uglifyjs, input: 'lib/logger.js', output: 'pack/lib/logger.js' });
await minify({ compressor: uglifyjs, input: 'routes/auth.js', output: 'pack/routes/auth.js' });

...
...

}


main();


```


