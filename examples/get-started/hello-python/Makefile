# SPDX-FileCopyrightText: 2026 Espressif Systems (Shanghai) CO LTD
#
# SPDX-License-Identifier: CC0-1.0

SOURCE := src/hello.py

prefix ?= /usr
bindir ?= $(prefix)/bin
DESTDIR ?=
INSTALL ?= install

.PHONY: all install clean

# A Python script needs no build step; the python3 interpreter on the target runs it.
all:

install:
	$(INSTALL) -d $(DESTDIR)$(bindir)
	$(INSTALL) -m 0755 $(SOURCE) $(DESTDIR)$(bindir)/hello-python

clean:
