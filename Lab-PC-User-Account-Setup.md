## Create User Account
Log into the main account with sudo permissions.
Then issue following command to create a new user account.
It will prompt you several settings like display username, password, etc.

```sh
sudo useradd <username>
```

TODO: screenshot of interactive terminal prompt

## Assign User Account to Groups
Now you've got a blank user account. The problem with this is that
you won't be able to install programs or access some hardware
or launch Docker containers, etc. Therefore you'll need to assign
you to following groups with the given command.

```sh
sudo usermod -aG <group> <username>
```

Groups to assign:
- adm
- cdrom
- sudo
- dip
- plugdev
- lpadmin
- lxd
- sambashare
- docker

*Note: You need a reboot to make the changes apply.*

## Validate User Group Assignment
After a reboot, you can log into the account you've just created.
For a quick verification of settings, execute following command.
It will list the groups your user account is assigned to.

```sh
id
```

An example output looks something like this:

```text
uid=<userid>(<username>) gid=<userid>(<username>) groups=<userid>(<username>),4(adm),
24(cdrom),27(sudo),30(dip),46(plugdev),120(lpadmin),132(lxd),133(sambashare),136(docker)
```
