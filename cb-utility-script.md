The Develop branch installs a helper script as `cb`.

This script is intended to provide shortcuts for common tasks.

Currently it can be used to run cloudbox roles an update the cloudbox repo.

```
Usage:
    cb [-h]                Display this help message.
    cb install <package>   Install <package>.
    cb update              Update Cloudbox project folder.
```

Using this script, you can run:
```
cb install SOMETAG
```
instead of:
```
cd ~/cloudbox && sudo ansible-playbook cloudbox.yml --tags SOMETAG
```

Also:
```
cb update
```
instead of:
```
cd ~/cloudbox && git fetch && git reset --hard @{u}
```

You can run this helper from anywhere; you don't have to cd into the cloudbox directory first.