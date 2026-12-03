---
title: "Tunnel Radio Communication and Monitoring Systems: Lessons for Tbilisi"
description: "How leaky feeder cable and distributed antenna systems (DAS) keep radio communication, operations and emergency safety working inside metro tunnels, applied to deep-station, long-tunnel conditions like those found in Tbilisi, Georgia."
lang: "en"
date: 2026-12-03
country: "Georgia"
tags: ["tunnel radio", "leaky feeder", "tunnel safety", "M&E systems"]
draft: false
heroImage: "/images/blog/thong-tin-vo-tuyen-tbilisi.svg"
heroImageAlt: "Cross-section diagram of a metro tunnel showing leaky feeder cable running along the tunnel ceiling connected to a ground-level base station"
---

## Why tunnels need a dedicated radio communication system

Ordinary radio signals — cellphone or two-way radio — barely penetrate the ground and thick concrete structure surrounding a metro tunnel. Without a dedicated engineering solution, operations staff, rescue teams and passengers effectively lose contact the moment a train enters the tunnel, which is a serious risk during an incident, a fire, or an evacuation. In metro systems with deep stations and long tunnels, such as Tbilisi — where hilly terrain pushes many stations well below the surface — keeping communication continuous from one end of a tunnel to the other matters even more, since travel time to a safe point or emergency exit tends to be longer than on shallower sections of track.

## Two core technologies: leaky feeder and distributed antenna systems

- **Leaky feeder cable** is a specialized coaxial cable with small gaps in its outer shielding that let radio signal "leak" out and back in continuously along its entire length. Strung along the tunnel ceiling or wall, it effectively acts as one long, continuous antenna — well suited to the narrow, elongated geometry of a metro tunnel.
- **Distributed Antenna Systems (DAS)** use multiple discrete antennas spaced at calculated intervals, linked by fiber-optic or coaxial cable to signal amplifiers. DAS typically supports higher data capacity, making it well suited to carrying several services at once — operations radio, public mobile networks, Wi-Fi — over the same infrastructure.

Many metro systems combine both: leaky feeder along the bulk of the running tunnel, where installation and maintenance costs are lower, and DAS at stations, where capacity and bandwidth demands are higher.

## System components and how it works

Signal from a base station, typically housed in a technical room at a station or on the surface, is amplified and fed into the leaky feeder cable or antenna network through repeaters spaced to compensate for signal attenuation along the tunnel. The system is designed with backup power (UPS, generator) so it keeps working during a mains power failure — a hard requirement for any communication system tied to life safety. This network typically carries, at the same time: operations and rescue team radio traffic, dedicated emergency communication channels, and, depending on the system, public mobile phone signal for passengers.

## Monitoring requirements and integration with safety systems

A tunnel radio system doesn't operate in isolation — it needs to be tightly integrated with the operations control center (OCC) and with fire detection and emergency ventilation systems:

- **Continuous monitoring of cable and amplifier condition** to catch damage, cable breaks or signal degradation early, before coverage gaps appear.
- **Priority partitioning of signal traffic** — in an emergency, operations and rescue team communication must take absolute priority over ordinary data traffic.
- **Periodic coverage testing** along the full length of the tunnel, especially at junctions, curves and near deep stations, where signal attenuation tends to be greatest.
- **Compatibility with external emergency responders' radio equipment** (police, fire services), so those agencies can use the same infrastructure when they need to access the tunnel during an incident.

## Takeaways

Leaky feeder and DAS systems are foundational infrastructure, often overshadowed by more visible M&E systems like train signaling or traction power, yet they are what determines how effectively an incident can be responded to. For systems with deep stations like Tbilisi, where travel time to a safe point runs longer than average, redundant design, proactive monitoring and periodic coverage testing need to be built into operational planning from the design stage onward — not added as an afterthought once the tunnel is already built.
