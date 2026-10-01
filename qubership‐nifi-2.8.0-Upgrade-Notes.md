# qubership-nifi 2.8.0 Upgrade Notes

qubership-nifi 2.8.0 includes an upgrade to Apache NiFi 2.10.0, which may affect existing deployments. This document outlines the key upgrade notes to help ensure a smooth transition to the new version.

## Updating Custom Components to Apache NiFi 2.10.0

Refer to recommendations provided on the page [Updating Custom Components to Apache NiFi 2.10.0](https://github.com/Netcracker/qubership-nifi/wiki/Updating-Custom-Components-to-Apache-NiFi-2.10.0).

## Property changes in Apache NiFi components

Apache NiFi 2.10.0 brings changes for properties in multiple components. Full list of changes compared with Apache NiFi 2.9.0 is available on [Apache NiFi 2.10.0 Component Properties Delta](https://github.com/Netcracker/qubership-nifi/wiki/Apache-NiFi-2.10.0-Component-Properties-Delta) page.

NiFi components modified by these changes contain `migrateProperties` method, which can handle migration from old properties to new.
When importing versioned flow from Registry or uploading process group via upload API (`/nifi-api/process-groups/{pgId}/process-groups/upload`) or UI, `migrateProperties` is automatically applied making process group configuration valid, but creating local changes for versioned process groups. Create APIs (e.g. `/nifi-api/process-groups/${pgId}/controller-services`) do not call `migrateProperties` and input JSON must be adapted to target NiFi version before the call.

## Broken external controller service resolution by name

Since 1.x, Apache NiFi's versioned flows support external controller services and can resolve them by either ID or name.
In Apache NiFi 2.x, this mechanism may not work correctly when a versioned flow is imported from an older export and the migrateProperties method logic is applied to migrate properties. Name-based resolution then fails if the property was migrated (for example, renamed).

### Mitigation options

1. Apply [the update script for 2.x flows](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-flow-2.x) with the `--external-cs` option before importing the versioned flow. It looks up external controller services by name on the root PG and updates the IDs inside the versioned flow to match the target Apache NiFi instance. If the export contains no external controller services, this step is skipped.
2. Apply [the update script for 2.x flows](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-flow-2.x) with the `--properties` option before importing the versioned flow. It renames all properties in the versioned flow export, using the source Apache NiFi version (from the export), the target Apache NiFi instance version, and a predefined list of renames between versions.

## Restricted Component Authorization removal

Restricted Component Authorization was removed in Apache NiFi 2.10.0. For more details refer to Apache NiFi JIRA issue [NIFI-15845](https://issues.apache.org/jira/browse/NIFI-15845).

Apache NiFi Policies API endpoints still accept resources for restricted components (`/restricted-components/***`).
Existing restricted component policies in authorizations.xml also do not cause any issues on startup or during runtime.
However, most restricted component policies are no longer displayed in UI and cannot be created/modified via UI.
The only exception is option = `regardless of restrictions`, i.e. policy with resource = `/restricted-components`, it's still available and can be created/modified in UI.

## Breaking changes in Apache NiFi API specification

Upgrade to Apache NiFi 2.10.0 brings the following breaking changes for API specification:
1. Removal of restricted components support (declared as deprecated in 2.9.0). Done in [NIFI-15845](https://issues.apache.org/jira/browse/NIFI-15845). Removes `/restricted-components` requirements from method `security` fields in OpenAPI specification. Affected paths:
    - /nifi-api/controller/controller-services
    - /nifi-api/controller/flow-analysis-rules
    - /nifi-api/controller/parameter-providers
    - /nifi-api/controller/reporting-tasks
    - /nifi-api/process-groups/*/controller-services
    - /nifi-api/process-groups/*/processors
    - /nifi-api/process-groups/*/replace-requests
    - /nifi-api/process-groups/*/snippet-instance
    - /nifi-api/versions/revert-requests/process-groups/*
    - /nifi-api/versions/update-requests/process-groups/*
2. Authorization Standardization for Verify Configuration Methods. Done in [NIFI-15875](https://issues.apache.org/jira/browse/NIFI-15875). Mostly replaces Read with Write requirement for resource itself and adds Read access requirement for referenced resources (e.g. referenced controller services) in method `security` fields in OpenAPI specification for APIs used in configuration verification. Affected paths:
    - /nifi-api/controller/flow-analysis-rules/*/config/verification-requests
    - /nifi-api/controller/registry-clients/*/config/verification-requests
    - /nifi-api/controller-services/*/config/verification-requests
    - /nifi-api/parameter-providers/*/config/verification-requests
    - /nifi-api/processors/*/config/verification-requests
    - /nifi-api/reporting-tasks/*/config/verification-requests

## Known issues

Apache NiFi JIRA contains several issues reported for Apache NiFi 2.10.0.
Notable issues are:

1. [NIFI-16043](https://issues.apache.org/jira/browse/NIFI-16043) - Redis optimistic-locking transactions that read a value between WATCH and MULTI fail with "Incorrect number of transaction results; Expected: 3 Actual: 2", which breaks DetectDuplicate and Wait/Notify with the Redis DistributedMapCacheClient. In previous versions it worked fine.