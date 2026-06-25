# qubership-nifi 2.6.0 Upgrade Notes

qubership-nifi 2.6.0 includes an upgrade to Apache NiFi 2.9.0, which may affect existing deployments. This document outlines the key upgrade notes to help ensure a smooth transition to the new version.

## Updating Custom Components to Apache NiFi 2.9.0

Refer to recommendations provided on the page [Updating Custom Components to Apache NiFi 2.9.0](https://github.com/Netcracker/qubership-nifi/wiki/Updating-Custom-Components-to-Apache-NiFi-2.9.0).

## Property changes in Apache NiFi components

Apache NiFi 2.9.0 brings changes for properties in multiple components. Full list of changes compared with Apache NiFi 2.7.2 is available on [Apache NiFi 2.9.0 Component Properties Delta](https://github.com/Netcracker/qubership-nifi/wiki/Apache-NiFi-2.9.0-Component-Properties-Delta) page.

NiFi components modified by these changes contain `migrateProperties` method, which can handle migration from old properties to new.
When importing versioned flow from Registry or uploading process group via upload API (`/nifi-api/process-groups/{pgId}/process-groups/upload`) or UI, `migrateProperties` is automatically applied making process group configuration valid, but creating local changes for versioned process groups. Create APIs (e.g. `/nifi-api/process-groups/${pgId}/controller-services`) do not call `migrateProperties` and input JSON must be adapted to target NiFi version before the call.

### Recommendations for process groups

1. if only the latest version must be supported: after upgrade commit all local changes that were applied automatically.
2. if multiple Apache NiFi versions must be supported:
    1. Option 1: adapt to presence of local changes that cannot be reverted, i.e. recreate process group, when upgrade is needed.
    2. Option 2: keep two flow versions. One for Apache NiFi 2.9.0+ and another for older versions.
3. alternatively, apply [update script for 2.x flows](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-flow-2.x) with `--properties` option before importing versioned flow. It renames all properties and deletes properties that do not have complex `migrateProperties` logic, as well as deletes propertyDescriptors for not set properties with complex `migrateProperties` logic. This script eliminates most of local changes after import, but not all of them, some complex logic inside `migrateProperties` may still apply and change properties.

## Connector Assets Directory

New directory have been added in Apache NiFi 2.9.0 for Connector's assets loaded via the NiFi API. 
If you plan to create Connectors and use assets in them, you may need to mount new directory 
as volume in the Docker container to ensure they persist between restarts. 

New directory is:
- `./connector_assets` - contains Connector-related assets, i.e. files used by Apache NiFi flows managed by Connectors, loaded via API.
  Directory path is defined by property `nifi.connector.asset.manager.properties.directory`.

## Known issues

Apache NiFi JIRA contains several issues reported for Apache NiFi 2.9.0.
Notable issues are:

1. [NIFI-15840](https://issues.apache.org/jira/browse/NIFI-15840) - ExecuteGroovyScript fails with error, if `Failure Strategy` property is set to `transfer to failure`. In previous versions it worked fine.
2. [NIFI-15841](https://issues.apache.org/jira/browse/NIFI-15841) - commit/revert for parent process group fails, if nested versioned process groups are not committed/reverted first.
3. [NIFI-15863](https://issues.apache.org/jira/browse/NIFI-15863) - edits for component properties, that were migrated, might not reflect as changes in versioned process groups. WA: add some other change to be able to commit changes to registry.
