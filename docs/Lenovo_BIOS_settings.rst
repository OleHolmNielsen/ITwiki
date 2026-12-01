.. _Lenovo_BIOS_settings:

======================================
Lenovo BIOS settings common to servers
======================================

Click on a heading to expand or collapse it, or use the menu bar on the left.

This page contains information about BIOS settings common to Lenovo servers.

Booting and BIOS configuration
==============================

* Press ``F1`` during start-up to enter the BIOS and firmware setup menus.
  In the BMC_ GUI you may also press ``Quick Actions`` and select the *Power Action* ``Boot Server to System Setup``.
* Press ``F10`` for PXE_ network boot.
* Press ``F12`` for a one-time boot menu with all available selections.

Note: The Lenovo UEFI_ boot goes through PEI_ and DXE_ phases before booting the OS.

Setting one-time boot device from the BMC CLI
------------------------------------------------

If you can login to the BMC_ CLI, you can set a one-time boot device::

  # ssh -i .ssh/id_dsa <BMC-address>
  Password:
  system> pxeboot -en enabled
  ok

Note that you may have to specify a single, working SSH key.

.. _UEFI: https://en.wikipedia.org/wiki/UEFI
.. _PEI: https://uefi.org/specs/PI/1.8/V1_Services_PEI.html
.. _DXE: https://uefi.org/specs/PI/1.8/V2_Overview.html
.. _PXE: https://en.wikipedia.org/wiki/Preboot_Execution_Environment
.. _MAC address: https://en.wikipedia.org/wiki/MAC_address
.. _BMC: https://en.wikipedia.org/wiki/Intelligent_Platform_Management_Interface#Baseboard_management_controller
.. _DHCP: https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol

Ethernet MAC address from BMC GUI
===================================

The system's Ethernet `MAC address`_ required for configuring the server's
Linux Ethernet interface(s) in DHCP_.
This can be read from the BMC_ GUI interface:

* In the BMC_ web GUI go to ``Inventory->PCI Adapters`` and locate the desired Ethernet interface for the Linux OS.
  Click the right-arrow on the adapter, then select ``Physical ports`` and locate the ``Burned-in Address`` (`MAC address`_).
  The `MAC address`_ must be added to the DHCP_ server's configuration.

* Optional: It *may* be possible afterwards to find the adapter `MAC address`_ in the menu item ``Server Configuration``
  and click on the ``Adapters`` menu.
  Identify the desired network adapter and read the `MAC address`_ the ``Permanent Address`` heading.

XClarity Provisioning Manager
==================================

Initial BMC_ login credentials are::

  Username: USERID
  Password: PASSW0RD   (Note the zero!)

Notes:

* At the first login the user ``USERID`` is **required to change the password**.
  By default the password must be at least 10 characters long and have some complexity.

* If using SSH login and you have several SSH_ authentication key files (``$HOME/.ssh/id_*``) they will be tried in turn, 
  and since the BMC_ accepts a maximum of 5 failed login attempts, SSH_ logins may fail with the error::

    Received disconnect from 10.x.x.x port 22:2: Too many authentication failures

  Workaround: Specify only one selected key to the SSH_ command, for example::

    ssh -i $HOME/.ssh/id_rsa <BMC_hostname>

.. _SSH: https://en.wikipedia.org/wiki/Secure_Shell

Minimal configuration of the BMC of a new server or replaced motherboard
=============================================================================

At our site the following minimal settings are required to configure a new server
or a replacement motherboard in an existing server.  

The BMC_ setup is accessed via the physical console or BMC_ web GUI.
Login with the above credentials.

Note: These settings were made with XCC/BMC_ firmware versions dated from the fall of 2025.
Older or newer firmwares may behave slightly differently.

Most settings can be made using the ``onecli config replicate`` command during our automated OS installation
(the script name is ``83_Lenovo_OneCLI``).
However, some of the settings **must** be made manually in the BMC GUI 
because the ``onecli config replicate`` command cannot perform these tasks.

You **must** change the ``BMC Configuration->Network`` settings:

