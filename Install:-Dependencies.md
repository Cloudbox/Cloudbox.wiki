
## 1. Install Dependencies


```bash
curl -s https://cloudbox.rocks/install_dependencies.sh | sudo -H sh

```

  or

```bash
wget -qO- https://cloudbox.rocks/install_dependencies.sh | sudo -H sh
```

**Current Compatible Ansible Version: `2.5.8`** 

- `2.6.0` probably works too.

## 2. Download Cloudbox Project


```bash
git clone --recursive https://github.com/cloudbox/cloudbox ~/cloudbox; cd ~/cloudbox && cp -n ansible.cfg.default ansible.cfg; cp -n accounts.yml.default accounts.yml; cp -n settings.yml.default settings.yml; cp -n adv_settings.yml.default adv_settings.yml

```
