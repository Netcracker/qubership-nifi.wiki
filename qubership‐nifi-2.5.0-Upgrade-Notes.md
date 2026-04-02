# qubership-nifi 2.5.0 Upgrade Notes

qubership-nifi 2.5.0 includes the quarkus consul app. The `NIFI_CONSUL_INT_FRAMEWORK` variable was added to select the operating mode. Resource files have been moved to a separate module.

## Add quarkus consul app

A quarkus-based Consul integration application has been added. Two consul app modes are now supported. In the `quarkus` mode, the application requires less resources and starts faster.
When using the `quarkus` mode, the CONSUL_URL must be in the following format:
```java
<protocol>://<host>:<port>
```

## NIFI_CONSUL_INT_FRAMEWORK env variable

The variable is used to specify the integration platform for connecting to Consul. The default is `quarkus`.

## Moving resource files for consul app

The logback.xml and nifi.properties templates files have been moved from `qubership-consul-util` to `qubership-nifi-consul-templates`. For the consul app to work correctly in `spring` framework, the following dependencies must be added:
```java
<dependency>
    <groupId>org.qubership.nifi</groupId>
    <artifactId>qubership-consul-util</artifactId>
    <version>2.5.0</version>
</dependency>
<dependency>
    <groupId>org.qubership.nifi</groupId>
    <artifactId>qubership-nifi-consul-templates</artifactId>
    <version>2.5.0</version>
</dependency>
```