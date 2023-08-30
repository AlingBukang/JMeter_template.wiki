### Objective:
_[Define the objective of this performance/load testing activity]_

To measure and evaluate the response time, throughput, and resource utilization of the web application under various load conditions and identify any performance bottlenecks or issues.
 
### Assumptions: 
_[Specify the assumptions; should align with the objective]_

	• We will be consuming API endpoints
	• UI rendering performance testing is out of scope
	• The performance tool will run on a local machine and will target the existing performance shared environment as SUT - list the hardware specs
	• Baseline load has been defined
 
### Scope:
	• Domains/API services
	• Desktop, Web, API
	• Performance tools to use
 
### Parameters:
	• Environment – describe the performance testing environment
		• Load balanced
		• Sufficient test data
	• Load scenarios -
		○ simulate real users load and user flow
			• We could select an existing user/client as our case study/model
		○ Identify high traffic/peak seasons
			• Day/Week/Month/Year
		○ Identify domains or features focus areas
			• Ones that users use during peak times
			• Web, API, etc.
		○ Simulate success and failure rates
			• Purposely fail some transactions to mimic production behaviour
	• Observability tool
		○ Existing tools - ex. InfluxDB, Grafana, Telegraf, Cloudwatch, New Relic, etc.
	• Test execution mode
		○ Single client / distributed
	• Underlying services limitations
		○ Check for: rate limits, scheduled jobs, asynchronous events
	• Test requirements
		○ Example - process x # of service calls an hour on x duration
		 
### Important stats to capture:
	○ Response times
		• Http calls
		• Sql transactions (?)
		• Latency (?)
	○ Apdex
	○ Identify potential bottlenecks 
		• Sql queries, apps integration/flow, load balancing distribution, etc.
	○ Scalability
	○ Failover behaviour
 
### Reports and Observability:
	• Metrics report
		○ test duration, response time, latency, concurrency rate, and response status rate of synchronous and asynchronous transactions
	• Monitoring dashboards
		○ DB
			• Unexpected long running queries
			• Connections/Sessions - verify expected behaviour here
				• Re-use existing session vs new each time
		○ Servers
			• CPU util
			• Mem util
			• App server load distribution
			
	•  JMETER plugin(s) : Performance Monitoring Metrics Collector
	

### Considerations:
	• Network speed / latency
	• Hardware set up - ram, speed, capacity
	• Rate limits
	• Stress testing max load
	• Environment -
		○ Desktop, WebApps, API
		○ Mono server / load balanced
  
### Create a test plan(rough draft):
	○ Load stats
		• Max virtual users
		• Max concurrent processes
		• Max open sockets/threads
		• Duration
		• Load scenario - daily/weekly/monthly/year-end
		• Load phases - define how many virtual users to generate per specified period of time
		• Error rate / rate limits
	○ Granular test requirements
	○ Execution strategy
		• Frequency, scheduled/ad hoc/in CI pipeline
		• Load phase execution
			• Sample execution flow
				○ 1st phase(warm up) - slow ramp-up phase to warm up the backend and other underlying services(some services likes a warm/hot start)
				○ 2nd phase(slow ramp load) - starts with a low-ish load and gradually load up until peak load is reached
				○ 3rd phase(sustain load) - simulate a sustained spike of max load. This phase is meant to stress test the backend to check system's sustainability over a period of time
				○ 4th phase(stress load) - optionally, can be used to check for scalability, failover behaviours
				○ nth phases - succeeding loads are taper loads
	○ Housekeeping - restore DB to previous state
	○ Report generation
	○ Publish metrics
	○ Interpret results - discuss findings with teams