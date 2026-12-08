# Hardening an Operating System and Services

Securing your Linux environment demands more than just traditional user permissions. That’s where Linux Security Modules (LSMs) like AppArmor and SELinux come in. Both implement Mandatory Access Control (MAC), but they differ in how they enforce policies and how complex they are to manage.

- AppArmor is a LSM that applies MAC by using path-based rules. It uses profiles to define what individual programs can access.

- SELinux is other LMS that enforce MAC by using label-based model to restrict the actions that users and programs can perform. It uses a comprehensive security model based on security labels and a rich policy language.

## Ex1: Secure configuration with SELinux and AppArmor

a. Install and verify SELinux and AppArmor.

 - Identify host OS: `cat /etc/os-release`

 - Install AppArmor

 ```bash
 sudo apt update
 sudo apt install apparmor apparmor-utils apparmor-profiles apparmor-profiles-extra
 ```
 
 - Install SELinux

 ```bash
 sudo apt install policycoreutils selinux-basics selinux-utils selinux-policy-default auditd
 ```

 - Check which LMSs the kernel has loaded

 ```bash
 cat /sys/kernel/security/lsm
 ```
    
 - Verify AppArmor status

 ```bash
 sudo aa-status
 ```
    
 - Verify SELinux status

 ```bash
 sestatus
 getenforce
 ```

 - Disable AppArmor

 ```bash
 sudo systemctl disable apparmor
 ```

 - Activate SELinux (AppArmor will be down)

 ```bash
 sudo selinux-activate
 sudo reboot
 ```

 - From SELinux back to AppArmor

 ```bash
 sudo nano /etc/default/grub
 #Remove security=selinux selinux=1 from GRUB_CMDLINE_LINUX
 sudo update-grub
 sudo systemctl enable apparmor
 sudo reboot
 ```

b. Configure SELinux in permissive mode and apply policies in Apache.

 - Make it permanent in the config file:cat 

 ```bash
 sudo sed -i 's/^SELINUX=.*/SELINUX=permissive/' /etc/selinux/config
 grep ^SELINUX /etc/selinux/config
 ```

 - Apply it now without rebooting:

 ```bash
 sudo setenforce 0
 getenforce
 sestatus
 ```

 - Install apache

 ```bash
 sudo apt install apache2 curl policycoreutils-python-utils
 ```
 
 - Make sure the Apache files have the right SELinux labels, then restart it:

 ```bash
 sudo restorecon -Rv /usr/sbin/apache2 /etc/apache2 /var/www /var/log/apache2
 sudo systemctl restart apache2
 ```

 - Verify apache service:

 ```bash
 ps -eZ | grep apache2
 ```

d. Verify and adjust the configuration.

- Verifications for SELinux:

 - Create a file in your home folder and move it into the web root.
 - mv keeps the original label, so the file arrives with the wrong one:

 ```bash
 echo "<h1>SELinux demo</h1>" > ~/act1.html
 sudo mv ~/act1.html /var/www/html/
 ls -Z /var/www/html/act1.html
 ```

 - Request the page:

 ```bash
 sudo load_policy #if policies are not triggered
 curl http://localhost/act1.html
 sudo ausearch -m AVC -ts recent | grep act1.html
 ```

 - Explain the denial

 ```bash
 sudo ausearch -m AVC -ts recent | grep act1.html | audit2why
 ```

 - Fix the label:

 ```bash
 sudo restorecon -v /var/www/html/act1.html
 ls -Z /var/www/html/act1.html
 ```

 - Verify the label correction:

 ```bash
 sudo load_policy
 curl http://localhost/act1.html
 sudo ausearch -m AVC -ts recent | grep act1.html
 ```

 > The real problem was a wrong label, not a missing permission. So the right fix is to correct the label, not to relax the policy.

