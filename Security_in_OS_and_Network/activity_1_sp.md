# Hardening an Operating System and Services

Proteger el entorno Linux requiere algo más que los permisos de usuario tradicionales. 

Ahí es donde entran en juego los módulos de seguridad de Linux (LSM), como AppArmor y SELinux. 

Ambos implementan el control de acceso obligatorio (MAC), pero difieren en la forma en que aplican las políticas y en la complejidad de su gestión.

   -	AppArmor es un LSM que aplica el MAC mediante reglas basadas en rutas.
   -	SELinux es otro LSM que aplica el MAC mediante un modelo basado en etiquetas.

SELinux Modes:
   -	Enforcing Mode: Modo por defecto que activamente aplica las políticas.
   -	Permissive Mode: Las políticas de SELinux no se aplican, pero cualquier intento de incumplimiento queda registrado
   -	Disabled

AppArmor profile modes

   -	Enforce: AppArmor aplica de forma activa las políticas de seguridad definidas en el perfil
   -	Complain: No aplica las políticas de seguridad. En su lugar, registra las acciones que se bloquearían en el modo de aplicación.

## Ex1: Secure configuration with SELinux and AppArmor

a. Install and verify SELinux and AppArmor.

 - Vamos a usar Ubuntu server para realizar las pruebas: `cat /etc/os-release`

 - En Ubuntu AppArmor está instalado por defecto (`aa-status`), pero otras capacidades deben instalarse.

 ```bash
 sudo apt update
 sudo apt install apparmor apparmor-utils apparmor-profiles apparmor-profiles-extra
 ```
 
 - Se instala selinux
 - Uno habilitado implica el otro deshabilitado

 ```bash
 sudo apt install policycoreutils selinux-basics selinux-utils selinux-policy-default auditd
 ```

 - Se revisa que el LSM esté presente:

 ```bash
 cat /sys/kernel/security/lsm
 ```
    
 - Se testea el estado de AppArmor:

 ```bash
 sudo aa-status
 ```
    
 - Se testea el estado de SELinux:

 ```bash
 sestatus
 getenforce
 ```

 - Se deshabilita SELinux

 ```bash
 sudo systemctl disable apparmor
 ```

 - Se habilita SELinux (AppArmor aparecerá apagado)

 ```bash
 sudo selinux-activate
 sudo reboot
 ```

b. Configurar SELinux en modo permisivo

 ```bash
 sudo sed -i 's/^SELINUX=.*/SELINUX=permissive/' /etc/selinux/config
 grep ^SELINUX /etc/selinux/config
 ```

 - Aplicar el modo permisivo:

 ```bash
 sudo setenforce 0
 getenforce
 sestatus
 ```

 - Instalar apache

 ```bash
 sudo apt install apache2 curl policycoreutils-python-utils
 ```
 
 - Asegurarse que los archivos de apache tienen las etiquetas correctas de SELinux:

 ```bash
 sudo restorecon -Rv /usr/sbin/apache2 /etc/apache2 /var/www /var/log/apache2
 ```

 - Reiniciar el servicio de apache

 ```bash
 sudo systemctl restart apache2
 ```

 - Verificar el servicio de apache :

 ```bash
 ps -eZ | grep apache2
 ```

d. Vamos a realizar las verificaciones sobre SELinux y luego volver a AppArmor

 - Crear un archivo en la carpeta de inicio y muévelo a la raíz del sitio web.
 - El comando «mv» conserva la etiqueta original, por lo que el archivo se guarda con una etiqueta incorrecta:

 ```bash
 echo "<h1>SELinux demo</h1>" > ~/act1.html
 sudo mv ~/act1.html /var/www/html/
 ls -Z /var/www/html/act1.html
 ```

 - Se verifica la regla al solictar acceso a la página:

 ```bash
 sudo load_policy #if policies are not triggered
 curl http://localhost/act1.html
 sudo ausearch -m AVC -ts recent | grep act1.html
 ```

 - Para explicar la denegación se utiliza el audit2why, donde el issue debería ser que httpd puede leer los archivos de contenido de los directorios de inicio de los usuarios genéricos.

 ```bash
 sudo ausearch -m AVC -ts recent | grep act1.html | audit2why
 ```

 - Se corrige la etiqueta agregando act1.html:

 ```bash
 sudo restorecon -v /var/www/html/act1.html
 ls -Z /var/www/html/act1.html
 ```

 - Se verifica la corrección al solictar acceso a la página:

 ```bash
 sudo load_policy
 curl http://localhost/act1.html
 sudo ausearch -m AVC -ts recent | grep act1.html
 ```

 - Conclusión: El verdadero problema era una etiqueta errónea, no la falta de un permiso. Por lo tanto, la solución adecuada es corregir la etiqueta, no flexibilizar la política.

