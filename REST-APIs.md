The Playground prototype exposes the following APIs

### Home APIs
`/home` 
This is a barebones "hello world" API to test spring routing and rest api handler


### Actuator APIs (To be made Non-public)
These APIs can be used for Monitoring our app, gathering metrics, understanding traffic, or the state of our database, etc. They will not be exposed to the end users but will be internally available to collect useful data.

- `/configprops` allows us to fetch all @ConfigurationProperties beans.

- `/env `returns the current environment properties. Additionally, we can retrieve single properties.

- `/health` summarizes the health status of our application.

- `/heapdump` builds and returns a heap dump from the JVM used by our application.

- `/logfile` returns ordinary application logs.

- `/loggers` enables us to query and modify the logging level of our application.

- `/metrics` details metrics of our application. This might include generic metrics as well as custom ones.

- `/prometheus` returns metrics like the previous one, but formatted to work with a Prometheus server.

- `/scheduledtasks` provides details about every scheduled task within our application.

- `/sessions` lists HTTP sessions given we are using Spring Session.

- `/shutdown `performs a graceful shutdown of the application.

- `/threaddump` dumps the thread information of the underlying JVM.
