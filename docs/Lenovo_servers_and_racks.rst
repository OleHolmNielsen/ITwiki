#########################
Lenovo servers and racks
#########################

Click on a heading to expand or collapse it, or use the menu bar on the left.

Servers, software, and storage
==============================

This page contains information about Lenovo servers and racks:

.. toctree::
   :maxdepth: 1

   Lenovo_BIOS_settings
   Lenovo_XClarity_BMC
   Lenovo_SD665_V3
   Lenovo_SD650-N_V3
   Lenovo_SD650-N_V2
   Lenovo_SR645_V3
   Lenovo_SR850_V3
   Lenovo_DW612S
   Vertiv_PDU

Lenovo product pages:

* `Lenovo rack`_ cabinet solutions.
* `Lenovo PDU`_ power distribution units.
* `Lenovo Neptune`_ liquid cooling technology.
* `Lenovo EveryScale`_ framework for data center solutions (formerly *Lenovo Scalable Infrastructure* or LeSI).
  See also Lenovo `EveryScale Best Recipes`_.

.. _Lenovo rack: https://lenovopress.lenovo.com/lp1287-lenovo-rack-cabinet-reference#availability=Available
.. _Lenovo PDU: https://lenovopress.lenovo.com/lp1556-lenovo-1u-switched-monitored-3-phase-pdu
.. _Lenovo EveryScale: https://lenovopress.lenovo.com/lp0900-lenovo-everyscale-lesi
.. _Lenovo Neptune: https://www.lenovo.com/us/en/servers-storage/neptune/
.. _EveryScale Best Recipes: https://support.lenovo.com/us/en/solutions/HT510136

Firmware and software download
==============================

Links to firmware and software download pages for specific products:

* `SD665 V3 <https://datacentersupport.lenovo.com/us/en/products/servers/thinksystem/sd665-v3/7d9p/downloads/driver-list/>`_
* `SD650N V3 <https://datacentersupport.lenovo.com/us/en/products/servers/thinksystem/sd650nv3/7d7n/downloads/driver-list/>`_
* `SD650N V2 <https://datacentersupport.lenovo.com/us/en/products/servers/thinksystem/sd650-n-v2/7d1n/downloads/driver-list/>`_
* `SR630 V3 <https://datacentersupport.lenovo.com/us/en/products/servers/thinksystem/sr630v3/7d73/downloads/driver-list/>`_
* `SR645 V3 <https://datacentersupport.lenovo.com/us/en/products/servers/thinksystem/sr645v3/7d9c/downloads/driver-list/>`_
* `SR850 V3 <https://datacentersupport.lenovo.com/us/en/products/servers/thinksystem/sr850v3/7d96/downloads/driver-list/>`_

Server firmware upgrades
==========================

In the BMC (XCC) GUI's ``Firmware Update`` window you may install update files.

The system product and SKU name can be read from the BMC (XCC) GUI's Home page.
You can also print the system information by these Linux commands::

  dmidecode -s system-product-name
  dmidecode -s system-sku-number
  dmidecode -s system-serial-number
  dmidecode -s bios-version

Go to the `Data Center Support`_ page and click on the ``Servers`` tile and select your server model:

* Select series: ``ThinkSystem``.
* Select subseries and search for the ``system product name``.
* Select machine type as the 4 first letters of the ``SKU number``.

Alternatively, just type in the ``System serial number`` in the search bar.

* The `Data Center Support`_ page including download pages.
* Firmware `Best practices <https://lenovopress.lenovo.com/lp0656-lenovo-thinksystem-firmware-and-driver-update-best-practices>`_.

.. _Data Center Support: https://datacentersupport.lenovo.com/us/en
