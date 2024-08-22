The linupdate ``reposerver`` module provides a connection between linupdate and a <a href="https://github.com/lbr38/repomanager">Repomanager</a> server.

The ``Manage hosts`` and ``Manage profiles`` parameters must be enabled on Repomanager's side.


## Repomanager preview

### Managing hosts

A host executing ``linupdate`` can send its system and packages informations to the **Repomanager** server, especially:

- General informations (hostname, IP, kernel, OS...)
- Available packages for update
- Installed packages
- Packages events history (installation, updates, uninstallation...)

If enabled, an agent on the host can regulary send those informations to the reposerver.


The **MANAGE HOSTS** tab regroups all hosts that have sent their informations:

![alt text](https://github.com/user-attachments/assets/56e5709d-ee10-42f7-957e-6ddca9ff667f)

![alt text](https://github.com/user-attachments/assets/2631816d-1b52-4464-9c73-df0fc26d59e4)


### Managing profiles

The **MANAGE PROFILES** tab provides a way to create configuration profiles for hosts executing ``linupdate``.

- A profile can define packages to exclude from updates, services to restart after an update, and repositories the hosts will have access to. It's a convenient way to manage multiple hosts with the same configuration and limit the risks on critical packages updates.
- Every time ``linupdate`` is executed on the host, it gets its profile configuration (including repositories and package exclusions) from its reposerver.

![alt text](https://github.com/user-attachments/assets/56ba2c08-7b80-4224-8188-f8f60c6b661b)

---

## Reposerver module

### Enable reposerver module

```
linupdate --mod-enable reposerver
```

---

### Configure target reposerver URL

<details>
   <summary><b>Linupdate 3</b></summary>
   <br>

   Configure target reposerver URL

   ```
   linupdate --mod-configure reposerver --url https://REPOMANAGER_URL
   ```
</details>

<details>
   <summary><b>Linupdate 2.x.x</b> (bash)</summary>
   <br>

   Configure target reposerver URL and fail-level.

   ```
   linupdate --mod-configure reposerver --url https://REPOMANAGER_URL --fail-level 3
   ```

   **Notes**:

   - ``--fail-level`` defines the module criticality (between 1 and 3):

      1: linupdate stops no matter the module error (disabled module, the target reposerver does not handle the same package type, minor or critical error...)
      
      2: linupdate stops on module critical error (continues on minor error)
      
      3: linupdate continues even in case of module critical error

</details>

---

### Register a host to a reposerver

- ``reposerver`` module must be enabled. See <a href="https://github.com/lbr38/linupdate/wiki/Module:-reposerver#enable-reposerver-module">Enable reposerver module</a>
- Target reposerver URL must be configured. See <a href="https://github.com/lbr38/linupdate/wiki/Module:-reposerver#configure-target-reposerver-url">Configure target reposerver URL</a>

You can then register the host to the reposerver and retrieve an authentication id + token (you'll need an API key from a Repomanager user):

```
linupdate --mod-configure reposerver --api-key <API-KEY> --register
```

From here, the host should become visible in the **MANAGE HOSTS** tab on Repomanager. Send informations to the reposerver:

<details>

   <summary><b>Linupdate 2.x.x</b> (bash)</summary>
   <br>

   ```
   linupdate --mod-configure reposerver --send-general-status    # send host's general informations 
   linupdate --mod-configure reposerver --send-packages-status   # send host's packages informations (available updates, installed...)
   linupdate --mod-configure reposerver --send-full-history      # send host's packages history
   ```
</details>

<details>

   <summary><b>Linupdate 3</b></summary>
   <br>

   ```
   linupdate --mod-configure reposerver --send-general-info    # send host's general informations 
   linupdate --mod-configure reposerver --send-packages-info   # send host's packages informations
   ```
</details>


You can enable reposerver agent to regulary send those informations. See <a href="https://github.com/lbr38/linupdate/wiki/Module:-reposerver#enable-reposerver-agent">Enable reposerver agent</a>


---

### Unregister a host from reposerver

```
linupdate --mod-configure reposerver --unregister
```

---

### Send general informations to the reposerver

<details>

   <summary><b>Linupdate 2.x.x</b> (bash)</summary>
   <br>

   ```
   linupdate --mod-configure reposerver --send-general-status
   ```
</details>

<details>

   <summary><b>Linupdate 3</b></summary>
   <br>

   ```
   linupdate --mod-configure reposerver --send-general-info
   ```
</details>

---

### Send packages informations to the reposerver

It will send all packages informations and history (installed, updated, uninstalled...)

<details>

   <summary><b>Linupdate 2.x.x</b> (bash)</summary>
   <br>

   ```
   linupdate --mod-configure reposerver --send-packages-status
   linupdate --mod-configure reposerver --send-full-history
   ```
</details>

<details>

   <summary><b>Linupdate 3</b></summary>
   <br>

   ```
   linupdate --mod-configure reposerver --send-packages-info
   ```
</details>

---

### Send all informations to the reposerver

Same as <a href="https://github.com/lbr38/linupdate/wiki/Module:-reposerver#send-general-informations-to-the-reposerver">Send general informations to the reposerver</a> and <a href="https://github.com/lbr38/linupdate/wiki/Module:-reposerver#send-packages-informations-to-the-reposerver">Send packages informations to the reposerver</a>

<details>

   <summary><b>Linupdate 2.x.x</b> (bash)</summary>
   <br>

   ```
   linupdate --mod-configure reposerver --send-full-status
   ```
</details>

<details>

   <summary><b>Linupdate 3</b></summary>
   <br>

   ```
   linupdate --mod-configure reposerver --send-all-info
   ```
</details>

---

### Enable/disable retrieving packages configuration from the reposerver

When enabled, linupdate will get its packages configuration (packages exclusions) from the reposerver.

<details>
   <summary><b>Linupdate 2.x.x</b> (bash)</summary>
   <br>

   Possible values: ``yes`` / ``no`` (default: ``yes``)

   ```
   linupdate --mod-configure reposerver --get-packages-conf-from-reposerver yes
   ```
</details>

<details>
   <summary><b>Linupdate 3</b></summary>
   <br>

   Possible values: ``true`` / ``false`` (default: ``true``)

   ```
   linupdate --mod-configure reposerver --get-profile-packages-conf true
   ```
</details>

---

### Enable/disable retrieving repos configuration from the reposerver

When enabled, linupdate will get its repos configuration from the reposerver.

<details>
   <summary><b>Linupdate 2.x.x</b> (bash)</summary>
   <br>

   Possible values: ``yes`` / ``no`` (default: ``yes``)

   ```
   linupdate --mod-configure reposerver --get-repos-from-reposerver yes
   ```
</details>

<details>
   <summary><b>Linupdate 3</b></summary>
   <br>

   Possible values: ``true`` / ``false`` (default: ``true``)

   ```
   linupdate --mod-configure reposerver --get-profile-repos true
   ```
</details>

---








Enable reposerver agent
=======================

When enabled, the reposerver module agent will regulary send informations to the Repomanager server, including:

- Host's global informations (OS, version, kernel..)
- Host's packages informations (installed, available...) and events history (installation, update, uninstallation...)

```
linupdate --mod-configure reposerver --enable-agent
```

Be sure that linupdate main agent is running (either you can check how to deploy it <a href="https://github.com/lbr38/linupdate/wiki/Documentation#agent">here</a>):

```
systemctl status linupdate
```


Enable watching request from the reposerver
===========================================

The Repomanager server can send requests to the host executing linupdate with the reposerver module and agent enabled. Including:

- Requesting the host to update its packages.
- Requesting the host to send its global informations.
- Requesting the host to send its packages informations.

```
linupdate --mod-configure reposerver --agent-watch-enable
```

**Notes**:

- No firewall configuration is required on the host as the Repomanager server uses a specific ping message to ask the host to execute the required action.


Disable watching request from the reposerver
============================================

```
linupdate --mod-configure reposerver --agent-watch-disable
```


Watching request incoming from the reposerver on a specific interface
=====================================================================

E.g: watch Repomanager requests incoming from the eth2 interface.

```
linupdate --mod-configure reposerver --agent-watch-int eth2
```