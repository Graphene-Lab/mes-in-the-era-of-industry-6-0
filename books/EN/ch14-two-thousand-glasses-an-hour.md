# Chapter 14 --- Two Thousand Glasses an Hour

The batch house at Vetreria Bosco smells of wet sand and hot iron at 2:40 on a Tuesday morning, and Elia Gatti crosses it with his hands in his pockets, because there is nothing yet to carry and nothing yet to write down.

The batch house is a shed inside the shed: a mixer the size of a delivery van, four hoppers above it, and a belt that climbs to the charging end of the furnace. On a card in a plastic sleeve, and in the MES, and on the screen of the batch controller, the recipe for B-2291 says the same thing. Sand, soda ash, limestone, dolomite, feldspar, and cullet. The cullet is the broken glass the plant feeds back into its own melt: rejects from the forming machines, trimmings from the cold end, and the crushed bottles the plant buys by the ton from a processor in the valley. B-2291 carries 41 percent. The target is 38. The band the recipe allows runs from 35 to 42, so 41 is legal, and nothing in the building is obliged to have an opinion about it.

Gatti has been night supervisor for four years. He is the only person on the floor with the authority to stop the line, and he has used it twice, both times for a reason that turned out to be wrong, which is the kind of education a plant gives slowly. He knows the furnace the way a man knows a dog he has walked for years: by the sound of it and by the color at the sight glass, which at this hour is a low orange, the color of a fire seen through a hand.

At the cold end, two hundred meters away, the line is doing the thing it does. Two thousand glasses an hour, one every 1.8 seconds, a number so small that it stops being a duration and becomes a texture, like a pulse. The individual section machine opens and closes its molds with a sound like a man clearing his throat, twice a second, and it has been making that sound since Sunday, and it will make it until the next rebuild, years from now. Between the machine and the lehr the glasses go by in a queue, still glowing at the base, and the lehr carries them through a tunnel of decreasing heat so that they arrive at the palletizer at the temperature of a hand. Then a robot lifts sixteen of them onto a layer of cardboard, and the pallet grows, and a forklift takes it away.

Nobody looks at the glasses. That is the first thing to understand about a plant like this. A glass is not inspected at Vetreria Bosco; a process is inspected, and the glasses are the evidence that the process is still the process. When the process is right, four thousand of them can be wrong before anybody notices, because each one is right enough to pass the eye and wrong enough to fail the customer.

At 03:12 the thermocouple in zone four reads 6.2 degrees above where it was eighteen minutes ago, and it is still climbing. Nothing in the building announces this. The screen in the glass box beside line two has a number that has moved by six degrees, and Gatti is not in the glass box, because the palletizer has been making a noise, and a noise is a thing a man can do something about.

What the floor sees at 03:14 is subtler than an alarm. The shear that cuts the gob from the forehearth hesitates, and the glow at the base of the glasses in the queue changes shade, from the orange of a candle to the orange of a coal. At 03:19 Gatti comes back past the glass box and glances at the screen out of habit. The pull rate reads 96 percent. He stops, because the pull rate does not read 96 percent at three in the morning; it reads what the schedule says, which is 100. He leans in, and under the number there is a new line of text, four lines actually, timestamped. He reads them twice. Then he puts his hands back in his pockets and walks on toward the palletizer, which is the hardest thing he will do all night.

## The Rhythm and the Balance

A plant like this does not think in orders. It thinks in rate.

The arithmetic is brutal and simple. A glass carries a contribution of about €0.42, and the furnace costs the same whether it is making glasses or not, because a glass furnace cannot be turned off and on the way a press can. It runs at fifteen hundred degrees for years, and cooling it is a project measured in months and millions. So the only variable the plant controls is how many good glasses come out of the furnace per hour of its life, and everything else --- the schedule, the maintenance, the staffing, the changeover plan --- is an instrument for protecting that number.

The number the schedule imposes is called the takt, which is the German word for the beat of a metronome, and that is exactly what it is: the beat the demand sets. For the mix loaded this week it is 1.8 seconds, which is 2,000 an hour, which is the rate at which the line must run to clear the order book in the furnace time available. If the plant plays faster than the takt, it makes glass it has not sold and fills the warehouse. If it plays slower, it misses dates and pays penalties it has never once managed to argue its way out of.

