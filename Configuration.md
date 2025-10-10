### Log File Location ###

You can change the log file configuration defined in [log4j2.xml](https://github.com/steve-community/steve/blob/master/src/main/resources/config/prod/log4j2.xml):
  - You _can_ change the [log directory](https://github.com/steve-community/steve/blob/master/src/main/resources/config/prod/log4j2.xml#L10). 
  The default location is `$HOME/logs/steve.log`. A more suitable location might be `/var/log/steve/steve.log` (remember to set directory permissions accordingly)
  - You _can_ change the [log level](https://github.com/steve-community/steve/blob/master/src/main/resources/config/prod/log4j2.xml#L32)
  - You _can_ change the `$HOME` directory at startup with: `java -Duser.home=/another/path`, in this case the *default* log file would be `/another/path/logs/steve.log`.

### Gzip compression ###

As default, gzip is [enabled](https://github.com/steve-community/steve/blob/master/src/main/resources/config/prod/main.properties#L23) to return compressed content. But, if you are running SteVe behind a proxy (like NGINX) that is already handling your compression, you should disable it in SteVe.

### Multiple interfaces ###

If your server has multiple network interfaces, using `0.0.0.0` as the [server host] (https://github.com/steve-community/steve/blob/master/src/main/resources/config/prod/main.properties#L22) will make the application listen to all interfaces. But this might have security implications.

### HTTPS ###

The basic building blocks to use HTTPS with SteVe are already there. You should enable it in the properties file and change the port if you wish. The main part is the keystore path and password, which have to be set. Java Keystore is a "store" that can hold private keys, certificates, etc. You should create one using the Java Keytool. Here is one tutorial: https://www.digitalocean.com/community/tutorials/java-keytool-essentials-working-with-java-keystores

### REST APIs ###

The functionality of some of the Web UIs is offered as REST APIs as well. The API access is protected behind [basic auth](https://en.wikipedia.org/wiki/Basic_access_authentication). So, an HTTP header `Authorization: Basic <credentials>` has to exist in the HTTP call.

The credentials come from the `web_user` database table. An entry similar to the following has to exist:

![db table](https://github.com/user-attachments/assets/00d2fa1d-98ac-4bae-a5f6-ea4c9e3922c1)

While `username` and `password` combination is used to sign in to the Web UIs, `username` and `api_password` combination is relevant for APIs.
Keep in mind that we store [bcrypt](https://en.wikipedia.org/wiki/Bcrypt)-hashed values under `password` and `api_password`.
So, the `<credentials>` part of the header is Base64 encoding of `username `and `api_password` (plain value) joined by a single colon `:`.

Note: If you click on the _APIs_ from the main menu of Web UI, you will be directed to Swagger UI. This page lists all API endpoints and you can make API calls directly from this page within your browser. On the right side, you should see an _Authorize_ button. Upon clicking on it, enter your `username` and `api_password` (the plain value, not the hash of it) in the popup. Afterwards, the calls you will be making from this page will include the correct Auth header with the correct value. The documentation even renders the respective `curl` commands for each endpoint, such as:

![example curl](https://github.com/user-attachments/assets/3b0d4d1e-e257-48e7-bc56-2b6dca1b71c5)

**Examples:**

Retrieve a list of all RFID-Tags:
```
curl -H "Authorization: Basic <credentials>" http://localhost:8080/steve/api/v1/ocppTags
```

Retrieve all transactions of Tag "tag007"
```
curl -H "Authorization: Basic <credentials>" http://localhost:8080/steve/api/v1/transactions?ocppIdTag=tag007
```

Retrieve a list of all transactions in January 2023
```
curl -H "Authorization: Basic <credentials>" "http://localhost:8080/steve/api/v1/transactions?from=2023-01-01T00:00:00&to=2023-02-01T00:00:00&periodType=FROM_TO"
```


The OpenAPI 3 schema can be retrieved at `/manager/v3/api-docs` of a running steve instance. The file is not meant to be human-readable. You can copy/paste its contents to https://editor.swagger.io/ in order to browse the endpoints and their specifications.