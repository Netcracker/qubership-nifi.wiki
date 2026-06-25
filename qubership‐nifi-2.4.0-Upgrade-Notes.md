# qubership-nifi 2.4.0 Upgrade Notes

qubership-nifi 2.4.0 includes an upgrade to Apache NiFi 2.7.2, which may affect existing deployments. This document outlines the key upgrade notes to help ensure a smooth transition to the new version.

## Updating Custom Components to Apache NiFi 2.7.2

Refer to recommendations provided on the page [Updating Custom Components to Apache NiFi 2.7.2](https://github.com/Netcracker/qubership-nifi/wiki/Updating-Custom-Components-to-Apache-NiFi-2.7.2).

## Property changes in Apache NiFi components

Apache NiFi 2.7.2 brings changes for properties in multiple components. Full list of changes compared with Apache NiFi 2.6.0 is available on [Apache NiFi 2.7.2 Component Properties Delta](https://github.com/Netcracker/qubership-nifi/wiki/Apache-NiFi-2.7.2-Component-Properties-Delta) page.
These changes are done in scope of Epic [NIFI-14863](https://issues.apache.org/jira/browse/NIFI-14863).

NiFi components modified by these changes contain `migrateProperties` method, which can handle migration from old properties to new.
When importing versioned flow from Registry or uploading process group via upload API (`/nifi-api/process-groups/{pgId}/process-groups/upload`) or UI, `migrateProperties` is automatically applied making process group configuration valid, but creating local changes for versioned process groups. Create APIs (e.g. `/nifi-api/process-groups/${pgId}/controller-services`) do not call `migrateProperties` and input JSON must be adapted to target NiFi version before the call.

### Recommendations for process groups

1. if only the latest version must be supported: after upgrade commit all local changes that were applied automatically.
2. if multiple Apache NiFi versions must be supported:
    1. Option 1: adapt to presence of local changes that cannot be reverted, i.e. recreate process group, when upgrade is needed.
    2. Option 2: keep two flow versions. One for Apache NiFi 2.7.2+ and another for older versions.
3. alternatively, apply [update script for 2.x flows](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-flow-2.x) with `--properties` option before importing versioned flow. It renames all properties and deletes properties that do not have complex `migrateProperties` logic, as well as deletes propertyDescriptors for not set properties with complex `migrateProperties` logic. This script eliminates most of local changes after import, but not all of them, some complex logic inside `migrateProperties` may still apply and change properties.

### Recommendations for controller services/reporting tasks
1. if only the latest version must be supported: after upgrade export the component and use new version.
2. if multiple Apache NiFi versions must be supported:
    1. Option 1: move controller service into process group, then `migrateProperties` will work for it as for the rest of process group.
    1. Option 2: use [update-scripts-prop-2.x](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-prop-2.x) to update resource export before calling create operation. These scripts cover all renames and deletes for controller service/reporting task properties, except for two controller services: GCPCredentialsControllerService, StandardS3EncryptionService - where complex migration logic is needed to set up replacing properties. For these two, either option #1 or option #3 must be used.
    2. Option 3: keep two resource versions. One for Apache NiFi 2.7.2+ and another for older versions.