A line is balanced when every station's cycle time is at or under the takt. Vetreria Bosco has five stations that matter: gob feed and blank forming at 1.6 seconds, blow forming at 1.8, take-out and hot-end inspection at 2.1, lehr loading at 1.7, and packing at 1.6. Four of the five are inside the beat. The third is not, and a line is only as fast as its slowest station, because the glasses arrive at a station at the takt and leave it at the station's own cycle. Divide 3,600 seconds by 2.1 and the station's ceiling is 1,714 glasses an hour. That is the real capacity of a line that advertises 2,000, and it explains two numbers from the morning report without any further argument: an overall equipment effectiveness of 71.4 percent, and an order book that is 0.4 days behind.

![Diagram](../../assets/diagrams/d14-takt-balance.svg)

The 71.4 percent is not a mystery once it is taken apart: availability 92 percent, performance 82 percent, quality 95 percent. Multiply the three and the answer is 0.716.

The chart that catches a change in the process is the one Walter Shewhart drew at Bell Labs in 1924. It plots the gob weight against its own history, with limits computed from the process rather than from the customer's tolerance, and its job is not to say whether a glass is good. Its job is to say that the process has changed. The drift at 03:12 was not a point outside a limit. It was a run of points on one side of the mean, which is the signal a control chart exists for and the one an alarm threshold cannot see. This is in-process quality in its purest form: the chart is not a final inspection, it is a watch on the process while the product is still being made.

The second thing a plant like this protects is the changeover. Vetreria Bosco makes tumblers in three sizes and two colors, and moving the line from one to another takes ninety minutes and about four hundred glasses of scrap while the molds come up to temperature. Ninety minutes at 2,000 an hour is 3,000 glasses of lost output, and the changeover plan is therefore a schedule of its own, nested inside the production schedule.

And the third thing is the one nobody can move. The furnace is the bottleneck in the way that a heart is a bottleneck: no second furnace, no buffer of molten glass, no way to make up an hour of furnace time later in the week. That is why the maintenance that matters here is not the maintenance of the machines, which can be repaired, but the maintenance of the furnace, which can only be anticipated. A bearing that seizes stops a machine for a day. A furnace that has to be rebuilt stops the plant for eleven days, and the rebuild costs €2.4 million before anybody makes another glass.

## The Ninth Minute

The agent's response took four seconds to decide and nine minutes to work, and it came out of four things the plant already had: the thermocouple history, the batch card, the station cycle times, and a memory of the last four times zone four had climbed at that slope.

The memory said that three of the four had closed on their own within twenty minutes, and that the fourth had not, and that the fourth had been the one charged with a cullet ratio above 40 percent from the new processor. It said that the two ways to close the drift were to reduce the pull rate, which lets the melt in the working end cool toward its set point, or to add cold cullet to the batch, which is faster and rougher and changes the chemistry of the next four hours. It said that a pull-rate reduction of 4 percent for nine minutes had closed the three that closed. And it said that a furnace rebuild costs €2.4 million and eleven days, which put the stop outside the envelope in any case, because the envelope forbids the agent from touching a burner management system at all.

So at 03:12:11 the pull rate went to 96 percent, and at 03:12:14 the agent did the part a control loop cannot do: it noticed that a line slowed by 4 percent for nine minutes would be 4 percent behind at 03:21, and that the changeover scheduled for two in the afternoon could move to half past eleven and be paid for out of the slack. It rebalanced station three at the same time, moving the base inspection to station four, which brought the third station from 2.1 seconds to 1.85 and lifted the line's ceiling from 1,714 to 1,945. Then it wrote the note for the shift leader and a message for Piero Rossi, the furnace technician, who was asleep in Nembro with the ringer on, because that is the arrangement.

At 03:21:40 the zone was at plus 0.4 degrees and flat. No glass went to the cullet pile. The line was running at 96 percent of a rate it had not been able to reach an hour earlier, and SO-8841, twenty-four thousand tumblers for a hotel supplier in Verona, was still on time for Friday.

Gatti read the log at 03:19 and did nothing, and that is a skill. Ten years ago he would have called the shift leader, who would have called the plant manager, and the three of them would have spent forty minutes on a decision the plant had already made correctly. Now he read four lines, checked that the fourth named a person and a time, and went back to the palletizer, which needed a photoelectric sensor wiped.

The telephone rang in Nembro at 05:02. Rossi answered on the third ring, in the dark, with the voice of a man who has been called at five for twenty-two years.

"Rossi."

"Good morning. This is the plant. Zone four drifted six point two degrees at 03:12 and closed at 03:21. The batch was B-2291, cullet at forty-one. I would like you to look at the electrode at seven."

