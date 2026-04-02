# qubership-nifi 2.5.0 Upgrade Notes

qubership-nifi 2.5.0 includes a Quarkus-based Consul application. The `NIFI_CONSUL_INT_FRAMEWORK` variable was added to select the Consul integration framework (`quarkus` or `spring`). Resource files have been moved to a separate module.

## Quarkus Consul application

A Quarkus-based Consul integration application has been added. Two modes are now supported: `quarkus` (default) and `spring`. In `quarkus` mode, the application requires fewer resources and starts faster.

## CONSUL_URL format difference

When using `spring` mode, `CONSUL_URL` must be in the following format:
```
<host>:<port>
```
In `quarkus` mode, `CONSUL_URL` must include the protocol:
```
<protocol>://<host>:<port>
```

## `NIFI_CONSUL_INT_FRAMEWORK` env variable

The variable specifies the Consul integration framework. The default value is `quarkus`.

The `start_consul_app.sh` startup script reads this variable to determine which Consul application to run. If the script is replaced with a custom version, this variable will have no effect.

## Resource files moved to separate module

Previous versions of the `qubership-consul-util` library (up to `2.4.1`) contained the `logback.xml` and `nifi.properties` template files.
Starting from version `2.5.0`, these files have been moved from `qubership-consul-util` to `qubership-nifi-consul-templates`.

When upgrading an existing Spring Boot-based Consul application to use `qubership-consul-util` version `2.5.0`, the following dependency must be added to your `pom.xml`:
```xml
<dependency>
    <groupId>org.qubership.nifi</groupId>
    <artifactId>qubership-nifi-consul-templates</artifactId>
    <version>2.5.0</version>
</dependency>
```
