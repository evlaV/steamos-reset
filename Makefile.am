# SPDX-License-Identifier: GPL-2.0+

# Copyright © 2022-2023,2026 Collabora Ltd
# Copyright © 2022-2023,2026 Valve Corporation

SHELL      := /bin/bash

BACKENDS   := status os-status boot-status factory-reset clear
SH_LIBS    := holo-reset.sh
CLI        := holo-reset-tool
POLICY     := org.valve.holo-reset.policy
BUILT      := holo-reset.sh $(CLI) $(POLICY)
CLEANFILES  = $(BUILT)

pkglibexec_SCRIPTS = $(BACKENDS) $(SH_LIBS)

polkitactiondir   = $(datadir)/polkit-1/actions
polkitaction_DATA = $(POLICY)

do_subst = sed -e 's|@pkglibexecdir[@]|$(pkglibexecdir)|g'

.PHONY: install clean debug-build

all: $(BUILT)
binaries: $(BUILT)

debug-build:
	@echo built: $(BUILT)

$(CLI): $(CLI).in Makefile
	$(AM_V_GEN)$(do_subst) $< > $@

$(POLICY): $(POLICY).in Makefile
	$(AM_V_GEN)$(do_subst) $< > $@

$(BACKENDS):

install-exec-hook: all
	install -d $(DESTDIR)$(sbindir)
	install -m 0755 -t $(DESTDIR)$(sbindir) $(CLI)

uninstall-hook:
	rm -vf $(DESTDIR)$(sbindir)/$(notdir $(CLI))

clean-local:
distclean-local:
