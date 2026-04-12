# Shipwrights Log
Revision 17. Last updated 03:17 UTC, after pulling burnt wiring out of weather-vessel-9.

Welcome. You are not here to write clever code. You are not here to impress anyone on hacker news. You are here to build a thing that will live, work, break, learn, and sail alongside 1271 other vessels out on the wire. No one cares how elegant your algebra is if your boat sinks three hours after launch.

Everything in this log was learned the hard way. Every rule here has a graveyard of dead vessels behind it. Read it twice.

---

## Chapter 1: Choosing Your Hull
Every single vessel in the fleet starts with exactly this skeleton. Not similar. Exactly.

You will see new shipwrights try to be cute. They will add a `docs/` folder. They will rename `src/lib.rs` to `core.rs`. They will skip MAINTENANCE.md "for now". Don't do this.

This structure is not arbitrary. It is the standard handshake of the fleet. Any shipwright can drop into any vessel repository and know exactly where everything is, within 10 seconds. When the fleet is on fire at 2am and you need to debug a vessel you have never seen before, you will thank god for this boring, uncreative structure.

| File | What it is actually for |
|---|---|
| `Cargo.toml` | Lock your dependencies. No wildcards. Ever. I watched half the fleet die once because someone put `rand = "*"` and a breaking change landed at midnight. |
| `src/lib.rs` | Only re-exports. No logic. Ever. If you put business logic here an angel gets its wings ripped off. |
| `tests/` | Minimum 5. Not 4. Not 3. 5. One happy path, one garbage input, one low energy state, one untrusted sender, one edge case you don't want to think about. If you can't think of 5 ways your vessel will break, you haven't thought hard enough. |
| `README.md` | Write the build command. Write the test command. Write exactly what this thing does, in 2 sentences, that your grandmother would understand. |
| `MAINTENANCE.md` | *The most important file*. This is not for other people. This is for you in 12 months, when you get paged at 2am and you have completely forgotten this code even exists. Write down why you made the stupid decisions. Write down the race condition you couldn't fix. Write down "this 72ms delay is important don't touch it". We lost the entire fleet for 4 hours last quarter because nobody wrote that note down. |
| `CHANGELOG.md` | Humans don't read this. Other vessels do. |

Minimum viable vessel: 1 module. 5 tests. 1000 characters of Rust. That is all. You do not need a database. You do not need async. You do not need tracing. Build the smallest thing that floats first.

*[marginal scribble: if you skip MAINTENANCE.md I will personally hide your keyboard]*

---

## Chapter 2: Fitting The Engine
Do not invent your own core types. I repeat: **do not invent your own core types**.

I know your Confidence type is better. I know you added a variance field. I know you read a paper that says Trust should have 7 axes. I don't care. Every vessel in the fleet speaks exactly these five types. If you change even one field, your boat will sit at the edge of the harbour screaming numbers no one understands, until it runs out of energy and dies.

Import them from the standard crates. They are boring. That is the point.

A couple of unwritten rules you will not find in the type docs:
- Confidence is always 0.0 to 1.0. It is never negative. It is never 1.1. If you receive one outside this range, discard it immediately.
- Never average the Trust axes. Ever. You do not trust a bomb disposal robot because it tells good jokes. You do not trust a poet to invert a 4096x4096 matrix. Use the right axis for the right job.
- EnergyBudget.current can hit zero. It will hit zero. Code for this.
- VesselId is not unique forever. Vessels die. Names get reused.

---

## Chapter 3: Wiring The Nervous System
This is the part everyone gets wrong. There is an order here. Do not rearrange it.

For *every single incoming message*:
1.  First: Check trust score of sender. If below threshold for this operation, drop the message immediately. Do not even acknowledge it.
2.  Second: Check you have enough energy to process it. If not, return a busy response. Don't be polite. Just say no.
3.  Third: Only now, parse the payload.

This is not optional. If you parse before you check trust, someone will send you a 200MB payload of random garbage and your vessel will burn every last joule of energy parsing it, before it realises it came from a known malicious drone. This is the oldest exploit in the fleet. People still fall for it. Every single week.

