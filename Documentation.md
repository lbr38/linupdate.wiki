
# Installation

## Requirements

**linupdate** ``3`` is regulary tested and should run fine on following systems (**python3** required):

- **Debian 11, 12** and derivatives (Ubuntu, Linux Mint, ...)
- **RHEL 9, 10** and derivatives (CentOS, Rocky Linux, Alma Linux, ...)

RHEL 8 and derivatives are not supported anymore.

Older OS can still run **linupdate** ``2.x.x`` (bash version) but will not be supported anymore:

- **Debian 10**
- **CentOS 7**

## Package installation

Login as ``root`` or use ``sudo`` to proceed installation.

DEB and RPM packages are hosted on my personal repository.

<details>

   <summary><b>Install linupdate 3.x</b> <img src="https://github.com/user-attachments/assets/96a36b42-254e-4e25-aa0d-cb159989c9e7" width="18" /></summary>

   ### Installation on a Debian family system <img src="https://github.com/user-attachments/assets/6bf74c2c-c8bc-4ffd-9fa4-ba1d89de0b27" width="18" /> <img src="https://github.com/user-attachments/assets/f11293d4-405b-4df2-aae0-4189065ddf7b" width="18" />

   Add linupdate repository key:

   ```
   curl -sS https://packages.repomanager.net/repo/gpgkeys/packages.repomanager.net.pub | gpg --dearmor > /etc/apt/trusted.gpg.d/packages.repomanager.net.gpg
   ```

   Add linupdate repository:

   <details>
      <summary><b>Debian 12 (Bookworm)</b> <img src="https://github.com/user-attachments/assets/6bf74c2c-c8bc-4ffd-9fa4-ba1d89de0b27" width="18" /></summary>
      <br>

   ```
   echo "deb https://packages.repomanager.net/repo/deb/linupdate3/bookworm/main/prod bookworm main" > /etc/apt/sources.list.d/linupdate.list
   ```
   </details>

   <details>
      <summary><b>Debian 11 (Bullseye)</b> <img src="https://github.com/user-attachments/assets/6bf74c2c-c8bc-4ffd-9fa4-ba1d89de0b27" width="18" /></summary>
      <br>

   ```
   echo "deb https://packages.repomanager.net/repo/deb/linupdate3/bullseye/main/prod bullseye main" > /etc/apt/sources.list.d/linupdate.list
   ```
   </details>

   <details>
      <summary><b>Ubuntu 24.04 (Noble)</b> <img src="https://github.com/user-attachments/assets/f11293d4-405b-4df2-aae0-4189065ddf7b" width="18" /></summary>
      <br>

   ```
   echo "deb https://packages.repomanager.net/repo/deb/linupdate3/noble/main/prod noble main" > /etc/apt/sources.list.d/linupdate.list
   ```
   </details>

   <details>
      <summary><b>Ubuntu 22.04 (Jammy)</b> <img src="https://github.com/user-attachments/assets/f11293d4-405b-4df2-aae0-4189065ddf7b" width="18" /></summary>
      <br>

   ```
   echo "deb https://packages.repomanager.net/repo/deb/linupdate3/jammy/main/prod jammy main" > /etc/apt/sources.list.d/linupdate.list
   ```
   </details>

   Install:

   ```
   apt update && apt install linupdate
   ```

   ### Installation on a RHEL family system <img src="https://github.com/user-attachments/assets/f14deb0d-bf59-4147-844b-b8a2762f7f13" width="18" /> <img src="https://github.com/user-attachments/assets/37f6b9ea-ee18-4df0-8c0f-694915283b6b" width="18" />

   <b>Important:</b> Be sure to have EPEL repository enabled (Fedora EPEL, CentOS EPEL, Oracle EPEL or whatever...) as it provides the necessary python3 packages.

   Add linupdate repository:

   <details>
      <summary><b>RHEL 9 and derivatives (CentOS, Alma, Rocky ...)</b> <img src="https://github.com/user-attachments/assets/f14deb0d-bf59-4147-844b-b8a2762f7f13" width="18" /> <img src="https://github.com/user-attachments/assets/37f6b9ea-ee18-4df0-8c0f-694915283b6b" width="18" /></summary>
      <br>

   ```
   echo -e "[linupdate3]
   name=linupdate3 repo on packages.repomanager.net
   baseurl=https://packages.repomanager.net/repo/rpm/linupdate3/9/prod
   enabled=1
   gpgkey=https://packages.repomanager.net/repo/gpgkeys/packages.repomanager.net.pub
   gpgcheck=1" > /etc/yum.repos.d/linupdate.repo
   ```
   </details>

   <details>
      <summary><b>RHEL 10 and derivatives (CentOS, Alma, Rocky ...)</b> <img src="https://github.com/user-attachments/assets/f14deb0d-bf59-4147-844b-b8a2762f7f13" width="18" /> <img src="https://github.com/user-attachments/assets/37f6b9ea-ee18-4df0-8c0f-694915283b6b" width="18" /></summary>
      <br>

   ```
   echo -e "[linupdate3]
   name=linupdate3 repo on packages.repomanager.net
   baseurl=https://packages.repomanager.net/repo/rpm/linupdate3/10/prod
   enabled=1
   gpgkey=https://packages.repomanager.net/repo/gpgkeys/packages.repomanager.net.pub
   gpgcheck=1" > /etc/yum.repos.d/linupdate.repo
   ```
   </details>

   Install:

   ```
   dnf install linupdate
   ```
