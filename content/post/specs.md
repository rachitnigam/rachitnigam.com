+++
title = "Systems & Specs"
date = 2026-12-06
draft = true

[extra]
summary = "The bitter lesson cometh"
+++

<!-- > **Summary.** I think the trade-off space of PL techniques has dramatically shifted because of LLMs.
> Because of this, I think we need to reconsider what kinds of PL research will remain long-term impactful.
> My thesis is that PL ideas need to scale with the "intelligence" explosion of LLMs; I suggest two concrete approaches:
> 1. *Build substantially larger systems.*
> 2. *Work on significantly more complex system specifications.* -->

I usually characterize research problems as needing to be both *interesting* and *important*.
A problem is *interesting* if there is opportunity to discover new approaches or reframe how we think about existing ideas.
An *important* problem is one that can have impact in the world.
The style of impact---theoretical or practical---and the time frame over which it occurs---in the next 5 years or 50---is dependent on the researcher.
Developing this *theory of impact* is a really important part of being an effective researcher because it informs how we pick problems and how we solve them.


This blog post is my articulation of *my* theory of impact and my goal is to set up my premises and drive out some conclusions.
I think people can reasonably disagree with both the premises and the conclusions (and I would love to hear why!)
Here are my premises:
1. Systems research is (a) often about trade-offs instead of finding a right answer, and (b) requires us to actually build interesting systems.
2. LLMs will continue improving at writing code and writing formal proofs.
3. Because of (2), systems can be developed at a much faster pace than they used to be.

## Systems Research

Building useful systems is all about playing within a trade-off space.
For example, if you want to build a new CPU, you have to worry about power consumption, performance (latency or throughput), and the area (physical resources).
Because trade-off spaces tend to be complex, there is rarely an "obviously right answer" when building a system: a faster CPU will often be more power hungry and require more resources; a simpler processor might require the compiler to be substantially more intelligent.

A good systems research project, then, is all about exploring new trade-offs: maybe there is a new technology (like high bandwidth memory) that changes the costs assumed by previous systems; maybe a new capability exists (like formal verification) that changes how the abstractions of a system interact with each other.


## Arc of a Research Project

<center>
<figure>
<img src="{{get_url(path="/img/timeline.svg" )}}" alt="timeline of a research project">
<figcaption>
Fig. 1: Timeline of a research project.
</figcaption>
</figure>
</center>

A standard (systems) research project has three parts (Fig. 1):
1. *Synthesis*: Examining a problems and synthesizing the prior approaches to the problem.
2. *System building*: Picking a specific technique to attack the problem.
3. *Publication*: Going through the peer review process to have the research published.

A project might need anywhere from 18--24 months to go from
inception to completion.
Figure 1 puts this project timeline against the timeline of LLM capability improvements.
For example, in late 2025, LLMs started to be able to solve math problems from the Putnam exam---traditionally, an impressive feat for an undergraduate math student.
By December 2026, LLMs have now given convincing proofs of some of the most famous math problems: finite time blowup for Naiver-Stokes and the Generalized Riemann Hypothesis.
The source of these improvements, at least in some non-trivial part, is because frontier labs have invested in post-training models to be better at writing code and writing formal proofs in machine-checked languages such as Lean.

This source of capability improvement (coding and writing proofs) leads to the following:
*what is the likelihood that, between the start and end of a systems research projects, LLMs get so much better that they make your specific approach irrelevant?*
If the likelihood is high, then it is probably not worth working on that specific problem.
On the other hand, there is no objective way to know the answer: the general public does not have access to either the internal models or the projections from ongoing pre-training runs.

<!-- This last piece leads to the following question: *how likely is it the case that a systems problem, which will take 18--24 months to solve, will remain relevant by the time one solves it?*
In other words, if the models have gotten exponentially better at solving math problems in the time it takes to complete one systems project, *what is the likelihood that they can simply and more effectively attack the research question underlying the project?* -->

---

This question of whether a problem is worth solving is really personal to me.
In January 2026, I started a [new research lab at MIT][flame] with a goal of studying programming languages and computer architecture.
One of the primary things I do day-to-day is to help PhD students learn new ideas and execute on problems that I think are going to be impactful.
Beyond the wonderful feeling of building a cool system (which I value tremendously), one of my goals is to help junior students pick problems that will help advance their careers.
The question that faces me and my research lab is: *how do we pick problems that allow us to grow as researchers while having impact on the world?*
The growth part is important but necessarily requires exploring ideas that take time.
However, it is in contention with the impact part: a problem might become irrelevant while we are working to solve it (and grow as researchers).

## Think Big

I do not have a perfect answer but I do have a framing that I think is promising.
I think, when selecting problems, we should prioritize at least one of the following two goals:

**Build bigger systems.**
Systems project often have to carefully choose the part of the system stack they want to change. Building a new architecture? Keep the same source language and compiler stack? Building a new compiler? Make it work on existing machines. I think we should remove these constraints and fantasize about truly radical changes to the systems stack. If LLMs can solve one piece of that puzzle, we can continue working on the rest.

**Work on harder specifications.**
Formal reasoning mostly focuses on functional correctness (*does my system do what I want it to do?*).
It is clear that [LLMs are *very good*][anthropic-theorem] at specifying and proving such properties.
Therefore, we should aim for richer properties--performance, security, reliability--where it is not even obvious how to model the property for a given system.

Implicitly, both require junior researchers to be much more careful in understanding the longer-term view of their work.

## Joy of Research

The idea of a purely objective, completely-rational scientist only exists in movies.
Scientists do science because we are often enamoured and curious about all sorts of things; being told that the things we enjoy thinking about are no longer worthwhile is painful.
There are ideas that I was really excited to explore when I started my lab that I no longer think are worthwhile and that makes me sad.
On the other hand, I see the opportunity to build systems and do research that were completely infeasible two years ago and this post is my articulation of how that might be possible.

However, I also think it is important to articulate a deeper reason that I do research: *research is fun for me because I get to help junior researchers grow and build wonderful things that I could not have imagined.*
While tools may change and LLMs might upend everything about the research processes, we must [care anyways](../care) and **find the things that bring you joy in research**.


[flame]: https://flame.csail.mit.edu
[anthropic-theorem]: https://www.anthropic.com/research/formal-verification
[netkat]: https://www.youtube.com/watch?v=CHHZwari_qA
