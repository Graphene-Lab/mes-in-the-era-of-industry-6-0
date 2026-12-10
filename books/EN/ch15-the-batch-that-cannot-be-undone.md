# Chapter 15 --- The Batch That Cannot Be Undone

The reactor hall at Aurelia Farmaceutici is lit like an operating theater at 2:40 on a Thursday morning and smells of nothing at all, which is the point of it.

The hall has four reactors, and they are not beautiful. R-3 is a glass-lined vessel four meters tall with a jacket around it, a manway on top, a set of valves in a cluster at its base, and a small panel on a pedestal beside it that shows the batch number, the jacket temperature, the product temperature, the agitator speed, and a strip of trend lines that scroll from right to left like a patient's monitor. The floor is epoxy, the walls are wipeable to a height of two meters, and the light is white and even and has no shadow in it. The room is held at a lower pressure than the corridor, so that air moves inward and nothing leaves it. There is no smell because the vessel is closed and the air is scrubbed, and the absence of smell is the most expensive thing in the building.

Ilaria Conti is the operator on R-3 tonight. She has been at Aurelia for nine years and on reactors for six, and she works the way experienced operators work, which is to say she reads the trend more than the number. At 02:29 the trend, which has been flat at 61.4 for forty minutes, lifts its head, and the panel sounds a two-tone alarm that everybody in the building can hear through a closed door and nobody enjoys. She looks at the number: 62.1 degrees. The upper limit in the master batch record is 62.0.

The batch is AB-2417, 2,400 kilograms of an intermediate that will become an injectable, and it is worth €380,000 in materials alone, before anybody counts the reactor time or the four weeks of scheduling that put it there. The validated range for the step is 58 to 62 degrees, established by three validation runs in 2021 and written into the master batch record in a table with a border around it.

Conti does what the procedure says. She picks up the telephone on the pedestal and calls the shift leader, whose name is Tomasi, who is in the utilities building two hundred meters away, because the chilled water loop has been making a noise all week and Tomasi has been sleeping there to listen to it. The telephone rings six times and goes to nothing. She calls again, and at 02:40, on the sixth ring of the second call, he answers.

"R-3, eight tenths over, eleven minutes," she says.

"Hold it. I'm coming."

"It's already held," she says, and then she looks at the panel properly for the first time since 02:29, and sees that it is true, and that she has not touched anything.

## The Recipe and the Record

A batch plant does not make things. It makes quantities.

The distinction sounds philosophical and is entirely practical. In a glassworks, a bad glass can be picked off a conveyor and dropped in a bin, and the line keeps running. In a reactor, the product is 2,400 kilograms of liquid in a vessel, and it is all one thing. You cannot sort it. You cannot pick out the part that was too hot. If the material is wrong, the material is wrong, and the only questions left are whether it can be made right by going back a step, or whether it must be destroyed, and both of those questions cost money in quantities that are large enough to have a meeting about.

The document that governs the batch is the master batch record: the recipe written as a set of instructions and a set of critical parameters, with the ranges inside which each parameter must stay, the materials and their quantities, the equipment, the sampling points, and the tests. For each batch, the master is copied into an executed record, and the executed record is filled in as the batch proceeds: who added what, when, at what temperature, with what result. In a paper plant, that record is a binder that follows the batch through the building and is signed at every step. In a plant like Aurelia, it is electronic, and the electronic version has three properties the paper one never had. It is contemporaneous, because the values arrive from the instruments rather than from a pen. It is complete, because nothing can be left blank. And it is immutable, because once an entry is signed, the only way to change it is to add another entry that says what was changed and why, with a name and a timestamp attached.

That last property is the whole of 21 CFR Part 11, the American regulation from 1997 that says what an electronic record must be if it is to stand in the place of a signed piece of paper. The rule is not about software. It is about the courtroom: an auditor, or an inspector, or a plaintiff's lawyer, must be able to look at the record and see not only what happened but who said it happened, when, and whether anybody has touched it since. A record that can be edited silently is not a record. It is a draft.

![Diagram](../../assets/diagrams/d15-batch-states.svg)

The diagram of a batch's life is short and unforgiving. A batch is in process, and then it is either finished or it is held. A hold is not a pause; it is a change of state that takes the material out of the flow and puts it somewhere the process cannot reach. From hold it goes to quarantine, which is a physical place and a status at the same time, and from quarantine it goes to review, where a person with a title decides whether it is released or rejected. Release sends it forward into the next step. Rejection sends it to destruction, with a witness and a certificate, because a pharmaceutical plant does not throw things away quietly.

Between in process and finished there is no branch that says *probably fine*. That is the design, and it is the reason the industry is slow, and it is the reason the industry is trusted.

## Eleven Minutes

What happened on the screen while Conti was dialing took ninety seconds and produced four things.

The first was the hold. At 02:29:14 the batch status changed from in process to hold, and the discharge valve at the base of R-3 was locked out at the control level, which meant that even a manual command from the panel would have been refused. The jacket setpoint went down three degrees at the same time. The lockout is the part that matters. A status on a screen is a label; a locked valve is a fact.

The second was the assay. The plant's laboratory information management system holds the results of every sample, and there was an in-process sample of AB-2417 taken at 01:50, before the excursion, which had come back at 98.9 percent purity with impurities at 0.11 percent. That result was not proof that the batch was good, because it predated the eleven minutes. But it was a strong prior, and it changed the question from *is this material destroyed* to *how much did eleven minutes at eight tenths of a degree cost us*.

The third was the genealogy. Two upstream lots fed AB-2417: the active ingredient lot API-3391 and the solvent lot SOL-7720. Both had been released, both had certificates, and both were now implicated in an investigation that might, in the worst case, have to reach forward into every batch that had used the same two lots. The agent assembled that list in under a minute, which is the kind of thing that takes a quality department three days when the links live in three spreadsheets and one of them is on somebody's laptop.

The fourth was the deviation. A deviation is the formal record of a departure from the master batch record, and it has a number, a description, a root cause, a product impact assessment, and a disposition. At 02:30:40 the agent opened DEV-1187 and wrote the first four sections from the data it had: what happened, when, for how long, against which limit, with which materials, with which assay. It left the root cause and the disposition empty, because those are judgments, and it left the approval line empty, because that is a signature.

Then, at 03:20, it calls Marco Rinaldi. It waits until three twenty because the batch is held and locked, the laboratory will not open before six, and a call at half past two would buy nothing but a man awake in the dark.

Rinaldi is the quality assurance manager, and he has been doing this for twenty-six years, and he answers the telephone at 03:20 in his kitchen with the light off, because he has learned to take these calls standing up and not to turn on the light until he knows how bad it is.

"Rinaldi."

"Good morning. Batch AB-2417 on R-3, temperature excursion. Eight tenths of a degree above the upper limit for eleven minutes, from 02:29 to 02:40. The batch is held and the valve is locked. The in-process assay at 01:50 was ninety-eight point nine. The two upstream lots are API-3391 and SOL-7720, both released. The deviation is open as DEV-1187."

"Who else knows?"

"Tomasi is on his way to the hall. The plant manager has not been called. The batch is not in the dryer, and it will not be."

Rinaldi stands in the dark kitchen for a moment. The distinction the agent has just made --- the batch is not in the dryer, and it will not be --- is the difference between an event and a catastrophe, and he hears it.

"What do you want from me?"

"A decision at seven fifteen. The validated procedure allows reprocessing by route RP-4, which returns the material to the crystallization step. The alternative is destruction. I have drafted the impact assessment and I need your signature, not your opinion at three in the morning."

"Seven fifteen," Rinaldi says, and hangs up, and does not go back to bed.

## What the Batch Record Would Have Said

A traditional MES would have logged the excursion, and it would have logged it well.

At 02:29 it would have written the temperature to the historian, flagged the limit, and generated an alarm. At 02:29:30 it would have produced a non-conformity record with the batch number and the parameter. And then, at 02:30, it would have printed a deviation form --- three pages, in the plant's format, with the batch number filled in and the rest blank --- and it would have left the batch exactly where it was: in process.

