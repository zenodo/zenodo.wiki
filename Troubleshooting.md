#### A single build in Travis grid fails with the following error:
```
E           ConnectionTimeout: ConnectionTimeout caused by - ReadTimeout(HTTPConnectionPool(host='localhost', port=9200): Read timed out. (read timeout=10))
```

It's an issue with elasticsearch timing out. Just restart the build and it should pass.

