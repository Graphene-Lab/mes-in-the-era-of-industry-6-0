# Chapter 10 --- The Supervisor Who Never Sleeps

At three in the morning, Vetreria Bosco is a building with three people in it and a fire that has not gone out since 2019.

The night shift is small because the line does not need hands, only attention. One man watches the forming machines, one drives the forklift between the lehr and the packing end, and one sits in the glass box beside line two with the lights off and the monitor on, which is why the box looks, from the floor, like an aquarium with a television in it. The furnace is at the far end, behind a steel wall with a window in it, and through the window the color is the color of a low sun, orange going to white in the middle, and it does not change, and that is the point of it.

At 03:12 the thermocouple in zone four reads 6.2 degrees above where it was eighteen minutes ago, and it is still climbing. Nothing in the building announces this. The screen in the glass box has a number that has moved by six degrees, and the man at the screen is looking at the palletizer, because the palletizer has been making a noise.

What happens next takes about four seconds and is invisible from the floor. The agent reads the zone, compares the slope against the last four occurrences of the same slope, finds that the batch charged at 02:40 is B-2291, finds that B-2291 carries a cullet ratio of 41 percent against a target of 38, and concludes that the drift is consistent with a melt that is running hot because the recycled glass in the batch has a different melting behavior from the virgin mix. It reduces the pull rate by four percent, which slows the line by a hair, and it holds that setting for nine minutes, which is what closed the drift in three of the four previous cases. It also moves the changeover scheduled for two in the afternoon to half past eleven, because the slowed line will be ahead of the plan by then, and rebalances two stations that would otherwise starve.

At 03:21 the zone is at plus 0.4 degrees and flat. No glass is scrapped. Order SO-8841, twenty-four thousand tumblers for a hotel supplier in Verona, is still on time for Friday. At 03:22 the agent writes a note for the shift leader, six lines long, and sends a message to the furnace technician's mobile: a ringing telephone at 03:22 is not an emergency, so it asks him to call at five and to come in for a check at seven.

Nobody is woken. That is the whole of the event, and I will tell the morning properly in the chapter about the glassworks. Here I want only the shape of the thing that produced it, because the shape is the argument: a loop that runs at the frequency the plant needs, decides inside an envelope, and leaves a record a person can read in a minute.

## The Plan Is a Hypothesis

The first thing to understand about the loop is that the schedule is not a fact. It is a hypothesis, and like every hypothesis it is wrong in a specific way, and the useful question is how quickly the plant finds out.

A production schedule is built from five constraints. Capacity: what each work center can do in the time available, net of maintenance and changeover. Material: what is in stock, what is on order, what is late. Labor: who is qualified for which operation on which shift. Priority: which order matters more when two cannot both be first. And changeover: the cost, in time and scrap, of moving a line from one product to another.

Every one of those five is an estimate. Capacity is an estimate because the standard time was measured in 2019 on a machine that has since been rebuilt. Material is an estimate because the supplier's confirmation is a promise, not a fact. Labor is an estimate because the person who was qualified is on holiday and the person who is not qualified is learning. Priority is an estimate because the penalty clause in the contract is not the same as the customer's real urgency. Changeover is an estimate because the last three changeovers went badly for reasons nobody wrote down.

A schedule that is generated on Sunday and frozen until Friday is therefore a hypothesis that has been insulated from evidence for five days. This is not a criticism of the planners who build them. It is a description of the arithmetic: a plan built from five estimates, executed over a week, will be wrong by Wednesday, and the plant's response has always been to let the shift leaders fix it locally, with a whiteboard and a telephone, which is a good response and an invisible one.

The agent's contribution is not a better estimate. It is a shorter loop between the estimate and the evidence. When the line slows at 03:12, the plan is re-drawn at 03:12, not at the next planning meeting, and the re-drawing includes the cost of the change: nine minutes of lost output, one changeover moved, two stations rebalanced, no scrap. The plan is still a hypothesis. It is a hypothesis that has been tested against the night.

