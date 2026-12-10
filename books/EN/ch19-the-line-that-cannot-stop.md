# Chapter 19 --- The Line That Cannot Stop

The bottling hall at Acque Alpina has one sound in it at 15:58, and the sound is the line.

It is the sound of water going into bottles at a rate with no gaps in it: 24,000 an hour, 400 a minute, a little under seven every second. At that rate the individual events stop being events and become a texture, the way rain on a roof stops being drops. Underneath the texture there are separate noises, if you know where to listen. The preform oven, a tunnel of quartz lamps at 280 degrees, breathing. The filler's valves hissing as the bottles rise into them. And at the end of the hall the shrink tunnel, which sounds like a hairdryer the size of a car.

The hall smells of hot plastic, faintly sweet, the smell of a new bag, and under it wet concrete and cold stone. The water comes out of the ground at 12 degrees and the hall is held at 18, and in July the difference is the first thing a visitor notices: you walk in from the heat and the air is cool and slightly wet, and for a moment you think you are in a cave. In a sense you are. The spring is in the mountain behind the plant, and the plant is where it is because a natural mineral water has to be bottled at its source.

Irene Dallago has been quality manager here for eight years. At this hour she is walking the line with a clipboard she will not write on. The clipboard holds the day's laboratory sheet, which is already in the system, and she carries it because empty hands make her look like a visitor. The line changed format at 14:20, from the half-liter to the liter and a half, which took forty minutes and a hundred and sixty bottles of scrap while the filler's valves came up to their new heights.

At the end of the line, after the labeller and before the two shrink-wrappers, the conveyor passes through a metal detector: a rectangular tunnel of stainless steel with a small screen on its side and, beside it, a bin with a lid and a lock. The detector is the last inspection point in the building. Everything before it is a process. The detector is a test, and it is the only test that every single bottle passes.

Dallago stops in front of it the way she stops in front of it four times a shift, and reads the screen, which says what it always says: a green bar, a count of rejects since the shift began, which is two, and a small graph of the last hour that is flat. Two rejects in six hours at 24,000 an hour is not a number. It is the noise floor of a machine that is asked to look at a hundred and forty-four thousand bottles and find the one in a million that carries a fragment of something.

She turns to go back up the line, and behind her the detector rejects a bottle.

## The Bottle and the Lot

A bottling line is the purest continuous flow in this book, and the reason is not the speed. It is that the product cannot be examined. A glass can be measured and a batch of injectable can be assayed, because a batch is a volume and a volume can be sampled. But a bottle of water is a sealed unit of a product supposed to contain nothing, and the only way to know that a particular bottle contains nothing is to open it, at which point it is no longer a bottle. So the plant tests the process, then a sample, then releases a lot on the strength of a record.

That is what makes the lot the unit of everything here. A lot begins when the line is cleared --- the previous format's bottles off the conveyor, the filler through its clean-in-place cycle, the first bottle of the new run checked and signed --- and it ends when the line stops for a changeover, a cleaning, or the end of the shift. A lot is between forty thousand and a quarter of a million bottles. Its code is printed on every cap by the inkjet coder, repeated on the label, written onto a pallet label by the palletizer, and carried into the shipping system when the pallet goes onto a truck.

The chain from a bottle in a shop to the plant has five links, and the law asks for two. European food law, in the regulation that has governed the trade since 2002, requires a business to know who supplied it and whom it supplied --- one step back, one step forward. A plant that meets it can tell you which distributor received a pallet. It cannot tell you which shop, and it cannot tell you, in under a day, which other pallets were made from the same preform lot on the same filler with the same cap batch. The difference is not in the law. It is in the shape of the data.

![Diagram](../../assets/diagrams/d19-recall-trace.svg)

At Acque Alpina the shape is good, because the plant sells to three retail groups and those groups audit. The palletizer writes each pallet's identity into the same record as the lot, the format, the filler, the capper head, the labeller roll, the preform lot, the cap lot, and the hour. The record is not a document. It is a set of relations, and it is the only reason the afternoon of the sixteenth of July is a story about four hours instead of a story about three days.

The line makes three formats, and the changeover between them is the plant's main source of lost time and its main source of error: forty minutes, a hundred and sixty bottles of scrap, and a set of heights, guides, and timing offsets that have to be right on the first bottle, because the first bottle goes to a customer like every other. The changeover is a recipe in the MES, a list of settings with a check after each. What the recipe cannot do is notice that the screen in the product line has been in service fourteen months when its replacement interval is twelve.

