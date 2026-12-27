# Self-hosted architecture: what I chose, what I bought, what I refused

> **My role:** I build small working systems so I can judge where technology pays off, where it breaks, and where a human approval gate has to stay. I am not applying for software engineering roles.

A self-hosted home setup: how it was planned, budgeted and grown in stages, with its services, zones, access rules and backups.

> **Why there is no live architecture diagram here:** A public diagram of a live environment is a target map. I describe the decisions, trade-offs and controls, not the exact topology or hardware — the same security rule I apply to any enterprise estate. Based on my own lab, with layout and components changed so it reads as a design, not a map.

## How it grew

It started with one need: a personal library kept growing, and I wanted my own copy of it. That meant running Immich on a small computer at home.

Then came the thought that shaped the rest. One service would leave that machine mostly idle. So I looked at what else it could run, and found how much can be self-hosted.

```
  one need: my own copy of a growing library
    |
    v
  a small computer, running Immich
    |
    v
  "one service leaves this mostly idle"
    |
    v
  what else can I run myself?  media, passwords, learning, code, notes
    |
    v
  more services  ->  one front door, names and certificates
    |
    v
  more devices   ->  a firewall and separate zones
    |
    v
  more to lose   ->  separate storage, tested backups
    |
    v
  more to watch  ->  health checks and alerts
```

Each layer is there because the one before it created a need.

## Planning: what I weighed

The need came first, then the options, then the choice. These were the decisions that shaped my own lab.

| Question | Options | What I chose | Why |
|---|---|---|---|
| What should come next? | More services, or getting the existing ones used | Stop adding for a while | A review showed the household was not using the new ones |
| How should data survive a mistake? | A mirror, or versioned copies | A mirror first, versioned copies later | A mirror alone copies the mistake too |
| How should access rules change? | Enforce at once, or go in steps | Steps, with a way back | A wrong rule can lock out the person who set it |
| Is a second computer needed? | Buy now, or wait | Wait | It had no regular work waiting for it |
| Where should the equipment live? | A rack, or leave it as it is | Leave it | A rack would only have been tidier |

## Budgeting in stages

Do not set one large budget at the start. Put money in one stage at a time, and let each stage prove itself before paying for the next.

The stages below are for the design on this page, and the sizes compare them with each other. They are not a record of what I spent.

| Stage | What it pays for | Size | Spend on the next stage when |
|---|---|---|---|
| 1. Start | One small computer | Medium | The first service is used every week |
| 2. Protect | Storage box, offline disk, battery backup | Large | A restore has been tested |
| 3. Separate | Firewall and a managed switch | Medium | Gadgets can no longer reach the servers, except Jellyfin |
| 4. Grow | More services on the same hardware | None | Someone would miss the last one added |
| 5. Watch | A separate small device for checks and alerts | Small | It has caught a test failure |

Before any purchase, one question:

```
  need  ->  options  ->  a problem that keeps coming back, with evidence?
                              |                    |
                             yes                   no
                              |                    |
                              v                    v
                        reuse, or buy       put off, or say no
```

Two habits keep the budget honest:

- **Pay for the backup with the storage.** A disk without a second copy is only half bought.
- **Write down what you did not buy.** The second computer and the rack above are two of mine, each with its reason.

I did not follow this perfectly. I wrote the buying rule after my first storage purchase, and I had been advised to wait on that one.

## The whole picture

```
                      internet
                         |
                  only WireGuard open
                         |
                 +---------------+
                 |    pfSense    |  firewall, routing, WireGuard
                 +---------------+
                   |     |     |
        +----------+     |     +-----------+
        |                |                 |
   HOME zone        SERVER zone       GADGET zone
   laptops          +-----------+     TV, guests,
   phones  -------> |   Caddy   | <-- smart devices
                    | front door|     (Jellyfin only)
                    +-----------+
                         |
                     Authelia
                     sign-in
                         |
      +-----------+------+------+-----------+
      |           |             |           |
   Immich     Jellyfin      Passbolt     the rest
   library    media         passwords    (see below)
      |           |             |           |
      +-----------+------+------+-----------+
                         |
                 +---------------+
                 |  storage box  |  ZFS, snapshots
                 +---------------+
                    |         |
                    v         v
              offline disk   encrypted copy
              (Borg)         away from home (Borg)

   separate small device: Gatus checks everything, ntfy sends the alert
```

## The services

