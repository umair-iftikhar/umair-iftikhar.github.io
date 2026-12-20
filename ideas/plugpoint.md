---
title: "PlugPoint (EV Stations)"
parent: Idea Vault
nav_order: 18
permalink: /ideas/plugpoint/
---

# PlugPoint (EV Stations)
{: .fs-9 }

{: .idea }
A charging-station network and mobile app for electric motorcycles in Pakistan.

| | |
|:--|:--|
| **Idea started** | 31 August 2022 |
| **With** | — |
| **Category** | EV · Mobility · Clean Energy |
| **Status** | Concept, market research, validation survey, business model and product design done; shared publicly under Creative Commons. |

---

## The problem

- Pakistan is the world's **sixth-largest motorcycle market**. About 2.07 million motorcycles were made in 2015-16 (up from 1.78 million the year before), 99.9% are made locally, annual sales more than doubled between 2012 and 2018, and 2021 sales reached **1.72 million (+14.2%)**, one of the best results in Asia.
- Petrol prices pushed demand for motorcycles up by about 53%, and **12 companies** got licences to make or assemble electric vehicles.
- Many startups are entering electric motorcycles, but the industry faces **two big challenges:** no charging infrastructure, and load-shedding that makes home charging unreliable.
- To keep bikes affordable, batteries cover only **60–80 km** on average. Riders need to charge near their office or institute during the day.

### Why now

The **EV Policy of Pakistan 2020–2025** cut tax on imported EV parts to 1% and import duty on batteries and charging equipment to 1%.

## Product vision

> Maintain a charging infrastructure that increases the commute limit of electric motorcycles, and lets riders charge while they are at work or study.

## Target market

- **Users:** riders who travel 50–60+ km a day and spend PKR 8,000 or more a month on fuel.
- **Customers:** motorcycle riders, college and university students, office workers.
- **Persona — Abdul Sammad:** 30, product manager at a fintech startup in Lahore, earns about PKR 200,000 a month, rides 60+ km daily between home and office and uses the bike for shopping too; likes café-racer, touring and adventure bikes.

## Validation research

I ran an online survey of **42 people** (students and office workers) in Faisalabad, Islamabad, Lahore, Rawalpindi, Karachi and other cities.

| Finding | Result |
|:--|:--|
| Students vs job holders | 21 study, 21 work |
| Daily travel by petrol motorcycle | 31 of 42 (about 74%) |
| Median distance home to institute/office | 10 km |
| Median daily bike travel | about 28 km |
| Riders covering 50 km or more a day | about one in three |
| Median monthly fuel spend | about PKR 6,300 (average about PKR 9,000) |

This confirmed a large group of daily riders with high fuel costs — the core users for electric motorcycles and daytime charging.

## How it works for the rider

1. **Station finder** — find the nearest hub on a map and navigate with Google Maps.
2. **Availability** — see which charging points are free.
3. **Scan QR (or NFC)** to activate one port.
4. **Charge** while parked.
5. **Pay and go** — wallet or debit/credit card.

## Product design

### Components

| Component | Role |
|:--|:--|
| C-Hub | AC charging station |
| S-Hub | Battery swapping station (later phase) |
| Host | Business or individual that gives space and electricity |
| Host Portal | Web app where hosts see stats and earnings for their hubs |
| App + HubFinder | Mobile app for riders |
| Motorcycle Profile | Bike makers add their models; riders pick their bike at sign-up (up to 6) |

### Main features

- QR scan to start; one plug per scan — if unplugged, the rider must scan again
- Two rates: one while charging, one for parking time after charging
- Time and energy measured for every cycle, and the bill calculated
- Admin panel to create packages, user groups (manual or by rules) and assign packages
- Add new motorcycle makers and models available in Pakistan
- Add new stations with a host ID; calculate host electricity cost and earnings

### Hardware (C-Hub)

- AC 220 V / 50 Hz in and out; about 4.5 A per line
- 4G, Wi-Fi or Ethernet; card or QR payment
- Energy meter in every hub to calculate the host's cost
- Port switches off when unplugged
- **Safety:** over/under-voltage, overload, short-circuit, grounding, over-temperature, low-temperature, lightning, emergency-stop and leakage protection
- **Indoor hubs** only need to be water-resistant (cheaper); **outdoor hubs** need IP54 waterproofing, flame-retardant and dust-proof casing

### Infrastructure strategy

Start with **AC charging stations**, because today's bikes have fixed batteries — this covers the biggest market. Move slowly to **swapping stations** as battery-swap bikes arrive.

## Host model

Cafés, restaurants, office plazas, malls, distributor outlets, educational institutes and companies with staff parking can host a hub. The host provides space, electricity (commercial connection) and internet. PlugPoint pays the host's costs **plus a profit share** every month. Anyone can apply to host; the team checks feasibility, installs the hub and registers it in the app.

## Business model

### Revenue streams

1. Monthly subscriptions (e.g. packages of 22, 35 or 50 charges a month)
2. Single-charge payments
3. Profit from selling electric motorcycles
4. Battery-cell replacement after the warranty ends

### Campus partnership model

Partner with colleges and universities: students and staff buy electric motorcycles on **instalments**, and get **free charging** in campus parking during the instalment period. This increases bike sales and adds stations — and riders of other brands pay to charge.

### Business model canvas

- **Value:** charge quickly while parked; ride further without range anxiety.
- **Channels:** events and expos at educational institutes, social media, paid ads, YouTube, motorcycle companies.
- **Key partners:** electric motorcycle makers, educational institutes, commercial plazas, parking managers, companies with staff parking, restaurants and cafés.
- **Key activities:** run servers, install stations, rent parking space, answer customers, R&D on stations.
- **Costs:** mostly team, infrastructure and paid marketing.

### SWOT

| Strengths | Weaknesses |
|:--|:--|
| Uses existing parking and electricity; scalable investment; easy to add solar | Only for two-wheelers at first; charging takes time; no seasonal energy storage |
| **Opportunities** | **Threats** |
| New business models; growth of renewable energy; electricity already everywhere | Change in fuelling habits is slow; uncertain consumer behaviour; possible government policy changes |

## Competitors studied

Local EV and charging apps in Pakistan, and international networks such as Ather Grid and Tata Power EV (India), Zeon Charging, Chargemap, and Gogoro battery-swap stations (Taiwan).

## Future scope

- **Solar-powered stations** to beat load-shedding
- **Fast-charging stations with advertising screens** for extra revenue
- Battery swapping network

## Open idea

The full idea was published on the Brainy StartupWiki under a **Creative Commons Attribution** licence, with a public pitch deck, so anyone can use and build on it.

## Related ideas

- [Brainy Startups]({{ site.baseurl }}/ideas/brainy-startups/)
