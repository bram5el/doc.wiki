**[How can I test the security of my server?](https://serverfault.com/questions/217021/how-can-i-test-the-security-of-my-server)**

**OS (Linux)**

* Apply updates/security patches including Kernel
* Checksum tool to detect file/permission changes like aide, fcheck, tripwire etc.
* Only enable network services you're actually using (check with netstat -tulpen)
* Sane user definition: who has root access?
* SSH: disable direct root logins
* Hard- or software firewall

**Apache**
* 1
* 2 
* 3
* 4 
* 5


**PHP**

* Use [hardened PHP](http://www.hardened-php.net/suhosin/) (Suhosin)
* Google the web for security best practices in PHP

**MySQL**
* Eiter let it run with Unix sockets or via TCP but only on localhost/your LAN
* Define a root password
* Define restricted users for every different application
  
That's just the pure basics written down in 2 minutes. Theres much more.