---
title: Plane tracker with raspberry pi
published: 2026-01-02
description: ''
image: ''
tags: [Guide,Experience]
category: 'Guide'
draft: true 
lang: ''
---

# Why is it possible to track planes

Like other Mode S communications, ADS-B makes use of the 1090 megahertz transponder to transmit data. The protocol for ADS-B is open, and low-cost receivers can easily be used to intercept its signals. ADS-B is a feature of many planes to self trasmit its data, we can make sure of it by having a antenna and a USB dongle to decode the data. By using dump1090 and tar1090, we can visually "see" where the plane we are tracking are on the map.

# Resources

Raspberry Pi, SDR Antenna, a usb decoder dongle and some clever brain cells.

# Benefits

If you have used FlightRadar24 before, you might know this app is used to track planes with detailed information.

By setting up a plane tracker, you can supply data to majors sites (eg. FlightRadar24, FlightAware, ADSB-Exchange) and get free business plans. Those plans cost around 500 USD per year, but this setup only cost 20$ and can last as long as you want.

You also get a change to use another operating system. Get more used to the command line in Linux.

# Method

Firstly, you will need to find a palce to palce your antenna. For me, I don't have access to the roof, but I am living on the top floor, which kind of helped with the signal. But the best place to mount your antenna is on top of the roof, presumebly through the chimney. The higher up the antenna is, the better signal and better range you will get. If you decided to mount your by a window like me, you will counter problems with places flying lower or opposite direction of the window. For me, I can detect planes from 400km away on a clear day, but with places flying behind the walls, my antenna easily lost track of the planes.