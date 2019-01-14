## An End-To-End Tuning Example

### Hardware
We use *m5d.xlarge* instance on AWS, which has 4 CPUs, 16GB RAM, and 150GB local storage SSD. We use local SSD to store the target database data since it does not have IOPS limits compared to EBS. However, you will lose your local data once stop/restart/terminate the instance (more [info](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html)).
We use *Ubuntu Server 16.04 LTS (HVM)* AMI.

### Installation
We choose Postgres 9.6 as the target database, i.e. the database we will tune on the client side. On the server side, we use MySQL to store the website data. We set up both client side and server side on the same machine, since we find that it has little effect on the performance. Follow the instruction on the [Linux Quick Start Wiki](https://github.com/cmu-db/ottertune/wiki/Linux-Quick-Setup) to install the packages on the bare-metal instance.