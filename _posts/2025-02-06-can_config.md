---
title: "MCP2515 CAN bus on a Raspberry Pi Zero 2 W: setup, test and start at boot"
date: 2025-02-08 00:00:00 -0500
categories: [linux]
tags: [linux, raspberry pi, can, embedded]
description: Set up an MCP2515 CAN module on a Raspberry Pi Zero 2 W, bring up can0, test it with can-utils and make it start at boot.
---

These notes are for a common MCP2515 SPI module wired to the Raspberry Pi's SPI0 bus, with its INT pin on GPIO25.

## Enable the driver

In order to config a driver add this to the boot config file. It is
*/boot/firmware/config.txt* on Raspberry Pi OS Bookworm and newer, and */boot/config.txt* on older releases:

    dtparam=spi=on
    dtoverlay=mcp2515-can0,oscillator=8000000,interrupt=25

`oscillator` must match the crystal on your module: many cheap boards use 8 MHz, others 16 MHz (`16000000`).
`interrupt` is the GPIO the INT pin goes to. Reboot after the change.

## Bring the interface up

    sudo /sbin/ip link set can0 up type can bitrate 500000

Now CAN can be seen here

    ip -details link show can0

To stop CAN if some error appears or resource is not released properly:

    sudo /sbin/ip link set can0 down

## Test it

Install the CAN tools, then listen in one terminal and send a frame from another. A frame only goes out
when another node on the bus acknowledges it, so connect a second device (and 120 Ω termination):

    sudo apt install can-utils
    candump can0
    cansend can0 123#DEADBEEF

## Start at boot

To bring `can0` up automatically, let systemd-networkd manage it. Create `/etc/systemd/network/80-can.network`:

    [Match]
    Name=can0

    [Link]
    RequiredForOnline=no

    [CAN]
    BitRate=500K

Then enable the service:

    sudo systemctl enable --now systemd-networkd
