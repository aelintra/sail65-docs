# Installation

V6.5 replaces V6.0 and all previous releases. It can be installed onto X86 or ARM platforms. Only 64-bit architectures are supported. It will happily install on bare-metal or in virtual environments and has additional support for AWS EC2 instances. SARK is developed on Ubuntu and it should ideally be installed onto that distro but you may be able to install it onto other "debian-like" distros (YMMV).

- It will work with most modern browsers.
- It will NOT work on any browser that doesn't support jQuery or has it disabled.
- It will NOT work on any browser that does not support HTML5 or CSS3.

## Before you begin

V6.5 is designed to run as an *appliance* and must not be installed onto a multi-purpose system that has other software already installed on it. If you try, you will likely break both the existing systems and SARK. You must begin with an Ubuntu 24.04 minimal install which contains nothing but an SSH server.

### Enable Ubuntu update pockets (required)

Ubuntu 24.04 needs the **noble-updates** pocket (and preferably **noble-backports**) enabled before you install SARK. Some images — especially **Ubuntu Server for Raspberry Pi** — ship with only the base `noble` suite. Without updates, `apt install sail` can fail with unmet LDAP dependencies (`slapd` / `ldap-utils` vs `libldap2`), and Fail2Ban may also be broken under Python 3.12.

Check whether updates are enabled:

```sh
grep -R Suites /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
```

You want to see `noble-updates` (and ideally `noble-backports`) listed. If you only see `noble`, enable them.

**Deb822 format** (common on 24.04 — file is often `/etc/apt/sources.list.d/ubuntu.sources`):

```sh
sudo sed -i 's/^Suites: noble$/Suites: noble noble-updates noble-backports/' /etc/apt/sources.list.d/ubuntu.sources
```

If that file uses a different name, edit the matching `*.sources` under `/etc/apt/sources.list.d/` the same way (or add `noble-updates` / `noble-backports` to the existing `Suites:` line in an editor).

**Classic one-line format** (`/etc/apt/sources.list` or `*.list`): ensure you have `noble-updates` and `noble-backports` lines for `main` / `universe` (and `noble-security` if not already present).

Then refresh:

```sh
sudo apt update
```

Optional check that OpenLDAP packages resolve from updates:

```sh
apt-cache policy slapd libldap2
```

## Installing the package manager

SARK uses the packagecloud repo.   Here are the steps you need to prepare to use it.

```sh
sudo apt update
sudo apt upgrade
sudo reboot
```

```sh
curl -s https://packagecloud.io/install/repositories/aelintra/SARK65/script.deb.sh | sudo bash
```


## SARK 6.5 Installation

