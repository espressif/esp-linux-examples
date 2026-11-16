ESP Linux Board Support File Layout Design Pattern
==================================================

This document defines a common file layout and layering model for ESP Linux
board support across chips, development boards, use cases, and build systems.

1. Model
--------

Board support files are grouped by responsibility:

* **Device Tree:** Describes hardware.
* **Kernel configuration:** Selects kernel features.
* **Root filesystem content:** Provides files installed in the target root filesystem.
* **Build-system configuration:** Selects and assembles the Device Tree,
  kernel, bootloader, packages, root filesystem, firmware, and image settings.

Each category uses the layers relevant to its responsibility:

* Device Tree uses
  - SoC layer;
  - development-board layer;
  - scenario layer.
* Kernel configuration uses
  - base layer;
  - generic layer;
  - scenario layer.
* Root filesystem content uses
  - generic layer;
  - scenario layer.
* Build-system configuration uses
  - base layer;
  - scenario layer.

Base and generic layers are reusable. A scenario layer contains only the increment required by one use case.

2. Device Tree
--------------

2.1. SoC
^^^^^^^^^

The SoC Device Tree is maintained in ``esp-linux``:

.. code-block:: text

   esp-linux/
   └── arch/<arch>/boot/dts/espressif/
       ├── <soc>.dtsi
       └── Makefile

The ``<soc>.dtsi`` describes resources present in every product using the
chip:

* CPUs, memory regions, and buses;
* interrupt controllers;
* clock and reset controllers;
* pinctrl and GPIO controllers and their available ranges;
* on-chip peripheral nodes, with board-dependent peripherals disabled by default;
* register ranges, interrupts, clocks, and resets;
* SoC-inherent interconnects and DMA request mappings.

.. note::

   The SoC ``.dtsi`` defines available pin functions and routing fixed by the
   SoC hardware. Development-board-specific IOMUX or GPIO matrix routing
   belongs in the board ``.dts``; scenario-specific routing belongs in the
   scenario ``.dtso``.

The SoC ``.dtsi`` should not contain development-board-specific pin
assignments, external devices, optional expansion hardware, or
scenario-specific enablement.

2.2. Development Board
^^^^^^^^^^^^^^^^^^^^^^

Device Trees for ESP Linux-supported development boards listed on Espressif's
official `ESP DevKits <https://www.espressif.com/en/products/devkits>`_
page are maintained in ``esp-linux``:

.. code-block:: text

   esp-linux/
   └── arch/<arch>/boot/dts/espressif/
       ├── <soc>.dtsi
       ├── <soc>-<devkit>.dts
       └── Makefile

The ``<soc>-<devkit>.dts`` includes ``<soc>.dtsi`` and describes
hardware physically present on the board:

* the board model and aliases;
* board-selected pin functions and fixed IOMUX or GPIO matrix routing;
* on-board devices and bus addresses;
* regulators, PHYs, clocks, and GPIO control signals;
* fixed connectors, endpoints, and bus topology;
* SoC peripherals permanently enabled by the board.

The SoC ``.dtsi`` and development-board ``.dts`` together form the base
hardware description. The board file must not contain optional expansion
hardware or settings required by one scenario.

2.3. Scenario
^^^^^^^^^^^^^

A scenario ``.dtso`` contains only the hardware increment for one use case,
such as ``blink``, ``usb_host``, or ``sd_rootfs``.

It may:

* select functions and routing for reusable pins exposed by the same physical
  board;
* describe optional hardware connected to those pins;
* enable an optional controller;
* add an expansion board or external device;
* override hardware-description properties valid only for that scenario, such
  as GPIO polarity or an optional device's maximum frequency.

.. note::

   Routing that represents fixed PCB wiring belongs in the board ``.dts``, not
   in a scenario overlay.

The overlay references labels from the SoC ``.dtsi`` and development-board
``.dts``. It must not duplicate either base file.

3. Kernel Configuration
-----------------------

Kernel configuration is built from a base defconfig and optional fragments.

