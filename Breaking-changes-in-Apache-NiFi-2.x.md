# Breaking changes in Apache NiFi 2.x

In Apache NiFi 2.x a number of previously deprecated components (processors, controller services and reporting tasks) and features were removed. For some of these components there are alternatives available in 1.x versions, for some others there are no alternatives.

A list of all deprecated components, features and some available alternatives can be found on Apache NiFi wiki page [here](https://cwiki.apache.org/confluence/display/NIFI/Deprecated+Components+and+Features).

## Notable breaking changes

1. Kafka related components (ConsumeKafka_2_6, PublishKafka_2_6, etc.): in Apache NiFi 2.x they are mainly replaced by completely new components, namely ConsumeKafka/PublishKafka + Kafka3ConnectionService. So if you want to support both 1.x and 2.x, it is necessary to create two versions of the flow: one for Apache NiFi 2.x and another for Apache NiFi 1.x.
2. Variables are no longer supported in Apache NiFi 2.x. Parameter Contexts must be used instead. You must migrate all variables from Variables to Parameter Contexts for process groups. It could be done before upgrading to 2.x and then upgrade won't cause any issues.
3. The ConvertJSONToSql processor is not available in Apache NiFi 2.x. You should use RecordReader + PutDatabaseRecord or PutSQLRecord instead. It could be done before upgrading to 2.x and then upgrade won't cause any issues.

## Upgrade Advisor

To identify issues with upgrade to 2.x, [Upgrade Advisor](https://github.com/Netcracker/qubership-nifi/blob/main/dev/upgrade-advisor) was created. Upgrade Advisor is a script that generates a report that lists all deprecated components and features from exported nifi configuration.