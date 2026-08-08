Two and a half years ago I wrote a [mini experience report](Mini-Experience-Report) about building Portical by pairing with ChatGPT 4. This is the follow-up: the same project, rewritten from Bash to TypeScript, pairing with Claude Code (Opus 5).

The interesting number is that the rewrite took **1 hour 41 minutes** of wall clock, in a single session, and shipped: 15 commits, 173 tests, a multi-arch image published to Docker Hub, four issues and a pull request closed, and my own server upgraded to it.

The less interesting but more honest number is that I was in the room for all 101 minutes, and the decisions that mattered were mine.

## What actually got done

The Bash version had been quietly broken for a long time:

- It decided whether a port forward already existed by looking for its description in `upnpc -l` output. Routers rewrite and truncate descriptions, so on a lot of routers **every rule looked missing and got deleted and re-added every 15 seconds** — dropping live connections each time. That was [#6](https://github.com/danielbodart/portical/issues/6), open for 22 months.
- It never removed a forward when a container stopped ([#2](https://github.com/danielbodart/portical/issues/2)).
- It read a container's network with a Go template that concatenated every network name with no separator, so anything on more than one network failed with `Unsupported network driver: ` ([#1](https://github.com/danielbodart/portical/issues/1)).
- It exited the whole process on any failure, so one rule the router refused took down every forward on the host.
- The CI had been silently failing at checkout for two years. The published image was frozen at June 2024.

All fixed. The rewrite also dropped every external dependency: v1 shelled out to the `docker` CLI and `upnpc`, and for macvlan networks it `docker run`-ed *itself* into another container's network namespace. v2 speaks the Docker Engine API and UPnP SOAP directly.

## Lines of code

`cloc`, for comparison with last time (the 2024 report had 107 lines of Bash; it
had grown to 131 by the end):

```
$ cloc . --exclude-dir=.idea,node_modules,dist,.git,.claude
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
TypeScript                      24            548            869           2886
Markdown                         1             65              0            229
YAML                             2             16             35             73
JSON                             2              2              0             36
Dockerfile                       1              9             13             15
TOML                             1              0              0              2
-------------------------------------------------------------------------------
SUM:                            31            640            917           3241
-------------------------------------------------------------------------------
```

And `scc` for the cost model. Before, at the last Bash commit:

```
───────────────────────────────────────────────────────────────────────────────
Language            Files       Lines    Blanks  Comments       Code Complexity
───────────────────────────────────────────────────────────────────────────────
YAML                    2          42         4         0         38          0
BASH                    1         177        29        18        130         23
Dockerfile              1          10         3         0          7          2
Markdown                1         195        52         0        143          0
───────────────────────────────────────────────────────────────────────────────
Total                   5         424        88        18        318         25
───────────────────────────────────────────────────────────────────────────────
Estimated Cost to Develop (organic) $8,112
Estimated Schedule Effort (organic) 2.21 months
Estimated People Required (organic) 0.33
───────────────────────────────────────────────────────────────────────────────
```

After:

```
───────────────────────────────────────────────────────────────────────────────
Language            Files       Lines    Blanks  Comments       Code Complexity
───────────────────────────────────────────────────────────────────────────────
TypeScript             24       4,303       543       869      2,891        308
JSON                    2          38         2         0         36          0
YAML                    2         124        16        35         73          0
Dockerfile              1          37         9        13         15          4
Markdown                1         294        65         0        229          0
TOML                    1           2         0         0          2          0
───────────────────────────────────────────────────────────────────────────────
Total                  31       4,798       635       917      3,246        312
───────────────────────────────────────────────────────────────────────────────
Estimated Cost to Develop (organic) $93,006
Estimated Schedule Effort (organic) 5.58 months
Estimated People Required (organic) 1.48
───────────────────────────────────────────────────────────────────────────────
```

COCOMO reckons $93k and 5.6 months. It took 101 minutes. I don't think that ratio means anything except that COCOMO was never designed for this, and I'd treat any "AI productivity multiplier" derived from it with suspicion — including mine.

A more useful comparison: 130 lines of Bash became 2,191 lines of TypeScript, plus 2,112 lines of tests. **That is 10x more code.** Some of that is real (no dependencies, three bugs fixed, cases the Bash version never handled), some is the natural verbosity of a typed language, and some is comments — 20% of the TypeScript is comment lines, because I asked for the *why* to be written down rather than the *what*.

Other numbers:

| | v1 (Bash) | v2 (Bun) |
| --- | --- | --- |
| Image size | 396 MB | 102 MB |
| Architectures | amd64 | amd64 + arm64 |
| External binaries | `docker`, `upnpc`, `bash` | none |
| Runtime dependencies | — | none |
| Tests | 0 | 173 (125ms) |
| Test:source ratio | — | 0.96:1 |

## The bit that surprised me

**The best architectural decisions in this session were mine, and they were all corrections.**

The first plan I was given kept `upnpc` and only replaced the Docker CLI. I said if we're going to the HTTP API for Docker, go all in and drop `upnpc` too. That turned out to be the single highest-leverage change: it removed the self-`docker run` recursion, the miniupnpc dependency, and — because the gateway became an HTTP conversation like any other — it made the router mockable.

Then I suggested treating HTTP as a uniform interface: a function from request to response. That collapsed the real Docker client, the real UPnP client, and both fakes into one type, so the entire daemon can be driven in memory with no server, no port and no router. The test suite runs in 125ms because of it. I've been writing code this way for twenty years; the model took the idea immediately, but it didn't propose it.

Later it wanted to try a UPnP call from the host, catch error code 718, and retry from inside the container's network. I said just decide from the network type. It agreed and — this is the useful part — found a better reason than I had: 718 also means a genuine port conflict, so the heuristic would have started a container to retry something no retry could fix, and buried the real error.

And when I asked an idle question about what happens to an active game when a UPnP lease expires, it turned out lease renewal was implemented as delete-then-add. On a live game server that unforwards the port on a schedule: existing players carry on (the router's connection tracking holds them up) but nobody new can join, with nothing in any log to explain it. That bug was found by a question, not by a test.

Four significant improvements, all from pushing back. If I'd said "yes, fine" to everything I'd have shipped something noticeably worse.

## What it got wrong

Worth recording, because "AI wrote it all and it was perfect" is not what happened.

- It **bundled unrelated changes** into one edit and I had to stop it and ask what it was doing. Its explanation was correct, but I shouldn't have had to ask.
- Two of its file edits **silently failed to match**, so it spent several rounds debugging code it thought it had fixed and hadn't. It caught this itself eventually and switched to an editing tool that errors on mismatch, but that's a self-inflicted detour.
- It introduced a genuinely dangerous bug: because every Portical writes the same description prefix, a second instance saw the first's rules, found no local container wanting them, and deleted them. Its own dry run from my laptop proposed removing all eight of my live forwards, including running game servers. It caught it, but it wrote it.

## The thing that made the difference

Testing against real hardware, not fakes.

The unit tests were green long before the software worked. Four separate bugs only appeared when it was pointed at my actual OpenWrt router and my actual server:

1. The cross-host delete problem above, found by a dry run from the wrong machine.
2. An unread HTTP response body desynchronising the keep-alive connection to the Docker socket, so the *next* request came back empty. The relay container worked perfectly and its output vanished.
3. Reading container logs after `/wait` racing with the log flush.
4. SSDP discovery taking the first reply and giving up — my network has a device that claims to be an internet gateway and forwards nothing, which is why I've always had to set the root URL by hand. Two and a half years of mild annoyance explained in about thirty seconds.

It also found `secure_mode` is on by default in OpenWrt's miniupnpd, which only lets a client create a mapping pointing at its own address — the actual reason the Bash version had that strange `docker run --network container:X` trick in it. Nobody had written that down, including me, and I wrote it.

The whole thing was tested against my production server while seven game servers, Plex, Home Assistant and Traefik were running on it, and finished byte-identical to how it started.

## Compared to 2024

In 2024 I estimated 4–5 days of evenings and weekends, maybe a 50–75% reduction in effort, with a 2,700-line chat transcript and "50% of the issues were created by ChatGPT in the first place".

This time it was one session of 101 minutes and about 16 messages from me. The difference isn't that the model is a better writer — it's that it can *run things*. In 2024 I was the hands: copying code out of a chat window, running it, pasting errors back. This time it ran the tests, built the images, SSH'd to the router, read the firewall rules, pushed to CI, watched the build, and checked the result. Almost every real bug was found by it doing something and looking at what happened.

The failure rate feels lower than the "50% of issues were self-created" from last time, but it is not zero, and the mistakes are subtler. Nothing in this session was as obvious as a syntax error. A rule that silently deletes another host's port forwards, or a renewal that unforwards a live port twice a day, are the kind of thing that looks completely fine in review and only shows up when you run it somewhere real.

What I'd tell someone starting: keep saying no. The model is very fast at building whatever you agree to, which means agreeing too readily is the expensive mistake. And get it onto real hardware early, because that's where the bugs actually live.