</details>

<details>

   <summary><b>Install linupdate 2.x </b> <img src="https://github.com/user-attachments/assets/0aa865ae-4bb2-4b84-bd33-56105fd80873" width="18" /> for older OS</summary>

   ### Installation on a Debian family system <img src="https://github.com/user-attachments/assets/6bf74c2c-c8bc-4ffd-9fa4-ba1d89de0b27" width="18" /> <img src="https://github.com/user-attachments/assets/f11293d4-405b-4df2-aae0-4189065ddf7b" width="18" />

   Add linupdate repository key:

   ```
   curl -sS https://packages.repomanager.net/repo/gpgkeys/packages.repomanager.net.pub | gpg --dearmor > /etc/apt/trusted.gpg.d/packages.repomanager.net.gpg
   ```

   Add linupdate repository:

   <details>
      <summary><b>Debian 10 (Buster)</b></summary>
      <br>

   ```
   echo "deb https://packages.repomanager.net/repo/deb/linupdate/buster/main/prod buster main" > /etc/apt/sources.list.d/linupdate.list
   ```
   </details>

   Install:

   ```
   apt update && apt install linupdate
   ```

   ### Installation on a RHEL/CentOS system <img src="https://github.com/user-attachments/assets/f14deb0d-bf59-4147-844b-b8a2762f7f13" width="18" /> <img src="https://github.com/user-attachments/assets/37f6b9ea-ee18-4df0-8c0f-694915283b6b" width="18" />

   Add linupdate repository:

   <details>
      <summary><b>RHEL 7 and derivatives (CentOS)</b></summary>
      <br>

   ```
   echo -e "[linupdate]
   name=linupdate repo on packages.repomanager.net
   baseurl=https://packages.repomanager.net/repo/rpm/linupdate/8/prod
   enabled=1
   gpgkey=https://packages.repomanager.net/repo/gpgkeys/packages.repomanager.net.pub
   gpgcheck=1" > /etc/yum.repos.d/linupdate.repo
   ```
   </details>

   Install:

   ```
   yum install linupdate
   ```

</details>

---

# Global configuration

#### Print current configuration (linupdate 3.x <img src="https://github.com/user-attachments/assets/96a36b42-254e-4e25-aa0d-cb159989c9e7" width="18" /> only)

It will print the current configuration of linupdate and its enabled modules in a YAML format.

```
linupdate --show-conf
```

### Profile and environment

On a basic usage of linupdate, profile and environment are useless, but some modules (e.g. ``reposerver``) can use profile and environment to provide different configurations.

#### Get current profile

```
linupdate --profile
```

---

#### Set profile

```
linupdate --profile <PROFILE>
```

---

#### Get current environment

```
linupdate --env
```

---

#### Set environment

```
linupdate --env <ENV>
```

---

#### Enable or disable mail report (linupdate 3.x <img src="https://github.com/user-attachments/assets/96a36b42-254e-4e25-aa0d-cb159989c9e7" width="18" /> only)

Mail report is send on every update performed by linupdate. You may have a local mail server running on your system to send mail (e.g. ``postfix``).

```
linupdate --mail-enable <true/false>
```

---

#### Get current mail recipient(s) (linupdate 3.x <img src="https://github.com/user-attachments/assets/96a36b42-254e-4e25-aa0d-cb159989c9e7" width="18" /> only)

