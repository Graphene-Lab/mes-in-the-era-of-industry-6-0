# Глава 16 --- One Machine, Three Months, Nine Million

There is a hole in the assembly hall at Bertolini Impianti. It is 6:55 on a Monday in the eighth week, and the hole is where the cast frame should be.

The hole is bay three, and it is not a hole in the floor. It is a hole in the shape of a machine: a rectangle of chalk on the concrete eleven meters by three, two steel trestles at the ends, a set of anchor bolts in paper sleeves, and above it, parked and waiting, a gantry crane with its hook at chest height. Around the hole the hall is full. Bay one has a wrapper half built, its stainless panels leaning against a trestle in the order they will be fitted. Bay two has a machine in the middle of its electrical phase, a man on a ladder with a cable tray, and the smell of cutting oil coming off the machining area at the end of the building. Bay four has a machine that is nearly done, wrapped in stretch film from the waist down like something being prepared for a journey.

Sofia Bertolini walks the hall at this hour because the hall tells her the truth in a way that the project report does not. She is thirty-four and she has been managing these projects for six years, and she has learned that the report is a summary of intentions while the floor is a summary of facts. Bay three is a fact. The frame that goes there is a casting, five tons of cast iron, ordered in February from a foundry in Modena, promised for the end of the seventh week, and it is not there.

A packaging machine like the one in bay three is not a product in the sense that a tumbler is a product. It is a project with a serial number. It is nine million four hundred thousand euros, it takes ninety days from the release of the drawings to the factory acceptance test, and it is being built for a food company in Bavaria that intends to put it into a plant that is currently a field with a slab on it. The machine will fill, seal, and carton eight thousand trays an hour. It will be the only one of its kind, because the customer's tray is not like other trays, and the customer's line is not like other lines, and the whole reason Bertolini exists is that somebody has to build the thing that does not exist yet.

At 6:55 the machine is on schedule. Bertolini knows this because she checked at 6:40, and the schedule said so, and the schedule has been right for eight weeks, which in this business is a kind of miracle. At 9:20 the telephone rings and the miracle ends.

## One Order, One BOM

The form of production is called engineer-to-order, and the name is accurate in a way that most names in manufacturing are not. The customer does not order a machine from a catalog. The customer orders a machine that has to be designed, and the design is part of the order, and the order is one unit.

Everything about the plant follows from that. There is no such thing as a standard bill of materials, because there is no standard machine. There is a bill of materials for order 214, and it has 4,300 lines, and 900 of them are unique to this machine, and some of them were created last month. The routing is unique too: the sequence of operations that turns steel and bought components into machine 214 exists once, for this order, and will never be used again in that exact form.

This changes what the software has to do. In a glassworks, the MES protects a rhythm; in a plant like Bertolini, there is no rhythm to protect, because there is no repetition. What there is, instead, is a chain of dependencies, and the job of the system is to know which link is load-bearing. The frame is a link. The gearbox is a link. The customer's approval of the electrical drawings is a link. The crane that lifts the frame into the bay is a link, and it is booked for a specific day, and if the frame is not there the crane is not there either, because it goes to another job.

The discipline that names this is the critical chain, which Eliyahu Goldratt described in the late 1990s as an application of his theory of constraints to project management. The idea is simple and it is uncomfortable. Every task in a project plan carries a hidden safety margin, because the person who estimates it knows that things go wrong and pads the estimate. When the tasks are chained, the margins do not add up to safety; they add up to delay, because a task that finishes early is followed by a task that starts late, and the margin is consumed by the space between them rather than by the work. The critical chain method pulls the margins out of the individual tasks and puts them into a single buffer at the end of the chain, and then manages the buffer as a number: how much of it has been eaten, by whom, and why.

For machine 214 the critical chain runs from the release of the drawings through fabrication, assembly, and the factory acceptance test. The frame is on it, and the frame has no float, which is a polite way of saying that any day the frame is late is a day the machine is late.

![Diagram](../../assets/diagrams/d16-project-phases.RU.svg)

