
## 1. Install Dependencies


```bash
curl -s https://cloudbox.rocks/install_dependencies.sh | sudo -H sh

```

  or

```bash
wget -qO- https://cloudbox.rocks/install_dependencies.sh | sudo -H sh
```

**Current Compatible Ansible Version: `2.5.1`**

## 2. Download Cloudbox Project


```bash
git clone http://github.com/cloudbox/cloudbox ~/cloudbox && cd ~/cloudbox
```

## 3. Prep Cloudbox folder

```bash
cp -n ansible.cfg.default ansible.cfg; cp -n settings.yml.default settings.yml; cp -n adv_settings.yml.default adv_settings.yml
```
