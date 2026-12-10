# Chapter 17 --- The Shop That Makes Everything Once

The five-axis machining center at Officine Valli begins to sing at 10:20 on a Tuesday morning, and then it stops singing.

A machining center at eighteen thousand revolutions per minute has a sound that the men in the shop can hear through their ear defenders, a high, clean whine that sits above the noise of the coolant and the compressors and the other four machines. Gianni Boselli has been setting this machine for eleven years, and he knows the whine the way a driver knows the sound of his own engine. At 10:19 it changes: a flutter, then a roughness, then a shriek that lasts about a second and a half. He hits the feed hold before the machine does, and the tool stops in the cut, halfway through a pocket in a block of steel.

The alarm on the screen says spindle orientation fault. Boselli opens the door, and there is a smell of hot insulation and burnt grease, which is the smell of a bearing that has just told the truth. The spindle is the heart of a five-axis machine, and it is not a part you can change like a drill bit. It is a unit that comes out of the head on a pallet, goes back to a specialist, and comes home weeks later, or it is exchanged for a rebuilt unit if you are lucky and the distributor has one.

Paolo Valli is in the office above the shop when the machine stops, and he knows it has stopped because the office is quieter. He has owned Officine Valli for twenty-two years, and the shop is five machines and eleven people and a tool crib and a yard with a forklift in it, and it makes parts for other people's machines: hydraulic blocks, die inserts, brackets, housings, the pieces of steel that hold other pieces of steel. There are fourteen jobs in the queue this morning, and two of them are promised for this week.

He comes down the stairs two at a time, which at fifty-six he should not do, and stands at the machine with Boselli and looks at the alarm.

"Bearing?" he says.

"Bearing," Boselli says.

"How long?"

"Two weeks if it goes to Milan. Five days if the distributor has a rebuilt unit."

"And if he doesn't?"

"Then two weeks."

Valli looks at the queue board on the wall, which is a whiteboard with fourteen rows of magnetic strips, and at the screen on the desk beside it, which is the MES, and which knows the same fourteen jobs in a different way. The whiteboard says what the men believe. The screen says what the system believes. This morning, for once, they agree: the shop has lost its only five-axis machine, and five of the fourteen jobs cannot be made anywhere else.

## Fourteen Jobs and Five Machines

A job shop is the oldest form of manufacturing that is still competitive, and the least understood by the software industry.

The logic is simple. Somebody needs forty pieces of a thing, or three, or one, and the thing is not standard, and the volume does not justify a dedicated line, and the tolerance is tight enough that it cannot be made by anybody with a drill and a good eye. So the work goes to a shop that owns general-purpose machines and skilled people, and the shop makes it, and then makes something completely different, and then makes something else.

That is the whole business, and everything difficult follows from it. Fourteen jobs in the queue means fourteen different routings. Job 4509 goes from the saw to the three-axis mill to the drill to the grinder to inspection. Job 4512 goes from the saw to the five-axis, then to the wire EDM, then to inspection. Job 4518 needs the five-axis twice, once for each face, with a fixture change in between. The same five machines appear in almost every route, in a different order, with a different setup, for a different customer, at a different tolerance.

The tax on all of this is the setup. Changing a machine from one job to another means changing the fixture, the tools, the program, and the offsets, and it takes between forty minutes and three hours depending on how much the two jobs have in common. A shop that runs fourteen jobs a week and sets up every machine for every job spends a third of its life setting up. A shop that groups jobs by fixture family --- all the jobs that hold the part in the same vise, all the jobs that use the same tombstone --- spends less. The grouping is not a detail. It is the difference between a shop that makes money and a shop that is busy.

The second difficulty is that the work in process is not a line. It is a scatter. There are baskets of parts on the floor, on shelves, on the bench by the grinder, in the inspection room, on a pallet by the door waiting for the customer's truck. A part can be in any of those places, and the only record of where it is may be a handwritten tag, and the tag may be wrong. In a plant that makes one product, WIP is a number. In a job shop, WIP is a geography, and knowing the geography is most of the scheduler's skill.