That is the phrase that matters. In process is not a decision; it is the absence of one. The material stays in the vessel, the vessel stays occupied, and the batch keeps its place in the flow while a human being decides what it is. In a plant with four reactors and a campaign scheduled to the day, a batch that sits in process is a reactor that cannot be used, which is a downstream batch that cannot start, which is a customer date that moves. The batch is not the only thing on hold. The plant is.

So the batch would have sat. Conti would have finished her shift at six and written a handover note. Tomasi would have arrived, looked at the trend, called the quality department, and left a message. Somebody from QA would have come at eight, read the paper, called the laboratory for the assay, found that the assay was from before the excursion and asked for another one, and the second assay would have been taken at nine and resulted at eleven. The deviation would have been written in the afternoon, by hand, from memory, by a person reconstructing eleven minutes from a trend line and a shift note. The downstream batch, which was scheduled for the same reactor at noon, would have been pushed to the next day, and the campaign would have slipped a day, and the customer would have been told on Friday.

None of this is negligence. Every step is what a careful organization does when it has a record and no hands. The MES would have recorded the excursion perfectly, and the record would have been exactly what the auditor wanted to see, and it would have been written by a plant that had already lost six hours and a day of campaign.

Here is the log, as it stood at seven fifteen.

```
02:29:07  R-3 product 62.1 C, limit 62.0; slope +0.07 C per min
02:29:14  AB-2417 to HOLD; discharge valve locked; jacket setpoint -3 C
02:29:31  LIMS 01:50 assay 98.9 percent; impurities 0.11 percent
02:30:02  genealogy: API-3391 and SOL-7720, both released; forward list built
02:30:40  DEV-1187 opened; impact assessment drafted; root cause left blank
02:40:12  peak 62.8 C, turning; 11 min above limit; no downstream start
03:20:05  call to QA Rinaldi, 4 min 10 s; decision set for 07:15
```

Seven lines, and six of them were written before a human being had finished dialing. The seventh is the call, and the approval that followed it at 07:15 is not in the log at all, because the log records what the agent did, and the signature is what the man did.

The objection is the one every quality manager raises, and it is the right objection. A system that holds a batch is a system that has decided the batch is suspect, and if it is wrong, it has stopped a €380,000 batch on a false alarm, and in a plant with four reactors a false alarm is not free. What if the thermocouple is drifting? What if the excursion is an instrument artifact, and the agent has just quarantined a perfectly good batch and cost the company a day?

The answer is in the second line and the third. The hold is reversible, and it is reversed by a person with a signature, and the assay is what tells the person whether to reverse it. The asymmetry is the argument: a hold that should not have happened costs hours, and a batch that should have been held and was not costs a recall. A plant that is wrong in the direction of caution loses time. A plant that is wrong in the other direction loses the company. Any system that decides under uncertainty has to be built to fail in the cheap direction, and that is a sentence that belongs in the envelope, not in the code.

The agent did not know what the molecule was. It knew a limit, a duration, an assay, two lot numbers, and a validated route called RP-4, and it acted inside a written envelope: it may hold a batch and lock a valve without asking, because a hold is reversible; it may not release a batch, sign a deviation, or authorize a reprocessing, because those are irreversible or they are somebody's name. Between the two, it may draft. Drafting is the work that consumes the six hours, and drafting is the part that has no signature on it.

## The Arithmetic of a Hold

A hold costs money in two currencies, and the plant feels the second one more.

The first is occupancy. A reactor at Aurelia costs about €9,000 an hour to keep occupied, when you count the utilities, the labor, the laboratory time, the depreciation, and the schedule it displaces. The hold on AB-2417 lasted four hours and forty-six minutes, from 02:29 to 07:15, which is €42,900. The traditional path, six hours and a day of campaign, is more than €54,000 before anybody counts the downstream batch that moved.

The second currency is the batch itself. Reprocessing 2,400 kilograms by route RP-4 costs €22,000, mostly in solvent, energy, and the second pass through crystallization. Destroying the batch costs €380,000, which is the material, and the reactor time, and the four weeks of scheduling, and the customer allocation that has to be renegotiated. The gap between those two numbers is €358,000, and it is the reason the validated procedure exists: somebody, years ago, ran the studies that proved the material could go back a step and come out right, and wrote the route down, and the route is now a document that a plant can use at three in the morning.