The latest SARK 6.5 will auto-install on Ubuntu 24.04 LTS (Noble Numbat).  It may install on other debian-like releases, but you will need to grab the deb packages from GitHub and install them manually (https://github.com/aelintra/sail65).


### Installing a Mail Agent

If this is a new install, you should install a mail agent. SARK has on-board support for a lightweight mail agent called *ssmtp*. If you install it, then SARK will provide a tab in the networking section for you to configure it. Install it now (so that SARK can set the correct permissions) ...:

```sh
sudo apt install ssmtp
sudo chmod +x /etc/ssmtp
```

### Install MySQL/Mariadb

SARK uses an SQL database to process call statistics.  It can be either mysql or mariadb but SARK does not specify which, so you'll need to decide. If in doubt, choose mariadb.   Install it now ...  


```sh
sudo apt install mariadb-server
```

OR

```sh
sudo apt install mysql-server
```

**N.B. DO NOT run mysql_secure_installation yet!!**   The SARK install will automatically build the CDR Database for you but it needs access to mysql root without a password.   Once the installation is done, you *should* then run **mysql_secure_installation** to secure your DB instance (see below).

### Install iptables

Ubuntu 24.04 favours *ufw*, SARK uses *shorewall* with *iptables*.   so... disable ufw and install iptables.

```sh
sudo systemctl disable --now ufw
sudo apt update
sudo apt install iptables iptables-persistent
```

### Install the SARK packages

```sh
sudo apt install sail
```

If apt reports unmet dependencies for `slapd` / `ldap-utils` vs `libldap2` (held broken packages), the Ubuntu update pockets are missing — go back to [Enable Ubuntu update pockets](#enable-ubuntu-update-pockets-required), then `sudo apt update` and retry.

The install will take a good few minutes depending upon the speed of the donor box and your internet speed. During the install, you may be asked to enter an admin password for LDAP (make a note of it, you'll need it later if you decide to deploy LDAP as a phone directory). It will also ask about dumpcap but just take the default (No) and let the install run to its conclusion.

### Reboot

Now reboot your new PBX:

```sh
sudo reboot
```

### Install Asterisk Extra Sounds Package

SARK requires the Asterisk extra sounds package. If you want UK English, there is a deb on the repo:

```sh
sudo apt install ast-en-gb-gpl-gsm-sounds
```

If you want "Alison" (US American), there is no deb available for this but it's pretty easy to install. At the Linux CLI, do the following:

```sh
cd /usr/share/asterisk/sounds
sudo wget http://downloads.asterisk.org/pub/telephony/sounds/asterisk-extra-sounds-en-gsm-current.tar.gz
sudo tar xvfz asterisk-extra-sounds-en-gsm-current.tar.gz
sudo rm asterisk-extra-sounds-en-gsm-current.tar.gz
```

### Check and secure your mysql/mariadb database

To check the db is good you can do the following:-

```sh
sudo mysql -u root
```

check the cdr database has been created:-
```
show databases;
+--------------------+
| Database           |
+--------------------+
| asterisk           |
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
5 rows in set (0.01 sec)

use asterisk
describe cdr;
+-------------+--------------+------+-----+-----------+-------------------+
| Field       | Type         | Null | Key | Default   | Extra             |
+-------------+--------------+------+-----+-----------+-------------------+
| calldate    | datetime     | NO   | MUL | curdate() | DEFAULT_GENERATED |
| clid        | varchar(80)  | NO   |     |           |                   |
| src         | varchar(80)  | NO   |     |           |                   |
| dst         | varchar(80)  | NO   | MUL |           |                   |
| dcontext    | varchar(80)  | NO   |     |           |                   |
| channel     | varchar(80)  | NO   |     |           |                   |
| dstchannel  | varchar(80)  | NO   |     |           |                   |
| lastapp     | varchar(80)  | NO   |     |           |                   |
| lastdata    | varchar(80)  | NO   |     |           |                   |
| duration    | int          | NO   |     | 0         |                   |
| billsec     | int          | NO   |     | 0         |                   |
| disposition | varchar(45)  | NO   |     |           |                   |
| amaflags    | int          | NO   |     | 0         |                   |
| accountcode | varchar(20)  | NO   | MUL |           |                   |
| userfield   | varchar(255) | NO   |     |           |                   |
+-------------+--------------+------+-----+-----------+-------------------+
15 rows in set (0.00 sec)
```

If you get the same output as above, you're golden.

Now you can run the secure script for your mysql or maria database

```sh
sudo mysql_secure_installation
```
Follow the script prompts.


## Next steps

If you were running a previous version of SARK on your browser then you will need to clear your browser cache or open an incognito/private window before proceeding. If you don't, you'll get odd-looking output as the cached jQuery code fights with the new V6.5 output.

Your SARK app will be at `https://your.server.ip.address`

Default login credentials will be...

- **UID:** admin
- **PWD:** sarkadmin

The SARK browser application will force you to change your password on first login. This will change BOTH the browser AND linux root passwords.

After first login, open **Settings → Network** and complete the following:

- In the **NTP** section, set the system timezone (TZ) to your local zone.
- If you want email alerts from Fail2Ban (F2B) or other system mail, fill out the **SMTP** section (requires `ssmtp` from the install steps above). You will also need a supervisor email address configured under Globals for ban alerts to be delivered.

## Restoring a backup from a pre-6.5 system

To migrate an existing SARK installation onto a new V6.5 host, install a clean V6.5 system first (this page), then load a backup from the old PBX. A fuller migration overview is in [Upgrade](upgrade.md).

1. On the old system, download a recent backup (`sarkbak.*.zip`) to your workstation.
2. On the new V6.5 system, go to **Settings → Backup/Restore**.
3. Click **Upload** and select the backup file. It will appear in the **Saved Backups** list.
4. Click the restore icon for that backup. Enter the admin password when prompted.
5. In the restore subpanel, set the blocks as follows:

| Block | Setting |
| --- | --- |
| Restore the SARK Database | **Yes** |
| Restore the Asterisk folder | **No** |
| Restore voicemail | **Yes** |
| Restore usergreetings | **Yes** |
| Restore the LDAP directory | **Yes** only if you use LDAP on the old system and want those contacts on the new host |

**Do not** restore the Asterisk folder when migrating from pre-6.5. V6.5 expects the PJSIP-based Asterisk platform files shipped with the new install; overwriting them from an older backup can break the system.

6. Click **Restore**, then issue a **Commit**.
7. Recreate any firewall rules you need (backups do not include Shorewall rules), then reboot.

If you are testing on a VM, take a snapshot of the clean V6.5 install before restoring so you can roll back quickly if something goes wrong.