The third difficulty is the one nobody notices until a customer calls. Every job carries a packet: the drawing, the NC program, the inspection plan, the material certificate. In a shop with fourteen codes in the queue, the wrong revision on the machine is not a clerical error; it is a scrapped part and a conversation. And because a customer may ask, two years later, which heat of steel went into the forty pieces delivered in March, the shop has to answer at the level of the job, and often of the serial number. Most job shops answer that question from a folder. The folder works until the person who kept it retires.

The fourth difficulty is that the customer is not buying a product. The customer is buying a date. A shop that says yes to everything and delivers late is a shop that will not have customers in three years, and a shop that says no too often is a shop that will not have customers in one. The quote is the moment where the shop's capacity, its skill, and its honesty meet, and it is usually made by one person, on the phone, in four minutes, from memory.

![Diagram](../../assets/diagrams/d17-job-routing.svg)

This is why the traditional MES struggles here more than anywhere else. The MES was designed around the idea that a product has a routing and the routing repeats. A job shop has a routing per job, and the routing changes when the customer changes a dimension, and the same machine performs differently on different codes because the material is different and the fixture is different and the man is different. An OEE averaged across fourteen jobs is not a measurement; it is a rumor.

## The Queue

By 10:24 the shop knows three things.

The first is that the spindle will go to Milan on the afternoon van, and the specialist will call on Wednesday with a diagnosis, and the best case is a rebuilt exchange unit in five days. The second is that jobs 4512 and 4518 are promised for Friday and Thursday, and both of them seem to need the five-axis. The third is that there are twelve other jobs, and some of them can be moved and some of them cannot, and nobody in the shop has the whole picture in his head at once, including Valli, who has been doing this for twenty-two years and is honest about the limits of his memory.

What happens next happens on the screen in the office and on the whiteboard, and then on the floor, and then on the telephone, and it takes about twenty minutes in total.

The agent takes the fourteen jobs and sorts them by what they need. Nine of them can be made on the three-axis machines, because their tolerance is loose enough and their geometry is simple enough, and the agent checks each one against the machine's capability rather than against the job's description, which is the difference between a promise and a guess. Five cannot: 4509, 4512, 4514, 4521, and 4523. Of those five, two are small enough to be made outside, at a partner shop in Vobarno that has done work for Valli before, and a third, 4512, is promised for Friday and goes with them, because the three-axis cannot reach its fifth face without a setup that would take longer than the wait. Which leaves two jobs to wait for the spindle, and both of them are promised for the week after next.

Then it does the part that no whiteboard can do. It groups the nine re-routed jobs by fixture, and finds that six setups will cover them instead of eleven, because four of the jobs hold the part in the same vise and two more share a tombstone. Six setups instead of eleven is five times forty minutes, which is three hours and twenty minutes of machine time that the shop did not know it had.

Then it looks at the two promised jobs. Job 4518, for a customer in Bologna, is one of the nine, but it needs a fixture modification before it can run on the three-axis, and the agent puts that modification on Boselli's bench for eleven o'clock and the job on the machine for Wednesday morning. Job 4512, for Franco Zani in Lumezzane, cannot be moved: it is a hydraulic block with five faces and a bore that has to be true to four hundredths. So it goes to Vobarno with the two small jobs, on the van at two o'clock, and it comes back Friday morning for inspection.

At 10:26 the agent calls Zani. It says what it is in the first sentence --- the shop's system, calling on Paolo's instruction, with Paolo in the building --- because the envelope requires it, and because a customer who is told who is calling is a customer who can decide whether to care.

"Franco. The five-axis is down. The spindle."

"How long?"

"Five days, maybe two weeks. Your block is going to Vobarno this afternoon. It comes back Friday morning, and I will inspect it myself, and it will be at your gate Friday afternoon."

"Friday is Friday, whoever is calling."

"Friday is Friday," the agent says, "and if it is not, you will know on Thursday at noon, not on Friday at four."

