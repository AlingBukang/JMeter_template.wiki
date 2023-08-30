### Checklist:
	
	Prepare test environment VM
	• verify SUT configuration(app & DB servers), prepare test users, set up monitoring tools
	• if SUT has LB enabled and use InfluxDB, install agent (i.e. Telegraf) for collecting and reporting metrics to all app servers.
	
	Prepare test client VM
	• install JMeter 
	• clone JMeter repo, if needed
		○ copy the user.properties file in {JMeterPath}\bin - see details in repo's 'Test Report' section
		○ Create input data in csv format
	
	Prepare test data
	
	Identity performance metrics
	• Baseline – response time, throughput, contraints
	• Success criteria – testable requirements
	
	Validate Performance test plan and design
	• Review test scenarios taking into account test data availability
