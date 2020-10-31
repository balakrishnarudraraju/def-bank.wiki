## Business Requirements

* Overhaul the IT design so the bank can provide industry standard services (APIs), which are scalable to the needs of the mobile bank
* It must be possible for the bank providing backend services to offer the same to other mobile only banks as a means of business growth
* Implementation must be resilient and with zero downtime
* Implementation must consider potential variations in security and data handling requirements owing to local regulations and data protection laws

## Architecture Proposal.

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


## Strengths & Drawbacks

Strengths:
1. Shall be able to meet the current and future (for next 10 years) requirements/growth of the enterprise
2. Having followed CI/CD, TDD, BDD approaches, requirement phase to production deployment phase can happen in less time in the long run (though it takes more time at the start)
3. Infrastructure cost can be minimized by utilizing the resources as and when needed.
4. Can manage the systems with zero downtime by following blue/green deployments.
5. Negligible Single Point Of Failures (SPOFs)


Drawbacks:
1. Converting the monolithic to microservices shall be done by system by system or at least not all systems at once.
2. There is a chance of inducing the old way of arranging the modules/systems (follow anti-corruption layer pattern appropriately)
3. Data and code duplication in certain places
4. Having the legacy system wrapped with microservices still might become bottleneck for performance until completely migrated to microservice.
5. Development team might have some hardship at the start to properly understand these approaches and the extra effort need to be put in for automation and different controls.