c. Configurar los perfiles de AppArmor para aplicar las políticas en Apache.

 - Se conmuta de SELinux to App Armor:

 ```bash
 sudo nano /etc/default/grub
 #Remove security=selinux selinux=1 from GRUB_CMDLINE_LINUX
 sudo update-grub
 sudo systemctl enable apparmor
 cat /sys/kernel/security/lsm
 sudo reboot
 ```

 - Después de reiniciar se verifica App Armor:

 ```bash
 cat /sys/kernel/security/lsm
 ```

 - Importante: Ubuntu no restringe Apache con AppArmor de forma predeterminada, por lo que tendrás hay que crear un pequeño perfil para él. Utilizarás el modo «complain», que es la versión de AppArmor del modo «permissive» de SELinux: registra lo que se bloquearía, pero lo permite.

 - Importante: Como he mencionado anteriormente: AppArmor toma sus decisiones en función de la ruta del archivo, no de la etiqueta. Un archivo que se mueva a /var/www/html/ con el comando «mv» se permite simplemente por la ubicación en la que se encuentra ahora.

 - Verificar si ya existe algún perfil de AppArmor para apache:

 ```bash
 sudo aa-status | head -3
 ls /etc/apparmor.d/ | grep -i apache
 sudo aa-status | grep -i apache 
 ```

 - Crear un perfil para Apache en modo compliant recordando que para AppArmor lo importante es el path y no las etiquetas. El perfil se ciñe a el path tradicional de apache:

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

 - Se carga el perfil:

 ```bash
 sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.apache2
 ```

 - Se reinicia apache2

 ```bash
 sudo systemctl restart apache2
 ```

 - Se verifica el perfil aplicado: `sudo aa-status | grep -A2 complain`

 - Se llevarán a cabo 2 test. En el primero la web se crea fuera del perfil, pero se mueve dentro (similar a SELinux), para el cual la regla no salta lo cual es lógico por las características de AppArmor. En el segundo lo que se altera es el path declarado en el archivo de configuración de apache, por lo que se sirve la web desde un path no incluido en el perfil creado.

 - Test 1:

 ```bash
 sudo rm -f /var/www/html/act1.html
 echo "<h1>AppArmor demo</h1>" > ~/act1.html
 sudo mv ~/act1.html /var/www/html/
 curl http://localhost/act1.html
 sudo ausearch -m AVC -ts recent | grep apparmor | grep act1.html
 ```

 - Test 2: 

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

- Se corrige el perfil agegando el path anterior en caso de que no se considere riesgoso:

 ```bash
 sudo sed -i 's|^  /var/www/html/\*\*.*|&\n  /srv/act1/**                      r,|' /etc/apparmor.d/usr.sbin.apache2
 grep srv /etc/apparmor.d/usr.sbin.apache2
 sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.apache2
 curl http://localhost/act1/act1.html
 ```

## Ex2: Security policies configuration with Firewalld/UFW (SSH)

a. Instalar y compruebar Firewalld:

 - En ubuntu ya viene por defecto instalado y activo ufw, resaltar de que en caso de que no: `sudo apt install ufw openssh-server`.

 - Revisar las versión de UFW:

 ```bash
 ufw version                          # ufw 0.36.1
 ```

 - Revisar el estado de UFM:

 ```bash
 sudo systemctl status ufw            # active (exited): only loads the rules at boot
 sudo ufw status verbose              # Status: inactive
 grep ENABLED /etc/ufw/ufw.conf       # ENABLED=no
 ```
 
b. Configurar zonas o servicios:

 - Listar las zonas o servicios

 ```bash
 sudo ufw app list                    # Apache, Apache Full, Apache Secure, OpenSSH
 sudo ufw app info "Apache"           # 80/tcp
 sudo ufw app info "Apache Full"      # 80,443/tcp
 sudo ufw app info "OpenSSH"          # 22/tcp
 ```

 - Aplicar las reglas por defecto, es decir por defecto el tráfico de entrada se deshabilita y el salida se habilita:

 ```bash
 sudo ufw default deny incoming
 sudo ufw default allow outgoing
 ```
  
c. Aplicar reglas de cortafuegos:

 - Apliquemos las reglas asociadas a los servicios, para no perder el acceso vía SSH OpenSSH se debe colocar antes de habilitar ufw:

 ```bash
 sudo ufw limit OpenSSH               # allow SSH, with rate limiting
 sudo ufw allow "Apache"              # allow HTTP (80)
 sudo ufw logging on
 sudo ufw enable
 ```
 
 - Se revisa el estado de la aplicación de las reglas:

 ```bash
 sudo ufw status verbose              # Status: active, 4 rules (IPv4 + IPv6)
 hostname -I                          # 192.168.75.134
 ```

 - A continuación se llevan a cabo las siguientes pruebas desde el servidor (192.168.75.1):

 ```bash
 curl -I http://192.168.75.134/act1.html          # HTTP/1.1 200 OK
 ssh test@192.168.75.134                          # password prompt
 curl -I --max-time 5 https://192.168.75.134      # Connection timed out (443 blocked)
 ```

 - Se revisan las evidencias de los intentos de acceso:

 ```bash
 sudo grep 'UFW BLOCK' /var/log/ufw.log | grep 'DPT=443' | tail -3
 ```
  
