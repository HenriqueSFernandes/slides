---
marp: true
theme: default
paginate: true
size: 16:9
title: A Language Runtime Inside Programmable Memory
description: State of work — literature review and gap
style: |
    section { font-size: 26px; }
    section h1 { font-size: 42px; }
    section h2 { font-size: 32px; }
    .muted { color: #777; font-size: 0.7em; }
    .big { font-size: 1.5em; font-weight: 700; }
    .cols { display: grid; grid-template-columns: 1fr 1fr; gap: 1.2em; }
    table { font-size: 0.75em; }
---

<!--
15 presented slides. 1-4: ~3 min. 5-6 (review): ~2.5 min. 7-8 (Devic): ~2.5 min.
9-10 (Yoshitsune): ~2.5 min. 11 (gap): ~1 min. 12-14 (plan): ~3.5 min. 15: ~1 min.
If running long, compress 2-4 — this audience knows the memory wall.

Slides 9-10 (Yoshitsune) are drafted from the agent's full-text read; read the
paper before presenting so the numbers are defensible in Q&A.
-->

<!-- _paginate: false -->

# A Language Runtime Inside Programmable Memory

<!-- your name · M.EIC, FEUP · December 2026 -->

<!--
Hi everyone. I'm going to walk through where my dissertation stands right now:
what I've read, what I've found, and the gap I think I'm working in. The claim
at the end is still a draft — it's built on two papers so far — and honestly
the most useful thing you could do today is tell me it's wrong.
-->

---

## Why processing-in-memory

- CPUs keep getting faster. DRAM latency and bandwidth do not.
- For data-heavy workloads, moving data to the CPU now costs more than
  the computation itself.
- PIM: put the computation next to the data instead.

<!--
Everyone here knows the memory wall story, so thirty seconds. CPUs scaled, DRAM
didn't, and now a whole class of workloads — analytics, genomics, ML inference,
databases — spend most of their time waiting on data movement rather than
computing. PIM is the family of ideas that says: stop moving the data, move
the computation. I'm skipping the taxonomy on purpose, there's a good primer
from Mutlu's group. The part that matters for me is that this stopped being
simulated. There's actual hardware you can buy.
-->

---

## UPMEM: PIM hardware

Each core (DPU):

- 32 KB program memory
- 64 KB scratchpad (WRAM)
- 64 MB bank-local DRAM
- 16 hardware threads, one pipeline

<!--
So this is the machine. UPMEM puts a tiny general-purpose core inside each DRAM
bank, and a full system can have two and a half thousand of them. You program
them in C, as a separate program from the host side. The numbers on the right
are the ones that shape everything I'm doing. Thirty-two kilobytes of program
memory — that's tiny, and it comes back on slide ten. Sixty-four k of
scratchpad. Sixty-four megabytes of the bank's own DRAM. Sixteen threads
sharing one pipeline, which means you need about eleven threads running just
to keep the pipeline fed.
-->

---

## Problems:

1. **The cores are small.** No OS, no floating point operations, 32 KB of program memory.
2. **Nothing moves by itself.** Current solutions involve manually copying data and results.
3. **When is it worth it?** Recent work has be more focused on optimizing specific programs instead of a general runtime.

<!--
These three are my problem statement, and they map onto my four research
questions, which are at the end. The first one is the feasibility risk, and I
want to be upfront that it might fail — a runtime that doesn't fit in the
device is a real possible outcome. The second is the part I find most
interesting: every existing system keeps the host in the loop for data
movement. The third is the honest one. The people who built kernels got
speedups. But nobody has shown where the crossover is for code you didn't
hand-tune.
-->

---

## The literature review so far

2,053 unique records screened, 60 kept.

| category         |   n |     | category     |     n |
| ---------------- | --: | --- | ------------ | ----: |
| software stack   |  32 |     | benchmarking |     5 |
| workload kernels |  10 |     | taxonomy     |     4 |
| hardware arch.   |   6 |     | **runtime**  | **3** |

<br>

<span class="big">Three of the sixty are about runtimes.</span>

<span class="muted">Also: 22 of the 60 papers are from 2026, so this field is moving right now.</span>

<!--
Quick detour through chapter two, because it's how I know the corner I'm
interested in is empty. We screened a bit over two thousand records and kept
sixty. Mostly software-stack work — compilers, frameworks, schedulers, which
is what you'd expect from a young field. The number I care about is that
three. Out of sixty papers, three are runtime work. And one of those is an
ONNX port, which is a runtime but not general. The rest of the talk is me
arguing that's a real gap and not an artefact of my search strings.
-->

---

## What PIM is used for today

**Kernels:** FHE, PIR, sequence alignment, joins, graph matching.
One task, hand-mapped, one publication each. PIM genuinely works for
these; the cost is that every new task is new work.

**Frameworks:** SimplePIM (CUDA-like API), PyGim / PyPIM (graphs and
tensors from Python), an ONNX runtime port.
<!--
Two levels in the literature. First, kernels: FHE, PIR, alignment, joins.
They work — PIM really does accelerate these. But each one is a single task,
mapped by hand, its own paper. If your workload matches one of these papers,
great. If not, you're writing the next paper yourself.
Second, frameworks: SimplePIM gives you a CUDA-like API, PyGim and PyPIM do
graphs and tensors from Python — which sounds close to what I want, and I'll
come back to why it isn't — and there's an ONNX port. Each step up is a real
productivity gain. What doesn't change: the set of programs is fixed before
execution. The abstraction got better, the scope didn't.
-->

---

## Devic et al., ISCA '22 - To PIM or Not

LLVM pass that takes **unmodified C/C++ applications** and picks regions to
offload, using static estimates of parallelism, vectorizability, and relayout cost.

They sorted their 16 applications by parallelism × vectorization:

|                         | low vectorizable | high vectorizable |
| ----------------------- | ---------------- | ----------------- |
| **high parallelizable** | A - 9 apps       | B - 4 apps        |
| **low parallelizable**  | D - 3 apps       | C - empty         |

<br>

On some applications, PIM was faster, but on others, it was slower; this shows that PIM is not a one-size-fits-all solution.

<!--
This is the paper I want to spend a minute on. They built a compiler pass that
reads ordinary C and C++ programs and decides, region by region, whether each
piece is worth sending to memory. They classified sixteen applications on two
axes — how parallel they are, and how vectorizable — and the interesting bit
is the shape: region C, low parallelism but high vectorization, is empty, and
not by accident. If code vectorizes, it parallelizes, so everything drains into
region B. And region D — MCF, OMNet++, chess — is where PIM just can't help:
those programs are serial, and relayout cost was almost zero there and they
still lost, because all that matters is raw per-core speed.

The uncomfortable headline is still the left number: in region A, four of the
nine applications ran at least one and a half times faster on the host. One
of them, Histogram, spent three quarters of its runtime just copying data into
bank layout. General-purpose offloading is not automatically a win.
-->

---

## Possible hardware improvements

- **More banks** (128 → 256): Word Count gets 198.7% faster (one offload round
  instead of two)
- **Faster DPUs** (200 → 400 MHz): Matrix Multiplication flips to beating the host
- **Weaker host** (Xeon Gold → a 2012 desktop i5): K-Means keeps a 9.4× speedup

<br>

<span class="muted">
Under-satisfied parallelism (more data than banks can
hold) is the dominant failure mode.</span>

<!--
These are their sensitivity experiments, and I found them the most interesting
part of the paper. Three knobs. If you double the number of banks, Word Count
doubles the data it can process in one round and gets about three times faster —
and the host still wins, because its problem was never bank count. If you double
the DPU clock, Matrix Multiplication actually flips sides and starts beating the
host. And if you swap the server CPU for a ten-year-old desktop i5, the
applications that liked PIM still like it, almost unchanged — nine and a half
times speedup.

So the answer to "to PIM or not" isn't inside the workload. It's a comparison
against a system you choose. Which means for me: any claim I make about my
runtime's performance has to state the host class it's measured against. And
the failure mode to watch is under-satisfied parallelism — more input than the
banks can hold in one round. That's what killed Word Count, and it's a static
chunking decision: the sizes were fixed at compile time. A runtime that sizes
chunks per input attacks exactly that.
-->

---

## Yoshitsune, 2026 - A JVM In-Memory Execution

Java methods executing on UPMEM DPUs.

- Real object heap, generational GC, SPMD threads
- Bytecode → C → DPU binary, compiled **before execution**
- 32 KB of program memory can't hold the program, so binaries
  are swapped at run time

<br>

<div class="cols">
<div>

<span class="big">0.99-100×</span> slower than handwritten C

</div>
<div>

<span class="big">6.02×</span> larger binaries than C

</div>
</div>

<!--
This is the closest thing in my sixty papers to what I want to do, and I want
to be fair to it, because it does a lot. A Japanese group, published this
year: they execute Java methods on UPMEM DPUs, with a real heap, a
generational collector, and threads across the sixteen hardware threads. This
is a runtime living in the DIMM, and it works. The performance is rough —
from about the same as hand-written C to a hundred times slower depending on
the program — but it runs. So the feasibility question, "can a runtime live
in there", is closer to answered than I expected when I started reading.
-->

---

## What Yoshitsune doesn't do

<div class="cols">
<div>

<span class="big">2.74 ms</span> per binary swap
<span class="muted">≈ 1M cycles. Each swap is driven from the CPU.</span>

</div>
<div>

<span class="big">9.7 KB</span> of 32 KB program memory
<span class="muted">is the runtime system alone, before any user code.</span>

</div>
</div>

<br>

Which methods can be offloaded is decided at **compile time**.

Every call that crosses a binary boundary goes back to the host.

<!--
So here's where my work starts. Two numbers from their evaluation. A binary
swap takes 2.74 milliseconds, about a million cycles, and it's driven from the
CPU — the host has to load the next binary and relaunch the DPU every time a
call crosses a binary boundary. And the runtime system by itself eats 9.7 of
the 32 kilobytes of program memory. So two things are true. First, the host is
never out of the loop: it's in there every few milliseconds, babysitting.
Second, what runs on the DPU was fixed before the program started. You decide
at compile time which methods are offloadable. There's no way to send new code
over at run time.
-->

---

<!-- _class: lead -->

# Nobody runs arbitrary code inside the DIMM.

### What executes in memory is decided before the program runs (by the programmer, by the compiler, or by an annotation).

<!--
That's my draft gap statement, and I want to stress the draft part. It's built
on two papers so far, out of eighteen I plan to read. Everything I've seen
decides what runs in memory before execution: the kernel writer decides, the
compiler decides, the annotation decides. Nobody takes code at run time. I
would genuinely like someone to tell me about a counterexample, because that
would save me a lot of work.
-->

---

## What I want to build

A general-purpose runtime that interprets code inside the DPU,
host out of the loop.

| RQ  | question                   | how I answer it                     |
| --- | -------------------------- | ----------------------------------- |
| 1   | does a runtime fit?        | a working port on real DPUs         |
| 2   | how do code and data move? | a dispatch model with the host free |
| 3   | when is it worth it?       | crossover vs host-side execution    |
| 4   | how much CPU is freed?     | concurrent-workload measurement     |

<!--
So the idea: a lightweight runtime — MicroPython, or Lua, or a small Wasm
interpreter — that runs inside the DPU and accepts code at run time, while the
host gets on with something else. The four questions. One, does it fit at all,
and that's a real risk, thirty-two k of program memory is not much. Two, the
dispatch model, which is where the host-out-of-the-loop requirement gets
designed in. Three, where the crossover is — and after Devic I'm not going to
pretend that's always on my side. Four, how much host CPU it actually frees,
which is the real system-level payoff.
-->

---

<!-- _paginate: false -->

## Backup — questions I expect

**"UPMEM support was discontinued in May 2025. Why build on it?"**
The claim is about where a runtime sits in the memory hierarchy, not about
one vendor. DPU-per-bank is the architecture the field is converging on, and
UPMEM is the only silicon that has shipped — so it's the only place to
measure. A portability argument with no hardware behind it is worth less than
a narrow result on real hardware.

**"Isn't this just an interpreter on a slow core?"**
Yes, and I don't claim speed. Devic shows offload losing to the host on 4 of
9 applications even with compiled C. Yoshitsune is up to 100× slower than C.
The claim is host CPU freed and no rewrite, and the crossover point is a
result to measure, not an assumption.

---
<!-- _paginate: false -->

**"Why not just compile C to the DPU like everyone else?"**
Because then the set of programs is fixed at build time and the programmer
has to know the bank layout. The open question is whether users can ship code
to the data.

---

<!-- _paginate: false -->

## Backup — sources

| work                                                    | why it's here                              |
| ------------------------------------------------------- | ------------------------------------------ |
| Mutlu et al., _A Modern Primer on PIM_ (2025)           | taxonomy and background                    |
| Gómez-Luna et al., _Benchmarking a New Paradigm_ (2022) | measured UPMEM characteristics             |
| Devic et al., _To PIM or Not_, ISCA '22                 | the compiler decides; PIM is not a panacea |
| Ichinose et al., _JVM for In-memory Execution_ (2026)   | closest prior art                          |
| Chmielewski et al., _UPMEM Unleashed_ (2025)            | practical limits of the SDK                |

<br>

