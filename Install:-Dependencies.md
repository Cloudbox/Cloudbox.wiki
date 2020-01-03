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

## Develop (Migrating Instructions Only)
<!--
```
curl -s https://raw.githubusercontent.com/Cloudbox/cb/master/cb_install.sh | sudo -H bash; cd ~/cloudbox
```

or

```
wget -qO- https://raw.githubusercontent.com/Cloudbox/cb/master/cb_install.sh | sudo -H bash; cd ~/cloudbox
```
-->
### 1) Update Ansible

```
sudo pip install 'ansible>=2.8,<2.9'
```

### 2) Cloudbox Folder Backup and CB Scripts Download

```
cd ~/cloudbox
sudo ansible-playbook cloudbox.yml --tags user
```
Cloudbox will now be moved to `/srv/git/cloudbox`.

\* You can remove the backup folder (`~/cloudbox_REMOVE_ME`) if you choose. 

### 3) Cloudbox Folder Symlink Creation

```
cd ~/
cb install user
```
A symlink to `/srv/git/cloudbox` is created at `~/cloudbox`.

\* Need to be out of cloudbox folder for this. 

### 4) CB Script Usage

You can now use `cb install <rolename>` to run roles from anywhere.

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

Do the combined install (vs dep + rep) as that installs the cb scripts as well. 