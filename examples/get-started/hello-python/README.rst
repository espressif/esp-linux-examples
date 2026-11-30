Hello Python
============

``hello-python`` is a minimal Python script for ESP SoCs running Linux. It
prints one line with the Python version and the machine type. The script needs
no cross-compilation: the ``python3`` interpreter on the target runs it
directly.

Prerequisites
-------------

* An ESP SoC development board capable of booting Linux
* A target root filesystem that includes ``python3``
* An SD card, if the script is not already part of the root filesystem image

Example Folder Contents
-----------------------

The example contains one Python script under ``src/`` and uses a Makefile to
install it.

.. code-block:: text

   ├── kconfig.fragment        Optional Linux kernel configuration requirements
   ├── Makefile                Install instructions
   ├── README.rst              This file
   └── src
       └── hello.py            Application script

Build
-----

The script requires no compilation, so ``make`` has no build step. To stage the
script into a root filesystem or packaging directory, use the ``install``
target with ``DESTDIR`` (default ``prefix=/usr``, ``bindir=$(prefix)/bin``).
The Makefile creates the destination directory and sets the execute
permission:

.. code-block:: bash

   make DESTDIR=/path/to/rootfs install

Deploy
------

Staging for Image or Package Creation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Install the script into a root filesystem or packaging directory:

.. code-block:: bash

   make DESTDIR=/path/to/rootfs install

This installs the script as ``/usr/bin/hello-python`` inside the staged root
filesystem. For a read-only root filesystem such as cramfs, rebuild and reflash
the image after staging the script.

Using an SD Card
~~~~~~~~~~~~~~~~

Insert the Linux SD card into the host and use ``lsblk -f`` to identify the
ext4 root filesystem partition, normally the partition labelled ``rootfs``.
Do not select the FAT boot partition. Mount the root filesystem and install the
script:

.. code-block:: bash

   sudo mkdir -p /mnt/rootfs
   sudo mount /dev/sdX2 /mnt/rootfs
   sudo make DESTDIR=/mnt/rootfs install

Replace ``/dev/sdX2`` with the partition reported by ``lsblk -f``. If the
desktop already mounted the partition, use its existing mount point as
``DESTDIR`` instead.

Flush pending writes and unmount every partition from the SD card before
removing it:

.. code-block:: bash

   sync
   sudo umount /mnt/rootfs

Run
---

Boot Linux and run:

.. code-block:: console

   # hello-python

Example Output
--------------

.. code-block:: console

   # hello-python
   Hello, ESP Linux! This is Python 3.12.15 on riscv32

The Python version shown depends on the interpreter installed in the root
filesystem.

Kernel Configuration Fragment
-----------------------------

This example does not require any additional kernel options, so the included
``kconfig.fragment`` contains no ``CONFIG_`` entries. See :doc:`hello-world`
for how to merge a fragment.

Troubleshooting
---------------

* **python3: not found:** The root filesystem has no Python interpreter. Check
  with ``python3 -V`` and add Python 3 to the root filesystem.
* **ModuleNotFoundError:** Root filesystems built for small flash devices often
  ship a reduced standard library. List the available modules with
  ``ls /usr/lib/python3.*/`` before adding imports to the script.
* **Slow first start:** The interpreter and its standard library are read from
  flash on the first run, so later runs start faster. ``python3 -X importtime
  /usr/bin/hello-python`` prints the time spent in each import.
