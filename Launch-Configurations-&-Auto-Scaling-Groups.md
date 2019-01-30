# Launch Configurations & Auto Scaling Groups

* Launch configuration must be first created before an auto-scaling group can exist.
* Pre-configuration an EC2 instance without provisioning the EC2 instance.
* Once a Launch configuratoin is created, the next step is to create the Auto Scaling Group
* Utilise the Elastic Load Balancer, receive traffic from ELB and configure health check type from ELB
* * Health Check Grace Period: length of time auto scaling waits before checking an instances health status. Grace period begins when an instance comes into service. Default is 300 seconds, Zero = no grace period.