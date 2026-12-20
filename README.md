# ansible

Fedora Linux installation and automatic configuration:

- [Download Fedora ISO](https://fedoraproject.org/workstation/download/)
- Create bootable USB using "Fedora Media Writer"
- Install Fedora
- Format and configure data disks: using the Gnome utility "Disks", rename data disks to "data1", "data2", etc.
- cd ~
- git clone https://github.com/jacquemv/ansible.git
- cd ansible
- sudo ./install --hostname HOSTNAME
- sudo ./install workstation