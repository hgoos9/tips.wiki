# nodejs 죽지 않도록 하는 방법

* https://nodejs.org/api/process.html#event-uncaughtexception

* uncaughtException 를 받으면 된다.

```
const process = require('node:process');

process.on('uncaughtException', (err, origin) => {
  fs.writeSync(
    process.stderr.fd,
    `Caught exception: ${err}\n` +
    `Exception origin: ${origin}`,
  );
});

setTimeout(() => {
  console.log('This will still run.');
}, 500);

// Intentionally cause an exception, but don't catch it.
nonexistentFunc();
console.log('This will not run.');COPY


```


* dev 에서는 하지 않아야 할것 같고, prod 에서 의미 있을까? 무한히 계속 찍히지 않을까? 죽었다 살아나는게 낫지 않을까?