## Three in a Row

The first reject is at 16:10:07. The pusher fires and a liter and a half of water goes into the locked bin with a sound like a bucket being kicked, and nobody looks up, because two rejects in six hours is the noise floor.

The second is at 16:10:11. Luca Gasperi, the line supervisor, is at the case packer with a pallet count in his hand, and he hears the pusher fire twice in four seconds and turns his head.

The third is at 16:10:16, and the line stops.

It stops because the detector's logic is not "reject the bottle." It is "three consecutive rejects is not three bad bottles; it is a broken process or a broken detector, and in neither case does the line keep making product while somebody thinks about it." The filler's valves close, the conveyor runs on for eight meters with nothing on it and stops, the shrink tunnel keeps going for a few seconds, and then that stops too, and the hall is a fan and a hiss and eleven people looking up.

Gasperi gets to the detector in forty seconds. Dallago gets there in ninety, from the other end, and she is not running, because a quality manager who runs makes everyone else run.

"Three in a row," Gasperi says.

"Where's the bin key?"

"On the panel."

"Open it. Don't touch what's in it. Get me the three bottles on the bench, upright, and photograph the caps before you move them."

He does it with gloves on, and the three bottles stand on a stainless bench under the window, and the water inside them is perfectly clear, which is the joke of the trade: the defect is invisible, and the only reason anyone knows it exists is a machine that can see metal.

Dallago reads the caps. The lot code is the same on all three, which is what she expected and what she was afraid of. The code is P-4471, and P-4471 began at six that morning, and by four in the afternoon it was two hundred and forty thousand bottles long and a good part of it was no longer in the building.

"Call the lab," she says. "Debora. Tell her I need the detector's reject log for the shift and the filler's valve record for the last hour, and tell her to bring the test pieces."

Then she stops doing things herself and starts reading.

The agent has been working since 16:10:16, because the detector's stop signal goes to the line controller and to the plant network in the same millisecond. By 16:10:19 it has sealed the reject bin, so the bin cannot be emptied without a signature and a scale reading, because the weight of the rejects is evidence. It has held the eight pallets downstream of the detector --- four on the dock, two in the wrapper, two on the conveyor --- which is 9,600 bottles, twenty-four minutes of a line that makes 400 bottles a minute, and the only part of the problem still in the building. And it has blocked the shipping system, because a hold that exists in a report is a hold that a helpful man with a truck can undo.

By 16:11:40 it has the extent. Lot P-4471, from the line clearance at 06:00 to the stop at 16:10: 240,000 bottles, 200 pallets, three distribution centers, and the shops beyond them. It knows this because the palletizer wrote it, pallet by pallet, and because the three retail groups send a daily receipt file that lands at four in the morning. The trace is not a search. It is a read.

Dallago is standing at the bench with three bottles when her phone shows the list, and she reads it twice. The list does not say *240,000 bottles, at risk*. It says *9,600 in the plant, 71,400 in the Bologna center since 11:20, 58,800 in Verona since 13:40, 46,200 on a truck to Padua, and the remainder in the finished-goods warehouse.*

"How long to pull those?" Gasperi says.

"That's not the question yet." She puts the phone down. "The question is whether we can release anything at all, and I can't answer that until I know what's in the water."

At 16:24 the agent opens a mock recall, and this is the decision that costs the plant four hours and saves it a great deal more.

A mock recall is a drill: a code goes into the trace system, the system produces a list, the list is checked against the paperwork, a form is signed. This one is run against a real lot, with real trucks on real roads. The agent sends the three distribution centers a retrieval request for the specific pallets and asks each to count them, quarantine them, and confirm. Bologna answers in nineteen minutes. Verona in thirty-four. Padua, whose load is still on a truck, answers at 17:52, when the truck arrives and the driver is told not to unload.

Dallago makes the calls herself. The agent drafts them, dials them, and puts the quality manager of each group on the line with the facts in front of her, and she says the same sentence three times, in three slightly different ways, because the sentence has to be true and also survivable: "We have a metal detection event on lot P-4471. We have stopped the line. We are holding everything we have and asking you to hold what you have. I will call you at eight tonight whether or not I know anything more."

Nobody argues. A recall called in the first hour is a procedure; the recall called on the third day is a scandal.