There is a discipline inside this that is easy to lose. A scheduler that re-draws the plan every four seconds is not better than one that re-draws it weekly; it is worse, because it produces a plan that nobody can commit to, and a plant that cannot commit to a plan cannot promise a date. The loop has a cadence, and the cadence is set by the decision, not by the data. Furnace drift is watched every second and decided in minutes. The weekly sequence is re-drawn when a customer moves a date, which happens a few times a week. The annual plan is re-drawn when the year changes. Three clocks, running at three speeds, and the art is in not letting the fast clock overwrite the slow one.

## Three Numbers and a Myth

The loop needs a scoreboard, and the factory has three numbers that it has been using for a century, each of which is usually quoted in a way that makes it useless.

The first is overall equipment effectiveness, which Seiichi Nakajima formalized in the early 1980s as part of total productive maintenance. OEE is a product of three ratios: availability, which is the time the machine was able to run divided by the time it was scheduled to run; performance, which is the actual output divided by the theoretical output at the standard cycle; and quality, which is the good units divided by the total units. Multiply the three and you get a number between zero and one.

The number is honest and the benchmark is not. Nakajima proposed 85 percent as a target for a well-run plant, and the industry turned the target into a grade, and the grade into a comparison, and the comparison into a slide. I have sat in meetings where a plant manager apologized for an OEE of 71 percent without anybody asking what the plant makes. A job shop with fourteen codes in the queue and a setup on every job will not reach 85 percent, and should not try, because the setups are the business. A bottling line that runs one product for three weeks can reach 92 percent and still be losing money, because the product is not selling. The number measures the equipment. It does not measure the plant.

The second is statistical process control, which Walter Shewhart published at Bell Labs in 1924, and which rests on a distinction that most factories still blur. A specification limit is what the customer will accept. A control limit is what the process actually does, computed from its own variation. A process can be perfectly in control and produce nothing but scrap, if it is centered on the wrong value. A process can be out of control and produce only good parts, for a while, because the excursion has not yet reached the limit. The chart's job is not to tell you whether the part is good. It is to tell you whether the process has changed, which is a different question and the one that matters at 03:12.

The third is Little's Law, which John Little proved in 1961 and which says, in its industrial form, that the amount of work in process equals the throughput multiplied by the time each unit spends in the system. Rearranged, it says something that every planner knows in their bones and no report ever states: if there are five hundred units in process and the plant completes a hundred a day, then the average unit will take five days, and no amount of urgency will change that, because the arithmetic is not a matter of opinion. Work in process is not a measure of busyness. It is a promise about time, and the promise is made whether or not anybody intends it.

Three numbers, and a fourth thing that is not a number. In 1984 Eliyahu Goldratt published a novel about a plant manager with a failing marriage and a bottleneck, and the sentence that survived from it is the one about the hour: an hour lost at the bottleneck is an hour lost for the whole plant, and an hour saved anywhere else is a mirage. The glassworks has one furnace and four forming machines, and the furnace is the bottleneck in the way that a heart is a bottleneck. The agent's 03:12 decision was not about the forming machines. It was about protecting the thing that everything else waits for.

## The Loop

![Diagram](../../assets/diagrams/d10-supervisor-loop.svg)

Here is the log the agent wrote, in full, at 03:22. I have kept the timestamps and removed nothing.

```
03:12:07  furnace zone 4: +6.2 C over 18 min, still rising
03:12:09  batch B-2291, cullet ratio 41 percent against a target of 38
03:12:11  action: pull rate -4 percent, hold 9 min
03:12:14  action: changeover 14:00 moved to 11:30; stations 3 and 5 rebalanced
03:21:40  drift closed at +0.4 C; no scrap; SO-8841 still on time for Friday
03:22:02  furnace technician messaged; call at 05:00, check at 07:00
```

Six lines. A person reads them in about forty seconds. Everything the plant needs to know about the night is in them, and nothing else is, which is the hardest part of the design.