There is a pause. Zani has been buying from this shop for nine years, and he has heard promises from it before, and he has heard them kept and he has heard them broken.

"Send me the confirmation in writing," he says.

At 10:31 the agent calls Bologna, and the news there is better, because the agent has checked that the fixture modification will work, and the job will be on the three-axis by Wednesday morning and finished Thursday. At 10:41 it quotes job 4520, a rush enquiry that came in by email at 9:50 for a customer in Modena who wants thirty pieces in ten days, and the quote it sends says fourteen days, with a note that says why: the five-axis is down until the eighth, and the part needs two operations on it, and the shop will not promise a date it cannot hold. The customer in Modena calls back at 11:20 and accepts the fourteen days, because a date that is real is worth more than a date that is early.

## What the Queue Would Have Said

A traditional MES would have marked the machine down, and it would have been right to.

At 10:21 the five-axis would have gone to a status called *down*, and every job routed through it would have gone to a status called *delayed*, and the queue would have frozen in the shape it had at 10:20. The board would have shown the cascade in red. The two promised jobs would have shown as at risk, and the other twelve would have shown as blocked, and the shop would have had a perfect picture of a problem and no picture of a solution.

Then the shop would have waited for Valli. He would have come up from the machine, looked at the screen, and started to re-plan by hand, which means with a pencil and the whiteboard and a telephone, and it would have taken him most of the day. He would have got there. He has done it before, and he is good at it, and the shop has survived twenty-two years on his ability to do exactly this. But he would have done it once, on Tuesday, and the plan would have been a snapshot, and by Wednesday morning the snapshot would have been wrong again, because the grinder would have gone down or a customer would have moved a date.

And the two promised jobs would probably have shipped late. Not because Valli could not have solved it, but because the solution required three things he could not do at once: check nine jobs against the capability of the three-axis machines, find the setup grouping, and make two telephone calls before the customers started calling him. He would have done the first, run out of time for the second, and made the calls at four in the afternoon, which is when a customer has already begun to worry.

Here is the log.

```
10:20:41  5-axis: spindle orientation fault; axis stopped; 14 jobs in queue
10:21:10  at risk: 4512 (Lumezzane, Friday), 4518 (Bologna, Thursday)
10:21:52  action: 9 jobs re-routed to 3-axis after capability check
10:22:30  action: setups grouped by fixture; 6 setups instead of 11
10:23:15  outsource: 4512, 4509, 4514 to Vobarno; van at 14:00
10:26:40  call Zani, 3 min 10 s; Friday held; Bologna called at 10:31
10:41:02  quote 4520: 14 days, not 10; reason stated; accepted 11:20
```

Seven lines. The interesting ones are the second and the last. The second is the list of what is at risk, which is the only part of the log a customer would ever see, and the last is a refusal, which is the hardest thing for a system to write down and the most valuable thing it can produce.

The objection comes from Valli himself, and he makes it before he signs anything. A system that re-routes work, groups setups, sends his jobs to a partner, and quotes his customers in his name is a system that is running his shop. What is left for him?

What is left is the part he actually does. He decides, in the first five minutes, that the spindle goes to Milan and not to the distributor, because Milan is cheaper and he can live with five days. He decides that Vobarno is acceptable for 4512, because he has known Contini for fifteen years and he knows what comes back from that shop. He decides that the fourteen-day quote is the right answer for Modena, because he knows the customer and he knows that a second delay would cost him the account. The agent does the arithmetic and makes the calls; Valli makes the three judgments that the arithmetic cannot make, and he makes them in the time it takes to walk down the stairs.

The distinction is the one this book keeps returning to. The system does not know what a customer is worth, or which partner is reliable, or when a date is worth more than a discount. It knows the queue, the capability of the machines, the setup families, and the promises that have been made. That is a great deal, and it is not judgment. It is the raw material of judgment, delivered in twenty minutes instead of a day.

## The Arithmetic of a Spindle

A spindle failure is a small event with a large bill, and the bill has three lines.

The first line is the machine. A five-axis machining center earns about €180 an hour in contribution when it is cutting, and it will not cut for six working days, which is about ninety-six hours across two shifts, and that is €17,280. Most of that is not lost, because most of the work moves to the other machines, and the other machines were not full. But some of it is lost, and the part that is lost is the part that only this machine could do.

The second line is the re-routing. Nine jobs on the three-axis machines, grouped into six setups instead of eleven, cost €1,900 more in setup time and fixture work than the original plan would have. That €1,900 buys back the two promised jobs, which would otherwise have been late, and two late jobs at Officine Valli cost about €12,000 in penalties and expediting, which is what the customers charge when a line stops because a block of steel is not there. The shop also saves the €9,600 it would have spent on air freight and overtime to recover the dates, so the net of the re-routing is a gain of about €7,700, before anybody counts the customers who did not leave.

The third line is the outsourcing. The three jobs that went to Vobarno cost €2,400 more than making them at home, and one of them is a €34,000 order from a customer who has been with the shop for nine years. Paying €2,400 to protect a €34,000 order is not a decision that needs a meeting. It is a decision that needs somebody to make it before two o'clock, because the van leaves at two.

Add the three lines and the event costs the shop a few thousand euros net, against a loss that would have been five figures and two customers. That is the arithmetic of a job shop on a bad Tuesday, and it is the reason the owner has a whiteboard: the numbers are small enough to be done by hand and large enough to matter, and the only scarce resource is the hour in which they have to be done.

## A Valley of Small Firms

The job shop is not a relic. It is the organizational form that made a part of Italy rich, and the best description of it was written by two American scholars who came to look at Emilia-Romagna and went home with a theory.

In 1984 Michael Piore and Charles Sabel published *The Second Industrial Divide*, and the argument was that the future of manufacturing was not necessarily the giant integrated plant that Ford and Sloan had built. There was another model, visible in the towns between Bologna and Rimini, where a packaging machine was not made by one company but by forty: a firm that designed it, a firm that cast the frames, a firm that made the gearboxes, a firm that did the sheet metal, a firm that wired the panels, a firm that ground the shafts, and a network of relationships dense enough that a designer could walk a drawing across town and have a prototype in a week. They called it flexible specialization, and the phrase was not a compliment to smallness. It was an observation about coordination: many small firms, each with a narrow skill, coordinated by market and habit rather than by hierarchy, can be faster and more adaptable than one large firm that owns everything.

The packaging valley around Bologna is the proof, and it is why a company like Bertolini can build one machine in ninety days, and why a shop like Officine Valli can exist at all: because there is always somebody within thirty kilometers who can grind a shaft, cast a frame, wire a cabinet, or take three jobs on a Friday when your spindle dies. The density is the asset. A job shop in a place with no other job shops is a job shop with no options.

The same density is why the software has to be different. In a plant that owns everything, a schedule is an internal document. In a district, a schedule is a set of promises to other firms, and the promises are made by people who have known each other for twenty years and who will remember, in March, whether you called on Tuesday. When the agent called Vobarno at 10:23 and asked whether Contini could take three jobs, it was doing what Valli would have done, in the same voice, at the same hour, and the answer came back in four minutes because the relationship was already there. The software did not create the relationship. It made it usable at the speed at which the crisis arrived.

At four o'clock the van goes down the hill with three jobs on it, and Boselli starts the fixture modification for Bologna, and Valli stands at the whiteboard with a marker in his hand and does not write anything, because the board is already right. The five-axis sits under a sheet of plastic with its head open, waiting for a pallet that will arrive on Thursday.

A job shop makes what the customer asks, one at a time, on machines that are booked, for people who need it on Friday. A configure-to-order line makes one thing in a thousand variants, on a line that runs all day, for three customers who each want their own version of it and will not accept anybody else's.

Elmec, in Treviso, has 312 units of a power controller on the line today, in four variants, and a batch of connectors with the wrong keying has just arrived at the kitting end.
