Hello World
===========

``hello-world`` is a minimal Linux userspace application for ESP SoCs.

Prerequisites
-------------

* An ESP SoC development board capable of booting Linux
* An SD card
* A RISC-V Linux cross-compiler compatible with the target root filesystem

Example Folder Contents
-----------------------

The example contains one C source file under ``src/`` and uses a Makefile to
build the ``hello-world`` executable.

.. code-block:: text

   ├── kconfig.fragment        Optional Linux kernel configuration requirements
   ├── Makefile                Build instructions
   ├── README.rst              This file
   └── src
       └── hello_world.c       Application source

Build
-----

Ensure that a RISC-V Linux cross-compiler is installed. Ensure the compiler
``bin`` directory has been added to ``PATH``, or pass the complete compiler
prefix to ``make`` manually:

.. code-block:: bash

   make CROSS_COMPILE=/path/to/toolchain/bin/riscv64-esp-linux-musl-

When a build system already sets ``CC`` in the environment or on the ``make``
command line, the Makefile uses that compiler directly and honours
``CPPFLAGS``, ``CFLAGS``, and ``LDFLAGS``. To stage the built executable into a
root filesystem or packaging directory, use the ``install`` target with
``DESTDIR`` (default ``prefix=/usr``, ``bindir=$(prefix)/bin``):

.. code-block:: bash

   make DESTDIR=/path/to/rootfs install

Run ``make clean`` before rebuilding with a different toolchain. The executable
is written to ``build/hello-world``.

Deploy
------

Using an SD Card
~~~~~~~~~~~~~~~~

Insert the Linux SD card into the host and identify its root filesystem
partition:

.. code-block:: bash

   lsblk -f

Select the Linux root filesystem partition, normally the ext4 partition
labelled ``rootfs``. Do not select the FAT boot partition.

Create a mount point and mount the root filesystem partition:

.. code-block:: bash

   sudo mkdir -p /mnt/rootfs
   sudo mount /dev/sdX2 /mnt/rootfs

Replace ``/dev/sdX2`` with the root filesystem partition reported by
``lsblk -f``. If the desktop has already mounted the partition, either use its
displayed mount point or unmount it before mounting it at ``/mnt/rootfs``.

Install the executable into the SD card root filesystem. The Makefile creates
the destination directory and sets the executable permissions:

.. code-block:: bash

   sudo make DESTDIR=/mnt/rootfs install

Flush pending writes and safely unmount every partition from the SD card before
removing it. For example, if only the root filesystem was mounted manually:

.. code-block:: bash

   sync
   sudo umount /mnt/rootfs

If the desktop automatically mounted other partitions from the same card, such
as a FAT boot partition, unmount those mount points as well.

Insert the SD card into the target. If the board boots a root filesystem from
internal flash by default, configure the bootloader to use the SD card root
filesystem. The required commands and partition number are board-specific.
Boot Linux and run:

.. code-block:: console

   hello-world

Example Output
--------------

.. code-block:: console

   # hello-world
   Hello, ESP Linux!

Kernel Configuration Fragment
-----------------------------

The included ``kconfig.fragment`` shows where an example can declare additional
kernel configuration requirements. This example does not require any additional
kernel options, so the fragment contains no ``CONFIG_`` entries.

To merge a fragment when working directly with the Linux kernel:

.. code-block:: bash

   ARCH=riscv scripts/kconfig/merge_config.sh \
       -O <build-dir> \
       <base-config> \
       <config-fragment>

Troubleshooting
---------------

* **Permission denied when running:** Check that the installed executable has
  execute permission with ``ls -l /usr/bin/hello-world``.
