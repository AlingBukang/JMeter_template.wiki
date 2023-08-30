### Categories:

**Performance** - _a measure of an application, component or service’s ability to respond within a defined period of time._

> Requirement examples:
> - Query service call must respond with 500 milliseconds,
> - A synchronous database request must respond with 1000 milliseconds,
> - A batch process must complete its processing within 60 minutes.
  
**Utilisation**- _Impact of high volumes of transactions on the infrastructure._

> Requirement examples:
> - The app servers shall not exceed X% CPU util while on peak volume and concurrency
> - The DB server shall not exceed X% free memory for an extended period of time(could be garbage collection isn't performing)
 
**Volume**- _the levels of load and concurrency under which the application has to perform while still meeting the response performance requirements_

> Requirement examples:
> - The application must be able to support X concurrent users
> - The DB must be able to support X records
  

***

### Definition of Terms:
* **95th Percentile** - a way to measure response times with a large sample size. This ensures anomalous results were ignored.
* **Resiliency**- recovery from failure
* **Scalability**- support predicted growth via increading the level of load and concurrency
 

***
 
### Summary of Testable Requirements:
- The query service must be able to support X requests per [quantity, i.e. second], and must respond within X ms, at the 95th percentile
- The application servers shall not exceed X% CPU consumption