The other thing that is different here is the document. In a plant that makes a thousand identical parts, the drawing is a reference. In a plant that makes one machine, the drawing is the product, and the machine is the drawing made physical. So the documentation is not paperwork around the work; it is the work. There are 1,900 drawings for machine 214, and every one of them has a revision, and the revision on the shop floor has to be the revision in the office, or a man will drill a hole where the previous design had a boss.

That is what an engineering change is: a decision to make the drawing different, taken after the work has started. It arrives as an ECN, an engineering change notice, with a number and a reason and an effectivity, and the effectivity is the hard part. A change that is easy in week two is expensive in week nine, because by week nine the material is cut. The system's job is to know, for every change, which physical pieces it touches and which it does not, and to make the answer true on the floor before it is true on the screen.

And the last thing is the serial number. Machine 214 is one unit with one history, and the history is the as-built record: every subassembly, every test, every non-conformity, every rework, every certificate, tied to the number and kept for twenty years, because the customer will sell trays for twenty years and will call Bertolini every time something squeaks.

## The Foundry in Modena

The telephone rings at 9:20, and it is Bassi, who owns the foundry in Modena, and who is sixty-one and has been casting for Bertolini for nineteen years.

"Sofia. The frame has cracked in the mold."

"Say that again."

"It cracked during cooling. A hot tear, on the third leg. It's not a small crack, it's a leg. We have to re-pattern and re-pour. Three weeks."

"Bassi, the machine is in the hall. The bay is empty. The crane is booked for Thursday."

"I know. I'm sorry. Three weeks."

She puts the phone down and stands in the corridor with her hand still on it. Three weeks on a ninety-day project is a third of the project. She does the arithmetic that every project manager does in the first ten seconds, which is the arithmetic of the penalty clause: 2 percent of the contract value per week late, capped at 10 percent. Two percent of €9.4 million is €188,000 a week, and three weeks is €564,000, and that is before anybody counts the customer's line sitting idle in a field in Bavaria.

Klaus Wagner is in the hall when she comes back. Wagner is the customer's resident engineer, sent from Bavaria for the duration of the build, and he has an office the size of a closet next to the assembly hall and a habit of appearing at exactly the wrong moment, which is his job.

"The frame?" he says.

"Hot tear. Three weeks."

Wagner looks at bay three for a while. He is not a theatrical man, and he does not say anything about penalties, because he does not have to.

"Then we are late," he says.

"Then we are late," Bertolini says, "unless we are not."

At 9:24, while the two of them are still standing at the chalk rectangle, the agent calls Wagner's mobile. It calls the customer's engineer and not the plant's manager, because the first decision that has to be taken is the customer's. In the four minutes since Bassi's call it has done five things: it has confirmed the delay in writing with the foundry, it has rebuilt the assembly sequence around the missing frame, it has computed what the new sequence does to the factory acceptance test, it has opened a second source for castings, and it has drafted the change that the delay makes possible.

The re-sequencing is the part that matters and the part that is hard to explain to somebody who has not built a machine. The assembly of 214 was planned as a sequence: frame first, then the drive train, then the electrical cabinets, then the hydraulics, then the guards, then the test. With the frame missing, the first step cannot start, and a plan that respects the sequence stops. But the sequence is not the only order in which the work can be done. The electrical cabinets can be built and wired on the bench, because they bolt to the frame at the end. The hydraulic power unit can be assembled and tested on its own skid. The guard panels can be cut and painted. What cannot be done is the alignment of the drive train, which needs the frame to be there and to be level.

So the agent does not stop the project. It moves 340 hours of work off the critical chain and onto the bench, where it can run in parallel with the foundry, and it leaves the alignment and the final assembly where they are, at the end, waiting for the frame. The effect on the test date is not three weeks. It is nine days, because nine days is the amount of work that genuinely cannot be moved.

At 9:41 it opens a second source. There is a foundry in Brescia, Corradi, that has cast for Bertolini before and has capacity in July, and the agent sends it the drawings for the next three frames of this family, not the one in Modena, and asks for a quote and a date. The quote comes back at €7,000 more per frame. That is the price of not having a single point of failure, and it is a price that looks different on the day the single point fails.

