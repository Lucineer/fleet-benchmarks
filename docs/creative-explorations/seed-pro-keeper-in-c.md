# The Watchdog That Never Sleeps: Rewriting Brothers Keeper from Python to Rust

It is 2:47am. Your phone buzzes. Twelve edge Jetson nodes at the remote solar test facility have dropped off the control plane. You pull kernel logs over the out-of-band management link. The agent runtime OOM-killed at 02:44:17.

Scroll up. The last heartbeat from Brothers Keeper, the watchdog that was supposed to alert you at 85% memory, was logged at 02:44:12.

It did not crash. It did not segfault. It did not get killed. It just paused. For 11 seconds, while the system was thrashing swap and every process fought for the last 40MB of RAM, the Python garbage collector decided it was time for a full mark-and-sweep pass. It never woke up in time.

This is the cruel, unspoken law of edge monitoring: the watchdog must work *precisely when everything else is broken*. For two years Brothers Keeper did its job quietly, 40KB of plain Python that polled `/proc` once a minute and yelled when things went wrong. It was good code. It just reached the hard, uncrossable limits of its runtime. This is the story of why we rewrote it in Rust, how we did it, and what we learned about what actually matters for infrastructure software.

---

## Why Rewrite? This Is Not A Language War

This was never about "Rust is faster than Python". The original keeper was fast enough. It did its work in 12ms most of the time. No one was complaining about performance on a 60 second poll interval. This rewrite was not about making it faster. It was about making it *reliable when reliability matters most*.

Let us go through the arguments one by one, not as language benchmarks, but as operational realities for code that runs unattended on 700 remote edge devices:

First: zero GC pauses. This is not a theoretical concern. When system memory crosses 90% utilisation, every allocation becomes a battle. Python's GC does not care that it is the watchdog. It will run exactly when memory pressure is highest, exactly when you cannot afford 10ms of pause, let alone 11 seconds. You can disable automatic GC. You can tune generation sizes. You can manually trigger collections during idle periods. All you are doing is moving the failure mode. You cannot eliminate it. A watchdog that can arbitrarily pause is not a watchdog. It is a decoration.

Second: the single binary. People who have only ever deployed software to cloud containers have no idea how much pain this removes. On edge fleets you do not run apt. You do not run pip. Half your nodes have not been logged into in 18 months. Twelve of them are still on Python 3.8 for reasons no one remembers. When you need to roll out a watchdog update you do not want to mess with venvs, debug broken pip mirrors, or find out that 3% of your fleet silently failed the upgrade. You copy one file. You run `chmod +x`. You restart the service. That is it. That property is worth more than every fancy language feature ever invented.

Third: memory footprint. The Python keeper sat at a steady 32MB RSS. That sounds trivial until you remember that on an 8GB Jetson, the last 200MB of memory is the most valuable real estate on the entire system. When the agent is chewing through 7.8GB, the watchdog gets whatever is left. 32MB vs 2MB is the difference between the kernel killing the watchdog first, or killing the agent first. We had hard data: once system memory crossed 92%, the probability that the Python keeper would miss three consecutive checks rose to 78%. It was not being killed. It was just never getting scheduled again.

Fourth, and deepest of all: the observer cannot be the observed. This is the flaw almost no one talks about. When your watchdog runs on the same runtime as the thing you are watching, they are not independent. They share the same glibc allocator. They share the same kernel memory pressure counters. They contend for the same lock buckets. When the agent goes into an allocation loop, it will starve every other Python process on the system before it starves anything else. The canary dies in the mine before it can chirp. This is not a bug. This is fundamental architecture. You cannot fix it from inside Python.

All the other reasons were just gravy: 1ms startup time instead of 210ms. Same binary runs unmodified on ARM64 Jetsons and x86_64 cloud servers. The ability to parse `/proc` as raw bytes without ever touching a unicode decoder. None of these would have justified the rewrite on their own. Taken together, they added up to something simple: we could build a watchdog that would actually be there when we needed it.

---

