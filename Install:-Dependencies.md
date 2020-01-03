Here you will install the Dependencies and the Download Cloudbox Repository.

_Note: You can run the following commands from any path._

_Note: Source for Master branch scripts can be found [here](https://github.com/Cloudbox/cloudbox.github.io/tree/master/scripts), while the ones for Develop branch can be found [here](https://github.com/Cloudbox/cb/tree/master)._


# Combined

## Master

```
curl -s https://cloudbox.works/scripts/dep.sh | sudo -H sh; curl -s https://cloudbox.works/scripts/repo.sh | bash >/dev/null 2>&1; cd ~/cloudbox
```

or

```
wget -qO- https://cloudbox.works/scripts/dep.sh | sudo -H sh; wget -qO- https://cloudbox.works/scripts/repo.sh | bash >/dev/null 2>&1; cd ~/cloudbox
```

## Develop

```
curl -s https://raw.githubusercontent.com/Cloudbox/cb/master/cb_install.sh | sudo -H bash; cd ~/cloudbox
```

or

```
wget -qO- https://raw.githubusercontent.com/Cloudbox/cb/master/cb_install.sh | sudo -H bash; cd ~/cloudbox
```


---

# Separated

## Master

### 1. Install Dependencies

Run one of the following commands:

```
curl -s https://cloudbox.works/scripts/dep.sh | sudo -H sh
```

  or

```
wget -qO- https://cloudbox.works/scripts/dep.sh | sudo -H sh
```

**Ansible Version Installed: `2.5.14`** 

### 2. Download Cloudbox Repository


Run one the following command:

```
curl -s https://cloudbox.works/scripts/repo.sh | bash >/dev/null 2>&1; cd ~/cloudbox
```
  or

```
wget -qO- https://cloudbox.works/scripts/repo.sh | bash >/dev/null 2>&1; cd ~/cloudbox
```

Note: If the above command fails, run the following:

```
git clone --recursive https://github.com/cloudbox/cloudbox.git ~/cloudbox; cd ~/cloudbox && cp -n defaults/ansible.cfg.default ansible.cfg; cp -n defaults/accounts.yml.default accounts.yml; cp -n defaults/settings.yml.default settings.yml; cp -n defaults/adv_settings.yml.default adv_settings.yml
```

## Develop

### 1. Install Dependencies

Run one of the following commands:

```
curl -s https://raw.githubusercontent.com/Cloudbox/cb/master/cb_dep.sh | sudo -H bash
```

or

```
wget -qO- https://raw.githubusercontent.com/Cloudbox/cb/master/cb_dep.sh | sudo -H bash
```

**Ansible Version Installed: `2.8.x`** 

### 2. Download Cloudbox Repository

Run one the following command:

```
curl -s https://raw.githubusercontent.com/Cloudbox/cb/master/cb_repo.sh; cd ~/cloudbox
```
or
```
wget -qO- https://raw.githubusercontent.com/Cloudbox/cb/master/cb_repo.sh; cd ~/cloudbox
```

Note: If the above command fails, run the following:

```
git clone --recursive  --branch develop https://github.com/cloudbox/cloudbox.git ~/cloudbox; cd ~/cloudbox && cp -n defaults/ansible.cfg.default ansible.cfg; cp -n defaults/accounts.yml.default accounts.yml; cp -n defaults/settings.yml.default settings.yml; cp -n defaults/adv_settings.yml.default adv_settings.yml
```