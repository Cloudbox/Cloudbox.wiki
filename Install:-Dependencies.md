
## 1. Install Dependencies

```
curl -s https://cloudbox.works/dep.sh | sudo -H sh
```

  or

```
wget -qO- https://cloudbox.works/dep.sh | sudo -H sh
```

**Ansible Version Installed: `2.5.8`** 

## 2. Download Cloudbox Repository

```
curl -s https://cloudbox.works/repo.sh | bash >/dev/null 2>&1; cd ~/cloudbox
```

  or

```
wget -qO- https://cloudbox.works/repo.sh | bash >/dev/null 2>&1; cd ~/cloudbox
```

## 3. Set Nano As Your Default Editor

```
if [ $SHELL == '/bin/bash' ]; then DOTFILE='.bashrc'; else DOTFILE='.zshrc'; fi && sed -i '/^[ \t]*export EDITOR=/{h;s/=.*/=nano/};${x;/^$/{s//export EDITOR=nano/;H};x}' $HOME/$DOTFILE && source $HOME/$DOTFILE
```
