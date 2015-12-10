### Log File Location ###

You can change the log file configuration defined in [log4j2.xml](https://github.com/RWTH-i5-IDSG/steve/blob/master/src/main/resources/config/prod/log4j2.xml):
  - You _can_ change the [log directory](https://github.com/RWTH-i5-IDSG/steve/blob/master/src/main/resources/config/prod/log4j2.xml#L10). 
  The default location is `$HOME/logs/steve.log`. A more suitable location might be `/var/log/steve/steve.log` (remember to set directory permissions accordingly)
  - You _can_ change the [log level](https://github.com/RWTH-i5-IDSG/steve/blob/master/src/main/resources/config/prod/log4j2.xml#L32)

### Gzip compression ###

As default, gzip is [enabled](https://github.com/RWTH-i5-IDSG/steve/blob/master/src/main/resources/config/prod/main.properties#L17) to return compressed content. But, if you are running SteVe behind a proxy (like NGINX) that is already handling your compression, you should disable it in SteVe.

### Multiple interfaces ###

If your server has multiple network interfaces, using `0.0.0.0` as the [server host] (https://github.com/RWTH-i5-IDSG/steve/blob/master/src/main/resources/config/prod/main.properties#L16) will make the application listen to all interfaces. But this might have security implications.