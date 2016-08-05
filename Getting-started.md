Before you do anything the best thing to do is clone a fork of this repository.

Please note that running this project is destructive, it will overwrite configuration and install applications, potentially different versions than the ones you already have. Therefore it is recommended to run this against a fresh install of a Debian-based Linux. I am using Ubuntu 16.02. 

Once you have your own forked copy cloned the first place you want to take a look at is [setup.yml](https://github.com/krisleech/ansible-desktop/blob/master/setup.yml), this contains a list of ansible tasks. When you run ansible each of the included tasks is run.

I would suggest you start by commenting out all but the base task and running ansible with:

```
ansible-playbook -K setup.yml
```

Take a look at [tasks/base.yml](https://github.com/krisleech/ansible-desktop/blob/master/tasks/base.yml) and you will see the basic pattern for a task. Each item in the file starts with a name and then uses one of the [core ansible modules](http://docs.ansible.com/ansible/modules_by_category.html) to perform some work, such as installing a package or copying a configuration file.

All configuration files are templates and can use variables set within `vars.yml` and the task yaml file itself.

The ansible [apt module](http://docs.ansible.com/ansible/apt_module.html) lets you install packages using apt-get:

```
- name: Install ectkeeper
  apt: name=etckeeper state=installed
```

This is how most software is installed.

