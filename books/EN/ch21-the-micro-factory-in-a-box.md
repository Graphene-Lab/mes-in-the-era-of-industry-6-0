# Chapter 21 --- The Micro-Factory in a Box

Marta Crippa is standing behind a table she made herself, in a hall that smells of carpet glue and new varnish, explaining a hinge. It is 11:14 on the second day of the Salone del Mobile.

The hinge is the reason she is here. It is a concealed hinge for a 22-millimeter door, and it costs eleven euros, and it is the difference between a kitchen that closes with a sound and a kitchen that closes with a noise. The buyer in front of her runs procurement for a hotel group in Bolzano, and he has forty rooms to furnish and a budget that was set in March, and he is not interested in the hinge. He is interested in whether she can deliver forty rooms by November.

"Forty rooms is forty kitchens," she says. "Not forty of the same kitchen. Forty of the same carcass with forty different fronts."

"And you can do that?"

"I can do four a week. Ten weeks."

He writes something on the back of her card. Behind them, in the next stand, a company that makes lamps is playing music, and the music is the same four bars it has been playing since ten o'clock, and Marta has stopped hearing it, which is a form of endurance.

Her telephone is in the pocket of her jacket, on silent, and at 11:20 it starts to buzz against her hip, and she does not take it out, because the buyer is mid-sentence and the sentence is about delivery. It buzzes again at 11:21. At 11:22 she takes it out, sees the name, and says, "Excuse me. That is my workshop."

Ivo Sala is the CNC operator at Legno Vivo, and he has been there for nine years, and he says four words.

"The Z axis is dead."

## One Machine, Six People

A micro-factory is a factory that is small enough to be one person's problem.

Legno Vivo has six employees and about €1.8 million of revenue, which it earns by making kitchens and furniture for architects and, occasionally, for a hotel group that wants forty rooms. It has two sites: the shop behind Marta's house, where the CNC router and the assembly benches are, and a finishing shop six kilometers away, in a shed that used to belong to a cabinetmaker, where the lacquering and the veneering happen because the smell and the fire risk do not belong next to a house.

The product is make-to-order and the batches are small. A kitchen is one batch. A reception desk is one batch. A run of fourteen tables for a co-working space is a big order, and it takes a week. Nothing is made to stock except the standard carcasses, which are cut in the quiet weeks and stored flat, and even those are cut in three sizes rather than ten because three sizes cover most of what architects ask for.

The constraint is the router. It is a three-axis machine with a 3.6-by-2-meter bed and a 12-kilowatt spindle, it cost €180,000, and it is the only machine in the company that can cut a shaped panel. The saw can cut rectangles. The edge bander can edge them. The router cuts the curves, the recesses, the hinge pockets, the cable runs, and the shape of a door that is not a rectangle, and without it the company can still make boxes. It cannot make the things that architects buy.

And the company has no MES. That is the first thing to understand about this chapter, and it is not an oversight. An MES, in the sense this book has been using the word, costs more than the router, takes a year to implement, and requires somebody to own it. A company with six people has nobody to own it. Marta is the owner, the salesperson, the planner, the buyer, and the person who answers the telephone when the bank calls, and she does not have a spare person, and she does not have a spare year.

What she has instead is a subscription. Six months ago she started paying €400 a month for a system that lives in someone else's data center and does four things: it takes the enquiries that arrive by email and turns them into quotes; it takes the orders and turns them into a cutting list; it puts the cutting list into a sequence for the router and the finishing shop; and it writes the documents --- the quote, the confirmation, the delivery note, the cutting list for the bench. It is configured, not programmed: Marta built the rate table herself in an afternoon, with the price of a square meter of each panel, the cost of an hour of the router, the cost of an hour of lacquering, and a margin she is not willing to go below.

That is what the architecture cluster of this book looks like when it is scaled down to six people. The cloud is not a fashion; it is the only way a company this size can have a system at all, because the alternative is a server in the office that nobody backs up. The low-code configuration is not a shortcut; it is the only way the system can speak her trade, because the words that matter in her shop are *melamine*, *veneer*, *edge*, *grain direction*, and no vendor's data model has ever contained them. And the multi-site support is not an enterprise feature; it is the difference between a cutting list that knows the panels have to go to the finishing shop on Thursday and a cutting list that does not.

