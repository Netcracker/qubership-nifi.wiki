# qubership-nifi 2.7.0 upgrade notes

qubership-nifi 2.7.0 upgrades the JDK to version 25. The base image is
`ghcr.io/netcracker/qubership-java-base:25-alpine-2.3.7`.

## Apache NiFi Kafka 2.6 components

Since version 2.3.2, qubership-nifi ships `nifi-kafka-2-6-nar` (version `2.0.0-M4`) for backward compatibility with
Apache NiFi 1.x.

This NAR contains the controller service `org.apache.nifi.record.sink.kafka.KafkaRecordSink_2_6` and four processors:

1. `org.apache.nifi.processors.kafka.pubsub.PublishKafka_2_6`
2. `org.apache.nifi.processors.kafka.pubsub.PublishKafkaRecord_2_6`
3. `org.apache.nifi.processors.kafka.pubsub.ConsumeKafka_2_6`
4. `org.apache.nifi.processors.kafka.pubsub.ConsumeKafkaRecord_2_6`

All of these components use kafka-clients 2.6.3. That version does not officially support JDK 25, and in some
configurations it fails on JDK 25.

### Known issues

For example, a `ConsumeKafka_2_6` processor with `Security Protocol` set to `SASL_PLAINTEXT` and `SASL Mechanism` set
to `SCRAM-SHA-512` can fail with the following `UnsupportedOperationException`:

```text
org.apache.kafka.common.errors.SaslAuthenticationException: An error: (java.security.PrivilegedActionException: javax.security.sasl.SaslException: User name or extensions could not be obtained [Caused by java.lang.UnsupportedOperationException: getSubject is not supported]) occurred when evaluating SASL token received from the Kafka Broker. Kafka Client will go to AUTHENTICATION_FAILED state.
- Caused by: javax.security.sasl.SaslException: User name or extensions could not be obtained [Caused by java.lang.UnsupportedOperationException: getSubject is not supported]
- Caused by: java.lang.UnsupportedOperationException: getSubject is not supported
```

### Mitigation

Replace the Kafka 2.6 components with `ConsumeKafka`/`PublishKafka` and `Kafka3ConnectionService`, which are part of Apache NiFi 2.x.