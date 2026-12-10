DAY 8: ANSIBLE INSTALLATION

OBJECTIVE

Install Ansible version 4.7.0 on the Jump Host using pip3 and make the executable accessible through "/usr/bin".

ENVIRONMENT

Server: Jump Host

Python Version: 3.9.19

pip Version: 21.3.1

Ansible Version: 4.7.0

INSTALLATION

Ansible was installed using the following command:

"sudo pip3 install ansible==4.7.0"

The installation completed successfully, including the required dependencies.

LOCATING THE EXECUTABLE

The following command was used to locate the Ansible executable:

"which ansible"

Output: "/usr/local/bin/ansible"

CREATING A SYMBOLIC LINK

A symbolic link was created to make the Ansible executable accessible through "/usr/bin".

"sudo ln -s /usr/local/bin/ansible /usr/bin/ansible"

VERIFICATION

The installation was verified using the following commands:

"pip3 show ansible | grep Version"

"ls -l /usr/bin/ansible"

"/usr/bin/ansible --version"

The installed Ansible package version was confirmed as 4.7.0, with Ansible Core version 2.11.12.

TECHNICAL KNOWLEDGE GAINED

Ansible: An automation tool used for configuration management and infrastructure automation.

pip3: A Python package manager used to install and manage Python packages.

Symbolic Link: A link that points to another file or executable.

/usr/bin: A standard Linux directory containing executable programs.

Jump Host: A server used as an access point to other servers.

OUTCOME

Successfully installed Ansible 4.7.0 using pip3 and configured a symbolic link under "/usr/bin".

This practical exercise strengthened my understanding of Linux software installation, Python package management, executable paths and configuration management.

LEARNING PROGRESS

Day 8 of 100 Days of DevOps.
