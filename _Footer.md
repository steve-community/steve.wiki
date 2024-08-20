Exception in thread "main" java.lang.ExceptionInInitializerError
        at de.rwth.idsg.steve.Application.<init>(Application.java:40)
        at de.rwth.idsg.steve.Application.main(Application.java:63)
Caused by: java.lang.IllegalArgumentException: The property '127.0.0.1' is not found
        at de.rwth.idsg.steve.utils.PropertiesFileLoader.checkForNullAndEmpty(PropertiesFileLoader.java:190)
        at de.rwth.idsg.steve.utils.PropertiesFileLoader.getString(PropertiesFileLoader.java:69)
        at de.rwth.idsg.steve.SteveConfiguration.<init>(SteveConfiguration.java:75)
        at de.rwth.idsg.steve.SteveConfiguration.<clinit>(SteveConfiguration.java:35)
        ... 2 more