## Proposed List of APIs:

Below are the list of APIs proposed for managing accounts and payment area of DEF mobile only bank. These are majorly for the mobile client and to serve majorly for the customer/user. Apart from these, there might be many other APIs needed for internal systems integration and back office, reporting to regulators, compliance etc. 

### Rationale to arrive at these design:
Restful based APIs normally driven by the resource and particular resource will be exposed via GET, PUT, POST, DELETE methods for Read, Update, Create and Delete respectively. But these are one to one mapped for CRUD operations but in the real world user will operate on the resource in many different ways. for example, customer will open an account, bank system put the block on fund transfer due to some compliance reasons etc, all these operations we shall be using the same API, that would be PUT method and /account/{id}. This way there is so much gap between Business requirements explained as part of domain design and the system implemented. Hence, in this proposal, these APIs are designed to be in such a way that these are closer to the domain and maintain the same phrase, keywords so that user explanations and application code will be as close as possible and talk the same (ubiquitous) language.

Example: /account/c/applyForAnAccount

 account - is the aggregate 

 c - denotes 'command'

 applyForAnAccount- action done by the user/customer


This proposal is CQRS ready, if we plan to change the services side components in a way to support CQRS architectural pattern, there will be less impact for the client/consumers of these APIs.

All the 'command' APIs will be supported by HTTP POST method. 'query' APIs will be both GET and POST depends on the data it carries to the service end. 

These APIs shall be exposed to consumers as **http//domain-dot-com/app-name/api/v0.x/account/c/applyForAnAccount** [colon missed after http intentional]

### Org/Bank:

/org/c/createBank

/org/c/changeLicenseNumber

/org/c/changeAddressForBranch

### Customer:

/customer/c/registerCustomer

/customer/c/suspendCustomer

/customer/c/changeAddressForCustomer

/customer/q/showCustomerDetails

### Account:

/account/c/applyForAnAccount

/account/c/approveAnAccount

/account/c/openAnAccount

/account/c/closeAnAccount

/account/c/suspendAnAccount

/account/c/reinstateAnAccount

/account/c/blockForCredits

/account/c/blockForDebits

/account/c/creditAmountToAnAccount

/account/c/debitAmountFromAccount

/account/q/showAccountDetails

/account/q/getAvailableBalance

/account/q/showSummaryOfTodayTxns

/account/q/showDetailsOfTodayTxns

### Payment:

/payment/c/registerPayment

/payment/c/processPayment

/payment/c/holdPayment

/payment/c/releasePayment

/payment/q/getPaymentStatus

/payment/q/listOfPayments


### API Response structure:

{  
   "status": "" //OK - success, FAIL- failure  
   "code" : "" //4 digits number to represent the error code. For successful response, status will be OK, code will be zero (0). for error responses, code shall be filled with a value of 4 digits number. 
   "message" : "" //represents the one line message for success or failure.  
   "data" : "" // successful responses, data returned from the server.  
   "traceId": //server side generated unique number for tracking purpose, timestamp also can be used for the same.  
}
