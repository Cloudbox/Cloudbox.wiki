This page is a primer on Ansible Vaul and, as an example, will take you through encrypting your [[settings.yml|Install: Settings]] file as well.


# Introduction

Ansible Vault is a feature of Ansible that allows users to encrypt data with AES 256 cipher. This allows us to secure sensitive data, such as passwords and keys, and have Ansible decrypt them automatically when they are needed.

When an Ansible Playbook is run the encrypted data is decrypted on the fly via a user-supplied password. This password is either provided via a password file or with a prompt.

# Ansible Vault

## Encrypting a File

To encrypt `settings.yml`, follow these steps.

1. Go to the Cloudbox folder:

   ```bash
   cd ~/cloudbox/
   ```

1. Run the following command:

   ```
   ansible-vault encrypt settings.yml
   ```

1. Set a new password at the prompt and confirm:

   ```
   New Vault password:
   Confirm New Vault password:
   ```

1. When finished, you'll get this: 

   ```
   Encryption successful
   ```

1. `settings.yml` will now look like this:

   ```
   $ANSIBLE_VAULT;1.1;AES256
   37616161623331636231363062326436653335616262383066336364303535663864666432373463
   3761383937646235666464323037623737316632323135380a376632323465646133353564636362
   64653965363831363032643534616163356531363531626537396362663335336665373633346132
   6438623434663235360a646132656130616239653837323461643937383264373263356638346634
   37366134356638373666356334373031373364656562316365396164666233336462666139313031
   34333165373838323233363438613938346166353566653933336232633961373062333632333135
   62653834306437616162653361336464353665396164363438383531636661626565663835646462
   30616438323639613162633937386535636136303966323266316638323266316530623532333463
   38363536616235336362333939633464633635303363313663643133626432376363306335383563
   38313530643233636531656461643564396334643865366561383063393362353566363133623833
   66616136303930376162323538633839626264623364373135326332633266623830303730313339
   37356337643232636332383137643235353334643332666531333466613637636263363037653432
   39303236326338393462663863373363383833623762666364623535653734653835336561323531
   64363765363764333634313664613465363735316534643036376536333831303134313735363761
   33653262633864386334343239613631636431653731386366343135613734313662646630313335
   32393464356633653430396164373639306662613834353433613533386633306562633830633235
   33646561356331353561343033663838386435663631363264306263343663333437353661646566
   33333934303965613633373131323034633766383665343133313035666334623537383363656436
   33383438666439393138353333646436653461333064393036666661386335646262646238346536
   65656639366663376430346463643734306162626565336664313636643237383836643631616666
   61376430393766396337633161303430626633643831343336613834316163333338336530396561
   61633462376531653035366364333464386663313239363861343164393336356465386130623035
   39313839386366316663353235333766653162656433613863323333383563633733366161653838
   64343636663362386130326264626166613339373762376632633931386233383861623330653963
   31366639336265663533333934346463613463646132363930633738373962643738373539383239
   34383763316361653365623661306339386430316337393732646638373239336262366465653061
   35363265313836336161636463396136633735336631646261653130646638353162646333316632
   62643361313161303435623232336234346137366638623961323630383734316139386537356365
   37383266316664363363396464373439363735366362383232333062663438623732643438313238
   30643931376535376663663031396536313961623730373339306332306338373233363234303732
   66333663626432363735346266663130356139383131313032653636386537663666333466393763
   62616234383035393836306362366638363535643362336232393561333265633934393463336139
   63306636333264326666626535663265376233613932643432373136333036346434656366386632
   6135323534313634356266343332303934303766303138643232
   ```

## Changing the Password of an Encrypted File

To change the password of `settings.yml`, follow these steps.

1. Go to the Cloudbox folder:

   ```bash
   cd ~/cloudbox/
   ```

1. Run the following command:

   ```
   ansible-vault rekey settings.yml
   ```

1. Type in the current password at the prompt:

   ```
   Vault password:
   ```

1. Type in and confirm a new vault password:

   ```
   New Vault password:
   Confirm New Vault password:
   ```

1. After successful re-encryption, you'll see this:

   ```
   Rekey successful
   ```

## Viewing an Encrypted File

To view the contents of `settings.yml`, follow these steps.

