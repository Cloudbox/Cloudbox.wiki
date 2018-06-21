
1. Go into the Cloudbox folder

    ```bash
    cd ~/cloudbox
    ```

1. Run the following command to start the install:

   ```bash
   sudo ansible-playbook cloudbox.yml --tags feederbox
   ```

1. Reboot after install (this is important):

    ```bash
    sudo reboot
     ```