# Chapter 28 --- The Arithmetic of the Unexpected

Renata Sala has been the controller at Vetreria Bosco for nine years, and she has a spreadsheet with four numbers on it, and she puts it on the projector at half past eight on a Thursday in November with the expression of a woman who has been asked to do something she considers slightly indecent.

The room is the meeting room beside the sales office, with a table that is too long for it and a window that looks onto the parking lot. Aldo Bosco is at the head of the table because he owns the company. Chiara Ferrero is opposite him. I am at the end, with a notebook, which is where I have spent most of this book.

The four numbers are the ones the plant uses to describe a bad day, and Sala has taken them from the accounts rather than from a brochure, which is the reason they are worth writing down.

An hour of stopped cold end costs €840, because the line makes 2,000 glasses an hour and each one carries about €0.42 of contribution. A late order costs about €12,000 in credits, which is the number the customer of the fourteenth of May negotiated and which the sales director has now put in every contract. A held batch, at the pharmaceutical plant near Latina that this book visited in an earlier chapter, costs €9,000 an hour in occupancy, which is the reactor, the utilities, the laboratory, and the schedule it displaces. A recall of one lot of bottled water costs about €46,000, and the same recall found late costs ten times that, and the ten times is not the money.

"So those are the four," Sala says. "Downtime, lateness, hold, recall. Every plant I have ever worked in has those four numbers somewhere, and none of them is in the budget as a line, because they are not costs. They are the absence of revenue, which is a different thing and much easier to ignore."

Bosco asks the question he always asks. "And the fifth?"

"The fifth is the one we don't have," she says. "The cost of a decision that arrives four hours late."

## The Fifth Number

The fifth number is not a cost. It is a rate, and it has a unit that no plant in Italy currently measures: euros per minute of decision latency.

The definition is narrow on purpose. Decision latency is the interval between the moment the plant could have known something and the moment the plant acted on it. Not the moment it found out, which is usually the same as the moment it could have known, and not the moment somebody wrote a report about it, which is usually much later and worth nothing. The interval between knowing and doing.

Every plant measures the first half of that interval obsessively. The historian timestamps a sensor to the millisecond, the MES records the reject to the second, the alarm arrives with four decimal places. The second half is measured by nobody, and it is the half that costs, because the first half is a property of the instrument and the second half is a property of the organization.

At Vetreria Bosco, before the agent, the second half was about three hours and forty minutes, as a median, across the events of a year. It was not anybody's fault and it was not a scandal. It was the time it took for a number on a screen to become a sentence in a room with a person in it who had the authority to act: the shift leader noticing, the shift leader deciding whether to call the plant manager, the plant manager being in a meeting, the maintenance technician being asleep in Nembro.

After the agent, the median is four minutes, and the four minutes are almost all of it spent working rather than deciding: the pull rate moves at the fourth second and the effect is confirmed at the fourth minute.

That is the whole of the change, expressed as one number, and it is the number this chapter is about.

The three hours and forty minutes were not measured by anybody until Sala measured them, in October, with a spreadsheet and a bad temper. The method was crude and anyone can copy it. She took the last twenty disruptions of the year from the incident log, and for each one she found two timestamps: the first moment the data existed that would have justified acting, which is usually the historian, and the moment the plant actually acted, which is usually a work order, a telephone record, or a line stop. The difference, twenty times, is the distribution.

The median came out at three hours and forty minutes. The ninety-fifth percentile came out at eleven hours, and the eleven hours were all the same kind of event: something that began on the night shift and was acted on by the day shift. That is the number that should have frightened the plant, and it did not, because it had never existed. A plant that knows its median latency believes it is responsive. A plant that sees its tail knows that one night in twenty, the decision arrives after the shift that could have made it has gone home.

The metric has one virtue that matters more than its precision: it is the only number in this book that a plant can compute on the day it decides to start, without buying anything, and it will be wrong in an interesting direction. Every plant that has done the exercise has found that its latency is longer than its managers believed and shorter than its operators feared, and that the disagreement between those two beliefs is itself a finding.

## The Staircase

The obvious next question is what a minute of latency costs, and the obvious answer --- that it is a constant --- is wrong, and the wrongness is the most useful thing in the chapter.

Take the night of the twelfth of May, which this book has already described, when the thermocouple in zone four climbed 6.2 degrees in eighteen minutes. Three versions of the same event, at three latencies, cost three very different amounts.

At four minutes, the plant slows the pull rate by four percent for nine minutes, holds, and loses 300 glasses of output, which is €126. The option that was used was available because somebody decided early.

At three and a half hours, which was the historical median, the drift has run to plus eleven degrees, the glasses coming out of the lehr have a dimensional drift that the cold-end gauge catches in batches, and about 4,000 glasses go to the cullet pile at €0.42, which is €1,680. That is the number the plant used to pay, four or five times a year, and it never appeared anywhere as a line.