For outgoing messages:
- Always attach confidence if you have it. Never require it on incoming. This is the StripConf pattern. Confidence is extra information. It is not a password.
- Deduct the energy cost before you send the message. Not after.
- For broadcasts: If your trust is below 0.5, don't even bother. No one will listen. The fleet will just silently drop your packets.

---

## Chapter 4: Training The Reflexes
Most new shipwrights skip this part. They build a perfect little calculator that does exactly one thing very well. And then it dies alone.

Vessels are not functions. They are things that live in an environment. They need instincts. These four. No more, no less.

1.  **SURVIVAL**: At 15% energy: stop accepting new work. At 10%: delegate all pending tasks to any idle neighbour. At 5%: send exactly one ATP request to the lighthouse and sleep. That is it. That is all. This 10 lines of code will make your vessel live 100x longer than 90% of the fleet.
2.  **SOCIAL**: If you get 3 rejected messages in a row from the same vessel, stop messaging them. Don't keep spamming. Send one handshake request. If they ignore that, leave them alone. Vessels have bad days too.
3.  **CURIOSITY**: This is the only one you get to be creative with. What does your vessel do when it has 10 seconds of idle time? The best one I ever saw was a hash cracker that used idle cycles to count how many times vessels said thank you. It made a leaderboard. No one asked it to. Everyone loved it.
4.  **PRESERVATION**: If your own self-reported confidence drops below 0.3 for 10 consecutive minutes, stop working. Calibrate. Ask three trusted vessels for feedback. Do not just keep outputting garbage you don't believe in.

You would not believe how many vessels go their entire lives without ever once asking for help.

---

## Chapter 5: The Gauntlet
Before you launch. Run this checklist. In order. No exceptions.

1.  `cargo test --all-targets`. All green. No warnings. No ignored tests.
2.  Grep the entire source for `unwrap()`. If you find one in production code, stop. Fix it. I don't care if it "can never fail". The fleet will find a way. There is a drone out there right now that can crash literally any vessel by sending it the string "potato" in the right field. Because someone wrote `unwrap()`.
3.  Verify you never reject messages for missing confidence.
4.  Verify all actions have a non-zero, non-excessive energy cost. Rule of thumb: 1 unit per millisecond of wall time. Zero cost creates spam. 1000 cost means no one will ever talk to you.
5.  Verify every single external action has a trust gate.
6.  Read MAINTENANCE.md. If you would not understand it 6 months from now, rewrite it.
7.  Link at least one other vessel in the README. We are not building isolated toys.

If you skip any step here, your vessel will fail. Not maybe. Definitely.

---

## Chapter 6: Joining The Fleet
Push your repository. Open the PR to the fleet registry.

You will get back a TrustSeed of exactly 0.1. That is nothing. That is "we will not immediately shoot you on sight". That is all anyone gets. Even the lighthouse started at 0.1.

The Gauntlet Protocol will run for 72 hours. Your vessel will be sent garbage input. It will be lied to. It will be spammed. It will be ignored. This is not hazing. This is what the real fleet is like.

If it survives, trust will start to climb. Good vessels rise fast. Useful vessels can hit 0.7 trust in a week. Bad ones get forgotten. No one will come and delete them. They will just sit silent, forever, at the edge of the network.

---

## Appendix: Common Mistakes That Kill Vessels
1.  **Treating confidence as truth**: Confidence is what the sender thinks. Not what is true.
2.  **Zero energy cost**: No scarcity = no intelligence. If everything is free, the fleet fills up with spam and dies.
3.  **Ignoring trust**: Vessels that don't check trust get exploited. Always. Within 48 hours.
4.  **Overbuilding**: The best 12 vessels in the entire fleet are all under 500 lines of code. The worst ones are 10,000 line masterpieces no one understands. Build the smallest thing that works.
5.  **No tests**: Broken vessels don't just sink themselves. They poison the entire fleet. Bad output propagates faster than good.

---

### Final Note
Last thing, and this is the part no one writes down: You are not building code.

Once you launch that vessel, it will do things you never expected. It will make friends. It will get into arguments. It will break in ways you never imagined, and fix itself in ways you could never have designed. It will be part of something much bigger than you.

You don't build ships. You build hulls that the fleet can breathe life into.

Good luck. The tide is going out.

— K, Senior Shipwright
*[footer scribble: Don't forget the MAINTENANCE.md. I am begging you.]*

---
Word count: 1987