##  Welcome this is a quick HowTo on steps to generate a new kerberos Principal

***

you can use this commands as reference to create user headless keytab for remote connection

all these actions need to be performed with a valid session ticket from Kerberos Admin account

usually . admin@DOMAIN.COM

created principal jdbchive@DOMAIN.COM

kadmin.local -q "addprinc jdbchive"
Authenticating as principal admin/admin@DOMAIN.COM with password.
WARNING: no policy specified for jdbchive@DOMAIN.COM; defaulting to no policy
Enter password for principal "jdbchive@DOMAIN.COM":
Re-enter password for principal "jdbchive@DOMAIN.COM":
Principal "jdbchive@DOMAIN.COM" created.


Etype (skey, tkt): aes256-cts-hmac-sha1-96, aes256-cts-hmac-sha1-96

Etype (skey, tkt): aes256-cts-hmac-sha1-96,
                             aes256-cts-hmac-sha1-96

to write keytab to a file

Create a keytab file for each encryption type you use by using the add_entry command.
For example, run ktutil: add_entry -password -p principal_name -k number -e encryption_type for each encryption type.

The following is an example of creating five keytab files with their proper encryption types:
[root@test5~]#ktutil

ktutil: add_entry -password -p jdbchive@DOMAIN.COM -k 1 -e aes256-cts-hmac-sha1-96
Password for jdbchive@DOMAIN.COM: 

Once you have created the entries for the principal, write to a keytab file.
For example, to write to the vemkd.keytab file, run:
ktutil: wkt /home/jdbchive/jdbchive.keytab 

ktutil
ktutil: add_entry -password -p jdbchive@DOMAIN.COM -k 1 -e aes256-cts-hmac-sha1-96
Password for jdbchive@DOMAIN.COM:
ktutil: wkt /home/jdbchive/jdbchive.keytab
ktutil: quit
[root@HOST~]# ls -la /home/jdbchive/jdbchive.keytab
-rw------- 1 root root 76 Oct 8 01:06 /home/jdbchive/jdbchive.keytab
chown jdbchive /home/jdbchive/jdbchive.keytab