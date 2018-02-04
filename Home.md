Welcome to the logstash-output-elasticsearch wiki!

## What's this modification for?

In a customer case, we encountered a performance problem while fetching high volume log data from Kafka and sending to Elasticsearch. The old solution was based on Fluentd, whose plugin was written by CRuby, due to its GIL limitation, it can't leverage multi-core/process capability. We turned to Logstash-based solution (which uses JRuby but not CRuby), and the throughput got great improved (about 10 times than Fluentd).

A side-effect brought by Logstash is: the order of logging fields now are inconsistent with the original message - Logstash's plugins we used will handling the message in such logic: deserializing into Ruby object, filtering data, serializing object to message string. Although all fields are maintained, the order of fields cannot be guaranteed.

After further digging, we decide to "skip" the deserialization/serialization procedure: which might be faster than previous logic.