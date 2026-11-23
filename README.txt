=====================================================================
 ASO - Tareas 3, 4 y 5 - Grupo 10 "anonymous"
 Despliegue remoto con Ansible (roles) sobre openSUSE Leap 16.0:
 Apache + PHP + phpMyAdmin + MariaDB + Samba + FTP + PostgreSQL
=====================================================================

a) REPOSITORIO GITHUB
---------------------
https://github.com/ErikaVidal/Trabajo-Ansible-Github
(Compartido con gcussi@yahoo.com)


b) PASOS PARA EJECUTAR EL PROYECTO
----------------------------------
Se usan DOS maquinas openSUSE Leap 16.0 en la misma red:

  +-------------------------+          SSH          +-------------------------+
  |  MASTER (control)       |  ------------------>  |  HOST (destino)         |
  |  - Ansible + git        |                       |  - instalacion limpia   |
  |  - este repositorio     |                       |  - sin servicios        |
  |  - aqui se EJECUTA todo |                       |  - Ansible le instala   |
  +-------------------------+                       |    todo de forma remota |
                                                    +-------------------------+

  IMPORTANTE: el repositorio, Ansible y los comandos ansible-playbook
  van SOLO en el MASTER. En el HOST no se instala nada a mano.

  Todos los comandos se ejecutan como root (su -).


=====================================================================
 PARTE 1 - EN EL HOST (destino)
=====================================================================
Requisito: openSUSE Leap 16.0 recien instalado (o restaurado al
snapshot "Base"), con contrasena de root e internet.

1.1 Habilitar SSH y permitir el ingreso de root (Ansible entra como root):

      zypper install -y openssh-server python3
      echo "PermitRootLogin yes" > /etc/ssh/sshd_config.d/root.conf
      systemctl enable --now sshd
      systemctl restart sshd
      firewall-cmd --permanent --add-service=ssh
      firewall-cmd --reload

1.2 Ver la IP del HOST (se usara en el MASTER):

      ip -4 addr

      (la linea "inet" de la tarjeta que no es "lo", ej. 192.168.43.209)

1.3 Comprobar que esta limpio (todos deben decir "is not installed"):

      rpm -q apache2 mariadb samba vsftpd postgresql-server

  Nada mas en el HOST. Lo demas lo hace Ansible desde el MASTER.


=====================================================================
 PARTE 2 - EN EL MASTER (control)
=====================================================================

2.1 Instalar Ansible, git y sshpass:

      zypper install -y ansible git sshpass

2.2 Instalar las colecciones de Ansible que usa el proyecto
    (Ansible las necesita ANTES de ejecutar el playbook):

      ansible-galaxy collection install community.general community.mysql community.postgresql ansible.posix

2.3 Descargar el proyecto:

      git clone https://github.com/ErikaVidal/Trabajo-Ansible-Github.git
      cd Trabajo-Ansible-Github

2.4 Poner la IP del HOST en el inventario (unico dato a cambiar):

      nano inventory/hosts.yml

      ansible_host: 192.168.43.209     <- IP del HOST (paso 1.2)
      
   Guardar: Ctrl+O, ENTER. Salir: Ctrl+X.

    Si la red NO es 192.168.x.x, cambiar tambien pg_remote_network
    en group_vars/all/vars.yml (red desde la que se acepta PostgreSQL).

    Verificar: cat inventory/hosts.yml


2.5 Acceso SSH al HOST. Elegir UNA opcion:

    Opcion A - con contrasena (usa sshpass, se agrega -k a los comandos):

      ssh root@IP_DEL_HOST          (escribir yes y la contrasena; luego exit)

      Preferentemente Opcion B - con clave SSH (sin contrasena, los comandos van SIN -k):

      ssh-keygen -t ed25519         (ENTER en las 3 preguntas)
      ssh-copy-id root@IP_DEL_HOST
      ssh root@IP_DEL_HOST

2.6 Probar la conexion:

      ansible all -m ping -k        (Opcion A)
      ansible all -m ping           (Opcion B)

      Debe responder:  srv01 | SUCCESS ... "ping": "pong"

2.7 Ejecutar el despliegue (con "time" para medir el tiempo total):

      time ansible-playbook site.yml -k --ask-vault-pass      (Opcion A)
      time ansible-playbook site.yml --ask-vault-pass         (Opcion B)

    Contrasenas que pide:
      SSH password   -> contrasena de root del HOST (solo Opcion A)
      Vault password -> se entrega junto a este README

    Resultado correcto en PLAY RECAP:  unreachable=0  failed=0
    "real" (al final) = tiempo total de la ejecucion.
    Una 2da ejecucion es mucho mas rapida: casi todo sale "ok".

    (Opcional) Ejecutar solo una parte con tags:
      lamp, apache, mariadb, phpmyadmin, samba, ftp, postgresql
      ansible-playbook site.yml --ask-vault-pass --tags postgresql