d. Comprobar y ajustar las configuraciones:

 - Ajuste 1: bloquear el tráfico HTTP eliminando las reglas de Apache. Luego se testará el acceso http:

 ```bash
 sudo ufw status numbered
 sudo ufw delete 4                    # Apache (v6)
 sudo ufw delete 2                    # Apache
 # Host: curl -I http://192.168.75.134/act1.html → Connection timed out
 ```

 - Se vuelven a revisan las evidencias de los intentos de acceso:

 ```bash
 sudo grep 'UFW BLOCK' /var/log/ufw.log | grep 'DPT=80' | tail -3
 ```

 - Ajuste 2: permitir el tráfico HTTP únicamente desde la red local:
 
 ```bash
 sudo ufw allow from 192.168.75.0/24 to any app Apache
 sudo ufw status numbered
 # Host: curl -I http://192.168.75.134/act1.html → HTTP/1.1 200 OK
 ```

 - Ajuste 3: comprueba el límite de velocidad de SSH (desde el cliente de Windows)

 ```bash
 for /L %i in (1,1,8) do ssh -o ConnectTimeout=3 -o BatchMode=yes test@192.168.75.134 exit
 # Attempts 1–5: Permission denied; attempts 6–8: Connection timed out

 sudo grep 'UFW LIMIT BLOCK' /var/log/ufw.log | tail -3
 ```

 - Cómo podemos visualizar el filtrado, por ejemplo, sólo 5 de 8 se alcanzan:

 ```bash
 $ sudo grep '192.168.75.1' /var/log/auth.log | grep '08:28'
 ```

 - Verificación final:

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

Es importante contar con Fail2ban en un servidor Linux para evitar accesos no deseados y ataques de fuerza bruta:

a. Install and Verify Fail2Ban:

 - Fail2Ban en la versión usada de Ubuntu no está instalado por defecto. Una vez instalado verificamos la versión:

 ```bash
 sudo apt install fail2ban
 fail2ban-client -V
 sudo systemctl status fail2ban
 ```

 - Tras la instalación, el servicio estaba «inactive (dead)» y «disabled», por lo que hay que iniciarlo y activarlo al arrancar el sistema:

 ```bash
 sudo systemctl enable --now fail2ban
 sudo systemctl status fail2ban
 sudo fail2ban-client version
 ```

b. Configure a local jail to protect SSH.

 - Revisa las jaulas existentes y la configuración predeterminada de Ubuntu:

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

 -  Creamos una jaula local. `jail.local` anula `jail.conf` y `jail.d/*.conf`; el archivo `jail.conf` no se modifica, ya que las actualizaciones de los paquetes lo sobrescriben:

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
 | `maxretry` / `findtime` / `bantime` | 3 fallos en 10 minutos → suspensión de 10 minutos |
 | `ignoreip` | Direcciones que nunca se bloquean (solo localhost) |
 | `action = ufw[...]` | Bloquear añadiendo una regla `REJECT` de UFW solo para el puerto SSH |

c. Apply and verify configurations. 

 - Comprueba la configuración y reinicia:

 ```bash
 cat /etc/fail2ban/jail.local
 sudo fail2ban-client -t
 sudo systemctl restart fail2ban
 sudo systemctl status fail2ban --no-pager
 ```

 - Comprueba la configuración que utiliza el servidor en ejecución:

 ```bash
 sudo fail2ban-client status sshd
 sudo fail2ban-client get sshd maxretry     # 3
 sudo fail2ban-client get sshd findtime     # 600
 sudo fail2ban-client get sshd bantime      # 600
 sudo fail2ban-client get sshd logpath      # /var/log/auth.log
 sudo fail2ban-client get sshd actions      # ufw
 sudo grep -E 'Jail|ufw|maxRetry' /var/log/fail2ban.log | tail -10
 ```

d. Simulate attacks to verify Fail2Ban operation.

 - En la máquina virtual, revisa el registro de Fail2Ban antes de iniciar el ataque:

 ```bash
 sudo tail -f /var/log/fail2ban.log
 ```

 - Desde el host: Conectarse e introduce una contraseña incorrecta tres veces:

 ```text
 ssh test@192.168.75.134
 test@192.168.75.134's password:
 Permission denied, please try again.
 test@192.168.75.134's password:
 Permission denied, please try again.
 test@192.168.75.134's password:
 test@192.168.75.134: Permission denied (publickey,password).
 ```

 - Al intentar nuevas conexiones SSH procedente del host debería ser rechazada:

 ```bash
 ssh test@192.168.75.134
 ssh: connect to host 192.168.75.134 port 22: Connection refused
 ```

 - Comprueba si hay alguna restricción en la máquina virtual:

 ```bash
 sudo fail2ban-client status sshd
 ```

 - Verificar ufw para asegurar que sólo se bloquea SSH:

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
 
 - La restricción solo afecta a SSH; el tráfico HTTP procedente del servidor restringido sigue estando permitido:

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

    b. Configure SELinux for ClamAV. 

    c. Update antimalware signature database.

    d. Enable and run the antimalware services. 

    e. Configure the antimalware to conduct daily automatic scanning of home/ directory at 02:00 am. 
    
    f. Verify that it is working properly, including by testing for malware and performing a manual scan to check for detection. 