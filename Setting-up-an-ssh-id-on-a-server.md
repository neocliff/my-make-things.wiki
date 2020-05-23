Quick and dirty how-to on setting up an ssh ID on a remote machine.

`user@antivenin:~$ ssh-copy-id user@north`
`/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed`
`/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys`
`user@north's password:`
 
`Number of key(s) added: 1`
 
`Now try logging into the machine, with:   "ssh 'user@north'"`
`and check to make sure that only the key(s) you wanted were added.`
 
`user@antivenin:~$ ssh north`
`Welcome to Ubuntu 20.04 LTS (GNU/Linux 5.4.0-26-generic x86_64)`
 
 `* Documentation:  https://help.ubuntu.com`
 `* Management:     https://landscape.canonical.com`
 `* Support:        https://ubuntu.com/advantage`
 
  `System information as of Thu 23 Apr 2020 05:41:10 PM UTC`
 
  `System load:  0.0                Processes:                182`
  `Usage of /:   0.7% of 915.89GB   Users logged in:          0`
  `Memory usage: 2%                 IPv4 address for docker0: 172.17.0.1`
  `Swap usage:   0%                 IPv4 address for eno1:    192.168.0.17`
  `Temperature:  35.0 C`
 
 
`0 updates can be installed immediately.`
`0 of these updates are security updates.`
 
 
`Last login: Thu Apr 23 17:40:03 2020 from 192.168.0.10`
`To run a command as administrator (user "root"), use "sudo <command>".`
`See "man sudo_root" for details.`
 
`user@north:~$`