And then there is the number that makes the hold cheap. If AB-2417 had gone forward, and into the dryer, and into vials, and into a shipment, and if the excursion had been found at the next audit instead of at 02:40, the recall of the finished product would have exceeded €4 million. Not the batch: the product made from the batch, in every warehouse and every hospital pharmacy that had received it, plus the investigation, plus the notice to the regulator, plus the sentence in the next inspection report that says the company's own records showed an excursion it did not act on.

Four million against forty-three thousand. That is the whole arithmetic of the chapter, and it is not close.

## The Memory of a Disaster

The batch record is a boring document, and it is boring on purpose, and the reason is a bottle of elixir sold in the United States in 1937.

The elixir was sulfanilamide, a drug that had been available in tablets and powder, dissolved in diethylene glycol so that it could be sold as a pleasant liquid for children. Diethylene glycol is a solvent, and it is also a poison, and the company that made the elixir, a small firm in Tennessee, tested it for flavor, appearance, and fragrance. It did not test it for toxicity, because in 1937 the law did not require it to. By the time the bottles were recovered, 107 people had died, many of them children, and the public reaction produced the Federal Food, Drug, and Cosmetic Act of 1938, which required a manufacturer to prove a drug safe before selling it, and which gave inspectors the right to walk into a factory and look at the records.

Twenty-four years later the lesson was taught a second time, in a different key. Thalidomide had been sold in Europe from the late 1950s as a sedative and as a treatment for morning sickness, and it caused severe birth defects in thousands of children. The United States was spared the worst of it, largely because a medical officer at the Food and Drug Administration, Frances Kelsey, kept asking the manufacturer for more data and would not approve the application. In 1961 the drug was withdrawn in Germany, and in 1962 the American Congress passed the Kefauver-Harris amendment, which required proof of efficacy as well as safety, and informed consent from patients in clinical trials.

Regulation, in this industry, is the memory of a disaster. The master batch record, the deviation, the hold, the signature with a name and a timestamp, the rule that a record cannot be edited without leaving a trace of the edit: none of these exist because somebody in a committee liked documentation. They exist because a hundred and seven people died of a solvent that tasted fine, and because a sedative that passed every test its era knew how to run damaged children who had not been born when it was approved.

The plant at Latina runs on that memory. The validated range of 58 to 62 degrees is not a preference; it is the residue of studies that established where the molecule is stable and where it begins to degrade, and the band is narrow because the studies were honest about the edges. The eleven minutes matter because the record of them will outlive everybody in the building, and because the question an inspector asks is not *did you have an excursion* --- every plant has excursions --- but *what did you do when you had one, and who decided, and where is the paper*.

At 07:15 Rinaldi sat at his desk with the draft on the screen. He read the impact assessment twice, changed one sentence about the sampling interval, and signed. The signature is an electronic one, with a name, a role, a timestamp, and a hash, and it is the only thing in the whole night that the law regards as a decision. Everything before it was preparation. The agent had done the preparation in four hours and forty-six minutes, most of it in the first ninety seconds, and the man had done the decision in eleven minutes, which is the correct division of labor and the one the industry has been trying to reach for thirty years without ever quite saying so.

The batch went back to crystallization at 09:00. The downstream batch that had been scheduled for noon took the reactor at nine, which meant the campaign did not slip, which meant the customer in Germany did not hear about any of it. The deviation was closed eleven days later with a root cause that had nothing to do with the reactor: a fouled jacket valve that had been slow to modulate since the maintenance window in March, and that a technician found because the trend had a shoulder in it, and because the agent had written the shoulder down.

A batch is measured in kilograms, and a bad one is a weight you either reprocess or destroy. A machine is measured in months: a contract, a delivery date, a penalty clause, and a customer who is waiting for something that has never been built before.

Four hundred kilometers north of Latina, in Bologna, a company called Bertolini Impianti is building one packaging machine for €9.4 million, and it has ninety days to do it, and a foundry in Modena is about to be late.