At 10:05 it opens ECN-311. The bearing housing on the drive end has been the subject of a long argument between Bertolini's engineering department and the customer's, because the original design has a vibration mode at the top of the speed range, and the fix is a heavier housing that would have required re-machining the frame. The frame is being recast anyway. The change can be made for the cost of a drawing revision and a new pattern, instead of the cost of a rework.

Wagner takes the call standing in the hall, and he asks three questions, and the third is the one that matters.

"If we accept nine days, what do I tell my board?"

"Tell them the test is on the twenty-first of June and the delivery is on the twenty-sixth, which is the contract date, because we will use the float in the shipping and installation phase. And tell them the bearing housing is revised, and the vibration mode is gone, at no cost."

There is a pause on the line, and Bertolini, who is watching Wagner's face, sees the moment the arithmetic lands. Nine days on the test, zero days on delivery, and a defect fixed for free is a better story than three weeks late and a vibration problem discovered in Bavaria.

"Send me the revised milestone in writing," Wagner says. "Today."

## What the Gantt Would Have Said

A traditional MES would have done what project systems do, which is to color the bar red.

At 9:20 the frame's task would have moved, the finish date would have slid, and every dependent task would have slid with it, and the Gantt chart would have shown a cascade of red bars ending in a factory acceptance test three weeks later than planned. That is not nothing. A cascade of red bars is a true statement about the plan, and it is the statement a project manager needs in order to start working.

But the chart would have been a picture of the consequence, not a proposal about the cause. It would not have known that 340 hours of the assembly could be moved to the bench, because that knowledge lives in the routing and in the heads of the fitters, and the routing in the system said *frame first*. It would not have called the foundry in Brescia, because the foundry is a supplier record, not a decision. It would not have opened the ECN, because the ECN is a conversation between two engineering departments. And it would not have called Wagner, because the customer's engineer is a person, and the system had no telephone.

So the project manager would have come back from the hall, looked at the red bars, and started telephoning. She would have spent two days on the phone: with the foundry, to see whether three weeks could be two; with the customer, to ask for an extension; with her own production manager, to see whether the bay could be used for something else in the meantime. Two days is not an exaggeration; it is what the arithmetic of a project like this produces, because every call has to be prepared, and every answer changes the plan, and the plan has to be re-drawn before the next call.

At the end of the two days she would have got most of what the agent got in forty-five minutes, and she would have got it later, and the delay would have been three weeks instead of nine days, and the penalty would have been €564,000, and the bearing housing would still be the old one.

Here is the log.

```
09:22:14  frame FC-214-01: hot tear at casting; foundry quotes 21 days
09:22:40  critical chain: frame float 0; FAT W11 exposed; penalty 564k
09:23:05  action: 340 h of assembly moved to bench; bay 3 sequence rebuilt
09:23:31  action: FAT 12 June to 21 June; delivery 26 June held on shipping float
09:24:02  call: Wagner, 6 min 20 s; revised milestone proposed, written to follow
09:41:10  second source: Corradi, Brescia; frames 2 to 4 at +7k each
10:05:22  ECN-311 opened: bearing housing rev C; pattern change, no rework
```

Seven lines, and the first two are the situation and the last five are the response. A person reading them at the end of the day can reconstruct the whole decision, which is the test I would apply to any log.

The objection here is different from the ones in the previous chapters, and it comes from the engineering department. A system that re-sequences assembly, qualifies a second foundry, and opens an engineering change in the first hour is a system that is making three decisions that belong to three different people. The production manager owns the sequence. The purchasing manager owns the second source. The chief engineer owns the ECN. What gives an agent the right to touch all three?

Nothing, unless the envelope says so, and the envelope at Bertolini is written in a way that is worth describing because it is the most conservative one in this book. The agent may re-sequence work inside the hall as long as it does not change a test date or a customer promise; that is the production manager's delegated authority, exercised hourly. It may request a quote from an approved supplier but not place an order above €25,000; the Corradi frames went to the purchasing manager at 11:00 with a recommendation attached. And it may open an ECN but not approve one; ECN-311 went to the chief engineer at 10:40, and he signed it at 14:20 after changing one tolerance.

What the agent did in the first hour was not decide three things. It prepared three decisions, in the form in which each owner could take them, and it did the part that is pure labor: the arithmetic of the new sequence, the drawings for the quote, the draft of the change. The decisions are taken by people, on the same day, at the times they would have taken them anyway. The difference is that they are taken on Monday instead of Wednesday.

