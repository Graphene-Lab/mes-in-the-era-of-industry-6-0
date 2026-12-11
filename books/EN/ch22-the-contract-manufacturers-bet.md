# Chapter 22 --- The Contract Manufacturer's Bet

Davide Lo Presti is standing in a corridor that smells of filtered air and isopropyl alcohol, putting on a suit that is not his. It is 06:20 in the morning.

The ritual takes eleven minutes and he has done it four thousand times. Shoe covers, then the bunny suit, then the hood, then the mask, then the goggles, then the gloves, and between each layer a pause in front of a mirror to check that nothing is exposed. On the wall there is a chart with a photograph of a correctly gowned operator and a red circle around the wrist, where a sleeve rides up. The corridor is white, the light is white, and the only sound is the air handler pushing twelve cubic meters a second through a filter that removes everything bigger than a tenth of a micron.

Beyond the airlock is the line, and the line is four chambers in a row, each the size of a small car, each with a window of thick glass and a robot arm inside it that moves like something underwater. This is where Semicron builds power modules: a silicon carbide die soldered or sintered onto a substrate, wired, encapsulated, tested. A module is about the size of a paperback, it goes into the inverter of an electric car or a solar plant or a train, and it sells for a price that would buy a good dinner for four. The plant makes 12,000 of them a week.

Lo Presti is the yield engineer, which means his job is a single number. The number is the proportion of modules that come out of the line conforming, and it sits at 97.8 percent, and every tenth of a point of it is worth about €450 a week. He knows this because he has done the arithmetic so many times that he does it now without thinking, the way a driver knows the width of his car. A point of yield is €4,500 a week. Four points is a salary.

He walks the line at this hour because the night shift leaves at six and the day shift arrives at six and there is a window of twenty minutes in which the chambers are between lots and a man can look at the tooling without a production manager asking him why. Chamber 3 has a new paste lot in it. Chamber 1 is running the rail customer's modules, which are the most expensive and the most fussy. Chamber 4 is down for a scheduled clean, and chamber 2 is running the automotive customer's second part number.

At 06:40 he takes a coffee he cannot drink into the office on the other side of the airlock, and at 10:12 the telephone on his desk rings, which it almost never does, because the system does not use the telephone. It uses the screen, and the screen says something that makes him put the coffee down.

## Four Chambers and a Number

Contract manufacturing is a business of promises made about somebody else's product, and its whole economics are in the difference between what you can do and what you promised.

Semicron does not design the modules it makes. Three customers design them, and each customer has a specification, a test program, a qualification file, and an auditor. The plant's job is to take the customer's die, the customer's substrate, and the customer's drawing, and produce modules that meet the customer's specification at a rate the customer has contracted for, at a price the customer has negotiated, at a yield that leaves Semicron a margin. The contract with the largest of the three is worth about €6 million a year, and it is not a purchase order. It is an agreement that says: you will make three thousand modules a week for us, you will hold the yield above a threshold, you will pass our audit twice a year, you will tell us within twenty-four hours if anything changes, and if you cannot, we will move the work to your competitor in Malaysia, who is waiting.

That is what makes this form of production different from everything else in Part III. The glassworks protects a rhythm. The quarry protects an asset. The batch plant protects a record. The contract manufacturer protects a number, and the number is audited.

The number is yield, and it is computed per chamber, per lot, per customer, per week. The four chambers are nominally identical and they are not: chamber 2 runs hotter on one zone, chamber 4 has a slower pump, chamber 3 has the best history in the plant and is therefore where the difficult parts go. A yield figure that is averaged across the four chambers is a figure that tells you nothing, which is why the traditional shift report, which averages them, is a document that has never once found a defect.

The other thing that is different here is that the product cannot be inspected into conformance. A module that looks perfect can have a void the size of a grain of sand in the sintered layer between the die and the substrate, and the void will not show up until the module has been in an inverter for eight months and has been through ten thousand thermal cycles, at which point it fails, and the failure is in a car, and the car is under warranty, and the warranty claim arrives at the customer, and the customer arrives at Semicron with an auditor and a file.

