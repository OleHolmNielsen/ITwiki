.. _RaspberryPi_devices:

===================
RaspberryPi devices
===================

Click on a heading to expand or collapse it, or use the menu bar on the left.

This page describes how to install RaspberryPi_ devices.

.. _RaspberryPi: https://www.raspberrypi.com

OS download
===========

Download an appropriate `Raspberry Pi OS`_ image.
Read about the `Legacy version <https://www.raspberrypi.com/news/new-old-functionality-with-raspberry-pi-os-legacy/>`_
of the `Raspberry Pi OS`_ based on the Debian Buster release.

.. _Raspberry Pi OS: https://www.raspberrypi.com/software/operating-systems/

Write OS to an SD card
======================

A computer with an `SD card`_ writer is required, see https://www.raspberrypi.com/software/

The *sudo* password or root superuser password will be required to write to disk devices.

.. _SD card: https://en.wikipedia.org/wiki/SD_card

On a Linux computer there are several tools:

* The `GNOME disks`_ GUI tool, start from CLI by::

    gnome-disks &

  Use the menu item *Restore Disk Image...*.
  This tool can unzip compressed images on-the-fly.

.. _GNOME disks: https://wiki.gnome.org/Apps/Disks


* The `CLI procedure <https://www.xmodulo.com/write-raspberry-pi-image-sd-card.html>`_ can also used:

  * First identify the `SD card`_ block device::

      lsblk

    For example, the `SD card`_ device may be ``/dev/sdb``.

  * If the `SD card`_ already contains data, erase the card::

      sudo dd bs=4M if=/dev/zero of=/dev/sdb oflag=sync status=progress

    This can take several minutes.

  * Unzip the image file with ``unxz``, for example::

      unxz 2022-04-04-raspios-buster-armhf-lite.img.xz

  * Write the image file to the `SD card`_::

      sudo dd bs=4M if=/path/to/image of=/dev/sdb oflag=sync status=progress

    This can take several minutes.

OS updates
==========

After booting the OS, update the Debian OS by::

  sudo apt upgrade

Raspbian configuration
======================

Several settings must be updated:

* Keyboard layout
* Date and NTP
* Timezone
* SSH server

In the *Desktop* version edit the *Preferences*.  In the *Lite* version::

  sudo raspi-config

SSH server
----------

The SSH server is enabled in ``raspi-config`` under *Interface options*.

NTP client
----------

The NTP configuration from DHCP is ignored.
You have to configure the NTP server IP-address -in ``/etc/systemd/timesyncd.conf``, for example::

  NTP=192.38.82.136

and restart the service::

  systemctl restart systemd-timesyncd

Apache web server
-----------------

Install this package::

  apt install apache2

This will start the web server on port 80 (HTTP).

.. warning::

   Older versions of the Apache web server has critical security issues!
   Apache should be version 2.4.53 or newer, see https://httpd.apache.org/security/vulnerabilities_24.html.
   The Raspbian versions have these versions:

   * Bullseye: Apache version 2.4.53
   * Buster: Apache version 2.4.38 (insecure)
