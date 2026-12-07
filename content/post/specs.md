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
A problem is *interesting* if there is opportunity to discover new approaches to solve a problem or reframe how we think about existing ones.
An *important* problem is one that can have impact in the world.
The style of impact---theoretical or practical---and the time frame over which it occurs---in the next 5 years or 50---is dependent on the researcher.
Developing this *theory of impact* is a really important part of being an effective researcher because it informs how we pick problems and how we solve them.


This blog post is my articulation of *my* theory of impact and my goal is to set up my premises and drive out some conclusions.
I think people can reasonably disagree with both the premises and the conclusions (and I would love to hear why!)
Here are my premises:
1. Systems research is (a) often about trade-offs instead of finding a right answer, and (b) requires us to actually build realistic systems.
2. LLMs are already really good at writing code and formal proofs. They will like continue to improve at both these tasks.
3. As a consequence of (2), systems can be developed at a much faster pace than they used to be.

## Systems Research

Building useful systems is all about playing within a trade-off space.
For example, if you want to build a new CPU, you have to worry about power consumption, performance (latency or throughput), and the area (physical resources).
Because trade-off spaces tend to be complex, there is rarely an "obviously right answer" when building a system: a faster CPU will often be more power hungry and require more resources; a simpler processor might require the compiler to be substantially more intelligent.

A good systems research project, then, is all about exploring new trade-offs: maybe there is a new technology (like high bandwidth memory) that changes the costs assumed by previous systems; maybe a new capability is unlocked (like formal verification) that changes how the abstractions of a system interact with each other.

<center>
<figure>
<img src="{{get_url(path="/img/timeline.svg" )}}" alt="timeline of a research project">
<figcaption>
<b>Fig. 1</b>: Timeline of a research project split into synthesis, system building, and publication.
</figcaption>
</figure>
</center>

Figure 1 overviews the arc of an academic systems research project.
The first phase is *synthesis*, where we play with existing systems to better understand the trade-offs that currently exist and synthesize our problem statement and our potential approach to solving the problem.
Next, we build a system which usually takes anywhere from 12--18 months and evaluate it on the metrics determined from the synthesis.
Finally, we publish (and publicize) the work, help industrial partners push the ideas into production.

A **key premise** in this structure is that *neither the problem nor the techniques change between when the ideas have been synthesized and when the system finishes development*.
This means that it is likely that is the system building portion is successful, then the system can have impact.

<center>
<figure>
<img src="{{get_url(path="/img/llms.svg" )}}" alt="timeline of a research project">
<figcaption>
<b>Fig. 2</b>: Systems project timeline in context of LLM capability improvement.
</figcaption>
</figure>
</center>

Figure 2 places the timeline of a systems project in the context of how quickly LLM capability has improved.
In December 2025, LLMs were able to solve the Putnam math problems---a set of competition problems for undergraduate students.
By December 2026, they have produced proofs for some of the most important problems in mathematics such as the Naiver-Stokes and the Generalized Reimann hypothesis.
The improvement in mathematical performance of LLMs comes from improved post training on coding and formal mathematics problems which means it is a good proxy of how quickly LLMs can develop systems.
Because of this, I think the **key premise** from the previous paragraph does not hold anymore: the speed of LLM improvement might expose a systems problem or a specific technique to solve it to being rendered obsolete by the time we are done building the system.
This is a **new risk in systems research**.

## Predicting Model Performance

A possible solution that people are tempted to suggest is to attempt to predict how LLMs are going to change in the next two years; roughly the length of a systems project.
There are two reasons that I do not think it is viable to do this in any accurate manner:

1. The general public, i.e., anyone not currently working at a frontier lab, does not have access to even the *current best models* which [labs refuse to release][memo-2].
2. Worse still, the general public has no sense of the scaling in ongoing pre-training runs. Recent [disclosures about perplexity loss][perplexity-loss] should make us even more certain that it is hard to predict model improvement from the outside.

At best, the two arguments the one argument I am willing to grant is that there will be *some* cost associated to each input and output token generated by a model, i.e., using models will not be completely free.
I do not place any specific priors on what that cost is.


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
[memo-2]: https://darioamodei.com/post/we-must-pace-the-frontier-part-2
[perplexity-loss]: https://openai.com/index/perplexity-and-intelligence/
