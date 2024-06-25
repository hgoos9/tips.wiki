
# nodejs finally 구문 주의 사항

* finally 구문에서는 웬만하면 return을 사용하지 않아야 할듯.
* finally 구문에서 return을 사용하면 catch 구문이 호출되지 않는 문제가 있음.

https://medium.com/@goradux/back-to-basics-javascripts-try-catch-finally-181f8f6bc370
