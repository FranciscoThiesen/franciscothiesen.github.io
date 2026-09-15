---
layout: post
title: "Compute has a turkey problem"
tags: [Modern C++, Python, Bindings, Reflection, C++26, Performance, Cloud]
---

![Reported compute price increases in 2026: Hetzner +40%, Intel CPUs +10%, TSMC wafers +10%, OVHcloud +8%](/assets/images/cpu_thanksgiving/p8_prices.png)

We are not used to seeing charts like this one. Most of us have spent
our careers assuming that CPUs are abundant and will cost less next
year. In 2026 that stopped being true, at least for a while. Hetzner
[raised its prices, citing component costs][hetzner], and OVHcloud [told
customers to expect increases too][ovh]. Further down the supply chain,
Intel [raised prices on CPUs it launched three years ago][intel-hike],
and TSMC [is charging more for all of its advanced nodes][tsmc-hike].

Things were not always this way. The computer that landed people on the
Moon had about 4 KB of RAM and ran roughly 85,000 instructions per
second. Printed out, its source code made a stack of paper as tall as
Margaret Hamilton, who led the team that wrote it.

During Apollo 11's descent, a radar left in the wrong switch position
flooded the computer with counter interrupts that ate about 15% of its
cycles. Minutes before touchdown, it ran out of headroom and raised the
famous 1201 and 1202 alarms. Those alarms were part of the design. The
software restarted, dropped the low-priority jobs and kept the
landing-critical ones running on the cycles that were left. Mission
control said "go", and Eagle landed. Don Eyles, who wrote the landing
software, tells the story in [Tales from the Lunar Module Guidance
Computer][eyles].

![Left: Margaret Hamilton beside the printed Apollo Guidance Computer listings, 1969. Right: the LUMINARY source lines that raise the 1201 and 1202 alarms, and the Apollo 11 transcript of the moment they fired](/assets/images/cpu_thanksgiving/apollo_pair.png)
*Left: Hamilton with the printed listings of the software her team
wrote. Right: [the lines in the lunar module software][luminary] that
raise the 1201 and 1202 alarms, and [the transcript][alsj] of the moment
they fired.*

Later, cycles became plentiful and we stopped counting them. Niklaus
Wirth was already complaining about bloated software in 1995, in [A Plea
for Lean Software][wirth], and "software is getting slower more rapidly
than hardware becomes faster" is now known as Wirth's law. [Casey
Muratori's "Clean Code, Horrible Performance"][muratori] is a recent
take on the same problem. To be fair, putting an interpreted language in
the hot path was sometimes the rational choice, because engineer time
cost more than CPU time.

## CPU Thanksgiving

In The Black Swan, [Taleb tells the story of a turkey][taleb] that is
fed every day for a thousand days. Plot its well-being and you get a
steadily rising line, and every new day of data makes extrapolating that
line look safer. Then, a few days before Thanksgiving, the process
behind the data changes, and nothing in the previous thousand points
warned about it. That is the turkey problem. A long, consistent trend
describes the past of a process, but it tells you nothing about whether
the process will keep running.

Decades of cheaper compute is a trend like that, and it was never a law
of nature. It came from fab economics and from demand staying below
supply, and the demand side has changed.

![The chart from The Black Swan: 1000 and 1 Days in the Life of a Thanksgiving Turkey, well-being rising for a thousand days then collapsing at day 1,001](/assets/images/cpu_thanksgiving/taleb_turkey.png)
*The turkey's data, from Nassim Taleb's The Black Swan.*

On August 19, 2026, the same argument played out on X. Chamath
Palihapitiya posted the cost-of-computation chart, 18 orders of
magnitude in 80 years, and said [it sits upstream of everything our
species has accomplished][chamath-post], as long as we keep it going.
Elon Musk replied with a cartoon of a turkey presenting its own weight
chart, captioned "I see no reason why excellent growth shouldn't
continue", and three words: ["Nothing is guaranteed"][musk-post].

