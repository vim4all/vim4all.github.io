---
title: Networking tool to setup wifi connection in a terminal
date: 2025-02-08 00:00:00 -0500
categories: [linux]
tags: [linux, networking, networkmanager]
description: Connect to Wi-Fi from a Linux terminal with NetworkManager, using the nmtui menu or the nmcli command.
---

Just not to forget. On systems that use NetworkManager, this opens a text menu to pick a network and enter the password:

    sudo nmtui

The same from the command line, handy over SSH or in scripts:

    nmcli device wifi list
    sudo nmcli device wifi connect "SSID" password "PASSWORD"
    nmcli connection show
