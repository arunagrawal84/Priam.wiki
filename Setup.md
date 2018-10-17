## Overview
Priam provides several default implementations (AWS, Configuration, credentials etc). You can use these or choose to create your own.  This document assumes you will be running on AWS. 
Overview of steps:

1. Build the code
1. Set up your auto-scale group (ASG) and spin up instances
1. Install Cassandra and web container (such as tomcat) on your instances.
1. Setup aws credentials and SimpleDB properties
1. Copy `priam-cass-extensions-<version>.jar` into your `$CASS_HOME/lib` directory
1. Add `-javaagent:$CASS_HOME/lib/priam-cass-extensions-<version>.jar` to cassandra's JVM arguments
1. Deploy `Priam.war` in your container

## Getting to build
Checkout the code from git and run:
```text
./gradlew build
```

The gradlew script will pull down all necessary gradle components/infrastructure automatically, then run the build. The Priam project used to directly rely on maven for builds, but was changed in August 2012 to use gradle.

This should create both a jar and a war file for your project. Note that, the default provided log4j.properties assumes tomcat deployment.  Modify this according to your needs.

Priam uses Google Guice. You can override several of the default implementations and bind your implementations in the provided Guice module (see _PriamGuiceModule.java_)

## AWS Auto Scaling Group(ASG) setup
When setting up ASG (http://aws.amazon.com/autoscaling/), using _as-create-auto-scaling-group_, set availability zone to single zone (_--availability-zones_). For high availability, set multiple ASGs with one zone per ASG.

**Choosing ASG name**

Your Cassandra cluster could be spanning multiple ASGs.  Such cases arise when you want to provide HA across zones and to overcome the AWS limitation of load balancing across zones i.e., currently, AWS does not guarantee instances will be balanced across zones if instances are not available in a particular zone.  In such cases, you could create multiple ASGs with each ASG bound to single zone.  

In such cases your ASG name should be suffixed with '-{ZONE}'. Eg: test_cluster-useast1a.

NOTE:  Your cluster name is inferred from your ASG name to fetch Priam properties.

## Web Container setup
Since Priam changes the configuration files for Cassandra and starts/stops the services, the web container it's running in must have execute rights on the script to modify the cassandra.yaml file and execute the */etc/init.d/cassandra* script.

## Providing credentials
The default implementation uses clear text credentials.  To use this provide AWS accessid and secrectkey in -`/etc/awscredential.properties` -- copy and modify from src/main/resources/conf/awscredential.properties.  You can however, override `ICredential` to provide a more secure way of obtaining credentials.  Additionally, ensure your keys do not contain special characters and are not enclosed in quotes of any kind.

There is also support for using Amazon's IAM key profile management.

## IAMCredential
Using IAM Credentials allows you to provide access to the AWS api without storing an AccessKeyId or SecretAccessKey anywhere on the machine. 

1. Modify priam/src/main/java/com/netflix/priam/defaultimpl/PriamGuiceModule.java
```java
// Add this line
import com.netflix.priam.aws.IAMCredential;

public class PriamGuiceModule extends AbstractModule {
    protected void configure() {
        bind(IBackupFileSystem.class).annotatedWith(Names.named("backup")).to(S3FileSystem.class);
        bind(IBackupFileSystem.class).annotatedWith(Names.named("incr_restore")).to(S3FileSystem.class);
        bind(IBackupFileSystem.class).annotatedWith(Names.named("backup_status")).to(S3FileSystem.class);
        .....
        // Add this line 
        bind(ICredential.class).to(IAMCredential.class);
    }
}
```
1. Create a new IAM Role in the AWS console or using the API and make sure it can access EC2, S3, and SimpleDB resources.
1. Assign that role to the auto scaling group.

## S3 Bucket and SimpleDB domains
1. Create an S3 bucket to store your backup files.  The default bucket name used by _PriamConfiguration_ is **cassandra-archive**.
1.  Create the following SimpleDB domains: **InstanceIdentity** & **PriamProperties**. Use _PriamProperties_ to add properties if you want to modify defaults. _InstanceIdentity_ is used by Priam to register nodes.  The SimpleDB domains must be located in the US-East-1 region.


## Configuration and Properties
Priam uses SimpleDB to register nodes as well as read properties.  

To change the default Priam properties, you can create property items in the PriamProperties SimpleDB domain. Each property item is defined by the attributes **appId**, **property** and **value**.  **appId** is set to the ASG name by default.  When using multiple ASGs, the zone suffix is removed.  Refer above for ASG naming convention.  Refer to [[Properties]] for **property** name and default **value** for all property items.

Note that some of the defaults provided by _PriamConfiguration_ are tuned for m1.xlarge instance type.

**PriamStartupAgent and NFSeedProvider**

These are the 2 classes that will be required by Cassandra for starting and fetching token, seeds and other information from Priam. You will need to copy `priam-cass-extensions-<version>.jar` into your `$CASS_HOME/lib` directory, and add `-javaagent:$CASS_HOME/lib/priam-cass-extensions-1.1.15.jar` to cassandra's JVM arguments.

Priam updates cassandra.yaml with _NFSeedProvider_ by default.

**Providing start and stop scripts**

As part of the configuration provide any custom start and stop scripts to Priam via properties.
_PriamConfiguration_ defaults to */etc/init.d/cassandra* script for starting and stopping. 

## Deploying
Copy the jar generated in the build step into the cassandra lib directory.  Deploy the war into your web container.  

**Verification**

To see if Priam has started successfully, you can lookup SimpleDB _InstanceIdentity_ domain for entries for the ASG.  Each entry will have instanceid, hostname, token and other details used by the particular node. 

You can also verify REST API by running:
```text
$curl http://localhost:8080/Priam/REST/v1/cassconfig/get_token
```
This should return the token used by node. Kudos if you reached so far!
Ensure your Cassandra process is up and is using the same token found by running the above command.  