The loop that produced them has four steps and a branch, and they are the same in every plant I have visited, whatever the product. Watch: read the plant at the frequency the decision needs. Think: put the reading in context, which means the batch, the order, the customer, and the last four times this happened. Act: do it, through a tool, with a timestamp. Record: write the log, tell the person who needs to know, and keep the outcome so that the next occurrence is cheaper. The branch leaves the loop when the thinking reaches a condition the envelope does not cover.

The first three steps are John Boyd's, compressed, and I have described them in an earlier chapter. The fourth is the one the factory has always done by hand, in a green notebook, and never in the system. What I want to point out here is the thing that is easy to miss in the diagram: the loop does not end. At 03:21:40 the drift closes, and the entry is written, and the loop returns to perceiving, and it will perceive again in one second, and it will do that for years. A person cannot run this loop. Not because a person is slow, but because a person has to sleep, and the loop does not, and the difference between a loop that runs for eight hours and a loop that runs for eight thousand is not a difference of degree.

There is a second thing in the diagram, and it is the arrow that goes out of the loop to a person. That arrow is the envelope. Most of the time the loop closes on itself, and nobody is involved, and that is the design working. Sometimes the loop reaches a condition it is not allowed to handle, and then it stops and calls somebody, and the somebody is named in advance, and the call is the most important output of the night.

## One Agent or Several

The loop I have described is one agent. A plant can also run several: a scheduling agent that owns the sequence, a quality agent that owns the holds and the investigations, a maintenance agent that owns the assets, and a supervisor agent that gives them objectives and arbitrates when they disagree. The industry calls the arrangement multi-agent orchestration, and the tool that assembles it an agent studio. It is a real architecture, and it has a real use: when the envelopes are genuinely different, and when the specialists need different memories, different tools and different review rules, separating them is clearer than one agent with eighty tools.

At Vetreria Bosco the choice was the other one. The reason is not that the plant is small. It is that the decisions are coupled: the changeover move that protects the furnace is the same decision that protects the order, and the order is the same decision that decides whether the cullet ratio can be changed. Two agents with two envelopes would have to negotiate that coupling, and the negotiation would be a new process with its own latency and its own failure modes. One agent with one memory and a single log kept the coupling inside one decision. A company that runs four agents does not get four times the intelligence; it gets four opinions and a meeting.

The rule I would give a plant is the one the book gives for tools: split when the envelope splits. If the quality agent may hold a batch and the scheduling agent may not, the boundary is real and the separation is honest. If both may do everything, the separation is a diagram, not an architecture. And whichever shape is chosen, the orchestration has to be written down: who gives the objective, who arbitrates, what happens when two agents propose incompatible actions, and which log is the one an auditor reads. A multi-agent system without that page is not an architecture. It is an argument with a token budget.

## What It May Never Do Alone

The envelope at the glassworks has four lines that the agent may not cross, and I want to state them because they are the reason a plant manager signed the page.

It may not touch a safety interlock, a guard, or a burner management system, in any circumstance, for any reason, even if the reason is good. It may not change a delivery date that a customer has been given, although it may propose a new date and prepare the call. It may not commit money beyond a threshold that the owner set, which at Bosco is two thousand euros, and which covers the technician's call at 05:00 and does not cover a furnace part. And it may not release a batch that has failed a specification, or override a quality hold, or do anything at all to a record that has already been signed.

Everything else is inside. It may slow the line by up to eight percent. It may scrap up to three hundred glasses without a second signature. It may resequence work orders inside the week if no customer promise is affected. It may move a changeover by up to four hours. It may call a supplier, a technician, or a customer, and it may send a document.

The four prohibitions are not a comment on the agent's competence. They are a comment on what a plant is. A factory is a place where certain decisions have been removed from the hands of the people closest to them, on purpose, because the cost of a mistake is not measured in money. The safety interlock exists because a person once reached into a machine, and the interlock is the memory of that. An agent that can override it is an agent that can forget.

