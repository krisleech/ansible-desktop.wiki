`ansible-desktop` provisions your Debian based development machine using [ansible](https://www.ansible.com/).

Read the [[Getting started]] guide for a quick introduction to how the project is structured and how to make your own customizations.

The first place you want to take a look at is [setup.yml](https://github.com/krisleech/ansible-desktop/blob/master/setup.yml), this contains a list of ansible tasks. I would suggest you start by commenting out all but the base task and running ansible with:

```
ansible-playbook -K setup.yml
```

Take a look at [tasks/base.yml](https://github.com/krisleech/ansible-desktop/blob/master/tasks/base.yml) and you will see the basic pattern for a task. Each item in the file starts with a name and then uses one of the [core ansible modules](http://docs.ansible.com/ansible/modules_by_category.html) to perform some work, such as installing a package or copying a configuration file.

All configuration files are templates and can use varibles set within `vars.yml` and the task yaml file itself.



## About 

Below is information about specific customisations I have made to default key bindings etc.

* [[i3]] Window Manager
* [[zsh]] Shell