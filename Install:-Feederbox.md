
1. Go into the Cloudbox folder:

    ```bash
    cd ~/cloudbox
    ```

1. To start the install, run the following command:

   ```bash
   sudo ansible-playbook cloudbox.yml --tags feederbox
   ```

   _Note: The installer may exit and reboot the system if the kernel is updated during install. If this happens, simply restart the rerun the above command once it's back up._

1. Reboot after install completes (this is especially important the first time):

    ```bash
    sudo reboot
     ```