The escalation rule is the other half, and it is where the arithmetic of the night shift lives. At Bosco the agent wakes somebody about twice a month. Before, the night shift leader was called about twice a night, for things that ranged from a real furnace problem to a palletizer that needed a reset. The calls did not decrease because the plant became safer. They decreased because most of the calls were not decisions; they were requests for permission to do what the person on the floor already knew how to do. The agent has that permission in advance, in writing, with limits, and so the phone rings when something is actually outside the limits, which is to say when it matters.

## The Objection About the Unwatched Supervisor

The objection is sharp, and it comes from a quality manager, which is where it usually comes from.

*A supervisor who never sleeps is a supervisor nobody watches. You have replaced a note at 6:40 with a log at 3:12 that nobody reads, and you have removed the one thing that made the old arrangement safe: a person who was awake and who could be asked a question. An agent that is right ninety-eight times out of a hundred teaches everybody to stop reading the other two.*

He is describing a real failure mode, and it has a name in other industries: automation complacency. The better a system is, the less attention it gets, and the less attention it gets, the longer it takes for anyone to notice when it is wrong. The flight deck is the classic case, and the operating room is the second, and the factory is the third.

Three things answer it, and none of them is a promise that the agent will be right.

The first is that the log is short and it is read at a fixed moment. Six lines, at six o'clock, before the shift meeting, by a person whose job that morning includes reading them. A log that is read at a fixed time is a different object from a log that is available. The first is a habit. The second is a hope.

The second is the sample audit, which is a ritual and not a report. Once a month, the plant manager takes three decisions from the log at random and reads them aloud in the meeting, and the question is not whether the outcome was good. The question is whether the decision was the one a competent person would have made with the same information. Twice a year the answer is no, and the envelope changes, or the tool changes, or the correlation that the agent believed turns out to be a coincidence that has been repeated. The audit is how the plant keeps the skill of judging, which is the thing that automation complacency destroys.

The third is the one I would put in the contract. The agent must be able to say what it did not do. At 03:12 it considered stopping the furnace and rejected it, and the rejection is in the record with its reason, which is that a stop costs eleven days and a rebuild, and the drift was consistent with a known batch condition. A supervisor who only reports the actions taken is a supervisor you cannot audit, because the interesting decisions are the ones that were not taken. The log has a line for those, and the line is the reason I trust the rest of it.

There is a residue that none of this removes. A plant that runs at level three for five years will have shift leaders who have never managed a furnace drift by hand, in the way that a pilot who flies automated approaches has less practice at the manual one. That is Bainbridge's irony, and it does not go away; it is managed, by rehearsal, by the sample audit, and by the fact that the envelope keeps a person in the room for the decisions that matter. What the plant gets in exchange is a night in which the drift is closed at 03:21 instead of discovered at 06:40, and four thousand glasses that were never made wrong.

## Six O'Clock

At six o'clock the shift leader comes in with her coat on and reads the note before she reads the screen, which is the reverse of the order she used to use. The note says what happened, what was done, what the technician will check at seven, and what she should look at first. She looks at zone four, which is flat, and at the changeover board, which now says half past eleven, and then she goes to the meeting and says the line is fine.

The meeting lasts eleven minutes. Nobody mentions the night, because the night has been resolved, and the resolution has left a trace, which is the difference between this morning and the morning in the first chapter of this book. The trace is six lines in a log, and it will still be there in five years, and the next time zone four drifts at three in the morning the agent will read it before it decides.

That is what a loop is: not a system that is always right, but a system in which the last time is available to the next time, at the speed at which the decision has to be made. The plant has always had the last time. It kept it in a green notebook, and in the head of the man who is retiring.

The agent can act on machines, because a machine accepts a number. A person does not. A person has to be told, and argued with, and asked to confirm, and the oldest instrument for that is a telephone, which has been ringing in factories since before the factories had electricity.

That is the next chapter.
