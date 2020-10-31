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
