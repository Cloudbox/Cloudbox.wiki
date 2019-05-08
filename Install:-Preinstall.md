
1. Go into the Cloudbox folder:

    ```bash
    cd ~/cloudbox
    ```

1. To start the install, run the following command:

   ```bash
   sudo ansible-playbook cloudbox.yml --tags preinstall
   ```

   _Note: The system will reboot at the end if the kernel is updated._