The Playground prototype exposes the following APIs

### Home APIs
`/home` 
This is a barebones "hello world" API to test spring routing and rest api handler

### Actuator APIs (Non-public)
These APIs can be used for Monitoring our app, gathering metrics, understanding traffic, or the state of our database, etc. They will not be exposed to the end users but will be internally available to collect useful data.

`/auditevents` lists security audit-related events such as user login/logout. Also, we can filter by principal or type among other fields.

`/beans` returns all available beans in our BeanFactory. Unlike /auditevents, it doesn't support filtering.

`/conditions`, formerly known as /autoconfig, builds a report of conditions around autoconfiguration.

`/configprops` allows us to fetch all @ConfigurationProperties beans.

`/env `returns the current environment properties. Additionally, we can retrieve single properties.

`/flyway` provides details about our Flyway database migrations.

`/health` summarizes the health status of our application.

`/heapdump` builds and returns a heap dump from the JVM used by our application.

`/info` returns general information. It might be custom data, build information or details about the latest commit.

`/liquibase` behaves like /flyway but for Liquibase.

`/logfile` returns ordinary application logs.

`/loggers` enables us to query and modify the logging level of our application.

`/metrics` details metrics of our application. This might include generic metrics as well as custom ones.

`/prometheus` returns metrics like the previous one, but formatted to work with a Prometheus server.

`/scheduledtasks` provides details about every scheduled task within our application.

`/sessions` lists HTTP sessions given we are using Spring Session.

`/shutdown `performs a graceful shutdown of the application.

`/threaddump` dumps the thread information of the underlying JVM.
