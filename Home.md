`ansible-desktop` provisions your Debian based development machine using [ansible](https://www.ansible.com/).

Read the [[Getting started]] guide for a quick introduction to how the project is structured and how to make your own customizations.

## About 

Below is information about specific customisations I have made to default key bindings etc.

* [[i3]] Window Manager
* [[zsh]] Shell

## VirtualBox

Getting Virtualbox to work took some extra steps, firstly Virtualbox requires kernel modules to be installed, which due to secure boot in ubuntu 16.04 required the modules to be manually signed first. Secondly I had to enable "Intel Virtualization Technology" within the BIOS.