# Chapter 24 --- The Twin and the What-If

The laptop sits on the corner of the desk in the glass box, and for eleven minutes nobody says anything.

It is twenty past two on a Tuesday in October, and the light outside is the flat white of a cloudy afternoon. The line is running at 1,940 an hour, which is a number nobody in the room is looking at. The fan on the filing cabinet turns. The printer clicks once, for no reason, the way printers do.

On the screen there is a cloud of five hundred dots.

Chiara Ferrero holds her cup and has forgotten it. Elia Gatti stands with his back to the window, because he does not sit down in this office, and standing lets him watch the line over the top of the screen. I am at the door with my coat over my arm, which is where I have learned to stand in plants, because a visitor who sits down changes the meeting.

The dots are the answer to a question that arrived by email on Monday and would, in an ordinary plant, have been answered by a meeting on Thursday and a trial run on Friday. A chain of household goods stores based in Bologna wants forty thousand tumblers in a new size, twenty-four centiliters instead of thirty, in amber instead of clear, delivered in three weeks. The commercial director has already said yes. That is what commercial directors do. The question is whether the plant can, and the plant has been asked to answer it in a day.

The model that is answering it was not bought. It was assembled, over eight months, out of things the plant already had: the asset list from the maintenance system, the route and cycle time of every article from the MES, the annealing curve of the lehr from the commissioning file, the mould inventory, the shift pattern, the cullet ratio of every batch for six years, and the electricity tariff. It is a model of Vetreria Bosco, not a photograph of it. It has no glass in it. It has the times, the temperatures, the capacities, and the queues, and it is fed every night with what the plant actually did, so that on any given morning its idea of the plant is one day out of date instead of one year.

Eleven minutes is a long time in a room with a fan.

The dots resolve. Each dot is one of five hundred futures, and the axes are the delivery date along the bottom and the cost of the week up the side. Most of the dots are in a tight knot at the left. A tail of them strays right, toward the end of the month, and a few straggle off the top of the chart where the cost stops being a number and becomes a conversation.

"So," Ferrero says, "can we?"

"Most of the time," says the engineer who built it, whose name is Tommaso Rea and who has been in the plant since June. "Four hundred and twelve of the five hundred finish on time. In the other eighty-eight, something has to give."

"What gives?"

"The lehr. In seventy-nine of the eighty-eight, it is the lehr."

And there it is, in one sentence, the thing that the meeting on Thursday would have found on Friday afternoon with three thousand glasses already in the cullet pile. The new size is not a problem for the furnace, which does not care what shape the gob is blown into. It is a problem for the annealing tunnel, because a twenty-four-centiliter tumbler has a thicker base than a thirty, for the simple reason that a smaller glass needs more weight at the bottom to stand up, and a thicker base has to be cooled more slowly or it carries stress that shows up as a crack three days later in a warehouse in Bologna. Slow the belt to anneal it properly and the lehr's ceiling falls from two thousand an hour to about 1,860. Not a catastrophe. A seven percent tax on every hour the article runs.

The second thing the model found is the one nobody had asked about. The expensive part of the order is not the size. It is the color. Changing from clear to amber is not a mould change of ninety minutes; it is five hours of flushing the forehearth, because color lives in the refractory and in the glass that is sitting in it, and it comes out slowly, in a gradient, for the first four hours of the new run. Five hours at two thousand an hour is ten thousand glasses of transition glass that will be sold as seconds or melted again. The customer is paying for forty thousand tumblers and the plant will make fifty thousand to deliver them.

The model put both facts in the same place, which is the only thing a model has ever been asked to do and the thing that meetings are worst at.

## The Model and the Mirror

Simulation is not new. In Houston, in April 1970, when a tank of oxygen exploded on Apollo 13 and turned a lunar landing into a rescue, the procedures that brought the crew home were written on the ground and rehearsed in the simulators before they were read to the crew. The carbon dioxide scrubber that had to be built out of a suit hose and a plastic bag was built first in a simulator, by men with the same materials in front of them, and then described, step by step, over the radio. The burn that brought the ship around the far side of the moon was run in the simulator until the numbers stopped moving. Nobody flew it first. That is what a simulation is for: it is a place to be wrong at no cost.

