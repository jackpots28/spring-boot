:docs: http://docs.spring.io/spring-boot/docs/1.5.x-SNAPSHOT/reference/htmlsingle/
:maven-docs: http://docs.spring.io/spring-boot/docs/1.5.x-SNAPSHOT/maven-plugin/
:framework-docs: http://docs.spring.io/spring-framework/docs/4.3.x/spring-framework-reference/htmlsingle/

= Spring Boot 1.5.0 Release Notes

== Upgrading from Spring Boot 1.4

=== Deprecations from Spring Boot 1.4
Classes, methods and properties that were deprecated in Spring Boot 1.4 have been removed in this release.
Please ensure that you aren't calling deprecated methods before upgrading.



=== Renamed starters
The following starters that were renamed in Spring Boot 1.4 have now been removed, if you get "unresolved dependency" errors please check that you are pulling in the correctly named starter:

* `spring-boot-starter-ws` -> `spring-boot-starter-web-services`
* `spring-boot-starter-redis` -> `spring-boot-starter-data-redis`


== New and Noteworthy
TIP: Check link:Spring-Boot-1.5-Configuration-Changelog[the configuration changelog] for a complete overview of the changes in configuration.



=== Third-party library upgrades
A number of third party libraries have been upgraded to their latest version.
Updates include ....

Several Maven plugins were also upgraded.


=== Miscellaneous


== Deprecations in Spring Boot 1.5


== Property Renames




---

TODO

Actuator role based security
Actuator not open by default
Mockito 2 support
Upgrades
Autodetect spring.jpa.database from url
Launch script force-stop
Transaction properties
Kafka
Auto-configure @IntegrationComponentScan
InMemoryMetricRepository prefix writer change
CF Support
admin -> actuator role
Cassandra user defined type support
/loggers endpoint
ApplicationStartedEvent -> ApplicationStartingEvent
Maven properties
JMX Loggers MBean
JMXEndpoint support
NamedEndpoint?
Custom Reservoir 7105

Deprecate Remote Shell
Vendor specific flyway 
Gradle 1 support dropped
Exclude test auto-configuration
SerachStrategy.PARENTS - ANSCESTORS
Multiple Main Methods 6496
@DataJdbcTest



- https://github.com/spring-projects/spring-boot/issues/7170#event-826053584
- Devtools exclude default
- Neo4j: `spring.data.neo4j.session.scope` removed and `spring.data.neo4j.open-in-view` added.
- No integration `<artifactId>spring-integration-jmx</artifactId>`
