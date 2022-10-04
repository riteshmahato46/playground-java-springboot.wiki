# Logging
Logging is made super easy with the Playground prototype. you're ready to go out of the box.

## Usage
Declare a static logger object inside your class

    `private static final Logger Logger = LoggerFactory.getLogger(HomeController.class);`
and use it to log messages anywhere in your class

    `Logger.debug("Log message");`

## Logs location
In the `prod` environment, the logs are written to `/var/log/playground.log` file.
In the `dev`  environment, the logs are written to `/var/log/playground-dev`.
In `test` and local (no env), logs will be written/displayed in the console.

### Details
Playground prototype uses `slf4j` with `logback`. This dependency is not separately injected via `pom.xml` but is a part of the `spring-starter-web` project. For configuration, look at `resources/config/logback-spring.xml`.