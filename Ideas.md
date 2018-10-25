* extends DSL to have `transaction(READ|WRITE)`
* code with cluster in mind, but not actually consider cluster 
* what happens when closing driver - what happens with active queries?
* think about upgrade to latest bolt driver -> reactive (fork already exists)
* move project to neo4j-contrib
* docs & examples
* use query.log as input -> gatling feeder, potenially reuse exsting code for parsin
    * 2 options: convert query.log to csv and use existing gatling feeder or
    * implement a QueryLogGatlingFeeder