The quoting is the part that pays for the subscription. Marta gets between four and nine enquiries a week, from architects, from a kitchen showroom in Monza that passes her the jobs it does not want, and from the website. Each enquiry is a drawing or a photograph and a sentence, and each one used to take her forty minutes to price, at night, after the shop had closed. Now the system reads the drawing, extracts the panels and the operations, applies the rate table, and produces a quote with her letterhead on it, and she checks it and sends it. The checking takes six minutes. The difference between forty minutes and six, four times a week, is the difference between a woman who has an evening and a woman who does not.

## The Z Axis

The fault code is on the screen of the router's control, and Ivo Sala reads it out over the noise of the shop, which at 11:20 is the noise of a dust extractor and a spindle winding down.

"Drive fault. Z axis. It won't reference."

"Did you reset it?"

"Twice. It comes back."

"Don't touch it again. I'm coming."

She is not coming. That is the decision she makes in the four seconds after she puts the phone in her pocket, standing behind a table with a buyer in front of her and ten thousand people in the hall around her, and it is worth stopping on, because it is the whole chapter.

The old arithmetic is simple and it is the arithmetic every owner in Italy runs. The fair costs €4,000 --- the stand, the lights, the samples, the hotel, the parking --- and it produces the year's leads, which is to say the work for the winter. A day at the fair is worth more than a day in the shop, and a day in the shop is worth €7,200. So the owner does not leave the fair. The owner goes home at nine, drives to the shop, looks at the machine in the dark, calls the dealer in the morning, and loses the evening. What the owner cannot do is be in both places, and the machine does not care about the fair.

The system is already working. The router's control is on the shop network, and the alarm reached the system four seconds after it reached Ivo's phone. By the time Marta has said goodbye to the buyer from Bolzano and walked to the edge of the hall where the noise is bearable, the system has done the first three things.

It has stopped the job. Job 2407, a kitchen for a villa in Cantù, is at 62 percent, which means the carcass panels are cut and the fronts are not. It has marked the job held, not failed, because the panels on the bed are good and a system that throws away good panels is a system that has never stood at a bench.

It has looked at the week. There are five jobs on the router between now and Friday: 2407, the kitchen; 2408, a reception desk for a dental studio in Seregno; 2409, fourteen table tops for the co-working space in Milan; 2410, a bookcase wall for a house in Brianza; and 2411, a replacement door for a customer who has been waiting since June. It has checked what each one needs from the router and what it needs from the finishing shop, and it has found that 2408 and 2409 are rectangles, which means the saw can cut them and the router does not have to.

It has checked the part. The Z-axis drive is a servo drive that the dealer in Bologna keeps in stock, because it is the same drive that is in three thousand machines of this model, and it costs €2,380 and it can be on a courier at eight in the morning and in Brianza by ten. Ivo has replaced one before, in 2021, and it took him two hours and a call to the dealer's technician, and the system knows this because the intervention is in the machine's history, which is the only kind of memory that makes a prediction possible.

Then it does the four things that a person would have done, in the order a person would have done them, in about nine minutes.

It re-plans the week. The router comes back tomorrow at noon, if the courier is on time, and the first thing it cuts is 2407, because 2407 is the only job whose date has a third party standing behind it: the kitchen is due at the villa on Friday, the architect has a tiler booked for Monday, and a kitchen that arrives on Monday costs a tiler's day and a customer's trust. The reception desk moves from Thursday morning to Thursday afternoon, which is inside its promised date. The table tops go to the saw, which can cut them on Friday morning while the router does the fronts. The bookcase wall moves to next week, which is inside its promised date. The door moves to Thursday evening, which is not inside its promised date, and that is a decision the system is not allowed to make, so it flags it.

It orders the part, and it books the courier, and it puts both on the account with the dealer that Marta has used for six years, inside the limit she set: €2,500 without a call. The drive is €2,380.

