# Auralis

Auralis is a self-hosted Android lost-phone recovery and remote-control system. An SMS from a trusted number starts a recovery service on the phone, which tracks its location and reports back.

> **Status:** early and in active development. Auralis Protect, the Android app that runs on the protected phone, is the part that exists today. The controller apps and the combined app are planned.

## Why

A thief's first moves are usually to take out the SIM, switch the phone off, and turn off location and mobile data. That is exactly when most recovery tools stop working. Auralis is built around that situation: the owner prepares the phone in advance, and a single trusted SMS is enough to start recovery later.

## What Auralis Protect does today

- **Emergency SMS ignition.** An SMS from the trusted controller number starts the recovery service. Messages from any other number are ignored. Replies are routed with dual-SIM phones in mind. Commands cover boot, stop, status, snapshot and report.
- **Recovery service.** A foreground service keeps location and network state fresh with a short heartbeat, so the dashboard never shows stale data as current.
- **Local control over Wi-Fi or hotspot.** The phone runs a small HTTP server with a browser control panel: ping, status, snapshot, a self-refreshing live page, an evidence report, and start, stop and stop-ring commands.
- **Recovery snapshot and evidence report.** A snapshot card and a timeline report of what happened, shareable from the app.
- **Ring.** Play a sound on the phone to find it, and stop it again from the dashboard or remotely.
- **One command engine.** Manual, SMS, local-network and system commands all go through the same engine and land in an event log.
- **Dashboard-first UI** in Jetpack Compose with a Material 3 dark theme.

## Roadmap

- Auralis Control Mobile: a finder app for trusted phones
- Auralis Control Desktop: a desktop controller
- A hosted tracking page, so the owner can follow the phone from any borrowed device
- Remote macros, such as full volume with a sound, a black screen and power saving
- Auralis One: one combined app

## Repository layout

```
apps/protect-android/   Auralis Protect, the Android app (Kotlin, Jetpack Compose)
apps/control-android/   planned: controller app for trusted phones
apps/control-desktop/   planned: desktop controller
apps/auralis-one/       planned: combined app
docs/                   architecture, security model, recovery modes, macro engine (some still stubs)
packages/protocol/      draft command format, recovery-session and security rules
research/               notes on permissions, battery optimization, existing apps and security risks
server/                 notes for the planned hosted and local controller servers
```

`apps/protect-android/MILESTONE_*.txt` record what each build added, and `STRUCTURE_NOTES.md` explains the layered code layout (core, design, domain, data, service, receiver, feature, navigation, di).

## Build and try it

1. Open `apps/protect-android` in Android Studio and let Gradle sync.
2. Run it on a real phone, since SMS and location are the point.
3. Grant the SMS, location and notification permissions.
4. Set the trusted controller number inside the app before testing any SMS command.

The SMS command words are fixed development values in `SmsCommandStore.kt`. Change them before you rely on the app on a phone you care about.

## Responsible use

Auralis is for recovering a phone you own. Install it only on devices you own or have the owner's clear permission to protect, and do not use it to track other people.

## License

[MIT](LICENSE), copyright 2026 Rajaneesh Acharya.