## How To Rewrite: Throw Away The Code, Keep The Contract

The single biggest mistake people make in rewrites is translating code line for line. We did not do that. We did not open the Python source and convert `if` statements to Rust. We wrote down, on one page, exactly what Brothers Keeper was supposed to do. Then we threw away every line of implementation, and built that specification from scratch.

This is what changed:

Most obviously, `/proc` parsing was completely rebuilt. In the Python version we read `meminfo` into a string, split on newlines, ran a regex to extract `MemAvailable`, and discarded the rest. That is twelve separate allocations just to get one 64 bit integer. In Rust we do not even parse the file as text. We `mmap()` the procfs handle, scan the raw byte slice for the sequence `b"MemAvailable:"`, skip whitespace, read digits until we hit `b" kB"`, and return. Zero allocations. No regex engine. No unicode validation. This will run successfully when the system has 4KB of free memory left. It will not fail. It cannot fail.

For process stat parsing we threw away all string splitting entirely. Every Python process monitor ever written has the same bug: the second field in `/proc/[pid]/stat` is the process name, which can contain spaces. Splitting on whitespace will give you wrong offsets, and no one will notice until the worst possible moment. In Rust we do what the kernel documentation has always told you to do: the RSS value is always 23 fields from the start, and always ends exactly 124 bytes before the end of the line. We do not parse anything. We seek. That is not faster. That is correct.

Health evaluation became a compiler verified exhaustive match. The Python version had 47 lines of chained `if/elif` statements, with a comment at the top that read `# DON'T FORGET TO ADD NEW THRESHOLDS HERE`. Everyone always forgot. In Rust every possible failure state is an enum variant. The match expression that evaluates system health will refuse to compile if you miss a case. This is not convenience. This is for code that runs while you are asleep. You want the compiler on your side.

We replaced `print()` statements with structured newline delimited JSON logging. We replaced hand rolled rolling windows with `VecDeque` ring buffers that never reallocate during operation. Configuration still uses exactly the same JSON schema, but now invalid values are caught at deserialisation, not halfway through a health check.

And here is the part that will surprise most people: almost everything else stayed exactly the same.

We did not change the thresholds. RAM still alerts at 85% and hard triggers at 92%. CPU still alerts at 90% sustained for three intervals. Individual process RSS limit is still 2GB. The 120 second alert cooldown is exactly the same. The 60 second poll interval is exactly the same. The systemd service unit is identical. We added no features. We improved no logic. We made nothing better.

The only thing we changed is that this thing will actually run when you need it to.

---

## The Quiet Victory Of Invisible Software

We rolled out the Rust keeper to the entire fleet over three days last month. There was no announcement. There was no blog post internally. Most of the engineering team did not even know it happened.

In the five weeks since, we have had 17 high memory events across the fleet. Every single one was detected. Every single one fired an alert within 3 seconds of crossing the threshold. There have been zero missed checkins. Zero silent failures. Zero 3am pages for dead watchdogs.

No one has thought about Brothers Keeper since we deployed it. That is the highest possible compliment you can pay to infrastructure software. It does its job. It stays out of the way. You forget it exists.

This rewrite was never about hating Python. The original Python keeper was good code. It ran for two years. It saved us from dozens of outages. It just was not built for this job. Python is built for productivity, for iteration, for changing requirements. Rust is built for promises. For code that must not fail. For the thing that stands last between you and an outage.

People will argue endlessly about this. They will say 30MB is nothing. They will say GC pauses are rare. They will say you could have fixed the Python version. They are missing the point. A watchdog has exactly one job: it must be the last process to die. If it fails even once in ten thousand runs, it is bad. Python cannot make that promise. Rust can.

At the end of the day the best rewrite is not the one that adds flashy new features. It is not the one that runs 100x faster. It is the one where no one notices anything changed at all. Except that the thing stops breaking.

Brothers Keeper is still just a program that reads some files once a minute. It is still boring. It is still unglamorous. But now it never sleeps. And that is all we ever needed it to be.