
Installation
============

Clone the project

```
git clone https://github.com/lbr38/linupdate.git /tmp/linupdate

```

Execute installation wizard

```
cd /tmp/linupdate
./linupdate -i
```


#############################################################


Usage
=====

Check for packages update
-------------------------

```
linupdate --check-updates
```

Update packages
---------------

Perform a basic update
~~~~~~~~~~~~~~~~~~~~~~

```
linupdate
```

Perform a dist-upgrade (Debian)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

```
linupdate --dist-upgrade
```

Perform a non-interactive update (cron, at...)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- The **--assume-yes** param must be specified to avoid any confirmation prompt.
- The **--keep-oldconf** is recommended to keep current packages config files safe from being updated.

```
linupdate --assume-yes --keep-oldconf
```

Exclude package(s) from updating
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Packages must be separated by a comma.
- You can use .* wilcard to match all packages name starting with specified pattern.

```
linupdate --exclude "httpd, mysql.*, php.*"
```


Exclude package(s) from updating on major release update
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This will exclude package(s) from being updated only if the available release version update is a major version.

- Packages must be separated by a comma.
- You can use .* wilcard to match all packages name starting with specified pattern.

```
linupdate --exclude-major "httpd, mysql.*, php.*"
```

**Notes**:

Linupdate consider it's a major update if the first digit of the version is changing. E.g:

- Current version is: 1.8.1
- Available version is: 2.0.0


#############################################################


Updating linupdate
------------------

Get current release version
~~~~~~~~~~~~~~~~~~~~~~~~~~~

```
linupdate -v
```

Update linupdate
~~~~~~~~~~~~~~~~

```
linupdate -u
```

Enable auto-update
~~~~~~~~~~~~~~~~~~

This will allow linupdate to self-update on every execution if a new release update is available.

```
linupdate --enable-auto-update 
```

Disable auto-update
~~~~~~~~~~~~~~~~~~~

This will disable linupdate self-update on every execution.

```
linupdate --disable-auto-update 
```


#############################################################


Profile
-------

Set profile
~~~~~~~~~~~

```
linupdate --profile PROFILE
```

Get current profile
~~~~~~~~~~~~~~~~~~~

```
linupdate --profile
```

#############################################################


Environment
-----------

Set environment
~~~~~~~~~~~~~~~

```
linupdate --env ENV
```


Get current environment
~~~~~~~~~~~~~~~~~~~~~~~

```
linupdate --env
```


#############################################################


Modules
=======

List available modules
----------------------

```
linupdate --list-modules
```

Enable a module
---------------

```
linupdate --mod-enable MODULE
```

Disable a module
----------------

```
linupdate --mod-disable MODULE
```

Print module's dedicated commands
---------------------------------

```
linupdate --mod-exec MODULE --help
```

Execute module's dedicated command
----------------------------------

```
linupdate --mod-exec MODULE 
```


#############################################################