What is new is not the idea of a model. It is the plumbing.

In 2002, Michael Grieves, an engineer working on product lifecycle management, described what he called a mirrored space: a virtual representation of a physical product, linked to it, updated from it, and used to understand it. The idea sat in the PLM world for most of a decade, and then NASA picked it up in its technology roadmaps around 2010, where the phrase *digital twin* appears in the context of spacecraft that are too far away to inspect. A twin is not a simulation that you run once at the design stage. It is a model that is kept true by the thing it models, continuously, for as long as the thing exists.

![Diagram](../../assets/diagrams/d20-twin-loop.svg)


The difference matters more than it sounds. A simulation answers a question about a plant that was designed. A twin answers a question about a plant that is running. The simulation is calibrated at commissioning and then slowly becomes fiction, because the plant changes and the model does not: a pump is replaced with a different curve, a conveyor is shortened, a mould set is retired, a new article is introduced with a cycle time nobody entered. The twin is fed, so it drifts for a day and then comes back. Its accuracy is not a property of the model. It is a property of the loop.

At Vetreria Bosco the loop runs at night, when the plant is quiet and the historian can be read without competing with the line. The model ingests what the plant did, compares it with what the model predicted, and where the two disagree it does not quietly adjust itself. It reports the disagreement, because a disagreement between a plant and its twin is information: either the plant changed and nobody told the model, or the model is wrong about the plant, and both of those are things a plant manager wants to know before a customer asks for forty thousand tumblers in amber.

That nightly reconciliation is the least glamorous part of the whole apparatus, and it is the part that decides whether the twin is worth having. A model that is allowed to drift toward whatever the plant did yesterday will agree with the plant and tell it nothing. A model that is corrected by hand, once a quarter, by an engineer who has other work, will be right about last quarter. The twin has to be corrected by the data and audited by a person, in that order, or it becomes one more document that describes a plant that no longer exists.

## A Distribution, Not a Number

The second thing to understand about the answer is its shape.

A person asked whether the plant can make the order will give you a number, because a person is asked for a commitment and a commitment is a point. Yes, we can, by the twenty-eighth. The model gives you a distribution, because the model is not being asked for a commitment; it is being asked what would happen, and what would happen depends on things that are not yet decided: whether the cullet processor delivers on Tuesday or Wednesday, whether the lehr belt holds its speed, whether the amber run starts at six in the evening or at ten, whether the customer accepts a part delivery.

So the answer is five hundred runs, and the runs differ in the values of the things that are not yet known, and the output is a shape.

Ferrero looks at the tail and asks the question that a plant manager asks, which is not "what is the average" but "what is the worst case that is not a disaster."

"Eighty-eight out of five hundred is seventeen percent. What does a bad run look like?"

"One to three days late, on about sixty of them. The rest are worse: four days or more, and in eleven of those you lose the order entirely, because the chain has a promotion on the fifth of November and a delivery after it is worth nothing to them."

"And the cause in the bad ones?"

"The same cause every time. The lehr. The model cannot find a run where the lehr is fine and the order is late."

This is the moment the twin earns its place in the room, and it is not because it is clever. It is because it converts an argument about opinions into a question about a mechanism. The commercial director believes the plant can do it because the plant has done harder things. The production planner believes it cannot because the planner remembers September. Neither of them knows that in this particular order the binding constraint has moved from the furnace, where the plant has spent twenty years building intuition, to a tunnel that nobody has thought about since it was installed.

Gatti, who has said nothing for fifteen minutes, asks the practical question.

"What if we run the amber at night and keep the clear on the small size in the day? Two articles, one lehr."

The engineer types. The dots rearrange. Four hundred and sixty-one finish on time. The tail shrinks by half. And a new cost appears in the model that was not there before: two extra changeovers in the week, each of them ninety minutes, each of them three thousand glasses of lost output, and a mould set that has to be brought up to temperature twice instead of once.

