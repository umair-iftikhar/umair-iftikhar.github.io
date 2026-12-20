---
title: "Smart Traffic Cones for Driving Tests"
parent: Idea Vault
nav_order: 17
permalink: /ideas/smart-traffic-cones/
---

# Smart Traffic Cones for Driving Tests
{: .fs-9 }

{: .idea }
LoRa-connected traffic cones that detect touches during driving-licence tests automatically.

| | |
|:--|:--|
| **Idea started** | August 2022 |
| **With** | — |
| **Category** | GovTech · IoT · Transport |
| **Status** | System designed and costed. |

---

## The problem

In a driving-licence test the examiner watches the cones by eye. A touched cone can be missed, or a candidate can argue about it, and the process is open to favouritism.

## The idea

Make every cone **report itself**.

### How it works

- **Smart cone:** a vibration and sound sensor detects any touch; an ESP32 LoRa module sends the event; a lithium battery with a small solar charger keeps it running all day.
- **Cone hub:** a LoRa gateway on a Raspberry Pi receives events from all cones on the track.
- **Server application:** records every test with time, candidate and which cone was touched; the result is decided automatically.
- Uses the building's network access point; no wiring on the track.

### Benefits

- Transparent, evidence-based results
- Less work for examiners
- A record of every test for audits and appeals

## Target market

Driving-licence test centres run by traffic police and transport departments, and private driving schools for practice.

## Background

This builds on the computerised driving-licence testing system I developed earlier.

## How it can grow

- Add cameras and GPS on the test vehicle for a full automated test.
- Live results on a screen for the candidate.

## Related ideas

- [Smart City LoRaWAN Network]({{ site.baseurl }}/ideas/smart-city-lorawan/)
