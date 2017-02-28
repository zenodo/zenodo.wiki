**Q 1: A single build in Travis grid fails with the following error:**
```
E           ConnectionTimeout: ConnectionTimeout caused by - ReadTimeout(HTTPConnectionPool(host='localhost', port=9200): Read timed out. (read timeout=10))
```
**A 1: It's an issue with elasticsearch timing out. Just restart the build and it should pass.**


**Q 2: I get the following when I try to run zenodo locally (``zenodo run``):**
```
sqlalchemy.exc.OperationalError: (psycopg2.OperationalError) fe_sendauth: no password supplied
```

**A 2:** This is because you need to set the configuration for your database (take a look at the variable ``SQLALCHEMY_DATABASE_URI`` in the config: https://github.com/zenodo/zenodo/blob/master/zenodo/config.py#L916-L918). The easiest way to do that is to set it in your shell like this:

``export APP_SQLALCHEMY_DATABASE_URI="postgresql://admin:zenodo@localhost/zenodo"``

NOTE: Depending on where the PostgreSQL is installed in your system, the URI of the DB might be slightly different. Nonetheless, it should follow the pattern ``postgresql://user:password@localhost:port/database_name``

**Q 3: I've tried to create an ES index and now I have the following error:**
```
elasticsearch.exceptions.NotFoundError: TransportError(404, 'index_not_found_exception', 'no such index')
```

**A 3:** Make sure you are using Elasticsearch in version 2.x. Elasticsearch 5.x is not yet supported. After execute the ``zenodo index destroy`` command. If you get the same error, it means that there was an error with the previous initialization of the index and now not all of indices are installed. You can fix that by force-removing it ``zenodo index destroy --force``. After that try again with ``zenodo index init``.