"There it is," Gatti says. "That's the one I'd have missed. I'd have run it at night and thought I was clever, and then I'd have lost Thursday to the moulds."

The model did not tell him he was wrong. It showed him the price of being right, which is a different service and a more useful one.

## The Golden Batch and the Weather

There is a batch in the plant's history that everybody remembers and nobody can reproduce, and it is worth a section of its own because it is where the twin stops being a scheduling tool and becomes something closer to a memory.

In February 2019 the plant ran a batch, B-1874, that came out with a scrap rate of 1.1 percent against a standard of 2.4. It was not a small batch and it was not a lucky one; it ran for three days and the number held. The foreman at the time wrote in the shift book that the glass "ran like oil," which is the kind of sentence that a plant keeps for thirty years and cannot use.

The agent was asked, in the autumn, to find out what was different. It walked the batch through the graph of everything recorded about it: the cullet ratio, which was 36.5 percent and lower than the plant usually runs; the pull rate, which sat at 98 percent for the whole three days; the zone four set point, which was 1,562 degrees and eleven degrees below where it sits now; the moisture of the batch, which was 0.4 percent because the sand had come in dry; the ambient humidity in the batch house, which was 31 percent because it was February and the roof leaks were frozen; and the supplier of the soda ash, which was a firm in Tuscany that closed in 2021.

Six conditions. Four of them are decisions the plant can make on Monday morning: the cullet ratio, the pull rate, the set point, and the batch moisture, which is a matter of how long the sand sits in the dryer. Two of them are not: the weather in February, and a supplier that no longer exists.

The agent's answer was not "run B-1874 again." It was a table with six rows and a column that said, for each one, whether the plant could reproduce it, and at what cost. That answer is worth more than the batch, because it tells the plant that seventy percent of its best week was a decision and thirty percent was luck, and it stops the argument that has been running since 2019 about whether the shift book was right.

The temptation, and it is a strong one, is to take the four reproducible conditions and make them a rule: run every batch at 36.5 cullet and 1,562 in zone four. The model will let you do it, and the model will show you what it costs, because the cullet ratio is not free: less cullet means more raw material, and raw material is the second-largest cost in the plant after energy. The golden batch is a teacher, not a recipe. What it teaches is which of your variables actually matter, and the answer is usually not the one the plant has been arguing about.

## The Training Room

At twenty to four the same model is doing a different job in a room next to the mould store, and the job is cheaper and harder to argue about.

The room has a headset on a table, two controllers, a screen, and a chair that is bolted to the floor so that a man wearing a headset does not walk into a wall. Nadir El Amrani is twenty-four and has been at the plant for five weeks, and he is learning to change the thermocouple in the forehearth, which is a job done at the hot end, on a machine that is at fifteen hundred degrees, in a space where a mistake costs either a burn or a week of bad glass.

The procedure takes about forty minutes on the real furnace. In the headset it takes twenty, and it can be done wrong four times without anybody being hurt. The model does not show him a video of the procedure. It shows him the forehearth, at the temperature it actually is, with the shield where it actually is, and it lets him reach for the wrong wrench and discover that the wrong wrench does not fit, and it puts the torque value beside the bolt in the air where his eye already is.

Rossi watches the fourth run from the door with his arms folded, and afterwards he says the only thing that matters.

"He did it in the right order. The order is the thing. The torque he'll learn."

That is the whole argument for training on a twin rather than on a machine, and it is not about cost, although the cost is real: an hour of furnace time for training is an hour of the plant's life, and a training session on the real forehearth cannot be scheduled when the line is making amber for Bologna. It is about the right to be wrong. A new technician on a real forehearth gets one attempt and a supervisor's hand on his wrist. In the model he gets four attempts, and the fifth is the one that counts.

The same room, the same model, three uses in one afternoon: a question about next month, a question about 2019, and a question about a man who has been here five weeks. A twin is not a screen that shows the plant. It is the plant, in a form that can be asked, and the asking is the only thing that distinguishes it from a very expensive drawing.

## The Objection

