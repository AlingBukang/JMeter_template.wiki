
	1. Introduction
	This document lists the test objectives, test requirements, test procedures, and other project management information in performing performance testing on MyApp query service.
	
	
	2. Objectives
		○ To generate a performance baseline from Expert MyApp version 1.0 query service
		○ To perform internal benchmarking on MyApp version 2.0 query service to be compared against the generated baseline
		○ To discover query service bottlenecks for different performance metrics
		○ To identify potential MyApp version 2.0 performance regression issues
		○ To determine MyApp version 2.0 production readiness

	3. Summary of MyApp version 2.0 Testable requirements
		a. MyApp version 2.0 query service must be able to support X requests per second and must respond within X ms, at the 95th percentile
		b. The application and DB servers shall not exceed X% CPU consumption
		c. The application and DB servers shall not exceed X% memory consumption
		d. No significant performance regression issues 

		
	4. Scope
		a. The test will focus on the following applications via the MyApp version 2.0 query service: 
		- MyApp AP, MyApp Web, MyApp Chat
		b. It is a critical requirement that the MyApp version 1.0 and MyApp version 2.0 environments characteristics and configurations are similar except those specifically varied as part of MyApp version 2.0 deliverables
		
	
	Out of Scope
		a. Testing scalability
		b. Testing elasticity
		c. Testing availability
		d. Testing reliability
		e. Testing resiliency


	5. Entry Criteria
	5.1. SUT environment readiness
		a. Describe environment capacity:
			i. App server - App version installed, i.e. MyApp version 1.0, CPU, RAM, load balancer, etc.
			ii. DB server - DB version, CPU, RAM, etc.
		b. Test data
		c. Monitoring - metrics collection agent configured
	
	5.2. Load injector environment readiness
		a. Jmeter installed and configured
		b. Jmeter scripts cloned
		c. Test data in csv format generated
		d. Monitoring tools installed and configured
			§ Monitoring and observability tools options:
				□ InfluxDb, Grafana, Telegraf
				□ Windows performance monitor, Azure AppInsights
				□ PerfMon Jmeter plugin
	5.3. JMeter Test Plan
		By default, the script uses Arrivals Thread Group which focuses on the number of requests rather than users. This can be easily changed to a more fit-for-purpose Jmeter thread type, if needed.
			□ Thread configuration(TBC)
				□ Action to be taken on sample error: CONTINUE
				□ Target Rate(arrivals/second): 
				□ Ramp up Time(seconds): 
				□ Ramp-up Steps Count: 
				□ Hold Target Rate Time(seconds): 
				□ Time Unit: SECONDS
				□ Thread Iteration Limit: 
				□ Concurrency Limit: 
				□ Log Threads Status into File: C:\...\Jmeter_LogStatus.log
				□ Think Time:
	

	6. Failure Criteria:
	 Conditions that will cause the test to fail -
		- During any x-second/minute interval:
			§ Peak average CPU usage > X% - Application and DB servers
			§ Peak average Mem usage > X% - Application and DB servers
			§ Peak average response time > Xms
		- Over the course of the entire test run:
			§ Error rate exceed 0.0X% of all requests
	
	
	7. Approach
		Two similar environments are set up by Devops - one installed with MyApp version 1.0 and the other with MyApp version 2.0. On this setup, performance baselining and performance benchmarking can be done concurrently depending on load injectors availability.
		
		- Baselining
			§ To generate performance baselines
			§ Test will be performed on MyApp version 1.0 environment
		
		- Benchmarking
			§ Performance test metrics from MyApp version 2.0 will be compared against the established baseline
			§ The same test will be performed on MyApp version 2.0 environment


	8. Testing Process, Status Reporting, Final Report
		a. Verify test entry criteria met
		b. Start monitoring tools, metrics collection agents
		c. Open logs for monitoring - application, servers, JMeter
		d. Run Jmeter test script
		e. Gather the following metrics:
			i. Test duration, average response time, latency, concurrency rate, and response status rate under various load levels
			ii. Any application and database errors as reported in the server logs
			iii. Failed request transactions
			iv. Resource utilisation - CPU, Memory, Disk I/O, Network I/O
			v. Observations: load balancing distribution, long running requests, etc.
		f. The following reports will be generated:
			i. Performance tests run
			ii. Performance metrics collected
			iii. Performance errors and status
			iv. Status Summary
			v. Observations
			vi. Recommendations, i.e. additional testing, etc.
		g. The final report will include:
			i. Summary of bugs
			ii. Overall performance assessment
			iii. Recommendations
			
			
	9. Test Deliverables
		a. Test plan
		b. Test scripts/suites
		c. Test run results - baseline and benchmark
		d. Analysis reports against the collected data
		e. Performance related error reports, e.g. failed requests
		f. Final report