At 16:47 the correlation arrives, and it is the only part of the afternoon that resembles detective work. The detector's reject log has the three timestamps, and the line controller has the filler's valve record at ten-millisecond resolution, and the two together say something specific: all three bottles came off valve 7, in three consecutive revolutions, which is 4.3 seconds of a machine that turns fourteen times a minute. A valve that produces three bad bottles in a row is not a valve with a problem. It is a valve with something in front of it.

The something is a screen. Upstream of the filler bowl, in the line that carries water from the spring's holding tank, there is a stainless mesh screen in a housing with a clamp, and its job is to catch exactly this. It costs sixty euros, and it is on a maintenance list that says *inspect quarterly, replace annually*. It was installed fourteen months ago. The last inspection recorded in the system is eleven months old, which means one inspection was missed, which means the mesh had been asked to do a year and a quarter of work.

A patch of mesh the size of a thumbnail had let go. The wires went into the bowl, the bowl's level control moved them across the bottom, and for nine seconds three of them went into three bottles on valve 7. Then the level rose and the rest of the wire went where wire goes, which is into the overflow and out through the drain, or into a bottle that has not been found yet.

That last possibility is the reason the line stays down. The screen is replaced by 17:05, and the detector is validated by 17:40 with the plant's three test pieces --- a 2.0-millimeter ferrous sphere, a 2.5-millimeter non-ferrous sphere, and a 3.0-millimeter stainless pin, each passed three times, each rejected, each logged. But Dallago will not restart until she knows whether the eight pallets are the whole of the contaminated product or only the part that was caught, and the only way to know is to find out what the three distribution centers have.

The line restarts at 20:20, four hours and ten minutes after it stopped, with a new screen, a validated detector, a new lot code, and a quality manager standing at the first bottle.

The mock recall closes at 20:30. Ninety-six percent of the pallets are accounted for and quarantined; the remaining four percent are on a truck in a yard in Padua and are confirmed at 21:10. The eight pallets in the plant are destroyed, not re-inspected, because a bottle that might contain a wire cannot be examined without being opened, and a bottle that has been opened is not a bottle. At 21:40 the rest of lot P-4471 is released, on the strength of the screen replacement, the detector validation, and the lab's result on the retained samples.

Dallago signs the release at 21:38 and goes out to the line, where Gasperi is watching the first pallet of the new lot come off the wrapper.

"Four hours," he says.

"Four hours and ten."

"For a mock recall."

"For a recall," she says. "The mock part was that nobody had to print a press release."

## What the Record Would Have Said

A traditional MES would have done the first thing correctly and the second thing not at all.

The first thing is the reject. At 16:10:16 it would have recorded three rejects against the line, the format, the lot, and the shift, raised a quality event with the code the plant uses for foreign bodies, and printed a non-conformity form for the shift leader to sign. That is a good record, and it is what a system of record is for.

The second thing is the extent, and here the record fails, not because it is wrong but because it is a record. The MES knows that lot P-4471 exists and that a pallet called something like 0044712213 was built at 09:40 from it. What it cannot do is answer the question the afternoon actually asks, which is *which pallets, where, and can you get them back before Friday*. That question lives at the boundary between three systems: the palletizer's database, which knows what it built; the shipping system, which knows what left; and the ERP, which knows who was invoiced. In a plant where those three have never been joined, the answer is assembled by hand, over a day and a half.

And the third thing, which is the real failure, is the decision to keep running. The traditional sequence is: the detector rejects, the operator clears the bin, the supervisor looks at the reject, the shift finishes the pallet, and the non-conformity is reviewed at the morning meeting. The line does not stop, because stopping a line that makes 400 bottles a minute is a decision with a price, the price is not in the operator's envelope, and the person whose envelope it is in is at home. So the pallet is finished, and the pallets behind it, and by the time anyone with authority has looked at the problem the truck has gone.

The recall, when it comes, takes three days and includes product that was never affected, because a trace that cannot resolve to the pallet resolves to the lot. The plant destroys good product to be sure about bad product, and the customer learns that this supplier's answer to a question takes three days.

Here is the log, as it stood at the end of the shift.

```
16:10:07  metal detector: 3 consecutive rejects, valve 7, line stopped at 24,000 bph
16:10:19  action: reject bin sealed; 8 pallets held; shipping blocked at print
16:11:40  lot P-4471 traced: 240,000 bottles, 200 pallets, 3 distribution centers
16:24:02  mock recall opened against the live lot; 3 DCs asked to count and hold
16:47:30  correlation: rejects at valve 7; screen in service 14 months, interval 12
17:05:12  action: screen replaced; detector validated Fe 2.0 / non-Fe 2.5 / SS 3.0
20:30:44  recall closed in 4 h 10 min, 96 percent accounted; release 21:40
```