It writes the two messages. The first is for Ornella Ferri, the architect who ordered the Cantù kitchen, and it says what has happened, what it costs her (nothing), what the new sequence is, and what time on Friday the kitchen will be at the villa. The second is for the dental studio in Seregno, whose desk moves by four hours, and it says the same thing in a shorter form. Marta reads both on her phone, changes one word in the first --- she does not like the phrase *we apologize for the inconvenience*, and she has said so before --- and sends it. Then she calls Ferri herself, because a kitchen that has moved by a day is a conversation, and the conversation is hers.

And it quotes three jobs. There are three enquiries in the inbox from the night before: a reception desk for a physiotherapy studio, a set of shelves for a bookshop in Lecco, and a table for a meeting room. The system has priced all three from the rate table and drafted three quotes, and they are sitting in the drafts folder waiting for her.

She reads them standing up, in the aisle, with her thumb, and sends two and holds one, because the third is a table with a 3.4-meter top in solid oak and she does not believe the drawing: a top that long in solid oak will cup, and she wants to talk to the architect before she puts a price on it. That judgment is not in the rate table and never will be, and the system does not pretend otherwise. It puts the quote in a folder called *held, needs a call* and it puts a note on her screen for Monday.

At 12:40 she is back at the stand, and the buyer from Bolzano comes back with a colleague, and they talk about forty rooms for an hour.

The system's record of the morning is short enough to read in the aisle.

```
11:20:44  router: Z axis drive fault; job 2407 held at 62 percent
11:21:10  week re-planned: 2408 and 2409 to the saw; 2410 to week 32
11:26:30  part: drive in Bologna, EUR 2,380, courier 10:00 Thursday
11:31:02  action: 2407 first at the router on restart; finishing slot Fri 07:00
11:33:40  2411 door: date at risk by 1 day; flagged, not decided
11:38:20  quotes: 3 enquiries priced, 2 sent, 1 held for a call
12:04:10  calls: Ferri by owner, Friday 15:00 agreed; Seregno message sent
```

Seven lines, and two of them are the ones that matter. The fifth is a decision the system refused to make, because a promise to a customer is not inside its envelope, and the refusal is what makes the rest of the log trustworthy. The seventh records who made the call, because the voice on the telephone has to be the owner's, and a system that forgets that is a system that will one day say the wrong thing in her name.

## What the Record Would Have Done

A traditional MES would have done nothing, because a micro-factory does not buy one.

That is not a joke at the expense of the software. It is an economic fact, and it is the reason this chapter is in the book. The MES was designed for a plant with a production manager, a quality manager, a maintenance planner, and an IT department, and its price reflects the cost of serving them. A company with six people cannot buy a system whose implementation costs more than its machine, and so it does not buy one, and so the entire apparatus of Industry 4.0 --- the historian, the OEE dashboard, the traceability, the scheduling engine --- has been, for most of the manufacturing companies in Europe, something that happens to other people.

What the micro-factory has instead is the owner's telephone and a paper diary. The failure mode of that arrangement is well known and it is not stupidity. It is that the owner is the only place where the information meets: the order book, the machine, the supplier, the customer, the courier. When the owner is at a fair, the information stops meeting. The machine breaks on Wednesday and the decision waits until Wednesday night, and the decision that waits is always the same decision: which customer to disappoint.

So the sequence without a system is this. Ivo calls. Marta says she is coming, or says she will call the dealer, and either way the next two hours are spent on the telephone instead of on the stand. The dealer is closed for lunch, or has the part but not the courier, or has the courier but not the part until Monday. The kitchen slips, because nobody re-planned the week and the router will cut in the order the paper diary says, and the paper diary says the desk first because the desk was booked first. The architect is told on Thursday that Friday is not possible, and the architect has a tiler, and the tiler has another job on Monday, and the kitchen arrives on Tuesday.

The cost of that is not the €2,380 for the drive. It is a day of the fair, two leads that were not followed up, a kitchen delivered three days late, and a sentence in the architect's next conversation with a client: *they are good, but you have to chase them*.

And there is a second cost that is harder to see, which is that the owner never gets an evening. The forty minutes per quote, four times a week, is a hundred and forty minutes a week of the only time she has, and it is the time in which she would otherwise have thought about the business instead of working in it. That is what a system buys a company this size: not the automation of a decision, but the return of the hours in which decisions are made.