So the plant inspects by sampling and by physics: X-ray for the solder layer, scanning acoustic microscopy for the sinter, thermal cycling on a sample from every lot, and a curve trace on every single module at the end. The record of what was measured is the product's only alibi, and it is serialized: every module carries a laser-marked identity, and the identity is linked to the chamber, the recipe, the paste lot, the substrate lot, the operator, the hour, and the test data.

## Fourteen Parameters

At 10:12 the screen shows a trend that Lo Presti has been waiting eleven months to see and hoped never to see.

Chamber 3's first-pass yield, on a rolling window of the last sixty modules, has moved from 97.8 to 96.9, and it is still moving. The window is small because the system watches at the level of the module, not the shift, and a window of sixty is about an hour and a half of production on that chamber. The number is not yet a disaster. It is a slope. This is predictive analytics in its narrow, honest sense: not a forecast about the market, but a probability about the next 140 modules, computed from eleven months of history and the slope of one chamber.

By 10:20 the agent has done three things, and the first one is the one a person would not have done at that hour.

It has isolated chamber 3. Not the line: the chamber. The other three keep running, because the other three are producing conforming modules and stopping them would cost 9,000 modules a week to protect 300. The isolation is a hold on the chamber's output and a hold on the recipe, which means chamber 3 will finish the module it is on and then stop.

It has quarantined what chamber 3 has made since 05:10, which is 187 modules, and it has checked where the rest of the week's chamber-3 output is. Forty-one modules are in the test area at the second site in Enna. None has shipped to the customer since Monday.

And it has begun the correlation, which is the part of this chapter that matters, and which is the reason the agent is not a dashboard.

A yield drop on one chamber can have forty causes. The paste, the substrate, the die, the profile, the nitrogen, the pump, the operator, the calibration, the humidity, the age of the paste after it is thawed, the placement force, the sintering temperature, the cooling rate, the handling, the ESD, the cleanliness of the tooling, the batch of the flux, the nozzle, the vision alignment, the atmosphere leak rate. A person investigates these in the order of their experience, which is efficient and biased. The system investigates them all at once, because it has the data for all of them, and it has eleven months of history to compare against.

It examines fourteen parameters that are logged at the module level, and it finds that thirteen of them are inside their normal bands for the period. The fourteenth is not a parameter of the machine at all. It is the dew point of the cleanroom, and it has been rising for three days.

The cleanroom's air handler dehumidifies, and the dehumidifier has a rotor that is regenerated by a heater, and the heater's element has been degrading since the spring. The dew point in the room has gone from minus forty to minus thirty-one, which is still a cleanroom by any standard and would not trouble a semiconductor fab making logic. But the paste in chamber 3 is a new lot, and the new lot has a shorter open time than the old one, because the customer changed a supplier in the spring to save four cents a gram. A shorter open time means the paste absorbs moisture faster, and moisture in a sintering paste means voids, and voids mean a module that passes the curve trace and fails the acoustic scan.

The correlation is not a cause. It is a coincidence of two things that moved at the same time, and Lo Presti knows the difference, which is why at 11:30 he is standing at chamber 3 with Sara Nicotra, the process engineer, and a tray of forty modules going into the scanner.

"Twelve of the forty have voids," Nicotra says. "All twelve were made after five this morning."

"Are they big enough to fail the spec?"

"Two are. Ten are under the limit and over what I would ship."

That is the sentence that decides the afternoon. The specification says a void under a certain area is acceptable, and ten of the twelve are acceptable, and acceptable is a word that means the customer has agreed that this much void will not fail in the field. Lo Presti has spent nine years learning to distrust that word, because the specification was written on a sample of two hundred modules and the field is a hundred thousand cars.

"Hold them anyway," he says. "All 187."

"That's half a shift."

"That's half a shift."

By 14:40 the agent has the mechanism and the numbers, and it has done something that a person would have done more slowly and less completely: it has computed what the excursion would have cost if it had run to the end of the week. Four point two points of yield on 12,000 modules is 504 modules. At about €38 each, that is €19,000 a week, and the week is not the unit that matters, because a yield problem that is found on Friday has already made a month of product.

At 15:10 Lo Presti calls the customer, and this is the decision that the chapter is really about.

The customer is a German automotive supplier with a quality manager called Ingrid Bauer, and the plant has an audit scheduled for Thursday morning at nine. The audit will look at the containment of non-conforming product, the calibration records, the change control, and the last six months of yield. It will not, on its own, find chamber 3, because chamber 3's average yield for the month is still 97.4 and the report averages the chambers.