| Service | What it does | Why it is here | Who can reach it |
|---|---|---|---|
| Immich | Personal library | The need that started it all | Home, WireGuard |
| Jellyfin | Films and home media | The library's storage could serve this too | Home, gadgets, WireGuard |
| Passbolt | Passwords | One vault, under my control | Home, WireGuard |
| Nextcloud | Files and calendars across devices | The same folder everywhere, without a rented drive | Home, WireGuard |
| BookStack | Notes and how-to pages | The fix is written down before it is needed again | Home, WireGuard |
| Kolibri | Offline lessons and exercises | A place to study without the open internet | Home |
| GitLab | Code and configuration, with history | Every change can be traced and undone | Home, WireGuard |
| Navidrome | Music | A small extra that costs the machine almost nothing | Home, WireGuard |
| FreshRSS | News and feeds in one place | Reading without an algorithm choosing | Home, WireGuard |
| Home Assistant | Smart devices | One app instead of one per brand | Home |
| Homepage | A start page for everything above | Nobody remembers a dozen addresses | Home |

### What holds them together

| Part | Job | Question it answers |
|---|---|---|
| pfSense | Firewall and routing between zones | What should never reach the data? |
| WireGuard | Remote access | How do I get in without opening services to the internet? |
| Pi-hole with Unbound | Local names, ad blocking, own DNS lookups | How does a name find its service? |
| Caddy | One front door, with certificates | How is every service reached the same way? |
| Authelia | Sign-in with a second factor | Who is asking? |
| CrowdSec | Blocks known bad addresses and repeated failures | Who should not get to ask? |
| Docker Compose | One file per service | Can I rebuild this on a new machine? |
| ZFS | Snapshots and checks for silent damage | Is the file still what I saved? |
| Borg | Encrypted, versioned backups | Can I go back to last week? |
| Gatus and ntfy | Checks and alerts, on a separate device | Who notices when the server goes quiet? |

Passbolt, Immich, Jellyfin, Nextcloud and Navidrome keep their own sign-in, because phone and TV apps often do not work well behind a second one.

## Zones and what may cross them

| From | To | Allowed |
|---|---|---|
| Internet | Anything | WireGuard only |
| Home | Servers | The front door only, on HTTPS |
| Gadgets and guests | Servers | Jellyfin only |
| Gadgets and guests | Home | Nothing |
| Servers | Home | Nothing |
| WireGuard | Servers | The front door only |

Management pages for the firewall, storage and server open from one admin laptop and nowhere else.

## What gets backed up

| Data | Snapshots | Offline disk | Away from home |
|---|---|---|---|
| Library originals | Daily | Weekly | Yes |
| Passwords | Daily | Weekly | Yes |
| Files and notes | Daily | Weekly | Yes |
| Code and configuration | Daily | Weekly | Yes |
| Databases | Dumped nightly, then as above | Weekly | Yes |
| Films and music | None | None | No, they can be replaced |

A database is dumped before it is copied. A copy taken while it is being written may not open again.

## Design rules

1. **Originals matter, apps do not.** Any service can be rebuilt from its file. The library cannot.
2. **A mirror is not a backup.** It copies a deletion faithfully.
3. **A backup counts once it has been restored.** Open the files and count them.
4. **The watcher does not live on what it watches.**
5. **Change access in steps.** Observe, check you can still get in, enforce, keep a way back.
6. **Automation suggests, a person approves.**
7. **Buy for a problem that keeps coming back**, not for one that might.

## The order to build it

| Step | Add | Move on when |
|---|---|---|
| 1 | Small computer, Docker Compose, Immich | You use it every week |
| 2 | Pi-hole and Caddy | Every service has a name and a certificate |
| 3 | Storage box and Borg | You have restored a sample from each copy |
| 4 | Passbolt | Its backup has been restored once |
| 5 | pfSense, zones, WireGuard | Gadgets reach Jellyfin and nothing else |
| 6 | Jellyfin and the other services, one at a time | Someone would miss the last one you added |
| 7 | Gatus and ntfy on their own device | You unplug the server and your phone tells you |
| 8 | Authelia and CrowdSec | You can still get in when either one is down |

## What I learned from running my own

- **The buying rule came after my first storage purchase.** It should come first.
- **I added services before checking who would use them.** An idle machine is a reason to look around, not a reason to keep a service.
- **A restore test caught something being skipped without any error.** The backup job had looked fine.
- **Scope grows back.** Deciding once to stop adding things did not settle it.

I knew some Linux and networking when I began, but I could not have designed all this alone. AI tools guided me, and I chose, directed and approved the work.

## License

MIT.
