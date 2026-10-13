# qubership-nifi 2.7.2 upgrade notes

qubership-nifi 2.7.2 moves the Oracle JDBC driver (ojdbc) out of the NiFi `lib` directory. For background, see
[issue 319](https://github.com/Netcracker/qubership-nifi/issues/319).

## Oracle JDBC driver location

The ojdbc driver files are in `${NIFI_HOME}/ojdbc-lib` instead of `${NIFI_HOME}/lib`. The qubership-nifi Docker image
sets the new `OJDBC_DRIVER_LOCATION` environment variable to the driver files:

```text
/opt/nifi/nifi-current/ojdbc-lib/ojdbc8.jar,/opt/nifi/nifi-current/ojdbc-lib/orai18n.jar
```

A DBCPConnectionPool or HikariCPConnectionPool that uses the Oracle driver must list these files in its Database
Driver Location(s) property. The recommended value is this expression:

```text
${OJDBC_DRIVER_LOCATION:replaceEmpty(${NIFI_HOME:append('/nifi-config-template')})}
```

The expression works on both old and new qubership-nifi versions. On 2.7.2 (or 2.8.6) and later, it resolves to the files in
`OJDBC_DRIVER_LOCATION`. On earlier versions, where the variable is not defined, it resolves to the
`nifi-config-template` directory. That directory exists and contains no JAR files, so the property stays valid, and
the pool loads the driver from `${NIFI_HOME}/lib`, where earlier versions keep it.

If a flow targets only qubership-nifi 2.7.2 (or 2.8.6) and later, you can set Database Driver Location(s) to
`${OJDBC_DRIVER_LOCATION}`.

### Automatic update on startup

On the first startup after the upgrade, qubership-nifi sets Database Driver Location(s) to the expression above on
each DBCPConnectionPool and HikariCPConnectionPool where both of these conditions hold:

- Database Driver Class Name is `oracle.jdbc.OracleDriver` or `oracle.jdbc.driver.OracleDriver`.
- Database Driver Location(s) is empty.

The update skips a pool that already has a driver location, including the old path
`/opt/nifi/nifi-current/lib/ojdbc8.jar`, and a pool that sets the driver class through a parameter or Expression
Language. Set the driver location on these pools by hand.

### Driver class not found error

A pool that uses the Oracle driver and has no Database Driver Location(s) fails to enable. For a DBCPConnectionPool,
NiFi logs this error:

```text
DBCPConnectionPool[id=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx] Failed to invoke @OnEnabled method: org.apache.nifi.processor.exception.ProcessException: JDBC driver class 'oracle.jdbc.OracleDriver' not found.
- Caused by: java.lang.ClassNotFoundException: oracle.jdbc.OracleDriver

org.apache.nifi.processor.exception.ProcessException: JDBC driver class 'oracle.jdbc.OracleDriver' not found.
...
Caused by: java.lang.ClassNotFoundException: oracle.jdbc.OracleDriver
    at java.base/java.net.URLClassLoader.findClass(Unknown Source)
    at java.base/java.lang.ClassLoader.loadClass(Unknown Source)
    at java.base/java.lang.ClassLoader.loadClass(Unknown Source)
...
```

To fix the error, set Database Driver Location(s) on the pool to the expression above and enable the pool again.

### Flows and controller services imported later

The startup update does not apply to a flow or a controller service imported after the first startup. Before you
import an export into qubership-nifi, run
[the Oracle driver location update script](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-ojdbc-location)
on it.