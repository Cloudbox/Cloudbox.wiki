Preinstall will create a user account (if one does not exist), update the kernel (if necessary), make appropriate GRUB edits (if it's a Hetzner system with Intel iGPU support), and install the [[Rclone|Install: Rclone]] binary, as that is needed for setup before the rest of Cloudbox is installed. 

 
1. Go into the Cloudbox folder:

    ```bash
    cd ~/cloudbox
    ```

1. To start the install, run the following command:

   ```bash
   sudo ansible-playbook cloudbox.yml --tags preinstall
   ```

   _Note: The system will reboot at the end if the kernel is updated._