c. Configure AppArmor profiles to apply policies in Apache.

 - Switch from SELinux to AppArmor:

 ```bash
 sudo nano /etc/default/grub
 #Remove security=selinux selinux=1 from GRUB_CMDLINE_LINUX
 sudo update-grub
 sudo systemctl enable apparmor
 cat /sys/kernel/security/lsm
 sudo reboot
 ```

 - After restart: `cat /sys/kernel/security/lsm`

 - Verify AppArmor status and existing apaches profile:

 ```bash
 sudo aa-status | head -3
 ls /etc/apparmor.d/ | grep -i apache
 sudo aa-status | grep -i apache 
 ```

 - Create AppArmor profile

 ```bash
 sudo tee /etc/apparmor.d/usr.sbin.apache2 > /dev/null <<'EOF'
 abi <abi/3.0>,
 include <tunables/global>
 
 profile apache2-demo /usr/sbin/apache2 flags=(complain) {
   include <abstractions/base>
   include <abstractions/nameservice>
   include <abstractions/openssl>
 
   capability net_bind_service,
   capability setuid,
   capability setgid,
   capability kill,
 
   network inet stream,
   network inet6 stream,
 
   signal (receive) peer=unconfined,
   signal (send, receive) peer=apache2-demo,
 
   # Apache binary, modules and config
   /usr/sbin/apache2                 mr,
   /usr/lib/apache2/modules/*.so     mr,
   /etc/apache2/**                   r,
   /etc/mime.types                   r,
   /usr/share/apache2/**             r,
 
   # Runtime and logs
   /{,var/}run/apache2/**            rwk,
   /{,var/}run/lock/apache2/**       rwk,
   /var/log/apache2/*                w,
 
   # Web content: ONLY this path is allowed
   /var/www/html/                    r,
   /var/www/html/**                  r,
 }
 EOF
 ```

 - Load the profile. A running process only picks up a profile when it starts.

 ```bash
 sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.apache2
 ```

 - Restart apache2

 ```bash
 sudo systemctl restart apache2
 ```