* Select ``Obtain Hostname from DHCP``.
  Alternatively, change the ``Host Name`` field to the BMC_'s DNS_ name. 

* In the ``Ethernet Configuration`` field ``Method`` menu change the setting to ``DHCP enabled``
  in stead of the default ``First DHCP, then static IP``
  so that the BMC_ does not fall back to an unreachable private IP-address!

* Set ``IPv6`` to ``Disabled``.

* When done press ``Apply``.

* Go to the ``User/LDAP`` menu.
  Edit the user ``root`` (a small pencil icon).
  In ``User accessible interface`` use the pull-down menu to add also ``IPMI over Lan``.
  After this you are requested to enter a new password for the renamed ``root`` user.
  Then click ``Apply``.

MANUAL configuration of the BMC of a new server or replaced motherboard
=============================================================================

Most settings can be made using the ``onecli config replicate`` command during our automated OS installation
(the script name is ``83_Lenovo_OneCLI``),
but if you need to perform manual configurations,
all the steps are listed below.

BMC date and time configuration
-------------------------------------

The BMC_ internal date and time configuration is made by clicking on the *clock icon* in the 
GUI's upper right corner.
You can choose to:

* Sync date and time with the server's OS or with an NTP_ server.

* Select the *Time Zone Offset* (our systems are in *Central Europe Time* UTC+01:00).

* Automatically adjust for *Daylight Saving Time* (DST).

.. _NTP: https://en.wikipedia.org/wiki/Network_Time_Protocol

BMC user configuration
------------------------

Go to the ``BMC Configuration -> User/LDAP`` menus and modify the login credentials as follows.

Click on ``Global Settings``:
 
1. Deselect ``Force to change password on first access`` 
2. Deselect ``Complex password required`` 
3. Set ``Minimum password length`` to ``8`` (or according to your site security policies).
4. Change ``Minimum password change interval`` to ``0`` so that you can change the password as needed.

In the ``User/LDAP`` menu it is preferable to change the BMC_ local ``User name``
from the factory default value of ``USERID`` to ``root``.
Unfortunately, it is **no longer possible** to change a BMC_ user name while that user is logged in!

Therefore a complicated procedure is required for the user name change:

* Click on ``+ Create`` to create a new **temporary user**, say, ``root3``.
  Enter a password for the ``root3`` user and click **Apply**.
  Note: The ``root3`` user will have an ``ID=3`` value as shown by the Linux command
  (if the OS is up and running)::

    ipmitool user list 2

* Logout user ``USERID`` from the BMC_ GUI, and login again as the ``root3`` user.

* Go to the ``User/LDAP`` menu and edit the user (a small pencil icon) to
  change the original user name ``USERID`` into ``root``.
  In user's ``User accessible interface`` use the pull-down menu to add also ``IPMI over Lan``.
  After this you are requested to enter a new password for the renamed ``root`` user.
  Then click ``Apply``.

* Logout user ``root3`` of the BMC_ GUI, and login again as the ``root`` user.

* Recommended for security: In the ``User/LDAP`` menu delete the temporary ``root3`` user.

.. _OneCLI: https://support.lenovo.com/us/en/solutions/ht116433-lenovo-xclarity-essentials-onecli-onecli

BMC Security
--------------

You may change the ``BMC Configuration->Security`` settings:

* If desired set the ``IPMI SEL Log Wrapping`` to ``Enabled``.

While this is theoretically a security risk,
we prefer to store all the latest IPMI SEL Log events even if the Log has become full,
so Log wrapping is preferres.

BMC network settings
----------------------

You may change the ``BMC Configuration->Network`` settings:

* Change the ``Network Interface Port`` (if available) to ``Dedicated`` (default may be LOM).
  Note that the ports' `MAC address`_ are different for the different Ethernet ports!

* Select ``Obtain Hostname from DHCP``.
  Alternatively, change the ``Host Name`` field to the BMC_'s DNS_ name. 

* In the ``Ethernet Configuration`` field ``Method`` menu change the setting to ``DHCP enabled``
  in stead of the default ``First DHCP, then static IP``
  so that the BMC_ does not fall back to an unreachable private IP-address!