"Is the line down?"

"No. The line is running at ninety-six percent."

"Then I'll be there at ten to seven."

"Thank you. The work order is open. The cost is one hundred eighty euros, which is inside my limit."

The call lasted two minutes and forty seconds. Rossi put the phone down, lay for a moment looking at the ceiling, and then got up, because a man who is told the line is running does not go back to sleep; he goes to see why the line is running and the furnace is not right. He was at the furnace door at 06:48 with a thermal imager and a coffee from the motorway service area.

Chiara Ferrero came down the aisle at 06:52 with her coat still on. She had read the note in the glass box and had not sat down. The two of them stood at the sight glass together, and Rossi put the imager against the refractory and said the thing that made the morning make sense.

"It's not the electrode. The electrode's fine. It's the cullet. Since May that processor has been sending us more container glass and less flat, and container glass carries more colorant and melts a little softer. At thirty-eight percent you'd never see it. At forty-one, in a batch that size, you see it in zone four."

"Can we run at forty-one?"

"You can run at forty-one. You can't run at forty-one and two thousand an hour and expect the zone to sit still."

Ferrero wrote nothing down. The agent had already written it, flagged the recipe band for review, and asked the batch house to hold the cullet ratio at 39 for the next three batches. What she did with the information was the part no system had done for her before: she used it in a sentence to a man, at a furnace door, before the shift meeting, and then she went to the meeting and said the line was fine.

## What the Record Would Have Said

A traditional MES would have done exactly what it was built to do, and the doing of it would have cost four thousand glasses.

At 03:12 it would have raised an alarm on zone four. The alarm would have appeared on the screen in the glass box, in a list that already had eleven items on it, and it would have been written to the historian with a timestamp and a tag name. The shift leader would have seen it at 03:14, or at 03:19, depending on the palletizer. And then he would have been alone with the choice the alarm implies: stop the furnace, which is the most expensive act available to a human being in that building, or keep running, which is what everybody does at three in the morning when the alternative is a decision they are not authorized to make.

So the line would have kept running. By 06:00 the zone would have been at plus 11 degrees, and the glasses coming out of the lehr would have had a dimensional drift that the cold-end gauge would have caught in batches, and about four thousand of them --- two hours of line --- would have gone to the cullet pile with a reason code of *out of tolerance, thermal*. The MES would have recorded the scrap with the reason code, in the correct units, attributed to the correct order, and the record would have been complete, auditable, and useless, because it would have been written after the loss and would have described the loss rather than prevented it.

The failure is not that the MES was blind. It saw the drift at 03:12, at the same second as the agent. The failure is that seeing was the end of its job. It had no hand to move the pull rate, no authority to move a changeover, no telephone to call Rossi, and no memory that connected a cullet ratio to a slope in zone four, because that connection had never been written into it by a consultant and could not have been, since nobody had written it down anywhere except in the head of a man who was on holiday in May. The MES was a witness with an excellent memory and no arms.

And the deeper failure is the choice the alarm offered. Stop or run is a false binary, and the plant knew it was false, because there was a third option that cost nine minutes and no glass: slow down, hold, and let the melt come back. That option was not in the alarm, because an alarm is a threshold, and a threshold has two sides. It took a system that could hold three things at once --- the slope, the batch, and the schedule --- to see that the third option existed and was cheap.

Here is the log, as it stood at seven o'clock.

```
03:12:07  zone 4: +6.2 C over 18 min, still rising
03:12:09  batch B-2291, cullet 41 percent against a target of 38
03:12:11  action: pull rate -4 percent (limit -8), hold 9 min
03:12:14  action: station 3 rebalanced 2.1 s to 1.85 s; changeover 14:00 to 11:30
03:21:40  drift closed at +0.4 C; 0 glasses to scrap; SO-8841 on time
03:22:02  technician Rossi: message left; call at 05:00, check at 07:00
05:02:18  call placed, 2 min 40 s, EUR 180 approved; 07:00 confirmed
```

Seven lines. A person reads the whole thing in under a minute, which is the design constraint that matters most and the one that is hardest to satisfy, because the temptation is always to log more.

The objection is fair: the drift might have closed by itself, as it had three times out of four, and then the agent would have taken credit for the weather. That is why the log carries the fourth line and the seventh. The fourth line is the changeover that was moved and the station that was rebalanced, which were not weather; they were work the plant needed and would not have done until Thursday. The seventh line is the call that brought a man in at ten to seven, and the man found the cause, which turned a correlation into a fact. An agent that had been right by accident would have produced a shorter log, and the shorter log is the one nobody would have trusted.

