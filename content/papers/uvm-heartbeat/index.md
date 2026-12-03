+++
title = "Mastering UVM: UVM Heartbeat"
description = "Detect stalled UVM simulations early by monitoring testbench activity."
author = "David Larson"
+++

This paper walks through configuring `uvm_heartbeat` to detect stalled testbench activity and end a simulation before the global timeout. It shows how to monitor existing run-phase objections and report outstanding objections when the heartbeat fails.

{{< paper-pdf "uvm-heartbeat.pdf" >}}