"We have a yield excursion on chamber 3," Lo Presti says. "Voids in the sinter layer, correlated with the dew point and a paste lot. We have isolated the chamber, we have held 187 modules, and we are requalifying. I wanted you to hear it from me before Thursday."

There is a pause on the line that lasts about four seconds, which is a long time in a telephone call between a supplier and a customer.

"How many shipped?"

"None since Monday. Forty-one are at Enna in test and they will not ship until we have the scan results."

"And the audit?"

"The audit will find a containment that is already closed, or it will find nothing, because the chamber will be back in production on Thursday morning with a requalification file that is thirty-six hours old. Either way I would rather you knew."

"Send me the file today. Not Thursday."

"Tonight."

The requalification starts at 20:00 on Tuesday and takes thirty-six hours, because that is what the customer's qualification protocol requires: three lots, a full acoustic scan of every module, a thermal cycling sample, and a curve trace on all of them. It ends at 08:00 on Thursday. The audit begins at nine.

The chamber comes back into production at 08:20 on Thursday, and the first module it makes is scanned at 08:40, and the void count is zero, and Lo Presti stands in front of the screen and watches the rolling window fill up with a number that is 97.9, which is where it was before.

Two days of work, in seven lines.

```
10:12:30  ch3 first-pass 97.8 to 96.9 over 60 modules; slope negative
10:20:05  action: ch3 isolated, recipe held; 187 modules quarantined since 05:10
10:41:20  14 parameters compared; 13 in band; room dew point -40 to -31 in 3 days
11:05:10  paste lot P-2291: open time 40 min shorter than P-2104, supplier change
11:30:44  scan: 12 of 40 with voids, 2 over spec, 10 under; hold extended to 187
15:10:02  customer QA called; disclosure before the audit; file promised by 20:00
20:00:00  requalification start, 3 lots, full CSAM, 36 h to Thu 08:00
```

The fifth line is the one that a plant without a system would have got wrong, and it is worth being precise about why. Ten of the twelve modules with voids were inside the specification, and a specification is a contract, and a plant that ships inside its contract has done nothing wrong. The agent held them anyway, and it did so on a rule that Lo Presti wrote in the spring and that nobody has ever invoked: when the mechanism is unknown, the specification is not evidence.

## What the Shift Report Would Have Said

A traditional MES would have found the same defect, and it would have found it four hours later, and four hours is the whole argument.

At 14:00, when the shift closed, it would have computed the yield for chamber 3 and written 93.6 percent into the shift report, next to 97.8 for the day before. That is a good number to have. It is accurate, it is timely by the standards of the industry, and it is the number the production meeting looks at on Wednesday morning.

What it would not have done is act, for three reasons that are structural and not fixable by buying a better MES.

The first is the aggregation. The shift report averages the four chambers, and the average is 96.8, and 96.8 against a threshold of 96.5 is a number that passes. The plant's own reporting convention hides the defect, not by malice but by arithmetic: an average is a statement about a population, and the defect is a statement about one chamber.

The second is the timing. A shift report is a document about the past, and the past is where a yield excursion is cheapest to look at and most expensive to have had. Between 10:12 and 14:00, chamber 3 makes another 140 modules. Between 14:00 and the Wednesday morning meeting it makes 600 more, because the report is reviewed in the morning and the chamber is not stopped until somebody decides to stop it. By Friday, when the correlation has been done by hand by an engineer with three other problems, 504 modules are affected and some of them have shipped.

The third is the boundary. A traditional MES knows the modules. It does not know the customer's audit calendar, the requalification protocol, the paste lot's open time, or the dew point of the room, because those things live in four other systems and one of them is a folder on a shared drive. The question *what does this cost if it runs to Friday* requires all of them, and the question *should I call Ingrid Bauer today* requires one more thing that no MES has ever had, which is the authority to decide that a bad number is worth a telephone call before it is worth a report.