The agent did not know what glass is. It knew a slope, a ratio, a set of cycle times, and four prior outcomes, and it acted inside a written envelope: no burner, no safety interlock, no pull-rate change beyond 8 percent, no changeover moved more than four hours, no money beyond €2,000 without a signature. It did not invent the third option. Somebody had put the third option into it, in a workshop, in 2023, with the plant manager and the furnace technician in the room, because that is how a decision gets into a system that is not allowed to guess.

## The Arithmetic of Nine Minutes

The nine minutes cost something, and the argument about whether a machine should be allowed to decide usually ends when somebody divides.

Nine minutes of a line that makes 2,000 glasses an hour is 300 glasses, and at €0.42 of contribution each, €126. That is the ceiling, not the bill, because the line was slowed rather than stopped. Call it a hundred euros, and add the technician: €180 for the call and the visit, which is the rate the plant has paid for twenty-two years. The night cost the company under €300.

The alternative costs 4,000 glasses at €0.42, which is €1,680, and that is only the glass. Add the four hours of line time spent making seconds that will be sold at a discount or melted again, and the customer conversation on Thursday if the Friday shipment is short. The €1,680 is the smallest part of the bill.

And then there is the number nobody wants to compute until it happens: a furnace rebuild is €2.4 million and eleven days. Eleven days at 2,000 glasses an hour, twenty-four hours a day, at €0.42, is another €221,760 of contribution that does not exist, on top of the rebuild, on top of the customers who find another supplier in the second week and do not come back in the third. Against that, the €126 and the €180 are not a cost of doing business. They are the cheapest insurance in the plant, and the plant had been buying it by hand, one night at a time, from a man with a torch and a good ear.

## A Ribbon on Tin

Glass is the oldest material in this book and the one that taught factories to be continuous.

In 1291 the government of Venice ordered the glassmakers to move their furnaces to Murano, an island in the lagoon, and the reason given was fire. A furnace at fifteen hundred degrees in a courtyard of wood and stone was a catastrophe waiting for a wind. The move had a second effect the decree may or may not have intended: it put the trade where its secrets could be kept, and the glassmakers of Murano became, for two centuries, the most protected and most confined craftsmen in Europe. Angelo Barovier, in the middle of the fifteenth century, made cristallo, a glass so clear that it was sold as a substitute for rock crystal, and the recipe for it was a state secret guarded with penalties that included death.

For four hundred years after that, glass was a craft, and a craft is a thing that lives in hands. The man at the furnace knew the melt by its color and its resistance to the pole, and when he was wrong the batch was lost, and when he died the knowledge went with him. What changed the trade was not a better craftsman but a better process. In 1952 Alastair Pilkington, at his family's works in St Helens, began work on an idea that sounds like a joke: float a ribbon of molten glass on a bath of molten tin, and let gravity and surface tension make it flat. Tin is denser than glass and does not mix with it, so the ribbon spreads, and its top and bottom become parallel and fire-polished, and the glass leaves the bath as a continuous sheet that needs no grinding. The float process went into production at the end of the decade and made the window in your house cheap.

The float line is the purest form of the thing this chapter is about. There is no craft in it, in the old sense: there is a ribbon, a bath, a temperature profile, a pull rate, and a thickness controlled by how fast you pull. Everything that matters is a parameter, and every parameter can drift, and a ribbon that drifts for eighteen minutes is a kilometer of the wrong thickness. Once glass became a process it needed a supervisor who never blinked.

At Vetreria Bosco the man is still there, and he is still good. What changed is that on this Tuesday the thing that noticed the drift was not the man, and the thing that decided was not the shift leader. The note was still written, and a man still read it, and a technician still came at ten to seven with a thermal imager. The chain of people did not disappear. It was relieved of the four hours in the middle, which is where the money was.

Glass can be melted again. A glass that is out of tolerance goes back into the cullet pile, and the next batch makes it into something else, and the loss is a number in a report. That is the mercy of a material that is never finished until it cools.

Some batches have no such mercy. Six hundred kilometers south of Bergamo, near Latina, there is a reactor that holds 2,400 kilograms of an injectable intermediate worth €380,000, and at 02:29 one night it went 0.8 degrees above its validated range and stayed there for eleven minutes, and the question that arrived with it was not how to save the glass. It was whether the batch could be saved at all.