## The Arithmetic of a Wednesday

The numbers in a company this size are small, and they are the only numbers the owner actually uses.

€1.8 million of revenue over about 250 working days is €7,200 a day, and in a shop where the material is a third of the price, the rent is paid whether the router runs or not, and the six people are on payroll whether the machine is cutting or not, most of that day is contribution. A day of downtime is therefore not a loss of profit; it is a loss of the day, which is worse, because the fixed costs keep running while the output does not.

The fair costs €4,000 and it is the cheapest marketing the company does, because the leads it produces in five days are the work for the winter. That is why the decision at 11:20 matters: leaving the fair to stand in a workshop looking at a dead axis costs €4,000 plus the leads, and it does not fix the machine, because the part is in Bologna either way.

The intervention costs €2,380 for the drive and about €300 for the courier and the account handling, and it happens in a window that was already going to be a changeover. The re-plan costs nothing except the thinking, because the thinking is what the system did while Marta was saying goodbye to the buyer.

And the relationship that was protected is worth about €90,000 over three years, which is what the architect's work has been worth to Legno Vivo since 2021: two kitchens, a bookcase, a reception desk, and the referrals that came with them. Ninety thousand euros over three years is thirty thousand a year, which is four days of the shop's output, which is less than a week. That is the arithmetic that owners carry in their heads and never write down: a customer is not worth a job, a customer is worth a few days a year for as long as they stay, and the cost of disappointing one is measured in years, not in deliveries.

The system's subscription is €4,800 a year. The three quotes it priced on the Wednesday, if two of them land, are worth about €19,000. That is not the argument for the subscription, because a subscription is not paid for by one good week. The argument is that the Wednesday happened at all, and that the owner heard about it in an aisle at the fair and did not have to leave.

## The Router and the District

The machine at the center of this chapter is the reason the small factory in this part of Italy is still alive, and its history is short.

Brianza, the strip of country north of Milan, has made furniture since the eighteenth century, and by the middle of the twentieth it had become the densest concentration of cabinetmakers, chair makers, and upholsterers in Europe. The companies were small and they were numerous, and they worked for each other: a shop with a good lathe turned legs for four neighbors, a shop with a spray booth lacquered for six. The district was not a plan. It was a set of habits, and the habits were the infrastructure.

The Salone del Mobile began in 1961, in Milan, and it did something to that district that no industrial policy had managed: it put the small workshop in front of the world once a year, and it made the world's buyers walk past the small workshop's stand. A company with six people and a good idea could be seen by a buyer from Chicago, and a company with six hundred people could be embarrassed by it.

The machine that made that sustainable was the CNC router. Numerical control arrived in the 1950s, in aircraft plants, with a punched tape and a budget that no cabinetmaker could imagine. It reached woodworking in the 1970s and the small shop in the 1990s, and when it did, it changed the economics of the batch. A shaped door, a curved reception desk, a panel with a hundred hinge pockets: these had been the work of a skilled man with a template and a day, and they became the work of a machine with a file and an hour. What the machine could not do was decide what to cut, in what order, for which customer, at what price. That part stayed with the person, and the person stayed with the company, and that is why the company stayed small.

The micro-factory is therefore not a nostalgia. It is a form of production with a specific technical basis: cheap flexible machines plus expensive skilled judgment, organized around a person who can hold the whole of it in their head. What this book has been arguing, chapter by chapter, is that the person can now be given a system that holds the parts they cannot, and that the system does not have to be an MES with a capital M and a year of consultants. It can be a subscription and a rate table and a router that reports its own fault code.

At four o'clock on Friday afternoon the kitchen is on the truck, and Ornella Ferri is at the villa with the tiler, and the tiler starts on Monday. Marta is still at the fair, on day five, and the buyer from Bolzano has sent a purchase order for the first four rooms.

A micro-factory bets on flexibility, and it wins the bet by being able to change the week on a Wednesday morning without closing the shop. A contract manufacturer cannot make that bet. It bets on yield, on a single line running at a single number, and a tenth of a percent is a salary.