* Set ``IPv6`` to ``Disabled``.

* When done press ``Apply``.

Modify the ``DNS and DDNS`` settings:

* Change DNS_ ``Preferred address type`` to ``IPv4``.

* Change DDNS_ to ``Disabled``.

* Disable ``Use DNS to discover Lenovo XClarity Administrator``.

  Explanation: By default the BMC_ will periodically search DNS_ for a `SRV record`_ ``_lxca._tcp`` in your DNS_ domain.
  If an LXCA_ instance is found, the BMC_ will attempt to announce its presence to the selected address of LXCA_ instance.

  Note: Your network may have a DNS_ configuration which advertises the address of a *Lenovo XClarity Administrator* (LXCA_) instance.
  Lenovo offers a **90 days trial license** for LXCA_.

* When done press ``Apply``.

Optional: If your server is actually up and running a Linux OS,
you can also use OneCLI_ to configure BMC_ network parameters,
see the :ref:`XClarity_Essentials_OneCLI` page.

.. _DDNS: https://en.wikipedia.org/wiki/Dynamic_DNS
.. _LXCA: https://sysmgt.lenovofiles.com/help/index.jsp?topic=%2Fcom.lenovo.lxca.doc%2Flxca_overview.html
.. _DNS: https://en.wikipedia.org/wiki/Domain_Name_System
.. _SRV record: https://en.wikipedia.org/wiki/SRV_record

IPMI over Lan
...................

In ``Service Enablement and Port Assignment`` enable the ``IPMI over LAN``.
The web GUI says::

  The current security settings require incoming IPMI over LAN connection to use cipher suite ID 17.
  If you are using the IPMItool utility (prior to version 1.8.19), you must specify the option “-C 17” to connect to this management controller.

When using the Linux FreeIPMI_ CLI commands use the `-I CIPHER-SUITE-ID` option, for example::

  ipmipower -I 17 -D LAN_2_0 ....

.. note::

   Some BMC_ brands (HPE, SuperMicro) unfortunately only support the default cipher suite ``-I 3`` and will reject connections with ``-I 17``.

.. _FreeIPMI: https://www.gnu.org/software/freeipmi/

Configuration using the console
==================================

While many settings can be performed in the BMC_ Web GUI,
processor and boot UEFI_ settings must be configured in the system console.

The BMC_ GUI has a ``Remote Console`` menu to open a console in a new browser tab.
Press ``F1`` during start-up to enter the BIOS and firmware setup menus.
In the BMC_ GUI you may also press ``Quick Actions`` and select the *Power Action* ``Boot Server to System Setup``.

.. _Lenovo_UEFI_Setup:

UEFI Setup
----------------

In the console go to the menu ``UEFI Setup``:

* In ``System Settings -> Processors`` select Disable SMT_ Mode (*Symmetric Multithreading*) aka Hyperthreading_ 
  for HPC compute nodes.
  For general IT loads you may keep the default SMT_ Mode setting.

* In ``System Settings -> Network -> Network Stack Settings`` you probably want to Disable ``IPv6 PXE Support``.

* In ``System Settings -> Network -> Network Boot Settings`` you have to **unconfigure PXE**
  for each individual NIC in the `MAC address`_ submenu that will never be used for network PXE_ booting:

  - Set ``UEFI PXE Mode`` to Disabled.
  - Set ``Legacy PXE Mode`` to Disabled.

* In ``Boot Manager -> Change Boot Order`` use + and - to change the boot order items (if desired) to 1) Network, 2) Hard disk.
  Press ``Commit Changes and Exit``.

* In ``Boot Manager -> Set Boot Priority -> Network Priority`` use + and - to move down the priority of IPv6.

* When done press ``Save Settings``.

* When all configuration is finished press ``Exit UEFI Setup`` and boot the server.

.. _SMT: https://en.wikipedia.org/wiki/Simultaneous_multithreading
.. _Hyperthreading: https://en.wikipedia.org/wiki/Hyper-threading
