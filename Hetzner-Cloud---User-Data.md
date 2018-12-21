passwd hash: `mkpasswd --method=SHA-512 --rounds=4096`


```yaml
groups:
  - docker

users:
  - name: seed
    sudo: True
    groups: sudo, docker
    ssh_import_id: foobar
    lock_passwd: false
    passwd: $6$rounds=4096$a/9BYJmHI1c0KhYi$zKHWPZzynckUSzS3lLCjpvjhRR.nn.ManqqPDo4OnjFMmXMfAfhopHb8sv9AtsOFQEYu4k4m.eT90HuT2oO.P1
```

or

```yaml
groups:
  - docker

users:
  - name: seed
    sudo: True
    groups: sudo, docker
    ssh_import_id: foobar
    lock_passwd: true
    ssh_authorized_keys:
      - <ssh pub key 1>
```