Seven lines, and the fourth is the one that cost the four hours. An agent that had skipped the drill would have had a shorter log and a weaker release, because the release of 230,400 bottles rests on knowing where the other 9,600 are.

The objection is the one Gasperi makes at half past nine, and it is the right objection. "You stopped a line for four hours on a drill. If we do that every time a detector sneezes, we lose a shift a month."

The answer is that the line did not stop for the drill. It stopped for the cause, and it stayed stopped because the alternative was making another 100,000 bottles into a lot that might have to come back. The drill ran in parallel, on the telephone, while the screen was being changed. What the four hours bought was the certainty that let Dallago release 230,400 bottles at 21:40 instead of holding them until Friday.

## The Arithmetic of Four Hours

The four hours and ten minutes are 100,000 bottles of a line that makes 24,000 an hour, and at the contribution a bottle of water carries --- about 3.8 cents, because the water is free, the bottle is seven, and the truck is four --- that is €3,800 of output that did not happen.

Against that, the eight pallets: 9,600 bottles, destroyed. At the price the plant invoices them, about €0.15 a bottle, that is €1,440 of product, and it fits inside the €3,800.

And against that, the recall that did not happen. A recall of one lot, done properly, costs about €46,000: 240,000 bottles at €0.15 is €36,000 of credit notes, and the retrieval, the transport, the destruction, and a week of two people on the telephone come to another €10,000. A recall found late --- after the product is on a shelf, after a customer has opened a bottle and found a wire, after the local health authority has been told --- costs ten times that, and the ten-times figure is not the money. It is the sentence in the retail group's supplier scorecard.

The four hours cost €3,800. The alternative cost, in the good case, €46,000, and in the bad case a contract. The plant bought the good case for eight percent of the price of the bad one, in daylight, with the shift still on the floor.

## Seven Deaths and a Sealed Cap

The reason a bottling plant has a metal detector, a locked bin, and a quality manager who will stop a line for four hours is not in the plant's own history. It is in the history of a drugstore shelf in Chicago.

In the last week of September 1982, seven people in the Chicago area died after taking acetaminophen capsules from bottles that had been opened, dosed with potassium cyanide, and put back on the shelf. The product was Tylenol, made by Johnson & Johnson, and it was the most successful over-the-counter medicine in the United States. The company recalled 31 million bottles, at a cost usually estimated at around a hundred million dollars, withdrew the product nationally, and did not relaunch until it had designed a package that could not be opened without leaving a mark. The tamper-evident seal --- the foil on the neck, the band on the cap, the box that tears --- is the direct descendant of that autumn. Before 1982, a sealed bottle meant a bottle with a cap. After it, a sealed bottle means a bottle that shows you it has not been opened.

The second lesson arrived thirty years later, in Europe, and it was about the chain rather than the package. In January 2013, Irish food inspectors found horse DNA in beef burgers that were supposed to contain none, and within weeks the same finding turned up in products in Britain, France, and beyond, in a supply chain that ran through traders, cold stores, and intermediaries across a dozen countries. Nobody died. What died was the assumption that a company could know what was in its own product by trusting the label of the company it bought from. The DNA tests that followed traced beef through a chain that in some cases had five intermediaries between the abattoir and the burger, and *traceability* moved from the quality manual to the board agenda.

Both stories end in the same place, which is a rule the plant now lives by without thinking about it: the record has to answer a question in hours, because the question arrives without warning and the answer is the product. Acque Alpina is not Johnson & Johnson, and a wire in a bottle of water is not a poisoner in a drugstore, but the structure of the afternoon is the same structure, which is why Dallago does not argue about the four hours.

At ten past ten the hall is running again at 24,000 an hour, the new lot is on the conveyor, and the three bottles with the wire in them are in a sealed bag in a locked cabinet with a label that says the date, the time, the valve, and the name of the person who found them.

Gasperi walks the line with a torch, checking the guards the fitter left, and Dallago goes back to the office to write the release. Neither of them says what they are both thinking: the failure happened where the detector was, on a format it could see through, with the quality manager in the building.

The next failure, if it comes, may happen somewhere with no detector and no network. Some factories are at the end of a road, where the signal drops when it rains and the machine is the only asset that matters.