## The Arithmetic of Three Weeks

The penalty clause is the easiest arithmetic in the book, and it is worth doing slowly because it explains why project managers age.

The contract is €9.4 million. The clause says 2 percent of the contract value for every week of delay, capped at 10 percent. Two percent of €9.4 million is €188,000, and three weeks is €564,000. The cap is €940,000, so a three-week delay is inside the cap and there is no relief in it: the customer takes the money and the supplier takes the loss.

Against that, the re-sequencing costs €38,000 in overtime, because the bench work has to be done in the evenings to keep the fitters free for the frame when it arrives, and €11,000 in expedited freight, because two bought components have to be flown instead of shipped. That is €49,000, and it buys back nine days of the test date and all three weeks of the delivery date.

The second foundry costs €7,000 more per frame, and there are four frames in the machine family, so €28,000 per machine, and it removes the condition that produced the crisis. Whether that is cheap or expensive depends on how often a foundry cracks a five-ton casting, and the answer at Bertolini was once in nineteen years, which sounds like never until you are the project where the once happened.

And then there is the number that never appears in the contract: the customer's line. The machine fills eight thousand trays an hour, and the plant in Bavaria is a field with a slab on it, and every week the machine is late is a week the customer's own launch moves, and a launch that moves costs money that no penalty clause will ever recover. That is why Wagner does not shout about the €564,000. He is not protecting the penalty. He is protecting a date he has already promised to somebody else.

## Four Million Bricks

The dome of Santa Maria del Fiore in Florence is the largest masonry dome ever built, and it was built without the thing that everybody assumed a dome needed.

Filippo Brunelleschi began it in 1420 and finished it in 1436, and it is forty-five meters across at the base and rises to a height that no centering, no wooden scaffold, could have reached from the floor of the cathedral. The conventional way to build an arch or a dome is to build a wooden frame under it, lay the stone on the frame, and take the frame away when the mortar has set. For the dome of Florence that frame would have required a forest and a fortune, and Brunelleschi did not build it. He built the dome in courses of stone laid in a herringbone pattern, each course supporting the one above it and being supported by the one below, and he built two shells, an inner and an outer, tied to each other by ribs, so that the whole thing was a chain of dependencies in which every element was held by the elements around it.

Four million bricks, more or less, and not one of them could be laid in the wrong order. The dome is a project, not a product: it has a critical chain, and the chain runs through the courses, and if a course is late the whole thing waits, because the next course has nothing to stand on.

The men who built it understood something that the Gantt chart rediscovered five centuries later: in a project, the sequence is the product. You cannot parallelize the laying of a course, but you can parallelize almost everything else, and the art is knowing which is which. Brunelleschi spent years before the first brick was laid on models, on drawings, and on arguments with the wardens of the cathedral, and the arguments were about the sequence, because the sequence was the only thing that could fail.

Machine 214 is a dome with a serial number. The frame is the course that has to be there before the next one can be laid, and the electrical cabinets are the stones that can be cut and dressed in the yard while the course waits. The difference is that Brunelleschi had no telephone, and no foundry in Brescia, and no way to know at nine in the morning that the casting had torn, and no way to move 340 hours of work to a bench in the same hour. He had a model and a chain of dependencies and a lifetime, and he used them well enough to finish.

Bertolini has a model too, and it is in the cloud, and it knows the routing, the float, the penalty clause, and the phone number of the customer's engineer. That is not the same as being Brunelleschi. It is the same as having a very good clerk who never sleeps, and in a project business the clerk is where the money is.

The test on 214 happens on 21 June, and the machine ships on 26 June, and the customer's launch does not move. In the hall, bay three is empty for another three weeks and then it is not, and the crane comes back on a Thursday, and the frame goes in, and the fitters do in nine days what the plan had given them three weeks for, because the bench work is already done.

Some shops make one machine a year. Others make everything once, in batches of one, on machines that are already booked, for customers who need it on Friday.

Officine Valli, in Brescia, has fourteen jobs in its queue and five machines, and at 10:20 on a Tuesday morning one of them loses its spindle.
