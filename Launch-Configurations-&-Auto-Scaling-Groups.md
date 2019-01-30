# Launch Configurations & Auto Scaling Groups

* Launch configuration must be first created before an auto-scaling group can exist.
* Pre-configuration an EC2 instance without provisioning the EC2 instance.
* Once a Launch configuration is created, the next step is to create the Auto Scaling Group
* Utilise the Elastic Load Balancer, receive traffic from ELB and configure health check type from ELB
  * Health Check Grace Period: length of time auto-scaling waits before checking an instances health status. The grace period begins when an instance comes into service. The default is 300 seconds, Zero = no grace period.
  * Scaling Groups determine instance growth sizes of the group
  * Scaling Groups increase group size based on alarms to increase or decrease group size
  * Add warm-up time after each step i.e. between each instance startup
  * These options can be configured for the increase and decrease of your instance group, the group will grow or shrink depending on the load e.g. on CPU (this is dependent on the execute policy selected for the auto scaling group
  * Configure notifications to mail recipients
  * Once Auto Scaling groups configured (with a Launch Configuration first), the EC2 instances (number in the group size) will be provisioned and launched. Launch configuration options will be applied to all the EC2 instances, e.g. a web application that will be redundant over X number of EC2 instances. All EC2 instances will have the exact same configuration on launch.
  * If you delete an Auto Scaling Group, all the EC2 instances in the group will be shut down and terminated
  * 