At eleven days, the furnace has to come down. A rebuild is €2.4 million and eleven days of lost production, and the second number is the larger one, because eleven days at 2,000 glasses an hour is another €221,760 of contribution that does not exist.

Three points, and the cost per minute of latency at each of them is €31, €8, and €151. The middle one is cheaper per minute than the first, which is the sort of fact that makes a controller put down her pen, and it is not an error. It is the shape of the thing.

The cost of latency is not a curve. It is a staircase, and the steps are the points at which the loss changes kind. On the first step, you are losing rate: a line running at 96 percent instead of 100. On the second, you are losing product: glass that goes back to the cullet pile. On the third, you are losing the asset: a furnace that has to be rebuilt, a contract that has to be renegotiated, a customer who has to be told.

Between the steps, time is cheap. At the step, it is catastrophic, and the catastrophe is not proportional to the delay, because what changes at the step is not the quantity of the loss but its category. A plant can lose rate all day. It cannot lose a furnace.

This is why the useful question is not "how much does a minute cost" but "how far am I from the next step". A shift leader with four hours of latency on a drift that has a nine-minute fix available is not in danger. The same shift leader with four hours of latency on a bearing that has been running hot since Tuesday is one shift away from a step, and the difference between those two situations is invisible in every dashboard the industry has ever built, because the dashboard shows the value and not the distance to the edge.

The agent lives on the flat part of the staircase, and that is the point of it. It does not make the steps smaller. It makes them arrive less often, because a decision taken at four minutes is a decision taken before the loss has changed kind.

## Little's Law as Money

The second place where latency turns into money is the one the accountants already believe in, and it is worth taking seriously because it is the only part of this argument that a bank will lend against.

In 1961, John Little, then at the Case Institute of Technology in Cleveland, proved a relation that had been used informally for decades: the average number of items in a system equals the rate at which they arrive multiplied by the average time they spend there. In a factory, that is WIP equals throughput times cycle time, and it is true of any queue, from a supermarket to a reactor.

The relation is trivial and its consequences are not. If the plant cannot promise a date it trusts, it compensates with inventory: finished goods held so that a customer can be served from stock rather than from the schedule. At Vetreria Bosco, finished stock was running at nine days of sales, and Sala's own note on the file said, in the flat prose of a controller, *held to cover scheduling uncertainty*. Nine days of a €10.4 million turnover is €256,000 of stock, at cost, sitting in a warehouse, and about three of those nine days exist because the plant does not trust its own dates.

At the pharmaceutical plant, the same law operates on a much more expensive item. A batch of 2,400 kilograms worth €380,000 sits in quarantine while the batch record is reviewed and released, and the review takes days because the record is assembled by hand from four systems. Forty batches a year, fourteen days in quarantine, is an average of about €580,000 of material waiting for a signature, and the signature is waiting for a document, and the document is waiting for a person who is waiting for a meeting.

Shorten the review from fourteen days to four, and the plant does not become more profitable in any way that shows in the operating account. It becomes less hungry for cash, which is the same thing seen from a different chair.

The working capital argument is real and it is modest, and it is worth stating modestly, because it is the argument that gets believed by people who do not believe the others. At Vetreria Bosco the release of three days of stock is €85,000 at cost and about €5,100 a year at the plant's cost of capital. At the pharmaceutical plant it is €35,000 a year. Neither of those numbers will change a company. Together with the rest, they change the sign of a spreadsheet.

## The Tail

Now the part of the arithmetic that matters, and the part that a controller will not put on a slide without being asked twice.

The average year at Vetreria Bosco is fine. The plant makes glass, ships most of it on time, loses a few percent to scrap, pays its penalties, and ends the year with a number the owner can live with. If you model the average, the agent is a modest investment with a modest return, and a careful board would put it in the pile marked *later*.

The average is not where the money is. The money is in the tail, and the tail has a property that makes it invisible to accounting: it is rare, it is large, and it is not in the budget, because a budget is a plan for a year that has not happened yet and the tail is the year that goes wrong.

On the eleventh of March 2011, at 14:46 in the afternoon, an earthquake of magnitude 9.0 struck off the coast of Tōhoku, and the tsunami that followed removed entire industrial districts from the map. Toyota stopped production in Japan. So did everybody else. The interesting part is what happened next.

Toyota knew, within days, which of its parts came from which supplier, and which of those suppliers had been hit, and which plant could make the part instead. It had built that map after a fire in 1997 at a supplier's plant making a small valve spring, a fire that had stopped Toyota's own lines within a day and taught it how little it knew about its own chain. Other manufacturers, with the same just-in-time logic and a worse map, spent weeks finding out what they were missing. The lesson that the industry took from 2011 was not that just-in-time was wrong. It was that a chain you cannot see is a chain you cannot rescue.

That is the same lesson as the staircase, in a different currency. The event is not the cost. The time between the event and the decision is the cost, and the tail is where that time is longest, because the tail is the event nobody has a procedure for.

