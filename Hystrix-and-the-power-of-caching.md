**Hystrix**
<br>
 Hystrix is Spring Cloud's implementation of circuit breaking. Circuit breaking is a crucial part of microservice architecture. If a service goes offline, circuit breaking will kick in and the api gateway won't even bother sending requests to the endpoints of that service. To elaborate on how circuit-breaking works - when a service is down or an exception is thrown, a fallback method is invoked to avoid a cascading effect where dependent services crash as a result. In this iteration of BAMForce, none of the microservices interact with each other - the only place where circuit breaking is implemented is between Zuul (api gateway) and each respective microservice.

**Caching**
<br>
If this application needs to be scaled up, then caching is something that should probably be looked into. Caching helps improve performance time in response to user actions, which is especially important as you have more traffic and demand placed on your website. Caching is just the process of storing frequently requested data for faster retrieval. Not only can caching improve the application's overall response times, but also circuit-breaking. 

With circuit-breaking, you have the option of implementing fallback methods sending messages or cached services back. Unlike fallback methods with customizable messages, cached services allow users to access more data than they would otherwise be able to, even if that data isn't the most recent or up-to-date. In this sprint, we implemented fallback methods that send back a response with a 503 status code (service unavailable). While such a message is better than an internal server error, cached information relevant to each service would be more ideal.

Memcached and Redis are two available caching systems to consider. While Memcached is preferable when dealing with small and static data like HTML fragments, Redis is really good at counting lists and sets of things - the ability to do key/value to sorted sets is where it is better than Memcached. Redis really shines at counting things like page clicks per sets of pages and then summing those numbers into analytics. 

ElastiCache is one of Amazon's web services that is compatible with both Memcached and Redis. Using ElastiCache makes the process of deploying, operating, and scaling caching services easier.

**TL;DR:** Caching is an essential scaling strategy - it ensures the server sends back a timely response to your user before they decide to go to another website. Additionally, if a microservice is down, having cached versions available makes for a more seamless user experience. In short, implement caching to improve your application's overall user experience.

**Resources:**

_how to implement hystrix:_
<br>
https://thepracticaldeveloper.com/2017/06/27/hystrix-fallback-with-zuul-and-spring-boot/<br>
_comparison of memcached and redis:_
<br>
https://d0.awsstatic.com/whitepapers/performance-at-scale-with-amazon-elasticache.pdf
<br>
https://www.codementor.io/rajeniitd/redis-vs-memcached-be5gg89ts<br>
_overview of msa(microservice architecture):_
<br>
https://wso2.com/whitepapers/microservices-in-practice-key-architectural-concepts-of-an-msa/#12