## macOS Quick Setup
- Platform: macOS 10.12+ (64-bit)
- Python3: OtterTune requires Python 3.5+
  ```
  brew update
  brew install python3
  ```
  You can also use virtual environments like [Pipenv & Virtual Environments](http://docs.python-guide.org/en/latest/dev/virtualenvs/#virtualenvironments-ref) to install Python3


#### Clone OtterTune repo
```
git clone https://github.com/cmu-db/ottertune.git
cd ottertune/server/website
```
#### Install MySQL
```
brew install mysql
```
#### Install Rabbitmq
```
brew install rabbitmq
```
The RabbitMQ server scripts are installed into /usr/local/sbin. This is not automatically added to your path, so you may wish to add
```
PATH=$PATH:/usr/local/sbin
```
to your .bash_profile or .profile. The server can then be started with rabbitmq-server.

#### Install the packages
```
brew install -r requirements.txt
```