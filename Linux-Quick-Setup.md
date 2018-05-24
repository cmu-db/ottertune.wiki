## Linux Quick Setup
- Platform: Ubuntu Linux 16.04+ (64-bit)
- Python3: OtterTune requires Python 3.5+, the default Python3 version of Ubuntu Linux 16.04 is Python 3.5.
If your Python3 version does not meet the requirement, we recommend to use virtual enviroments like [pyenv](https://github.com/pyenv/pyenv) and [virtualenv](https://github.com/pyenv/pyenv-virtualenv) 


#### Clone OtterTune repo
```
git clone https://github.com/cmu-db/ottertune.git
cd ottertune/server/website
```

#### Install the packages
```
sudo apt-get update
sudo apt-get install git python3-pip python3-dev python-mysqldb python3-tk rabbitmq-server libmysqlclient-dev libssl-dev mysql-server
sudo pip3 install -r requirements.txt
```
