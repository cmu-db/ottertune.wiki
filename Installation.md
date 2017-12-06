## Quick Setup with Vagrant

1. Install Git and Vagrant (if needed).

* [Git download](https://git-scm.com/downloads)
* [Vagrant download](https://www.vagrantup.com/downloads.html)
* [Getting started with Vagrant](https://www.vagrantup.com/intro/getting-started/index.html)

2. Clone the OtterTune repo
    ```sh
    git clone https://github.com/cmu-db/ottertune.git
    ```
3. Initialize the vagrant box
    ```sh
    cd ottertune/server/website/script/installation
    vagrant up
    ```

4. Connect to the vagrant box
    ```sh
    vagrant ssh
    ```

5. Now move on to the [Getting Started](https://github.com/cmu-db/ottertune/wiki/Getting-Started) instructions