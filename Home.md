#Jenkins Pipeline using Kafka

The purpose of this wiki page was to demonstrate the complete release management workflow using Jenkins pipelining using Kafka to asynchronously deploy applications to servers in different landscapes. Ansible is used to schedule the deployment to occur at a stipulated time in future. There are several steps involved in accomplishing this.

##Pre-requisites
1. Jenkins 2.0 has already been installed on jenkinshost
2. Ansible has been installed on jenkinshost
3. Kafka server and topics are running on kafkahost
4. Zookeper server is running on installed on zoohost
5. Kafka producer is available on jenkinshost and kafka consumer is available on apphost

##Steps involved in the 