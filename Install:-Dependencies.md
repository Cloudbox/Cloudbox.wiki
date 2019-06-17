Here you will install the Dependencies and the Download Cloudbox Repository.

You can run the following commands from any path.


_Note: Source for these scripts can be found [here](https://github.com/Cloudbox/cloudbox.github.io/tree/master/scripts)._

# Split

## 1. Install Dependencies

Run the following command:

```
curl -s https://cloudbox.works/scripts/dep.sh | sudo -H sh
```

  or

```
wget -qO- https://cloudbox.works/scripts/dep.sh | sudo -H sh
```

**Ansible Version Installed: `2.5.14`** 

## 2. Download Cloudbox Repository

Run the following command:


```
curl -s https://cloudbox.works/scripts/repo.sh | bash >/dev/null 2>&1; cd ~/cloudbox
```

  or

```
wget -qO- https://cloudbox.works/scripts/repo.sh | bash >/dev/null 2>&1; cd ~/cloudbox
```

Note: If the above command fails, run the following:

```
git clone --recursive https://github.com/cloudbox/cloudbox.git ~/cloudbox; cd ~/cloudbox && cp -n ansible.cfg.default ansible.cfg; cp -n accounts.yml.default accounts.yml; cp -n settings.yml.default settings.yml; cp -n adv_settings.yml.default adv_settings.yml
```

---


# Combined


```
curl -s https://cloudbox.works/scripts/dep.sh | sudo -H sh; curl -s https://cloudbox.works/scripts/repo.sh | bash >/dev/null 2>&1; cd ~/cloudbox
```

or

```
wget -qO- https://cloudbox.works/scripts/dep.sh | sudo -H sh; wget -qO- https://cloudbox.works/scripts/repo.sh | bash >/dev/null 2>&1; cd ~/cloudbox
```