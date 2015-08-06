Configuration properties change between `1.3.0.M2` and `1.3.0.BUILD-SNAPSHOT`

The following keys were **added**:

.New keys in `1.3.0.BUILD-SNAPSHOT`
|======================
|Key  |Default value |Description
|`endpoints.docs.enabled` |`true` |Enable actuator docs endpoint.
|`endpoints.hal.enabled` |`true` |Enable the endpoint.
|`endpoints.links.enabled` |`true` |Enable the endpoint.
|`logging.pattern.console` | |Appender pattern for output to the console.
|`logging.pattern.file` | |Appender pattern for output to the file.
|`management.health.defaults.enabled` |`true` |Enable default health indicators.
|`server.compression.excluded-user-agents` | |
|`server.session.persistent` |`false` |Persist session data between restarts.
|`server.tomcat.accesslog.directory` |`logs` |Directory in which log files are created.
|`server.tomcat.accesslog.enabled` |`false` |Enable access log.
|`server.tomcat.accesslog.pattern` |`common` |Format pattern for access logs.
|`server.tomcat.accesslog.prefix` |`access_log` |Log file name prefix.
|`server.tomcat.accesslog.suffix` |`.log` |Log file name suffix.
|`server.undertow.accesslog.dir` | |Undertow access log directory.
|`server.undertow.accesslog.enabled` |`false` |Enable access log.
|`server.undertow.accesslog.pattern` |`common` |Format pattern for access logs.
|`spring.autoconfigure.exclude` | |Auto-configuration classes to exclude.
|`spring.devtools.restart.additional-paths` | |Additional paths to watch for changes.
|`spring.h2.console.enabled` |`false` |Enable the console.
|`spring.h2.console.path` |`/h2-console` |Path at which the console will be available.
|`spring.jackson.locale` | |Locale used for formatting.
|`spring.jackson.time-zone` | |Time zone used when formatting dates.
|`spring.jms.listener.acknowledge-mode` | |Acknowledge mode of the container.
|`spring.jms.listener.auto-startup` |`true` |Start the container automatically on startup.
|`spring.jms.listener.concurrency` | |Minimum number of concurrent consumers.
|`spring.jms.listener.max-concurrency` | |Maximum number of concurrent consumers.
|`spring.mail.protocol` |`smtp` |Protocol used by the SMTP server.
|`spring.mongodb.embedded.features` | |Comma-separated list of features to enable.
|`spring.mongodb.embedded.version` |`2.6.10` |Version of Mongo to use.
|`spring.rabbitmq.listener.acknowledge-mode` | |Acknowledge mode of container.
|`spring.rabbitmq.listener.auto-startup` |`true` |Start the container automatically on startup.
|`spring.rabbitmq.listener.concurrency` | |Minimum number of consumers.
|`spring.rabbitmq.listener.max-concurrency` | |Maximum number of consumers.
|`spring.rabbitmq.listener.prefetch` | |Number of messages to be handled in a single request.
|`spring.rabbitmq.listener.transaction-size` | |Number of messages to be processed in a transaction.
|`spring.thymeleaf.template-resolver-order` | |Order of the template resolver in the chain.
|======================

The following keys were **removed**:

.Removed keys in `1.3.0.BUILD-SNAPSHOT`
|======================
|Key  |Default value |Description
|`spring.http.gzip.enabled` | |Enable gzip filter support.
|`spring.resources.favicon-locations` | |
|======================