# Setting up your local environment
##Try an IDE in the cloud
This is the fastest way to get started. We recommend [Cloud 9](https://ide.c9.io/).

When creating a new workspace, copy this url into the "Clone from Git or Mercurial" text box:
git@github.com:MozillaHive/HiveCHI-rwm.git

##Try using [Vagrant](https://www.vagrantup.com/)
You can use Vagrant to create a virtual machine that is preconfigured with all the software and settings you need to to work on this project. This is completely optional, and may not be worthwhile if you already have a Rails development environment mostly set up; however, it may be a good option if you're having trouble setting up your environment.

This Vagrant config was set up using [railsbox](https://railsbox.io/boxes/66312daa6dfc).

####Requirements
You will need VirtualBox, vagrant and ansible to be installed. ansible also requires Python and some Python modules to be installed.

* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* [Vagrant](http://www.vagrantup.com/downloads)
* [Ansible](http://docs.ansible.com/ansible/intro_installation.html#installation) (Mac users: `brew install ansible`)

####Setup

`cd /path/to/rails/project/railsbox/development`

`vagrant up`

vagrant will download the base box and provision it with ansible using your configuration (this will take ~15-20 minutes if this is your first time using vagrant).

Note that vagrant may ask for a sudo password. That's required when you're using NFS for folder synchronization.

Once it's done, you'll be able to login into it using `vagrant ssh` command.
The application is stored in /HiveCHI-rwm directory.

To start the app,

`rails s -b0.0.0.0`

The app can be hit locally on your machine at 192.168.20.50:3000/

##Setting up your environment locally
To contribute without using a cloud IDE or vagrant, you'll need to do the following:
* Install [Git](https://git-scm.com/downloads).
* Install either [RVM](https://rvm.io/rvm/install) or [rbenv](https://github.com/sstephenson/rbenv).
* Install the Bundler gem (`gem install bundler`).
* Install Postgres and configure it so that Rails can connect properly. (The simplest way to install Postgres on OS X is to use [Postgres.app](). You can find detailed configuration instructions in [this Slack post]().)

More detailed setup instructions follow:
