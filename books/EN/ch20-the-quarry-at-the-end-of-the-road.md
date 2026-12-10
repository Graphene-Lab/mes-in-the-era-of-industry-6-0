# Chapter 20 --- The Quarry at the End of the Road

The quarry is still in shadow at 5:50 in the morning, and the only thing moving is water.

It comes down the bench in a black plastic pipe, splits at a manifold, and falls onto the cut in two thin sheets that turn white where they hit the stone. The wire saw is a loop of steel with diamond beads strung on it like a rosary, running between two flywheels forty meters apart, and it makes a sound that is not a cutting sound: a low, even hum, the sound of a machine doing something slowly and correctly. The water carries the dust away as a gray sludge the men call marmettola, and the sludge runs down the channel they have cut in the floor of the bench and into a settling pit, and by six o'clock the pit is the color of milk.

Giulio Fanti is the site manager, and he has been on this mountain for twenty-six years. He walks the bench every morning before the sun comes over the ridge, and he walks it the way a man walks a roof he has repaired: not looking at the view, looking at the edges. There are four saws on three benches. Two are cutting, one is being moved, and one, on the upper bench, has been idle since Tuesday because the block it was cutting turned out to have a fracture line and the customer would not take it.

The block under the saw this morning is 6.4 meters long, 3.2 wide, and a little over 3 high, and it is the one for the studio in Milan. It has a number chalked on its face, and a destination, and a value of about €28,000, which is what a block of that size and that whiteness is worth when it comes out of the mountain in one piece and goes onto a truck without a crack in it. The saw has been cutting it for nineteen hours. It has two more days to go.

Nello Tosi is at the control panel, which is a stainless box under a plastic hood, and he is watching the ammeter and the wire speed and the water, in that order, because that is the order in which the three things fail. He has been running saws for eleven years, and he can hear a bad cut from the cab of a truck.

"Water's low on the left," he says, when Fanti comes up the ramp.

"Open the valve a quarter."

"I did. It's the filter."

The filter is a screen in a housing the size of a paint can, and it is the kind of part that is cleaned on Fridays, and today is Wednesday. Tosi cleans it anyway, and the sheets come back to full width, and the hum goes back to what it was, and the two men stand there for a minute in the noise and the wet.

This is the whole of the quarry's morning: a machine cutting stone at fifteen centimeters an hour, a man listening to it, and a filter that needs cleaning.

## The Bench and the Block

Extraction is the oldest form of production in this book and the least forgiving, and it is worth saying plainly what makes it different from a factory.

A factory decides what to make. A quarry decides what it can make from what the mountain gives it. The block is not designed; it is found. It is cut free from the bench in three passes --- two vertical, one horizontal underneath --- and whether it is worth €28,000 or €4,000 or nothing at all is decided by what is inside it, which nobody can see until it is out. A fracture, a vein of iron that will rust and stain, a pocket of clay: any of these turns a block into a heap of rubble on the yard, and the rubble is sold by the ton to a company that makes calcium carbonate, at a price that does not pay for the cut.

So the quarry runs on a strange arithmetic. It is asset-bound: four saws, three benches, one road. It is slow: a cut takes two days, and the machine that makes the cut cannot be hurried without ruining the wire and the stone. It is heavy: the block that comes off the bench weighs twenty tonnes and is moved by a crane that costs more per day than the saw. And it is remote: the site is nine kilometers up a road that was built for trucks, and at the top of that road there is no fiber, no cable, and no neighbor.

The remoteness is not a detail. It is the reason this chapter exists. A quarry is a factory at the end of a road, and everything the modern plant takes for granted --- a fast link to a data center, a person who can drive over in twenty minutes, a supplier who is an hour away --- is either slow, expensive, or absent. The nearest person who can diagnose a bearing is in Pisa, an hour down the mountain, and the nearest warehouse that stocks the part closes at five.

That is the condition under which the decisions here have to be made, and it shapes what a system can be. A system that lives in a cloud and needs a link is a system that is blind whenever it rains hard enough to knock out the antenna, which on this mountain is several times a month. A system that lives on the bench and needs nothing is a system that can act at 4 a.m. in a storm, and cannot know anything the rest of the company knows.

The compromise is the one this book has been building toward since the private cloud: put the perception and the reflexes at the edge, put the memory and the judgment in the cloud, and let the two disagree gracefully when the link is down. At Cave di Carrara the edge is a fanless industrial computer in the site office, with two terabytes of disk and a copy of the model that watches the saws. It buffers every waveform it collects. When the link is up it sends summaries and receives updates; when the link is down it keeps deciding, and it writes down what it decided and why, and it uploads the whole of it when the link comes back.

The link itself is a 4G router with a directional antenna on the office roof, pointed at a mast in the valley, plus a microwave hop that a previous owner installed and nobody has replaced. On a good day it delivers four megabits and a latency of two hundred milliseconds. On a bad day it delivers nothing for six hours. The quarry has learned to treat connectivity the way a ship treats weather: not as a service that is on or off, but as a condition that is good, poor, or impossible, and that has to be planned for in all three states.

## Nine Days

The vibration signature of saw 3 changes on the twenty-sixth of July, at 4:12 in the morning, and the first thing that notices is the edge.

The saw's main pulley turns at three hundred revolutions a minute, and it carries a bearing the size of a dinner plate. The edge samples the pulley's accelerometer twenty thousand times a second and computes a spectrum every ten minutes, and for eleven weeks the spectrum has had a peak at 87 hertz that sits at 1.2 millimeters per second and does not move. At 4:12 the peak is at 1.9. At 4:22 it is at 2.4. At 4:40 the overall velocity crosses 4.5 millimeters per second, which is the alarm band the plant set with its maintenance contractor two years earlier, and the edge does three things in nine seconds.

It reduces the cut rate by fifteen percent, which is the only parameter it is allowed to touch on a saw, and it increases the water flow by ten percent, which costs almost nothing and buys time. It raises the alarm on the panel in the cab and on the phone of the shift foreman, who is at home in Carrara and does not answer. And it writes a note that says, in the plant's own words, *saw 3 pulley bearing, outer race, rising; cut rate reduced; link down; data buffered.*

The link is down. It has been down since 23:40 the previous evening, when a thunderstorm came over the ridge and the antenna lost the mast. This is the sixth outage of the month and the longest. The edge does not know whether the part is in stock in Pisa, whether the crane is booked for the shutdown, or what the studio's deadline costs if it slips. It knows one thing, which is that the bearing is failing and that continuing at full cut rate will turn a bearing replacement into a flywheel replacement, and it acts on that, and it records that it acted without the cloud.

Fanti learns about it at 5:55, from the panel, because the panel is where the edge puts its alarms and the panel is in the cab where a man stands. He reads the four lines, looks at the block, and does the arithmetic a site manager does: fifteen percent off the cut rate on a two-day cut is seven hours, and seven hours on this block is nothing, and a seized pulley in the middle of the cut is a wire jammed in a channel and a block with a gouge in it and a crane that has to come up the road.

"Leave it at eighty-five," he says to Tosi. "And don't touch the water."

At 11:38 the link comes back. The edge uploads twelve hours of buffered data, and the cloud, which has been waiting, does in ninety seconds what the edge could not: it compares the spectrum to the eleven weeks of history, finds the 87-hertz peak growing at a rate that matches the two bearing failures the group has had since 2019, and puts a date on it. Nine days. Not "soon," not "monitor": the fourth of August, plus or minus a day, with the failure certain and the timing not.

Then it does the rest of the work, which is where the chapter's argument actually lives.

The part is a spherical roller bearing, and the local dealer in Pisa has one, because the group's other quarry in the same province ordered two in the spring and used one. The agent reserves it at €3,100 with a ten-day delivery, which lands on the fifth of August, two days after the earliest date the prediction allows, and it solves that by moving the delivery and not the failure: the dealer can have it in Carrara on the thirty-first if it goes on the overnight truck from the distributor in Bologna, which costs another €240 and removes the risk entirely.

The crane is the constraint nobody outside the trade thinks about. A twenty-tonne block and a flywheel that weighs four tonnes need a mobile crane, and the crane operator in Carrara is booked for the first two weeks of August by every quarry on the mountain, because August is when the quarries close and do their maintenance. The agent books the crane for the fourth of August at seven in the morning, which is the first day of the shutdown, and it books it for a full day rather than the four hours the job should take, because a bearing that will not come off its shaft is a crane that has to stay.

The shutdown is the third thing. The quarry closes for two weeks in August, from the fourth to the eighteenth, and the saw that is needed for the studio's block is the saw that needs the bearing. The agent takes the studio's block and one other off saw 3 on the second of August, moves both cuts to the partner quarry at Torano, which has a saw of the same size and a spare slot because its own August shutdown starts a week later, and books the transport, which for a block 6.4 meters long means a low-bed trailer and an escort.

And the fourth thing is the telephone, which is the part that keeps the contract.

Bianca Sarti runs the studio in Milan that ordered the block, and she has a lobby to deliver in September and a client who has been told the stone is coming. She is called at 12:20 on the twenty-sixth of July, by Fanti, with the agent's summary in front of him.

"The block is fine," he says. "The saw that is cutting it is not. We are moving the cut to Torano on the second, and the block will be in your yard on the ninth of September, which is the date on the order."

"What is wrong with the saw?"

"A bearing. It has nine days left and we are changing it in the shutdown, which is when we change everything."

"And if it fails before?"

"Then it fails on a saw that is not cutting your block."

That is the sentence the whole morning was for. The traditional sequence would have had Fanti say something else, or say nothing, and Sarti would have found out in September.

Here is what the system wrote that day, on two machines in two places.

```
04:12:40  saw 3 pulley: 87 Hz peak 1.2 to 1.9 mm/s; link down since 23:40
04:12:49  action (edge, local): cut rate -15 percent, water +10 percent
04:13:02  alarm to panel and foreman; raw data buffered since 23:40
11:38:20  link restored; buffer uploaded; 11 weeks of spectra compared
11:41:05  diagnosis: outer race, failure 4 Aug +/- 1 day; part reserved EUR 3,100
11:52:30  action: crane booked 4 Aug 07:00, full day, EUR 2,800
12:05:10  action: 2 blocks to Torano 2 Aug; studio date held at 9 Sept
```

Read the second line against the fourth. The decision that mattered most, the one that kept the bearing from seizing during the eight hours the link was down, was taken by the edge, alone, with no knowledge of the crane or the studio or the price of a block. The decisions that needed the company --- the diagnosis, the part, the crane, the reroute, the customer --- were taken by the cloud twenty minutes after the link came back. Neither machine could have done the other's work, and the design of the system is the admission of that: the edge owns the reflexes, the cloud owns the context, and the buffered log is the seam between them.

## What the Record Would Have Waited For

A traditional MES in a quarry is usually a maintenance module and a production report, and it would have done what it was built to do: it would have waited.

The vibration monitor, if there was one, would have sent its alarm to the maintenance system and opened a work order with a priority of *high*, and the work order would have sat in a queue behind eleven others until a planner looked at it, which happens on Monday. The alarm would have said *saw 3, vibration high*. It would not have said *bearing, outer race, nine days*, because that sentence requires eleven weeks of history, a model, and a comparison with two previous failures, and the maintenance module has none of those. It stores the alarm and it stores the work order and it stores the closure, and between the alarm and the closure there is a human being with a list.

The second failure is worse, and it is the failure of the boundary. A traditional system at the quarry is connected to the company's network, and the company's network is connected to the cloud, and when the link is down the system is a screen with a red cross on it. The storm at 23:40 would have taken the monitoring with it, and the saw would have run at full rate until the pulley seized, which on the evidence of the 2019 failure takes about six days from the first change in the spectrum. Six days of a saw down in the middle of the season, a block with a gouge in it, a €28,000 loss on the block alone, and a technician driven up from Pisa at emergency rates on a Sunday.

The third failure is the one that costs the contract rather than the block. A system that knows a bearing is failing but not what the bearing is for cannot reroute a cut, cannot book a crane in a shutdown that is four weeks away, and cannot tell a studio in Milan a true sentence in July. Those three acts are not monitoring. They are decisions, and they require the schedule, the supplier, the calendar, and the customer to be in the same place at the same time, which is the definition of the thing this book has been describing.

## The Arithmetic of a Bearing

The numbers here are small enough to check on the back of a delivery note, which is why they are worth checking.

The bearing and the crane and the labor come to €7,400: €3,100 for the part, €2,800 for the crane and its operator for the day, and €1,500 for the two fitters and the overtime that goes with a shutdown job. That is the whole cost of the intervention, and it is a scheduled cost, in a week when the quarry is closed anyway and the fitters would be on the mountain doing other jobs.

The failure costs more. A seized pulley ruins the block it is cutting, which is €28,000, and it stops a saw for six days while a part is found and a crane is brought up the road. The site's contribution runs at about €23,000 a day across its benches, so six days is €140,000 of output that does not happen, and that is before the block is counted and before the customer is told. The €28,000 and the €140,000 are not additive in any strict sense, because the block is part of the output, but the order of magnitude is right and the direction is not in doubt.

Seven thousand four hundred against a hundred and forty thousand. The intervention costs five percent of the failure, and it happens in a week when the saw was going to be stopped anyway.

There is a fifth number, which does not go in the table because it is not money. A wire saw that seizes under load can throw its wire, and a wire that throws is a wire at the height of a man's chest moving at thirty meters a second. The quarry has not had a serious injury from a thrown wire in eleven years, and the reason is partly that the men stand where they are told to stand, and partly that the machines are stopped before they get to that point. A system that predicts a bearing is also, in a small and unglamorous way, a safety system, and the men on the bench know it, which is why nobody argues about the fifteen percent.

## A Block at Polvaccio

The trade on this mountain is older than any machine in it, and the reason a block is worth €28,000 has been the same for five hundred years.

Michelangelo went to Carrara himself in 1497 to choose the stone for the Pietà, and the block he chose came from a quarry called Polvaccio, above the town. He was twenty-two and the contract was with a French cardinal, and the finished work, carved in Rome between 1498 and 1499, is the only piece he ever signed. The point of the story is not the sculpture. It is the selection. A sculptor of that period chose his own block, in person, on the mountain, because the block determined what could be carved: a vein in the wrong place, a flaw under the surface, and the figure would have to be smaller, or thinner, or abandoned. The stone was the constraint, and the artist's first act was to read it.

The quarry's problem has not changed in five centuries. What has changed is who reads the stone. In 1497 it was a sculptor with a hammer and a lifetime of looking. Today it is a man with a phone and a system that has seen four thousand blocks, and the system's contribution is not that it is wiser than the sculptor. It is that it never forgets a block, and the sculptor forgets everything except the ones he carved.

The second story is more recent and much worse, and it is about what happens when nobody owns the history of an asset.

On the seventeenth of October 2000, a train derailed at Hatfield, north of London, at about a hundred and fifteen miles an hour. Four people died and more than seventy were injured. The immediate cause was a rail that fractured at a set of points, and the fracture had begun as gauge corner cracking --- a form of rolling contact fatigue that is well understood and can be found by inspection if you know where to look. The public inquiry that followed found that the maintenance regime had been fragmented between the infrastructure owner and its contractors, that the inspections had been reduced, and that the knowledge of the asset's condition was distributed among organizations in a way that meant no single one of them could see it. The infrastructure owner collapsed into administration within a year.

The lesson is not about trains, and it is not about negligence in the ordinary sense. It is that an asset has a history, that the history is the only thing that predicts the failure, and that a history split among three organizations with three databases is not a history. The bearing on saw 3 has a history too: eleven weeks of spectra, two previous failures in the group, a replacement interval, a filter that gets cleaned on Fridays. When those things live in one place, the bearing announces its death nine days early. When they live in four places, the pulley seizes on a Tuesday and everyone is surprised, and the surprise is the only part of it that is new.

At four in the afternoon on the fourth of August, the crane lifts the flywheel off saw 3 and sets it on the yard, and the fitters pull the bearing with a hydraulic puller that has been in the group's toolbox since 2011. The race is blue and pitted, and one of the rollers has a flat spot the size of a fingernail. Fanti photographs it, and the photograph goes into the record with the spectrum that predicted it, which is the only way a prediction ever becomes knowledge.

The block for Milan is at Torano, half cut, and it will be in the studio's yard on the ninth of September.

Not every factory is a quarry. Some are six people in a shed behind a house, with one machine that cost more than the house, and a man at a trade fair in Milan when the machine stops.
