# Zuul

Gateway Service Zuul is fully implemented in our application. Zuul is built to enable dynamic routing, monitoring, resiliency and security. It uses a variety of different filters that enable us to quickly apply functionality to our service. These filters help perform functions such as:

* Authentication and Security - identifying authentication requirements for each resource and rejecting requests that do not satisfy them.
* Insights and Monitoring - tracking meaningful data and statistics at the edge in order to give us an accurate view of production.
* Dynamic Routing - dynamically routing requests to different backend clusters as needed.

# Implementation

Add dependencies to the pom.xml like so: 

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-zuul</artifactId>
    <version>1.0.4.RELEASE</version>
</dependency>

Annotate main class with @EnableZuulproxy like so:

@EnableZuulProxy
@EnableEurekaClient
@EnableSwagger2
@SpringBootApplication
public class GatewayServiceApplication {

	public static void main(String[] args) {
		SpringApplication.run(GatewayServiceApplication.class, args);

	}

Configure discovery client in bootstrap.yml like so:

cloud:
    consul:
      discovery:
        prefer-ip-address: true
      host: "localhost"
      port: 8500

Then create a application.yml file like so:

server:
  port: 8765

spring:
  application:
    name: gateway-server

# Endpoints

[GET] - /users/**

Returns all bam users or a particular user, if specified by id.

[GET] - /batches/**

Returns all bam batches or a particular batch, if specified.

[GET] - /calendars/**
Returns all calendars or particular calendar, if specified.

[GET] - /curriculums/**

Returns all curriculums or particular curriculum, if specified.

# Useful Resources:

[Microservice communication](https://dzone.com/articles/microservices-communication-zuul-api-gateway-1)

[Netfilx zuul example](https://howtodoinjava.com/spring-cloud/spring-cloud-api-gateway-zuul/)

[Spring REST with zuul proxy](https://www.baeldung.com/spring-rest-with-zuul-proxy)

