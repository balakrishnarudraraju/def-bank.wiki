## Business Requirements

* Overhaul the IT design so the bank can provide industry standard services (APIs), which are scalable to the needs of the mobile bank
* It must be possible for the bank providing backend services to offer the same to other mobile only banks as a means of business growth
* Implementation must be resilient and with zero downtime
* Implementation must consider potential variations in security and data handling requirements owing to local regulations and data protection laws

## Enterprise Architecture

Suggesting to transform the whole enterprise architecture from Monolith and legacy systems to Microservice and Modern systems. This shall not be done in all at once type conversion. Proposing to change the whole enterprise architecture components with 2 or 3 transition architectures.

**Transition 1:**
1. Use microservice Architecture and Domain Driven Design (DDD) approaches for any new systems development.
2. Develop the adapter or converters wherever applicable to integrate with old existing systems which cannot be changed to Microservice architecture for now.
3. Have a plan to convert those legacy systems as part of modernization.

**Transition 2:**
1. Plan to have at max of 50:50 share of old and new systems in place and have it running seamlessly.

**Transition 3 (Target Architecture):**
1. Have all the legacy systems converted to modern infrastructure as per the current enterprise architecture standards.



## Technical Architecture

**Design Considerations:**

1. Business Growth/Expansion
2. Multi-tenant/country/lingual/currency
3. Scalable and Resilient
4. Zero downtime
5. Varying security and data handling requirements

As the existing infrastructure and systems are tightly coupled and there is very less chance for making them scalable, proposal is to go with Microservice architecture by following the domain driven design principles. Micro service architectural pattern gives the flexibility to manage the system as many small components and each component/services life cycle shall not impact other much. 

To support expected scalability, these microservices shall be developed using CI/CD practices and deployed using containers. The container orchestration platform gives us the scalability and elasticity to increase/decrease system resources depends on the need. 

These services can be orchestrated/choreographed using concepts like service mesh. Can be secured/consolidated/load balanced using API gateway.

### Security:

**Network level**
* Hardware/Software Firewalls
* Different zones(red,green,blue) depends on the sensitive systems
* Manage the Whitelist/Blacklist of users/systems/partners at various levels of entry channels into the ecosystem.		   
* DMZ marking
* Audit log
* Multi-factor authentication
		 
**Application level**
* WAF/application gateway
* OWASP security standards
* Deny by default
* zero trust between services		   
* certificates (x501, trusted when two systems communicating)
* Service to service - Oauth establishments, JWT, Client-credentials
* Multi-factor authentication  


### Technology Stack/ Platform/Tools

**Application:**
1. Spring Boot
2. Java 11
3. Spring Data JPA
4. Spring Data REST
5. Spring AOP
6. Spring Integration/Apache camel - (different protocol adapter, data conversions, message format conversions)
7. Resilienc4j
8. Lombok 
9. JSR 303 - Validation 
10. Jackson JSON
11. Spring Batch (for background, data processing etc)
12. Apache Kafka
13. Active MQ (for asynchronous behaviour/publish-subscribe/content-routing)
14. OAuth & OpenId (required for authentication and authorization)
15. Swagger with Open API Specification (WAML)
16. SOAP UI/Postman - API testing and automation
17. Flyway - database migrations

**Database:**
1. Oracle
2. Cassandra/Infinispan/Hazelcast/WebsphereXtreamScale/Redis - Caching Solution

**Runtime:**
1. Tomcat/Jetty
2. Docker Container
3. Kubernetes

**Infrastructure:**
1. ELK- grafana - for Log monitoring
2. Promptheous - alterting and notification
3. Openshift Platform (internally uses K8s)
4. IBM API connect (service catalog, authentication, authorization, api monitoring, metrics, API Gateway)

## NFR & Scalable

* Cache at different levels of the system (web level, application level, database level - enterprise cache)
* Following the CQRS & Event Sourcing patterns - give the flexibility to fine tune the system behavior between read & write services and snapshot data availability
* Spin on/off the more instances of services as per the load on the systems
* Consider the security and performance criteria from the very beginning of the system development
* Having asynchronous messaging pattern to reduce the wait time between system 
* Circuit breaker pattern/timeouts/retry patterns to avoid the cascading failures of services.
* Multi tenant/country being maintained at aggregate entity level (for ex: main domain aggregates/entities are tracked with orgId (bankId))


## Strengths & Drawbacks

Strengths:
1. Shall be able to meet the current and future (for next 10 years) requirements/growth of the enterprise
2. Having followed CI/CD, TDD, BDD approaches, requirement phase to production deployment phase can happen in less time in the long run (though it takes more time at the start)
3. Infrastructure cost can be minimized by utilizing the resources as and when needed.
4. Can manage the systems with zero downtime by following blue/green deployments.
5. Negligible Single Point Of Failures (SPOFs)
6. No vendor lock-in for platform selection (can run on-premise, on-cloud, hybrid cloud as well)

Drawbacks:
1. Converting the monolithic to microservices shall be done by system by system or at least not all systems at once.
2. There is a chance of inducing the old way of arranging the modules/systems (follow anti-corruption layer pattern appropriately)
3. Data and code duplication in certain places
4. Compromise on data consistency between systems due to the nature of distribution systems (CAP theorem -as we choose Performance over consistency)
5. Having the legacy system wrapped with microservices still might become bottleneck for performance until completely migrated to microservice.
6. Development team might have some hardship at the start to properly understand these approaches and the extra effort need to be put in for automation and different controls.