The objection arrives, as it usually does, from the person with the most to lose, and it is not stupid.

"We did this in 2005," Aldo Bosco says. He is seventy-one and he still comes in on Tuesdays. "A company from Milan built us a model of the furnace. It cost a hundred and forty thousand euros and it was wrong within a year, and we used it twice."

He is right about the model, and the reason it was wrong is the reason this one might be: a model that is not fed becomes a document. In 2005 the furnace model was calibrated against three weeks of data taken by hand, and then the plant replaced a thermocouple, changed the cullet supplier twice, and rebuilt the working end, and the model went on predicting a furnace that had stopped existing. It was not a bad model. It was an unmaintained one, and an unmaintained model is worse than no model, because it is quoted in meetings.

The second half of the objection is about money, and it is fairer than it looks. A twin is not free. The model at Vetreria Bosco cost about €90,000 to build, most of it in the eight months of an engineer's time, and it costs about €14,000 a year to keep fed and audited. For a plant with a turnover of ten million, that is a real number, and it has to be defended.

The defense is not the eleven minutes. Eleven minutes is a nice thing to watch, and no plant ever paid for a nice thing to watch. The defense is the number of questions the plant asks with a trial run because it has no other way to answer them. At Vetreria Bosco that was, before the twin, about thirty a year: a new article, a new mould, a customer who wants a different packing, a change in the cullet mix. Each trial run costs two changeovers and a day of line time, which is €2,520 in lost output before anybody counts the scrap of the trial itself, and each one is done on the real line, at the real rate, with real customers waiting. Thirty of those a year is €75,000 of line time spent learning things that a model could have told you in eleven minutes, and that is before the trial that goes wrong.

The deeper answer is about what a plant knows. Ask a plant manager what the constraint is and she will tell you, and she will be right about the constraint she has been fighting for two years and wrong about the one that moved last month. That is not a failure of attention. It is what a plant is: a system of ten thousand variables in which the binding one moves, and the knowledge of where it moved lives in the people who are on the floor at the hour it moves. A twin is a way of asking the plant a question it cannot answer from memory, and the answer is only as good as the plant's willingness to keep the model honest.

## Eleven Minutes

The order was accepted, on the Thursday, with a condition that the customer did not see and did not need to: the amber run would start on the night of the twenty-fourth, the clear order for the hotel supplier in Verona would move two days to the right, and the cullet ratio would be held at 39 for the week, which was the number that Rossi and the agent had agreed in May after the zone four drift.

The week ran at 1,930 an hour, which is 96.5 percent of a rate the plant cannot exceed, and it shipped on the twenty-eighth, and the scrap on the new article was 2.6 percent against a predicted 2.4. The prediction was wrong by two-tenths of a point, and the model said so in its nightly report, and the engineer spent a morning finding out why: the mould set for the twenty-four-centiliter had been reworked in 2021 and its cooling channels were four percent narrower than the drawing. Nobody had updated the asset record. The model was corrected, and the next article that used that mould set was predicted correctly.

That is what the eleven minutes actually bought: not the answer to one question, but the correction of one record, which will be right for the next five years.

A twin is not a crystal ball, and the temptation to treat it as one is the main way these projects fail. It does not tell you what will happen. It tells you what would happen under assumptions you can inspect, and it shows you which of those assumptions the answer is sensitive to, and it tells you when it has stopped being true. A plant that uses it to avoid a trial run is using it well. A plant that uses it to avoid a decision has misunderstood it, because the model will happily run a thousand futures in which nobody has to call the customer.

What the twin cannot do is tell you why the lehr is the constraint. It knows the annealing curve, the belt speed, and the thickness of the base. It does not know that the curve was set in 2011 by a man who has retired, that he set it conservatively because of a cracking problem in 2009 that turned out to be a mould release agent, and that the plant has been paying a seven percent tax on small articles ever since for a reason that no longer exists. That knowledge is not in the model and not in the MES. It is in the relations between a date, a person, a decision, and a defect, and the only structure that holds relations of that kind is a graph.

The twin answers what if. The graph answers why.

That is where we go next.