Sala's spreadsheet has a row for it, at the bottom, in a font one size smaller.

One furnace event in eleven years at €2.4 million is €218,000 a year of expected loss, and it appears in no budget, because the plant does not have a line called *expected loss* and would not know what to put in it. One recall found late, at ten times €46,000, is €460,000, and the plant has never had one. One penalty of the size that Bertolini Impianti paid, €564,000 for three weeks on a €9.4 million machine, is a number that a company of that size survives once.

Add the three-year case up and it looks like this, in thousands of euros, net of everything.

| | Year 1 | Year 2 | Year 3 |
|---|---|---|---|
| Conservative case, net | −205 | +97 | +145 |
| Base case, net | −133 | +169 | +217 |
| Conservative, cumulative | −205 | −109 | +36 |
| Base, cumulative | −133 | +35 | +252 |

The conservative case assumes the plant captures a quarter of its own avoidable losses in the first year, and half by the third. The base case assumes it captures forty percent and then sixty-five. The investment is €344,000 in the first year, most of it the private cloud, the tool, and the study, and €114,000 a year after that. The avoidable pool is €480,000 a year, taken from the plant's own incident log over three years, and it is not a consultant's estimate: it is what the plant actually spent on downtime, credits, excess scrap, expediting, and recovery overtime.

The conservative case pays back in about thirty months and ends three years thirty-six thousand euros ahead. That is not a reason to do anything. It is a reason to say no, and a plant manager who cannot say it out loud has not understood her own numbers.

The base case pays back in twenty-one months and ends three years a quarter of a million ahead, which is a good investment and not a transformation.

The reason to do it is the row that is not in the table, because the table is an average and the row is a tail. If the agent moves one furnace event from *eleven days and €2.4 million* to *nine minutes and €126*, once in eleven years, the expected value of that single line is €218,000 a year, and it is larger than the entire conservative case. If it turns one late recall into an on-time one, it has paid for three years of the programme in an afternoon.

You do not buy this for the average. You buy it for the bad night, and the bad night is precisely the thing that a budget cannot contain.

## The Objection

The objection comes from Sala, and it is the best one in the book, because it is aimed at the method and not at the machine.

"This is a sales document. You have chosen the pool, chosen the capture rate, chosen the three years, and the answer came out positive. I can make the same spreadsheet say anything by changing one of those three numbers, and so can the next person who walks in here with a product."

She is right, and the answer is not that her numbers are wrong. The answer is where the numbers have to come from.

The pool is not an estimate. It is the plant's own incident log, backwards, for three years: every stoppage with a duration, every credit note with a customer, every hour of recovery overtime, every expedited truck. If the model does not reproduce those three years when it is run on them, the model is wrong and the programme does not start. That is the first test, and it is a test the plant can run before it buys anything, with a spreadsheet and two people and a week.

The capture rate is not chosen either. It is measured, in shadow mode, before any authority is transferred, which is the subject of the next chapter. The plant runs the agent for three weeks with a human acting on every decision, and counts how often the agent's decision would have been better, worse, or the same. That count, and not an assumption, is the capture rate, and if it comes out at ten percent the programme is smaller than the table says.

The third number, the horizon, is a choice, and it is the only one. Three years is chosen because the private cloud and the tool have a life longer than that and the plant intends to keep them, and because a five-year case would flatter the answer and a one-year case would make any change look impossible. A plant that wants a one-year case should not do this, and should say so, and should spend the money on a second furnace instead.

The objection underneath the objection is the one that matters, and it is not about arithmetic. It is that a plant manager who puts a number on the tail has agreed to be judged by the tail, and the tail is the one thing she cannot control. If the furnace does not fail in the next three years, the agent will look like an expensive way to save €126 nine times, and the person who approved it will have to defend it in a meeting where somebody will say, with the confidence of a person who has never been on the floor at three in the morning, that nothing happened.

The honest answer to that is the one Ferrero gave in the meeting, and it is not a number. "We have been buying insurance for eleven years and calling it maintenance. The difference is that this one tells us what it did."

There is one more limit, and it belongs in a chapter about arithmetic. The model cannot price the thing that most of this book has been about, which is the difference between a plant that knows and a plant that acts, and the effect of that difference on the people in it. A shift leader who is woken twice a month instead of twice a night is not a line in a spreadsheet. A quality manager who can answer a question in forty seconds instead of a day is not either. The controller knows this, and she said it in the meeting in her own way, and then she went back to the spreadsheet, because somebody has to.

The arithmetic justifies the change. It does not explain it, and a plant that buys on the arithmetic alone will be disappointed by the second year, when the easy losses are gone and what remains is a system that has to be fed, audited, and argued with. The method is what makes the second year work, and the method is a sequence of small transfers of authority, each one earned, and it takes ninety days to do the first one.