3.1. Base
^^^^^^^^^

The base kernel defconfig is maintained in ``esp-linux``:

.. code-block:: text

   esp-linux/
   └── arch/<arch>/configs/
       └── <kernel-defconfig>

It enables the architecture and common kernel features required to boot the
SoC. It must not contain options required only by one build system or scenario.

3.2. Generic
^^^^^^^^^^^^

A generic kernel fragment adds kernel ``CONFIG_*`` options shared by
configurations within one build-system project. It is maintained with the
build-system files and is optional when no shared increment is required.

3.3. Scenario
^^^^^^^^^^^^^

A scenario kernel fragment adds only the kernel ``CONFIG_*`` options required
by one scenario, such as an optional device driver or kernel subsystem. It is
optional when the scenario needs no additional kernel option.

Kernel fragments are increments, not complete kernel configurations.
Each build-system entry point must explicitly select the applicable generic
and scenario fragments. The selection mechanism is build-system-specific.

4. Root Filesystem Content
--------------------------

Root filesystem content consists of files installed into the target
filesystem. Package selection is part of the build-system configuration, not
this category.

4.1. Generic
^^^^^^^^^^^^

Generic root filesystem content contains configuration files, service files,
and startup scripts shared by configurations within one build-system project.

4.2. Scenario
^^^^^^^^^^^^^

Scenario root filesystem content contains only files required by one scenario.
It must remain separate from generic content so that adding a scenario does not
change the base root filesystem.

5. Build-System Configuration
-----------------------------

Build-system configuration is the top-level entry point that selects and
assembles the Device Tree, kernel and bootloader configuration, packages, root
filesystem content, firmware, and image settings.

Bootloader configuration fragments are build-system inputs in this model.
They follow the same generic and project-specific split as kernel fragments
but remain in a separate directory.

5.1. Base
^^^^^^^^^

A base build-system configuration identifies one SoC, development board, and
boot medium. It selects:

* the base Device Tree;
* the base kernel defconfig and any generic kernel fragment;
* the base package set and generic root filesystem content;
* bootloader configuration and any generic bootloader fragment;
* firmware, root filesystem, and image-generation settings.

5.2. Scenario
^^^^^^^^^^^^^

A scenario build-system configuration selects the same base inputs plus only
the scenario ``.dtso``, kernel or bootloader fragments, packages, and root
filesystem content that are required.

Buildroot represents these entry points with defconfigs. Yocto distributes the
same responsibilities across machine, image, recipe, packagegroup, and feature
metadata.

6. Buildroot Mapping
--------------------

The target layout for ``esp-buildroot-external`` is:

.. code-block:: text

   esp-buildroot-external/
   ├── <project>/
   │   ├── external.desc
   │   ├── Config.in
   │   ├── external.mk
   │   ├── configs/
   │   │   └── espressif_<soc>_<devkit>_<boot-media>_<project>_defconfig
   │   ├── dts/
   │   │   └── espressif/
   │   │       ├── <soc>-<product>.dts
   │   │       └── <soc>-<devkit>-<project>.dtso
   │   ├── fragments/
   │   │   ├── linux/
   │   │   │   ├── generic.fragment
   │   │   │   └── <project>.fragment
   │   │   └── uboot/
   │   │       ├── generic.fragment
   │   │       └── <project>.fragment
   │   ├── rootfs_overlay/
   │   │   ├── generic/
   │   │   └── <project>/
   │   ├── package/                 # Optional
   │   ├── post-image.sh            # Optional
   │   └── ...
   └── ...

The ``dts/``, fragment, root filesystem, package, and image-script entries are
present only when the project needs them.

The four categories map to the target Buildroot layout as follows:

* Device Tree files come from ``esp-linux`` and the project's ``dts/``
  directory.
* Kernel configuration comes from the ``esp-linux`` base defconfig and the
  project's optional ``fragments/linux/`` directory.
* Root filesystem content comes from the project's ``rootfs_overlay/``
  directory.
