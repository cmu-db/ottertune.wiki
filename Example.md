## An End-To-End Tuning Example

### Hardware
We use *m5d.xlarge* instance on AWS, which has 4 CPUs, 16GB RAM, and 150GB local storage SSD. We use local SSD to store the target database data since it does not have IOPS limits compared to EBS. However, you will lose your local data once stop/restart/terminate the instance (more [info](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html)).