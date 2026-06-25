# qubership-nifi 2.6.0 Upgrade Notes

qubership-nifi 2.6.0 includes an upgrade to Apache NiFi 2.9.0, which may affect existing deployments. This document outlines the key upgrade notes to help ensure a smooth transition to the new version.

## Updating Custom Components to Apache NiFi 2.9.0

Refer to recommendations provided on the page [Updating Custom Components to Apache NiFi 2.9.0](https://github.com/Netcracker/qubership-nifi/wiki/Updating-Custom-Components-to-Apache-NiFi-2.9.0).

## Property changes in Apache NiFi components

Apache NiFi 2.9.0 brings changes for properties in multiple components. Full list of changes compared with Apache NiFi 2.7.2 is available on [Apache NiFi 2.9.0 Component Properties Delta](https://github.com/Netcracker/qubership-nifi/wiki/Apache-NiFi-2.9.0-Component-Properties-Delta) page.

NiFi components modified by these changes contain `migrateProperties` method, which can handle migration from old properties to new.
When importing versioned flow from Registry or uploading process group via upload API (`/nifi-api/process-groups/{pgId}/process-groups/upload`) or UI, `migrateProperties` is automatically applied making process group configuration valid, but creating local changes for versioned process groups. Create APIs (e.g. `/nifi-api/process-groups/${pgId}/controller-services`) do not call `migrateProperties` and input JSON must be adapted to target NiFi version before the call.

### Recommendations for process groups

1. If only the latest version must be supported: after upgrade commit all local changes that were applied automatically.
2. If multiple Apache NiFi versions must be supported:
    1. Option 1: adapt to presence of local changes that cannot be reverted, i.e. recreate process group, when upgrade is needed.
    2. Option 2: keep two flow versions. One for Apache NiFi 2.9.0+ and another for older versions.
3. Alternatively, apply [the update script for 2.x flows](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-flow-2.x) with the `--properties` option before importing the versioned flow. The script renames all properties and deletes those that have no complex `migrateProperties` logic. It also deletes `propertyDescriptors` for unset properties that do have complex `migrateProperties` logic. The script eliminates most local changes after import, but not all: some complex logic inside `migrateProperties` may still run and change properties.

## Broken external controller service resolution by name

Since 1.x, Apache NiFi's versioned flows support external controller services and can resolve them by either ID or name.
In Apache NiFi 2.x, this mechanism may not work correctly when a versioned flow is imported from an older export and the migrateProperties method logic is applied to migrate properties. Name-based resolution then fails if the property was migrated (for example, renamed).

### Mitigation options

1. Apply [the update script for 2.x flows](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-flow-2.x) with the `--external-cs` option before importing the versioned flow. It looks up external controller services by name on the root PG and updates the IDs inside the versioned flow to match the target Apache NiFi instance. If the export contains no external controller services, this step is skipped.
2. Apply [the update script for 2.x flows](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-flow-2.x) with the `--properties` option before importing the versioned flow. It renames all properties in the versioned flow export, using the source Apache NiFi version (from the export), the target Apache NiFi instance version, and a predefined list of renames between versions.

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