1. Go to the Cloudbox folder:

   ```bash
   cd ~/cloudbox/
   ```

1. Run the following command:

   ```
   ansible-vault vew settings.yml
   ```

1. Type in the password at the prompt:

   ```
   Vault password:
   ```

1. The screen will now show you the contents:

   ```
   ---
   user: seed
   passwd: password123
   domain: testcloudbox.ml
   email: your@email.com
   cloudflare_api_token:
   nzbget:
     downloads: /mnt/local/downloads/nzbget
   rutorrent:
     downloads: /mnt/local/downloads/rutorrent
   plex:
     tag: public
     transcodes: /home/{{user}}/transcodes
   rclone:
     version: latest
   backup:
     tar_dest: /home/{{user}}/Backups
     rsync_dest: rsync://somehost.com/Backups
     rclone_dest: google:/Backups
     keep_local_copy: true
     use_rsync: false
     use_rclone: false
     cron_time: weekly
     cron_state: absent
     pushover_app_token:
     pushover_user_key:
   (END)
   ```

1. When finished viewing, hit <kbd class="platform-all">Q</kbd>.


## Editing an Encrypted File

To edit the contents of `settings.yml`, follow these steps.

1. Go to the Cloudbox folder:

   ```bash
   cd ~/cloudbox/
   ```

1. Run the following command:

   ```
   ansible-vault edit settings.yml
   ```

1. Type in the password at the prompt:

   ```
   Vault password:
   ```

1. This will open the decrypted file in nano.


1. When done editing, save the file: <kbd class="platform-all">Ctrl + X</kbd> <kbd class="platform-all">Y</kbd> <kbd class="platform-all">Enter</kbd>.


## Decrypting an Encrypted File

To decrypt `settings.yml`, follow these steps.

1. Go to the Cloudbox folder:

   ```bash
   cd ~/cloudbox/
   ```

1. Run the following command:

   ```
   ansible-vault decrypt settings.yml
   ```

1. Type in the password at the prompt:

   ```
   Vault password:
   ```

1. When finished, you'll get this: 

   ```
   Decryption successful
   ```


1. `settings.yml` will now look like this:

   ```
   ---
   user: seed
   passwd: password123
   domain: testcloudbox.ml
   email: your@email.com
   cloudflare_api_token:
   nzbget:
     downloads: /mnt/local/downloads/nzbget
   rutorrent:
     downloads: /mnt/local/downloads/rutorrent
   plex:
     tag: public
     transcodes: /home/{{user}}/transcodes
   rclone:
     version: latest
   backup:
     tar_dest: /home/{{user}}/Backups
     rsync_dest: rsync://somehost.com/Backups
     rclone_dest: google:/Backups
     keep_local_copy: true
     use_rsync: false
     use_rclone: false
     cron_time: weekly
     cron_state: absent
     pushover_app_token:
     pushover_user_key:
   ```


# Password Setup

## Password File

Before running commands via Ansible Playbook, a password file will need to be created and it's location setup in `ansible.cfg`. 

_Note: Prompted vault passwords (i.e. `--ask-vault-pass` or `--vault-id @prompt`) will not work with Cloudbox's Ansible playbook._


1. First we need to create a password file. The location and name is up to you.

  ```
  touch ~/.ansible_vault 
  ```

1. Will use an example password of `password321`.

  Command:
  ```
  cat ~/.ansible_vault
  ```
  Output:
  ```
  password321
  ```

## Ansible Config

We will now need to add the location of the password file into `ansible.cfg`, in the format of:

```
vault_password_file=PATH/TO/PASSWORD/FILE
```

Example:

Command:
```
cd ~/cloudbox
cat ansible.cfg
```

Output:
```
[defaults]
inventory = inventories/local
callback_whitelist = profile_tasks
command_warnings = False
retry_files_enabled = False
vault_password_file=/home/seed/.ansible_vault
```


## Encrypt Settings

If you haven't already done so, encrypt the `settings.yml` file. You will not be prompted for a password this time.

Command:
```
ansible-vault encrypt settings.yml
```

Output:
```
Encryption successful
```

## Ansible Playbook

Running `ansible-playbook` tasks, will no longer prompt you for a vault password.

Example:

```
sudo ansible-playbook cloudbox.yml --tags cloudbox
```


