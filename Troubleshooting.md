## A build in Travis grid fails with the following error:
```
E           ConnectionTimeout: ConnectionTimeout caused by - ReadTimeout(HTTPConnectionPool(host='localhost', port=9200): Read timed out. (read timeout=10))
```

**Answer:** It's an issue with elasticsearch timing out. Just restart the build and it should pass.

## Error during ``zenodo run``:
```
sqlalchemy.exc.OperationalError: (psycopg2.OperationalError) fe_sendauth: no password supplied
```

**Answer:** This is because you need to set the configuration for your database (take a look at the variable ``SQLALCHEMY_DATABASE_URI`` in the [config](https://github.com/zenodo/zenodo/blob/master/zenodo/config.py#L916-L918)). The easiest way to do that is to set it in your shell like this:

```sh
export APP_SQLALCHEMY_DATABASE_URI="postgresql://admin:zenodo@localhost/zenodo"
```

**NOTE:** Depending on where the PostgreSQL is installed in your system, the URI of the DB might be slightly different. Nonetheless, it should follow the pattern ``postgresql://user:password@localhost:port/database_name``

## I've tried to create an ES index and now I have the following error(s):
```
elasticsearch.exceptions.NotFoundError: TransportError(404, 'index_not_found_exception', 'no such index')

...or...

elasticsearch.exceptions.RequestError: TransportError(400, 'mapper_parsing_exception', 'No handler for type [attachment] declared on field [_attachment]')
```

**Answer:** Make sure you are using Elasticsearch in version 2.x. Elasticsearch 5.x is not yet supported. Another requirement is the [Elasticsearch Mapper Attachments Plugin](https://github.com/elastic/elasticsearch-mapper-attachments), used for file content indexing, which can be installed by running

``/usr/share/elasticsearch/bin/plugin install -b mapper-attachments``

Don't forget to restart your Elasticsearch instance with

``sudo service elasticsearch restart`` (also wait for a couple of seconds because Elasticsearch takes a while to start).

After executing the ``zenodo index destroy`` command, if you get the same error, it means that there was an error with the previous initialization of the index and now not all of indices are properly created. You can fix that by force-removing it ``zenodo index destroy --force`` and retrying again with ``zenodo index init``.


## NPM errors while running ``./scripts/setup-assets.sh``:
```
(...)
npm ERR! Cloning into bare repository '/user/.npm/_git-remotes/git-github-com-webcanvas-angular-schema-form-ckeditor-git-b213fa934759a18b1436e23bfcbd9f0f730f1296-b1e2a8ac'...
npm ERR! fatal: unable to connect to github.com:
npm ERR! github.com[0: 192.30.253.112]: errno=Operation timed out
npm ERR! github.com[1: 192.30.253.113]: errno=Operation timed out
(...)
```

**Answer:** Multiple users have already reported this to be a networking issue. If you're behind a proxy or on a university connection which might be blocking some sites, please try change networks or take a look at possible solution here: https://jjasonclark.com/how-to-setup-node-behind-web-proxy/

## Error during ``docker-compose build``:

```
  Cannot initiate the connection to deb.debian.org:80 (..) - connect (101: Network is unreachable)
W: Failed to fetch http://deb.debian.org/debian/dists/jessie/InRelease
W: Failed to fetch http://deb.debian.org/debian/dists/jessie-updates/InRelease
W: Failed to fetch http://security.debian.org/debian/dists/updates/InRelease
(...)
W: Some index files failed to download. They have been ignored, or old ones used instead.
```

**Answer:**  It's also related to the network you're in and/or proxy settings, please take a look at this SO question:
http://stackoverflow.com/questions/23111631/cannot-download-docker-images-behind-a-proxy/28093517#28093517
and this docker guide:
https://docs.docker.com/engine/admin/systemd/#/http-proxy

In addition to that, if you get the following (or similar) error with the DNS:
```
fatal: unable to access 'https://github.com/zenodo/zenodo-migrator.git/': Could not resolve host: github.com
```
You need to follow the guide here:
https://robinwinslow.uk/2016/06/23/fix-docker-networking-dns/

If still getting problems related to npm try out using different connections instead of your university connection or see some solutions here:

1. http://stackoverflow.com/questions/7559648/is-there-a-way-to-make-npm-install-the-command-to-work-behind-proxy
2. http://stackoverflow.com/questions/25660936/using-npm-behind-corporate-proxy-pac
3. https://github.com/angular/angular-phonecat/issues/235