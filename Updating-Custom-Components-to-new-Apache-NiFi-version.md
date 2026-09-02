# Updating Custom Components to new Apache NiFi version

This document outlines the steps required to update custom Apache NiFi components (processors, controller services, reporting tasks, etc.) for compatibility with new Apache NiFi version. Placeholders **<nifi.version>**, **<nifi-api.version>** are used to reference relevant nifi version and nifi-api version.

## Dependency Updates

### Update NiFi Version in `pom.xml`

Depending on your configuration, update the NiFi version property and the NiFi API version property or dependencies in your root `pom.xml` file, or in all `pom.xml` files through the project.

For example, if you use properties to manage versions, update the `nifi.version` property:

```xml
<properties>
...
    <nifi.version>${nifi.version}</nifi.version>
...
    <nifi.api.version>${nifi-api.version}</nifi.api.version>
...
</properties> 