```
linupdate --get-mail-recipient
```

---

#### Set mail recipient(s) (linupdate 3.x <img src="https://github.com/user-attachments/assets/96a36b42-254e-4e25-aa0d-cb159989c9e7" width="18" /> only)

Multiple recipients can be specified by separating them with a comma.

```
linupdate --mail-recipient <EMAIL>
```

---


# Update options and usage

## Check for available package updates

```
linupdate --check-updates
```

## Update packages

#### Perform a basic update

```
linupdate
```

---

#### Perform update with dist-upgrade (Debian)

```
linupdate --dist-upgrade
```

---

#### Perform a non-interactive update (with cron, at...)

The ``-y`` (assume yes) parameter must be specified to avoid any confirmation prompt.

```
linupdate -y
```

Notes:

By default, the update will keep current packages configuration files (``Dpkg::Options::=--force-confdef`` & ``Dpkg::Options::=--force-confold``)

---

#### Perform an update and ignore all packages exclusions

```
linupdate --ignore-exclude
```

---

#### Exclude package(s) from update

- Packages must be separated by a comma.
- You can use ``.*`` regex to match all packages name starting with specified pattern.

```
linupdate --exclude httpd,mysql.*,php.*
```

---

#### Exclude package(s) from update (on major release update)

This will exclude package(s) from being updated only if the available release version update is a major version.

- Packages must be separated by a comma.
- You can use ``.*`` regex to match all packages name starting with specified pattern.

```
linupdate --exclude-major httpd,mysql.*,php.*
```

Notes:

Linupdate consider it's a major update if the first digit of the version is changing. e.g:

- Current version is: ``1.8.1``
- Available version is: ``2.0.0``

---

#### Restart service(s) after update (linupdate 3.x <img src="https://github.com/user-attachments/assets/96a36b42-254e-4e25-aa0d-cb159989c9e7" width="18" /> only)

Services must be separated by a comma. Services will be ignored if they are not installed on the system.

```
linupdate --restart-service httpd,mysql
```

---

#### Change update method (linupdate 3.x <img src="https://github.com/user-attachments/assets/96a36b42-254e-4e25-aa0d-cb159989c9e7" width="18" /> only)

By default, linupdate will use ``one_by_one`` method to update packages, meaning that it will update packages one by one (using one dnf or apt command **per** package). Another ``global`` method is available to update all packages at once (using one dnf or apt command for **all** packages).

Recommended method: ``one_by_one``.

```
linupdate --set-update-method <one_by_one/global>
```

---

#### Exit on package update error (linupdate 3.x <img src="https://github.com/user-attachments/assets/96a36b42-254e-4e25-aa0d-cb159989c9e7" width="18" /> only)

If set to ``true`` and when update method is ``one_by_one``, linupdate will immediately exit if an error occurs during package update and do not update the remaining packages

```
linupdate --exit-on-package-update-error <true/false>
```

---

# Modules

#### List available modules

```
linupdate --mod-list
```

---

#### Enable a module

```
linupdate --mod-enable <MODULE>
```

---

#### Disable a module

```
linupdate --mod-disable <MODULE>
```

---

#### Print module's commands

```
linupdate --mod-exec <MODULE> --help
```

---

#### Execute module's command

```
linupdate --mod-exec <MODULE> <MODULE_PARAM>
```

---

# Agent

linupdate agent is a ``systemd`` service that is running in background to execute modules commands on a regular basis.

#### Check if the service is running

```
systemctl status linupdate
```

If any module is enabled, it will run its agent and execute its commands. E.g. when ``reposerver`` module is enabled:

```
août 22 10:28:45 host service.py[45881]: [linupdate] Hi, I'm linupdate service. I will start all enabled module agents and let them run in background. Stop me and I will stop all module agents.
août 22 10:28:48 host service.py[45881]: [linupdate] Starting reposerver module agent
août 22 10:28:48 host service.py[45902]: [reposerver-agent] Hi, I'm reposerver module agent
août 22 10:28:50 host service.py[45902]: [reposerver-agent] Periodically sending informations about this host to the repomanager server
août 22 10:28:50 host service.py[45902]:  Sending general informations to http://repomanager-dev.localhost:
[...]
```

#### Restart the service

Restarting the service will stop all enabled module agents and start them again.

```
systemctl restart linupdate
```