The consequence is not that the customer finds out. The customer finds out eventually, because the modules fail in the field or because the audit's sampling finds the voids. The consequence is *when* the customer finds out, and whether they find out from the supplier's engineer on a Tuesday afternoon or from their own auditor on a Thursday morning. The first is a company with a problem. The second is a company with a problem and a habit of not mentioning it, and the second is the one that loses the €6 million contract.

## The Arithmetic of Four Point Two

The arithmetic of yield is the arithmetic of a business that lives on a margin of a few points.

12,000 modules a week at 97.8 percent yield is 11,736 conforming modules. At 93.6 percent it is 11,232. The difference is 504 modules, and at about €38 each, that is €19,000 a week. A month of that is €76,000, and a year of it, if nobody found the cause, is close to a million, against a contract worth six.

The requalification costs 36 hours of chamber 3 and a full scan of everything it makes in those hours, and the lots are sellable if they pass, so the cost is the inspection and the delay rather than the capacity. The held modules are 187, and the scan finds voids in twelve of the first forty, two of them outside the specification, and the rest go back into the flow after inspection. The whole intervention, in money, is under €15,000.

The alternative is not €19,000. The alternative is the number that does not appear in any report: the contract. Six million a year, with a customer who audits twice a year and who has a competitor in Malaysia, and an audit finding that says the supplier knew about a yield excursion on Tuesday and did not disclose it until the auditor asked. That finding does not cancel the contract on Thursday. It changes the next negotiation, and the negotiation after that, and it moves the second part number to Malaysia in the spring, and the €19,000 becomes the smallest number in the story.

## A Number Nobody Recalled

The most expensive defect in the history of the semiconductor industry was not a defect. It was a decision about when to talk about one.

In June 1994 a mathematician named Thomas Nicely, at Lynchburg College in Virginia, was computing the reciprocals of prime numbers and found that his results disagreed with the known values. The disagreement was tiny and it was systematic, and it came from a lookup table in the floating-point unit of the Pentium processor, which had been introduced the year before. The table had five entries missing, and the consequence was an error in division that occurred, by Intel's own estimate, about once in every nine billion operations.

Intel's first response was to say that the error was insignificant and that only a small number of users would ever encounter it, and to offer replacement processors to those users who could demonstrate that they were affected. That response was defensible on the arithmetic and catastrophic in public. The story ran in the trade press, then in the general press, then on television, and by December the company had reversed itself and offered a replacement to anyone who asked. It took a charge of $475 million, and it replaced a processor that had been, in the narrow technical sense, only slightly wrong.

The lesson is not that Intel should have designed a better table. It is that a defect and a known defect are two different products. The first is an engineering problem, and engineering problems are solved with a fix and a schedule. The second is a problem of trust, and trust is not fixed by a schedule. A company that says *we found something, here is what it is, here is what we did* is a company with a defect. A company that says *the error is insignificant* is a company whose next sentence nobody believes.

The second story is about a different kind of exposure, and it arrived seventeen years later.

In the second half of 2011, monsoon flooding in Thailand submerged industrial estates north of Bangkok, and among them were plants that made hard disk drives and the components inside them. The world's production of drives fell by a third within a quarter. Prices doubled. Computer makers who had never thought about where a drive came from discovered that they had a single source, or a single source's single source, and that the flood was now a line item in their quarterly results. The shortage lasted into 2012.

A contract manufacturer reads both stories as a description of its own position. It is, by definition, a single source for its customers, and its customers are, by definition, single sources for theirs, and the chain that looks robust from the top is a set of single points of failure that have agreed not to mention it. The only defense is the one Semicron used on the Tuesday: know early, say early, and have the file ready before anybody asks for it.

On Thursday at nine, Ingrid Bauer's auditor sits in the meeting room at Semicron with a laptop and a checklist, and at 09:40 he asks about the chamber 3 excursion, because Lo Presti's file arrived on Tuesday night and it is in the audit pack, and because an auditor who is given a document tends to ask about it.

The auditor reads the correlation, the hold, the requalification, and the scan results, and he asks one question, which is whether the ten modules under the specification were shipped. They were not. He writes something down, and the audit moves on to calibration records, and the contract is not mentioned again for a year.

Yield is a number, and for thirty years it has been the number that a contract manufacturer is judged by. Carbon is becoming one too, and it is arriving in the same shape: a number that is audited, that a customer asks about, and that is cheaper to decide than to report.
