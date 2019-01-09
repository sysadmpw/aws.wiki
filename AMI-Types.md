# EBS vs Instance Store
***
You can select your AMI based on:
* Region
* Operating System
* Architecture (32 or 64 bit)
* Launch permissions
* Storage for the root device (root device volume)
* Instance store (EPHEMERAL STORAGE)
* EBS Backed Volumes

All AMI's are categorised as either backed by Amazon EBS or backed by Instance store.

* For EBS volumes: Root device for an instance launched from AMI is an Amazon EBS volume created from Amazon EBS snapshot
* For Instance Store Volumes: The root device for an instance launched from the AMI is an instance store volume created from a template stored in Amazon S3.

***
Exam Tips
- instance store volumes are sometimes called Ephemeral Storage
- Instance store volumes cannot be stopped, if the underlying host fails - you will lose data
- EBS backed instance can be stopped, data will not be lost if instance is stopped
- EBS backed volumes  and Instance store volumes can be rebooted - you will not lose data
- Default, both ROOT volumes will be deleted on termination - with EBS volumes you can tell AWS to keep the root device volume.