d. Verify and adjust the configuration.

 - Verify applied profile:

 ```bash
 $ sudo aa-status | grep -A2 complain
 19 profiles are in complain mode.
    /usr/bin/irssi
    apache2-demo
 --
 3 processes are in complain mode.
    /usr/sbin/apache2 (3391) apache2-demo
    /usr/sbin/apache2 (3393) apache2-demo
 ```

 - Test1 AppArmor without result. The file is under the allowed path /var/www/html/**, so it doesn't matter where it came from:

 ```bash
 sudo rm -f /var/www/html/act1.html
 echo "<h1>AppArmor demo</h1>" > ~/act1.html
 sudo mv ~/act1.html /var/www/html/
 curl http://localhost/act1.html
 sudo ausearch -m AVC -ts recent | grep apparmor | grep act1.html
 ```

 - Test2 AppArmor with result. Serve a page from /srv/act1, which isn't in the profile:
 
 ```bash
 sudo mkdir -p /srv/act1
 echo "<h1>AppArmor demo - outside profile</h1>" | sudo tee /srv/act1/act1.html
 
 sudo tee /etc/apache2/conf-available/act1.conf > /dev/null <<'EOF'
 Alias /act1 /srv/act1
 <Directory /srv/act1>
     Require all granted
 </Directory>
 EOF
 
 sudo a2enconf act1
 sudo systemctl reload apache2
 
 curl http://localhost/act1/act1.html
 sudo ausearch -m AVC -ts recent | grep apparmor | grep act1
 ```

- Fix: allow the path in the profile

 ```bash
 sudo sed -i 's|^  /var/www/html/\*\*.*|&\n  /srv/act1/**                      r,|' /etc/apparmor.d/usr.sbin.apache2
 grep srv /etc/apparmor.d/usr.sbin.apache2
 sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.apache2
 curl http://localhost/act1/act1.html
 ```

## Ex2: Security policies configuration with Firewalld/UFW (SSH)

a. Install and Verify Firewalld. 

 ```bash
 sudo apt install ufw openssh-server
 ufw version                          # ufw 0.36.1
 sudo systemctl status ufw            # active (exited): only loads the rules at boot
 sudo ufw status verbose              # Status: inactive
 grep ENABLED /etc/ufw/ufw.conf       # ENABLED=no
 ```
 
b. Configure zones or services.

 ```bash
 sudo ufw app list                    # Apache, Apache Full, Apache Secure, OpenSSH
 sudo ufw app info "Apache"           # 80/tcp
 sudo ufw app info "Apache Full"      # 80,443/tcp
 sudo ufw app info "OpenSSH"          # 22/tcp
 sudo ufw default deny incoming
 sudo ufw default allow outgoing
 ```
  
c. Apply firewall rules.

 ```bash
 sudo ufw limit OpenSSH               # allow SSH, with rate limiting
 sudo ufw allow "Apache"              # allow HTTP (80)
 sudo ufw logging on
 sudo ufw enable
 sudo ufw status verbose              # Status: active, 4 rules (IPv4 + IPv6)
 hostname -I                          # 192.168.75.134
 ```

 - Tests from the host (192.168.75.1):

 ```bash
 curl -I http://192.168.75.134/act1.html          # HTTP/1.1 200 OK
 ssh test@192.168.75.134                          # password prompt
 curl -I --max-time 5 https://192.168.75.134      # Connection timed out (443 blocked)
 ```

 - Evidence on the VM:

 ```bash
 sudo grep 'UFW BLOCK' /var/log/ufw.log | grep 'DPT=443' | tail -3
 ```
  
d. Verify and adjust configurations.

 - Adjustment 1: block HTTP by removing the Apache rules

 ```bash
 sudo ufw status numbered
 sudo ufw delete 4                    # Apache (v6)
 sudo ufw delete 2                    # Apache
 # Host: curl -I http://192.168.75.134/act1.html → Connection timed out
 ```

 - Adjustment 2: allow HTTP only from the local network
 
 ```bash
 sudo ufw allow from 192.168.75.0/24 to any app Apache
 sudo ufw status numbered
 # Host: curl -I http://192.168.75.134/act1.html → HTTP/1.1 200 OK
 ```

 - Adjustment 3: check the SSH rate limit (from the Windows host)

 ```bash
 for /L %i in (1,1,8) do ssh -o ConnectTimeout=3 -o BatchMode=yes test@192.168.75.134 exit
 # Attempts 1–5: Permission denied; attempts 6–8: Connection timed out

 sudo grep 'UFW LIMIT BLOCK' /var/log/ufw.log | tail -3
 ```

- Final verification:

 ```bash
 sudo ufw status verbose
 sudo iptables -S ufw-user-input      # kernel rules: recent --hitcount 6 --seconds 30 (SSH),
                                         # -s 192.168.75.0/24 --dport 80 -j ACCEPT (Apache)
 ```

## Ex3: Security policies configuration for a DB Server (MySQL) with SELinux

    a. Install and Verify MySQL. 

    b. Configure SELinux polciies to MySQL. 

    c. Implement policies and verify their operation. 

    d. Simulate an unauthorized access attempt and check the logs. 

## Ex4: Security policy configuration for a Files Server (Samba) with AppArmor

    a. Install and Verify Samba. 

    b. Create and Apply AppArmor Profiles for Samba

    c. Modify and reinforce profiles. 

    d. Check and adjust settings. 

## Ex5: Security policies configuration for an Email Server (Postfix) with SELinux

    a. Install and Verify Postfix. 

    b. Configure SELinux polciies to Postfix. 

    c. Implement policies and verify their operation. 

    d. Simulate an unauthorized access attempt and check the logs. 

## Ex6: SELinux vs. AppArmor

    a. Explain in detail the main differences between implementing access controls with SELinux and with AppArmor.

## Ex7: Security policies configuration with Fail2Ban

a. Install and Verify Fail2Ban.

 - Install fail2ban and verify the version and status:

 ```bash
 sudo apt install fail2ban
 fail2ban-client -V
 sudo systemctl status fail2ban
 ```

 - After installation the service was `inactive (dead)` and `disabled`, so it has to be started and enabled at boot:

 ```bash
 sudo systemctl enable --now fail2ban
 sudo systemctl status fail2ban
 sudo fail2ban-client version
 ```

b. Configure a local jail to protect SSH.

 - Review the existing jails and Ubuntu's default config:

 ```bash
 sudo fail2ban-client status
 cat /etc/fail2ban/jail.d/defaults-debian.conf
 ```
  - Expected output:

  ```text
  Status
  |- Number of jail:      1
  `- Jail list:   sshd
 
  [sshd]
  enabled = true
  ```

 - Create the local jail. `jail.local` overrides `jail.conf` and `jail.d/*.conf`; `jail.conf` itself is not edited because package updates overwrite it:

 ```bash
 sudo tee /etc/fail2ban/jail.local > /dev/null <<'EOF'
 [DEFAULT]
 ignoreip = 127.0.0.1/8 ::1
 bantime  = 10m
 findtime = 10m
 maxretry = 3
 
 [sshd]
 enabled  = true
 port     = ssh
 filter   = sshd
 logpath  = %(sshd_log)s
 backend  = %(sshd_backend)s
 maxretry = 3
 findtime = 10m
 bantime  = 10m
 action   = ufw[application=OpenSSH, blocktype=reject]
 EOF
 ```

 | Setting | Meaning |
 |---|---|
 | `maxretry` / `findtime` / `bantime` | 3 failures within 10 minutes → ban for 10 minutes |
 | `ignoreip` | Addresses that are never banned (localhost only) |
 | `action = ufw[...]` | Ban by adding a UFW `REJECT` rule for the SSH port only |

c. Apply and verify configurations. 

 - Test the config and restart:

 ```bash
 cat /etc/fail2ban/jail.local
 sudo fail2ban-client -t
 sudo systemctl restart fail2ban
 sudo systemctl status fail2ban --no-pager
 ```

 - Check the settings the running server uses:

 ```bash
 sudo fail2ban-client status sshd
 sudo fail2ban-client get sshd maxretry     # 3
 sudo fail2ban-client get sshd findtime     # 600
 sudo fail2ban-client get sshd bantime      # 600
 sudo fail2ban-client get sshd logpath      # /var/log/auth.log
 sudo fail2ban-client get sshd actions      # ufw
 sudo grep -E 'Jail|ufw|maxRetry' /var/log/fail2ban.log | tail -10
 ```

  - Expected output:

  ```text
  08:44:48 [7563]: INFO    maxRetry: 5            ← Ubuntu default
  08:44:48 [7563]: INFO    Jail 'sshd' started
  08:53:00 [7563]: INFO    Jail 'sshd' stopped
  08:53:01 [7868]: INFO    maxRetry: 3            ← jail.local
  08:53:01 [7868]: INFO    Jail 'sshd' started
  ```

d. Simulate attacks to verify Fail2Ban operation.

 - On the VM, follow the Fail2Ban log before starting the attack:

 ```bash
 sudo tail -f /var/log/fail2ban.log
 ```

 - From the host: connect and type a wrong password 3 times.

 ```text
 ssh test@192.168.75.134
 test@192.168.75.134's password:
 Permission denied, please try again.
 test@192.168.75.134's password:
 Permission denied, please try again.
 test@192.168.75.134's password:
 test@192.168.75.134: Permission denied (publickey,password).
 ```

  - Expected output: Fail2Ban detects the failures and bans the host:

  ```text
  [sshd] Found 192.168.75.1 - ...
  [sshd] Found 192.168.75.1 - ...
  [sshd] Found 192.168.75.1 - ...
  NOTICE  [sshd] Ban 192.168.75.1
  ```

 - A new SSH connection from the host is refused:

 ```bash
 ssh test@192.168.75.134
 ssh: connect to host 192.168.75.134 port 22: Connection refused
 ```

 - Check the ban on the VM:

 ```bash
 sudo fail2ban-client status sshd
 ```

  - Expected output: 

  ```text
  |- Currently failed: 0
  |- Total failed:     3
  |- Currently banned: 1
  |- Total banned:     1
  `- Banned IP list:   192.168.75.1
  ```

 - Verify ufw to ensure that only SSH is blocked::

 ```bash
 sudo ufw status numbered
 ```
  - Expected output: 

  ```text
  [ 1] OpenSSH                    REJECT IN   192.168.75.1
  [ 2] OpenSSH                    LIMIT IN    Anywhere
  [ 3] Apache                     ALLOW IN    192.168.75.0/24
  [ 4] OpenSSH (v6)               LIMIT IN    Anywhere (v6)
  ```
 
 - The ban only covers SSH; HTTP from the banned host is still allowed:

 ```bash
 $ curl -I http://192.168.75.134/act1.html
 ```

 - Expected output:

  ```log
  HTTP/1.1 200 OK
  Date: Sun, 06 Dec 2026 09:10:50 GMT
  Server: Apache/2.4.52 (Ubuntu)
  Last-Modified: Sun, 06 Dec 2026 07:07:41 GMT
  ETag: "17-661f1c3da14ce"
  Accept-Ranges: bytes
  Content-Length: 23
  Content-Type: text/html
  ```

## Ex8: ClamAV Antimalware installation

a. Download ClamAV.

 - Switch to SELinux:
 
 ```bash
 sudo systemctl disable apparmor
 sudo selinux-activate
 grep GRUB_CMDLINE_LINUX /etc/default/grub      # security=selinux selinux=1
 grep ^SELINUX= /etc/selinux/config             # SELINUX=permissive
 ls -l /.autorelabel
 sudo reboot
 ```

 - Verify the Linux Security Modules
 
 ```bash
 cat /sys/kernel/security/lsm                   # ...,selinux
 sestatus                                       # enabled, permissive
 ```

 - On Ubuntu, "downloading" ClamAV means installing it from the official repository:
 
 ```bash
 sudo apt update
 sudo apt install clamav clamav-daemon clamav-freshclam
 dpkg -l | grep -i clamav
 clamscan --version
 ```

b. Configure SELinux for ClamAV. 

c. Update antimalware signature database.

d. Enable and run the antimalware services. 

e. Configure the antimalware to conduct daily automatic scanning of home/ directory at 02:00 am. 
    
f. Verify that it is working properly, including by testing for malware and performing a manual scan to check for detection. 