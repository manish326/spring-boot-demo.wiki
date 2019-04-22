## Spring Boot Main Class

`import org.springframework.boot.SpringApplication;`

`import org.springframework.boot.autoconfigure.SpringBootApplication;`

`@SpringBootApplication(`
		`scanBasePackages={"com.luv2code.springboot.demo.rest"})`

`public class MycoolappApplication {`

	`public static void main(String[] args) {`
		`SpringApplication.run(MycoolappApplication.class, args);`
	`}`
`}`

## @SpringBootApplication

Bootstrap the spring boot application. Composed of following annotation -

**@EnableAutoConfiguration**  
- Enable Spring Boot auto-configuration support.
				
**@ComponentScanning** 
- Enable component scanning of current package. Also recursively scan sub-packages.

**@Configuration** 
- Able to register extra beans with @Bean or import other configuration classes.

## Component Scanning

By default spring boot search all component inside the package/subpackage of main spring boot application class.
If you have different package to search by spring boot, then it must be explictly defined inside @SpringBootApplication

@SpringBootApplication(scanBasePackages={"com.luv2code.springboot.demo.rest"})

## Spring Boot Starter

-A collection of dependencies grouped together. For example spring-boot-starter-web contains

* spring-web
* spring-webmvc
* hibernate-validator
* json
* tomcat

## Spring Boot Devtool

* spring-boot-devtools
* Automatically reflect the changes your application when code is updated. No need to restart.

## Spring Boot Actuator

* spring-boot-starter-actuator
* Expose endpoints to manage and monitor your application
* You easily get DevOps functionality out-of-box
* Endpoints are prefixed with : /actuator

	/health  -- health information about your application

	/info    -- Information about your project

## To expose all actuator endpoints over HTTP
management.endpoints.web.exposure.include=*

## Exclude individual endpoints with a comma separated list
management.endpoints.web.exposure.exclude=health,info

## Get a list of beans
http://localhost:8080/actuator/beans
	
## Applying security to actuator endpoints

-spring-boot-starter-security

## Application properties File

* By default Spring boot reads information from a standard properties file (application.properties)
* Your spring boot app can access properties using @Value

@Value("${coach.name}")

private String coachName;
	
@Value("${team.name}")

private String teamName;

## Configuring the Spring Boot Server
* logging.level.org.springframework=DEBUG
*  logging.level.org.hibernate=TRACE
*  logging.level.com.luv2code=info (set logging level based on package name)

## Log file name
 logging.file=my-crazy-stuff.log
 
## HTTP Server Port
 server.port=7070
 
## Context Path of the Application
 servlet.servlet.context-path=/my-silly-app
 
## default HTTP session time-out
 servlet.servlet.session.timeout=15m
