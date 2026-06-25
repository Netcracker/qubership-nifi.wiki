# qubership-nifi 2.0.0 Upgrade Notes

qubership-nifi 2.0.0 includes an upgrade to Apache NiFi 2.5.0, which may affect existing deployments. This document outlines the key upgrade notes to help ensure a smooth transition to the new version.

## Notable Changes

- Apache NiFi 2.x requires updates to custom components (processors, controller services, reporting tasks). See the [Updating Custom Components to Apache NiFi 2.5.0](https://github.com/Netcracker/qubership-nifi/wiki/Updating-Custom-Components-to-Apache-NiFi-2.5.0) page for details on how to update custom components.

- Apache NiFi 2.x supports Python-based processors. For this functionality to work, Python must be installed in the Docker image used to run qubership-nifi. See the qubership-nifi Dockerfile for reference.

- A new directory has been added in Apache NiFi 2.x to support Python: `./python_extensions`. It contains Python files used by Python-based processors. Directory path is defined by property `nifi.python.extensions.source.directory.default` in `nifi.properties`. If you plan to use Python-based processors, you may need to mount this directory as a volume in the Docker container.

- The vanilla Apache NiFi 2.x Docker image changes the NAR autoloader directory from `./extensions` to `./nar_extensions`. qubership-nifi image retains `./extensions` to maintain backward compatibility with 1.x version.

- New directories have been added in Apache NiFi 2.x for NAR files and assets loaded via the NiFi API. If you plan to use the NiFi API to load NAR files or assets, you may need to mount these directories as volumes in the Docker container to ensure they persist between restarts. These directories are:
    1. `./nar_repository` - contains NAR files for NiFi extensions loaded via the NiFi API (directory path is defined by property `nifi.nar.persistence.provider.properties.directory` in `nifi.properties`).
    2. `./assets` - contains assets (various files used within flows) loaded via NiFi API (directory path is defined by property `nifi.asset.manager.properties.directory` in `nifi.properties`).

- Apache NiFi 2.x prohibits changing the key used to encrypt sensitive properties. Therefore, `NIFI_NEW_SENSITIVE_KEY` environment variable should not be changed after first deploy. Any change to it would cause an error. `NIFI_PREVIOUS_SENSITIVE_KEY` environment variable is ignored in qubership-nifi 2.x version.

- PrometheusReportingTask is deprecated and removed in NiFi 2.x. See the [Monitoring changes in Apache NiFi 2.x](https://github.com/Netcracker/qubership-nifi/wiki/Monitoring-changes-in-Apache-NiFi-2.x) page for details. Some of the metrics that were used from PrometheusReportingTask are now available in ComponentPrometheusReportingTask.

- Apache NiFi 2.x relies on Jetty 12.x, which by default has `jetty.ssl.sniHostCheck` property set to `true`. As a result, HTTPS liveness and readiness probes set like below:
```
            livenessProbe:
              httpGet:
                path: "/"
                port: web
                scheme: HTTPS
```
will fail with status code = 400. To avoid these errors, you need to add httpHeaders section to probes like below (where `<common-nifi-hostname>` must be replaced with some hostname included in nifi server TLS certificate Subject Alternative Names (SANs) and common for all cluster nodes):
```
            livenessProbe:
              httpGet:
                path: "/"
                port: web
                scheme: HTTPS
                httpHeaders:
                - name: Host
                  value: "<common-nifi-hostname>"
```
See the [Jetty documentation](https://jetty.org/docs/jetty/12/operations-guide/protocols/index.html#ssl-sni) for more details on property `jetty.ssl.sniHostCheck` and its behavior.

- Apache NiFi 2.5.0 and newer allow to start Invalid processors, but only indirectly by starting parent process group or by enabling the controller service with option to start related components. The reasoning for this behavior is explained in [defect NIFI-14999](https://issues.apache.org/jira/browse/NIFI-14999). As a result of this change, after the process group is started invalidCount on it will become 0, although individual processors can still be invalid. If client code relies on invalidCount from the process group, then it need to be captured before starting process group.

## Property changes in Apache NiFi components

Apache NiFi 2.5.0 brings changes for properties in multiple components. Full list of changes compared with Apache NiFi 1.28.1 is available on [Apache NiFi 2.5.0 Component Properties Delta](https://github.com/Netcracker/qubership-nifi/wiki/Apache-NiFi-2.5.0-Component-Properties-Delta) page.

Most NiFi components modified by these changes contain `migrateProperties` method, which can handle migration from old properties to new.
When importing versioned flow from Registry or uploading process group via upload API (`/nifi-api/process-groups/{pgId}/process-groups/upload`) or UI, `migrateProperties` is automatically applied making process group configuration valid, but creating local changes for versioned process groups. Create APIs (e.g. `/nifi-api/process-groups/${pgId}/controller-services`) do not call `migrateProperties` and input JSON must be adapted to target NiFi version before the call.

### Recommendations for process groups

1. If only the latest version must be supported: after upgrade commit all local changes that were applied automatically.
2. If multiple Apache NiFi versions must be supported:
    1. Option 1: adapt to presence of local changes that cannot be reverted, i.e. recreate process group, when upgrade is needed.
    2. Option 2: keep two flow versions. One for Apache NiFi 2.5.0+ and another for older versions.
3. Alternatively, apply [the update script for 2.x flows](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-flow-2.x) with the `--properties` option before importing the versioned flow. The script renames all properties and deletes those that have no complex `migrateProperties` logic. It also deletes `propertyDescriptors` for unset properties that do have complex `migrateProperties` logic. The script eliminates most local changes after import, but not all: some complex logic inside `migrateProperties` may still run and change properties.

Note: property `version` rename to `Version` for TagS3Object processor is not handled by `migrateProperties` method. If it's used in the process group, two versions must be used to support both old and new versions.

### Recommendations for controller services/reporting tasks
1. if only the latest version must be supported: after upgrade export the component and use new version.
2. if multiple Apache NiFi versions must be supported:
    1. Option 1: move controller service into process group, then `migrateProperties` will work for it as for the rest of process group.
    1. Option 2: use [update-scripts-prop-2.x](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-prop-2.x) to update resource export before calling create operation. These scripts cover all renames and deletes for controller service/reporting task properties.
    2. Option 3: keep two resource versions. One for Apache NiFi 2.5.0+ and another for older versions.

## Broken external controller service resolution by name

Since 1.x, Apache NiFi's versioned flows support external controller services and can resolve them by either ID or name.
In Apache NiFi 2.x, this mechanism may not work correctly when a versioned flow is imported from an older export and the migrateProperties method logic is applied to migrate properties. Name-based resolution then fails if the property was migrated (for example, renamed).

### Mitigation options

1. Apply [the update script for 2.x flows](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-flow-2.x) with the `--external-cs` option before importing the versioned flow. It looks up external controller services by name on the root PG and updates the IDs inside the versioned flow to match the target Apache NiFi instance. If the export contains no external controller services, this step is skipped.
2. Apply [the update script for 2.x flows](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-flow-2.x) with the `--properties` option before importing the versioned flow. It renames all properties in the versioned flow export, using the source Apache NiFi version (from the export), the target Apache NiFi instance version, and a predefined list of renames between versions.