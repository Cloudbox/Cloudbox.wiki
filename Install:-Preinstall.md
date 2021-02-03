**Preinstall** will do the following:

- create a user account (if one does not exist) and add that to the `sudo` group so that it can run privileged commands.

- update the kernel (if necessary). 

- make appropriate GRUB edits (if it's a Hetzner system with Intel iGPU support)

- install [[Rclone|Install: Rclone]] (as it should be configured before the rest of Cloudbox is installed). 


To run **Preinstall**: 

1. Go into the Cloudbox folder:

   _Note: If you're following the install steps in order, you are already in this directory._

    ```bash
    cd ~/cloudbox
    ```
    <details>
      <summary>Are you running develop branch?</summary>
      <br />

    ```bash
    cd /srv/git/cloudbox
    ```
    </details>

1. To start the install, run the following command:

   ```bash
   sudo ansible-playbook cloudbox.yml --tags preinstall
   ```

   _Note: The system will reboot at the end if the kernel was updated as part of the preinstall process.  The kernel does not always need to be updated, so the system **may not** reboot._
