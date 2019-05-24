Trellis/Cassandra ships with [Logback](https://logback.qos.ch/) for logging. To enable and configure logging, configure Logback via:
```
-Dorg.jboss.logging.provider=slf4j  -Dlogback.configurationFile=/your/logback/config
```
Because Trellis/Cassandra [lifts `java.util.logging` over SLF4J](https://www.slf4j.org/legacy.html#jul-to-slf4j), any Logback configuration [should use Logback's `LevelChangePropagator`](https://logback.qos.ch/manual/configuration.html#LevelChangePropagator). You can do this in an XML Logback configuration file via:
```
  <contextListener class="ch.qos.logback.classic.jul.LevelChangePropagator"/>
```