* The project's defconfigs under ``configs/`` are complete build-system entry
  points. They may select U-Boot configuration increments from
  ``fragments/uboot/`` and packages from ``package/``.

Each project owns its Device Tree files, Linux and U-Boot fragments, root
filesystem content, packages, and image scripts. Generic fragments and root
filesystem content may be reused by multiple defconfigs within that project;
they are not shared implicitly with sibling projects. U-Boot fragments use the
same generic and project-specific split as Linux fragments.

Each defconfig passes selected Linux and U-Boot fragment paths through
``BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES`` and
``BR2_TARGET_UBOOT_CONFIG_FRAGMENT_FILES``, respectively.

A project defconfig is named:

.. code-block:: text

   espressif_<soc>_<devkit>_<boot-media>_<project>_defconfig

It explicitly selects the kernel source and base defconfig, Device Tree,
fragments, packages, root filesystem content, bootloader, firmware, and image
settings required by the project. It is complete and does not implicitly
inherit another project's defconfig.

A baseline image may be represented by another independent project tree, such
as ``base/``. Its defconfig omits the project suffix:

.. code-block:: text

   espressif_<soc>_<devkit>_<boot-media>_defconfig

6.1. ESP32-S31 Example
^^^^^^^^^^^^^^^^^^^^^^

Under the target layout, the ESP32-S31-Function-CoreBoard-1 with the ``blink``
scenario would use:

.. code-block:: text

   esp-linux/
   ├── arch/riscv/configs/
   │   └── esp32s31_minimal_defconfig
   └── arch/riscv/boot/dts/espressif/
       ├── esp32s31.dtsi
       └── esp32s31-function-core-board-1.dts

   esp-buildroot-external/
   └── blink/
       ├── external.desc
       ├── Config.in
       ├── external.mk
       ├── configs/
       │   └── espressif_esp32s31_function_core_board_1_nor_blink_defconfig
       ├── dts/
       │   └── espressif/
       │       └── esp32s31-function-core-board-1-blink.dtso
       ├── fragments/
       │   └── linux/
       │       ├── generic.fragment
       │       └── blink.fragment
       ├── rootfs_overlay/
       │   ├── generic/
       │   └── blink/
       ├── package/
       └── post-image.sh

The Blink defconfig explicitly selects the base kernel and board Device Tree
plus the Blink ``.dtso``, fragments, packages, root filesystem content, and
image settings from this project tree.

7. Yocto Mapping
----------------

Yocto uses the same Device Tree, kernel configuration, root filesystem, and
build-system responsibilities, expressed through Yocto metadata:

.. code-block:: text

   meta-espressif/
   ├── conf/machine/
   │   └── <machine>.conf
   ├── recipes-kernel/linux/
   │   ├── linux-esp_%.bbappend
   │   └── files/
   │       ├── <soc>-<devkit>.cfg
   │       ├── <soc>-<devkit>-<scenario>.cfg
   │       └── <soc>-<devkit>-<scenario>.dtso
   ├── recipes-core/images/
   │   ├── esp-image-core.bb
   │   └── esp-image-<scenario>.bb
   └── recipes-support/
       └── <scenario>/

The machine configuration selects the SoC, development board, kernel Device
Tree, bootloader, and boot medium.

The generic kernel configuration is shared by every configuration for that
machine. A scenario kernel fragment contains only the additional options
required by that scenario. The machine or kernel recipe metadata must
explicitly select the applicable ``.cfg`` files.

``esp-image-core`` selects the base packages and generic root filesystem
content. A scenario image recipe, packagegroup, or feature adds only
scenario-specific packages and root filesystem content.

Recipe and directory names may follow the conventions of the Yocto layer, but
the responsibilities remain the same:

* machine metadata selects the SoC and development-board Device Trees;
* generic kernel configuration and root filesystem content remain reusable;
* scenario metadata adds only scenario-specific increments;
* scenario metadata does not modify the base SoC ``.dtsi`` or
  development-board ``.dts``.