2.8 Verificar (despues del despliegue):

      ansible-playbook verify.yml -k --ask-vault-pass         (Opcion A)
      ansible-playbook verify.yml --ask-vault-pass            (Opcion B)

    Revisa servicios activos, puertos 80/445/21/5432, que la web y
    phpMyAdmin respondan y que PostgreSQL tenga SSL activado.

2.9 Ver las contrasenas de los servicios (para probarlos):

      ansible-vault view group_vars/all/vault.yml


=====================================================================
 PARTE 3 - PROBAR LOS SERVICIOS (desde el MASTER u otra maquina)
=====================================================================
  Cliente necesario en el MASTER:
      zypper install -y samba-client lftp postgresql

  Apache/PHP   http://IP_DEL_HOST/
  phpMyAdmin   http://IP_DEL_HOST/phpmyadmin          (usuario aso_admin)
  PHP->PgSQL   http://IP_DEL_HOST/pgtest.php
  Samba        smbclient //IP_DEL_HOST/aso_share -U estudiante
               (Windows: \\IP_DEL_HOST\aso_share)
  FTP          lftp -u estudiante IP_DEL_HOST
  SFTP         sftp estudiante@IP_DEL_HOST
  PostgreSQL   psql "host=IP_DEL_HOST dbname=aso_pgdb user=aso_pguser sslmode=require"
               (con sslmode=disable la conexion es RECHAZADA: solo cifrada)

  Usuarios y contrasenas (ansible-vault view group_vars/all/vault.yml):
    aso_admin   -> vault_mariadb_app_password
    estudiante  -> vault_share_user_password
    aso_pguser  -> vault_pg_app_password


ESTRUCTURA
----------
ansible.cfg            Configuracion (pipelining, ControlPersist, forks, tiempos)
inventory/hosts.yml    HOST destino: solo la IP, sin usuario ni contrasena
group_vars/all/
  vars.yml             Variables comunes (usuarios, bases, red permitida)
  vault.yml            Contrasenas cifradas con Ansible Vault (AES256)
  vault.yml.example    Plantilla del vault sin secretos
site.yml               Playbook principal (llama a los roles)
verify.yml             Comprobacion de servicios y puertos
roles/
  apache_php/          T3  Apache + PHP, SELinux y firewall
  mariadb/             T3  MariaDB: clave root, sin anonimos, base y usuario
  phpmyadmin/          T3  phpMyAdmin publicado en /phpmyadmin
  samba/               T3  usuario de sistema, usuario Samba, directorio,
                           smb.conf con create mask / directory mask
  vsftpd/              T3  FTP con chroot y puertos pasivos
  postgresql/          T5  PostgreSQL + php8-pgsql, clave de postgres,
                           usuario y base nuevos, conexion remota solo SSL

TAREA 4 (GitHub)
----------------
Scripts y plantillas versionados en el repositorio:
  roles/samba/templates/smb.conf.j2
  roles/vsftpd/templates/vsftpd.conf.j2
  roles/phpmyadmin/templates/config.inc.php.j2, phpmyadmin.conf.j2
  roles/apache_php/templates/index.php.j2
  roles/postgresql/templates/pgtest.php.j2

MEJORAS PEDIDAS
---------------
- Host file sin usuario/contrasena visibles: el inventario solo tiene la
  IP; la clave SSH se pide con -k (o se usa clave publica) y los demas
  secretos van cifrados en el vault. Tareas con secretos usan no_log.
- Tiempo de respuesta: pipelining + ControlPersist (menos conexiones
  SSH), forks=10, gather_facts desactivado, paquetes de cada rol en una
  sola transaccion de zypper, sin "zypper update" completo y tareas
  idempotentes (en la 2da ejecucion casi todo sale "ok"). El callback
  profile_tasks muestra cuanto tarda cada tarea.
- Roles independientes, ejecutables por separado con --tags.

PostgreSQL: cifrado y acceso remoto
-----------------------------------
- listen_addresses = '*' y ssl = on (certificado autofirmado generado
  en el destino), contrasenas con scram-sha-256.
- pg_hba.conf: "hostssl" para la red permitida y "hostnossl ... reject",
  asi una conexion remota sin SSL es rechazada.
