# qubership-nifi 2.9.0 Upgrade Notes

qubership-nifi 2.9.0 includes an upgrade to Apache NiFi 2.12.0, which may affect existing deployments. This document outlines the key upgrade notes to help ensure a smooth transition to the new version.

## Updating Custom Components to Apache NiFi 2.12.0

Refer to recommendations provided on the page [Updating Custom Components to new Apache NiFi version](https://github.com/Netcracker/qubership-nifi/wiki/Updating-Custom-Components-to-new-Apache-NiFi-version) where ${nifi.version} = 2.12.0 and ${nifi-api.version} = 2.12.0

## Property changes in Apache NiFi components

Apache NiFi 2.12.0 brings changes for properties in multiple components.
Full list of changes compared with Apache NiFi 2.10.0 is available on [Apache NiFi 2.12.0 Component Properties Delta](https://github.com/Netcracker/qubership-nifi/wiki/Apache-NiFi-2.12.0-Component-Properties-Delta) page.

NiFi components modified by these changes contain `migrateProperties` method, which can handle migration from old properties to new.
When importing versioned flow from Registry or uploading process group via upload API (`/nifi-api/process-groups/{pgId}/process-groups/upload`) or UI, `migrateProperties` is automatically applied making process group configuration valid, but creating local changes for versioned process groups.
Create APIs (e.g. `/nifi-api/process-groups/${pgId}/controller-services`) do not call `migrateProperties` and input JSON must be adapted to target NiFi version before the call.

## Broken external controller service resolution by name

Since 1.x, Apache NiFi's versioned flows support external controller services and can resolve them by either ID or name.
In Apache NiFi 2.x, this mechanism may not work correctly when a versioned flow is imported from an older export and the migrateProperties method logic is applied to migrate properties. Name-based resolution then fails if the property was migrated (for example, renamed).

### Mitigation options

1. Apply [the update script for 2.x flows](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-flow-2.x) with the `--external-cs` option before importing the versioned flow.
   It looks up external controller services by name on the root PG and updates the IDs inside the versioned flow to match the target Apache NiFi instance.
   If the export contains no external controller services, this step is skipped.
2. Apply [the update script for 2.x flows](https://github.com/Netcracker/qubership-nifi/tree/main/dev/update-scripts-flow-2.x) with the `--properties` option before importing the versioned flow.
   It renames all properties in the versioned flow export, using the source Apache NiFi version (from the export), the target Apache NiFi instance version, and a predefined list of renames between versions.

## Breaking changes in Apache NiFi 2.12.0

### Cluster addresses with TLS

With TLS enabled, Apache NiFi 2.12.0 requires `nifi.cluster.node.address` and `nifi.cluster.load.balance.host` to be DNS hostnames, because it verifies the hostname in the peer certificate.
By default, qubership-nifi sets `nifi.cluster.node.address` to the pod's fully qualified hostname (`hostname -f`), and an empty `nifi.cluster.load.balance.host` falls back to that address, so default deployments need no change.
If you set `NIFI_CLUSTER_ADDRESS` or `NIFI_CLUSTER_LOAD_BALANCE_HOST` to an IP address, replace it with a DNS hostname that the node certificate covers.

## Deprecated features in Apache NiFi 2.12.0

Fine-grained component-level authorization is deprecated for removal, as described in [NIP-39](https://issues.apache.org/jira/browse/NIP-39).
Plan to move access policies from individual components to process groups.