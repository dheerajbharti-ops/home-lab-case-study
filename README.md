# From household need to working lab: what I chose, bought and left out

## Summary

**Need.** A personal library kept growing, and I wanted my own copy of it.

**My role.** I chose what to run and what to buy. I directed and approved the work, using AI tools as a guide, and learned as I went.

**Three decisions that shaped it:**

1. A review found the household was not using the new services, so I stopped adding services.
2. I set a buying rule: buy only for a recurring problem I can show.
3. I added versioned copies of application databases and settings, and checked them with a restore test.

## Where I started

I knew some Linux and networking, but I could not have designed this lab alone. AI tools guided me through it. I understood the choices, made them and approved the work.

## Planning: what I weighed

| Question | Options | What I chose |
|---|---|---|
| What should come next? | More services, or getting the existing ones used | Stop adding services |
| Where should the equipment live? | Several rack options, or leave it as it is | Leave it, defer the rack |
| How should access rules change? | Enforce at once, or go in steps | Steps, with a way back |
| How should data survive a mistake? | A mirror, or versioned copies | A mirror first, versioned copies added later |

## Buying: in the order it happened

| When (2026) | Need | Choice | Status |
|---|---|---|---|
| March | A machine to run services at home | Small computer | Bought |
| April | A way to connect things properly | Network switch and cabling | Bought |
| April | Protection against sudden shutdown | Battery backup | Bought |
| June | Storage, with backups in mind | Two disks | Bought |
| - | Room for more work | Extra computer | Deferred |
| - | A tidier home for the equipment | Rack | Deferred |

After the disks, I set a rule:

```
  need
    |
    v
  options
    |
    v
  recurring problem, with evidence?
    |                    |
   yes                   no
    |                    |
    v                    v
  reuse or buy      defer or decline
```

*Adopted after my first storage purchase.*

I put off two things. The extra computer had no regular work waiting for it, and the rack would only have been tidier. I also removed an admin tool that was not managing anything.

## Making it happen

```
  small computer
    |
    v
  first services, network and battery backup
    |
    v
  usage review: stop adding services
  disks bought and mirrored
    |
    v
  access rules changed in steps
    |
    v
  buying rule
    |
    v
  versioned copies, restore tested
    |
    v
  automation kept apart
```

**Changing access rules in steps.** A wrong access rule can lock out the person who set it. So I worked in this order: observe, verify access, enforce, keep a rollback.

**Keeping versions.** A mirror copies a deletion faithfully. So I added versioned copies of application databases and settings, which keep an earlier state to go back to.

**Testing the restore.** A restore test caught something silently skipped. No error had told me. The question is whether I can get the data back, not whether the copy job finished.

**Separating the watcher from the watched.** I separated an alert from the thing it watched. If both depend on the same part, one fault can take out the warning too.

**Keeping automation apart.** Software that acts on its own is kept apart. It recommends, and I approve before anything important changes.

## What I got wrong

**I bought storage against advice.** The June review also said to wait before buying disks. I bought them that month anyway, because I wanted backups.

**The buying rule came late.** I had already bought storage when I wrote it.

**I added services before checking use.** Who will use it is a question for the start, not for a review afterwards.

**The scope grew again.** Stopping once did not settle it.

## Today

* A library service and a media service are running.
* I am the main user for now.
* Others in the household use parts of it.

This page covers decisions that are finished. Work still in progress is left out.
