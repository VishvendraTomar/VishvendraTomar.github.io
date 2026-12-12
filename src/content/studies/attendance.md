---
slug: verified-clock-in
title: A clock-in you can't fake from home
summary: "Picture 06:00 at a restaurant. Eight people are on the schedule and seven are in the kitchen. The eighth clocked in from the bus, using a photo of the QR code a colleague sent him. Payroll will pay him for the hour anyway."
figure: clockcheck
order: 1.5
stack: [NTAG 424 DNA, AES-CMAC, Python, FastAPI, PostgreSQL]
updated: 2026-12-13
before:
  - "A shared PIN can be passed to anyone."
  - "A QR code on the wall can be photographed and sent."
  - "A GPS check can be fooled by a free location-spoofing app."
after:
  - "Every tap carries a one-time signature that only the server can check."
  - "A copied tag or a reused tap adds no hours."
  - "When a signal is missing, the manager decides, with the evidence in front of them."
eyebrow: Attendance / Anti-fraud
tagline: "Proof that a worker was really there, without a camera."
highlights:
  - title: "One-time taps"
    text: "Each tap carries a counter and a signature. The same tap never works twice."
  - title: "Copies can't sign"
    text: "The tag's key never leaves the chip. A copied tag shows the ID, not a valid signature."
  - title: "Two views of the network"
    text: "The phone's Wi-Fi access point and the request's network both have to match the venue."
  - title: "Doubt goes to a person"
    text: "A missing signal doesn't block a real worker. It goes to the manager with the reason."
---
## My role

I designed and built this on my own: the tag setup, the verification service and the manager's review screen. I test it with real NTAG 424 DNA tags.

## What a tap actually proves

The tag at the venue is an NXP NTAG 424 DNA. It holds an AES-128 key that cannot be read out of the chip. Every time a phone taps it, the tag increases a counter and signs its ID and that counter with the key.

The phone passes the signed data to the server. The server holds the same key, checks the signature and checks that the counter is higher than the last one it accepted.

A valid tap proves that this exact tag was touched just now. A copied tag can show the same ID, but it cannot produce the signature. A tap that was recorded and sent again carries a counter the server has already seen.

## Why the network is checked too

A valid tap proves the tag was touched. It does not prove that the phone sending the clock-in is still at the venue. Tap data could be passed on to someone somewhere else.

So the clock-in also has to come from the venue's network, checked two ways:

- **The Wi-Fi access point.** The app reads the identifier (BSSID) of the access point the phone is connected to and compares it with the venue's registered access points.
- **The network the request arrives from.** The server sees the public address of the connection. The app cannot change what the server sees.

Each check covers a weakness of the other. An app on a tampered phone could report a fake access point, but not a fake connection. A shared connection could be used by a nearby business, but not with the venue's access point.

## Three outcomes, nothing in between

| Tag | Network | Outcome |
| --- | --- | --- |
| Valid signature, new counter | Matches the venue | **Verified.** The hours count. |
| Valid signature, new counter | Doesn't match | **Needs review.** The manager sees which check failed and why. |
| Invalid signature or used counter | Any | **Rejected.** No hours are recorded. |

Only verified entries reach payroll. An entry waiting for review adds nothing until a manager approves it.

## Two decisions and their cost

### A missing signal is a question, not a verdict

**Decision.** When the tap is valid but the network doesn't match, send the entry to the manager instead of rejecting it.

**Why.** Real workers turn Wi-Fi off. Venues replace routers. A hard rejection would block genuine people at 06:00, and they would start asking for manual fixes, which brings back the old problem.

**Cost.** The manager gets a review queue. Approving a new access point once registers it for the venue, so the same reason doesn't come back every shift.

### The counter only moves forward

**Decision.** The server stores the last accepted counter for each tag and accepts a tap only if its counter is higher. The check and the update happen in one database operation.

**Why.** Two copies of the same tap can arrive at almost the same moment. If the check and the update were separate steps, both could pass.

**Cost.** A tag that is replaced or reset needs to be registered again before it works.

## What it doesn't prove

It proves that a phone signed in as the worker touched the venue's tag while on the venue's network. It does not prove whose hand held the phone. A worker who hands their phone and login to a friend at the venue still gets through.

A face check would close that gap, but face data is biometric data under GDPR and brings far heavier obligations. For most venues, a manager who knows the team covers the last step.

## Where this matters now

Belgium has required flexi workers' start and end times to be registered electronically since July 2026, and Spain is preparing digital time records that cannot be edited without a trace. In both cases, the hours on file have to be the hours that were worked.