![The exchange: Chamath's cost-of-computation chart next to the turkey-weight cartoon Musk replied with, captioned "Nothing is guaranteed"](/assets/images/cpu_thanksgiving/turkey_pair.png)

We might be on day 1,001. The big cloud providers are spending [hundreds
of billions of dollars a year][capex-2026] on new datacenters, and every
one of those servers competes with your next CPU instance for the same
wafers, power and rack space. North American datacenter vacancy has been
around 1% for three years ([CBRE][cbre]), grid transformers have
128-week lead times, and Microsoft's CFO has said "We have been short of
power and space." The capacity being built through 2028 is already
spoken for, so I don't expect this to be fixed in a quarter or two.

## The Python tax

For compute-heavy loops, C++ is often [one to two orders of magnitude
faster than Python][pereira]. Even I/O-heavy services, where the
interpreter spends most of its time waiting, [tend to get 2x to 5x
faster][greencoding]. At scale, saving CPU time means running fewer
servers. An engineer at Meta used Strobelight, the company's fleet
profiler, to find a one-character C++ fix (a vector copy that should
have been a reference) worth an estimated 15,000 servers of capacity per
year ([see "The Biggest Ampersand"][strobelight]).

So when did you last profile your heaviest workloads? An afternoon with
a profiler usually turns up a few Python loops that account for a
surprising share of the bill, and those are natural candidates for a C++
port. Finding them is the easy part. Moving them to C++ meant building a
bridge back to Python: hand-written pybind11 glue, a second build
system, and type stubs that drift out of date. Often, paying for more
CPU was cheaper.

C++26 reflection changes that, because a binding generator can now read
a class and derive the glue from it. [mirror_bridge][repo] turns C++
classes into a Python module with one command and no hand-written
binding code, so the bridge is now almost free.

## Try it

Here is a real run on a header mirror_bridge has never seen:

![Animated terminal: cat a plain C++ header, run one mirror_bridge command, then import the module from Python and call it](/assets/images/cpu_thanksgiving/mb_terminal.svg)

The command, if you want to copy it:

```bash
mirror_bridge generate include/ --module vec3 --lang python --release-gil --stubs
```

`generate include/` finds every class in the directory. `--module vec3`
names the module you import, and `--lang python` picks the target (Lua
and JavaScript also work). `--release-gil` releases Python's global
interpreter lock while the C++ code runs, so a long call doesn't block
your other Python threads. `--stubs` writes a `vec3.pyi` with the
signatures from the C++ class, which gives you autocomplete and type
checking in your editor.

There is not much to maintain. The C++ stays an ordinary header without
macros, annotations or wrapper classes, and when the class changes you
run the same command again to regenerate the module and its stubs.

How much you save depends on what your hot path does. I have written
about two larger examples: [porting Open3D][open3d] (25,262 hand-written
binding lines down to 71) and [benchmarking the generated bindings
against V8, PyPy and LuaJIT][multilang].

## The point

I am not saying you should rewrite your service in C++. The old rule of
thumb, *leave it in Python, the rewrite isn't worth the bridge*,
depended on cheap CPUs and on glue that took weeks to write. Both of
those changed. Reflection is standard C++26, and with stock GCC 16.1
(`-std=c++26 -freflection`) the bridge is one command. Move the
hundred-odd lines that burn 80% of your cycles to C++, and leave
everything else where your team is productive.

---

*Written with LLM assistance. The opinions and the mistakes are mine.*

[wirth]: https://cr.yp.to/bib/1995/wirth.pdf
[eyles]: https://www.doneyles.com/LM/Tales.html
[luminary]: https://github.com/chrislgarry/Apollo-11/blob/master/Luminary099/EXECUTIVE.agc
[alsj]: https://www.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html
[taleb]: https://en.wikipedia.org/wiki/The_Black_Swan:_The_Impact_of_the_Highly_Improbable
[chamath-post]: https://x.com/chamath/status/2090076460866244855
[musk-post]: https://x.com/elonmusk/status/2090138513421512999
[capex-2026]: https://techblog.comsoc.org/2025/12/22/hyperscaler-capex-600-bn-in-2026-a-36-increase-over-2025-while-global-spending-on-cloud-infrastructure-services-skyrockets/
[muratori]: https://www.computerenhance.com/p/clean-code-horrible-performance
[cbre]: https://www.cbre.com/insights/reports/global-data-center-trends-2026
[hetzner]: https://www.datacenterdynamics.com/en/news/german-cloud-firm-hetzner-hikes-prices-by-up-to-50-percent-due-to-drastic-component-price-increases/
[intel-hike]: https://www.tomshardware.com/pc-components/cpus/intel-reportedly-raising-prices-on-ever-popular-raptor-lake-chips-outdated-cpus-to-get-over-10-percent-price-hike-due-to-disinterest-in-ai-processors
[tsmc-hike]: https://www.tomshardware.com/tech-industry/semiconductors/tsmc-is-reportedly-hiking-prices-for-all-advanced-nodes-accounting-for-74-percent-of-the-companys-wafer-business-nvidia-amd-apple-qualcomm-and-others-will-face-higher-wafer-costs
[ovh]: https://www.theregister.com/2025/11/24/ovh_cloud_price_rise_prediction/
[pereira]: https://www.researchgate.net/publication/348523926_Ranking_programming_languages_by_energy_efficiency
[greencoding]: https://www.green-coding.io/case-studies/energy-efficiency-python/
[strobelight]: https://engineering.fb.com/2025/01/21/production-engineering/strobelight-a-profiling-service-built-on-open-source-technology/#:~:text=The%20Biggest%20Ampersand
[open3d]: https://chico.dev/Mirror-Bridge-Open3D-71-Lines/
[multilang]: https://chico.dev/Mirror-Bridge-Multi-Language/
[repo]: https://github.com/FranciscoThiesen/mirror_bridge
