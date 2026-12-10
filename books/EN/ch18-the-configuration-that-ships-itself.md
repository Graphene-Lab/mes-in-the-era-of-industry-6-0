# Chapter 18 --- The Configuration That Ships Itself

The line at Elmec is already running at 6:55 on a Wednesday morning, and the first four units on it are not the same product.

They look the same from the door. A power controller is a grey box the size of a shoebox with a terminal block on one end and a fan at the other, and at six meters nobody could tell one from another. Up close they are four different things. Unit one has a 48-volt module and a keyed connector for a German customer's harness. Unit two is the same board with a 24-volt module and a different keying, for a machine builder in Vicenza. Unit three has the potted enclosure for a rail application, which is why it takes longer to build and why it cannot be opened. Unit four is a variant that was introduced in March and will be withdrawn in September, because the customer's product it goes into has a life cycle of eighteen months and this is the second half of it.

Nadia Corrà runs operations at Elmec, and at this hour she is standing at the kitting end with a printout of the day's sequence and a cup of coffee she will not finish. The sequence is the most important document on the line, more important than any work instruction, because the line is mixed-model and the order of the units determines whether it flows or stumbles. The rail unit takes forty seconds longer than the German one. It also needs a different test fixture, and the fixture change takes ninety seconds. If three rail units come in a row, the line starves at the test station and the buffer fills at the front. If they are spaced, the ninety seconds is absorbed by the units around them and nobody notices.

The week's sequence is 312 units, four variants, three customers; today's slice of it is 104, and it was built by the agent at 5:40 from the order book and the component stock. Corrà checks it against the fixture plan on the wall, finds it right, and signs the top of the printout with a pen, which is a ritual she keeps because the line supervisor likes to see a signature on paper even though the sequence is on the screen.

At 14:12, unit SN-8842 fails the final test, and Elisa Marchetti, who has been running the test station for four years, takes about nine seconds to see why.

## One Product, Four Products

Assemble-to-order is the form of production that the electronics industry invented and then exported to everything else, and its logic is worth stating plainly because it is the logic of most of the goods in a modern house.

The company does not build to a forecast of finished goods, because a finished controller for a German customer is worthless to a rail customer. It builds modules to stock, and it assembles the finished unit when the order arrives, from a configuration that the customer chose. The configuration is a short list: voltage, connector keying, enclosure, coating, firmware version, label. Four variants in the current book, and the number could be forty if the sales department had its way, and the reason it is four is that every variant costs something in setup, in test fixtures, in training, and in the risk that a unit gets the wrong one.

The configuration lives in the ERP, as a set of options attached to an order line. The line does not read the ERP. The line reads a work instruction, and the work instruction has to be the configuration translated into what a person does with their hands: this connector, this torque, this firmware, this test, this label. The translation is where configure-to-order plants live or die. If the instruction says keying A and the bin contains keying B, the unit will be built correctly to the wrong specification, and it will pass every test that does not check the keying, and it will fail at the customer's harness, six weeks later, in a way that costs a recall.

![Diagram](../../assets/diagrams/d18-variant-config.svg)

The second thing that makes this form of production different is the genealogy. In a glassworks, traceability at the level of the batch is enough. In a controller, the customer's auditor will ask which power module went into serial number 8842, and the answer has to be a serial number, not a lot, because the modules are serialized by the supplier and the supplier's recall, when it comes, is specified in serial numbers. So every unit carries a record: the board's serial, the module's serial, the connector lot, the firmware version, the test results, the operator, the date. That record is the product's memory, and it is the only thing standing between a bad component and a recall of everything.

The third thing is change. The product lives eighteen months. In that time the board goes through three revisions, the firmware through five, the connector through two, and the customer changes a label twice. Every change is an ECN, and every ECN has an effectivity: from this serial number forward, or from this date, or when the old stock runs out. The line has to build the old version and the new version in the same shift, sometimes in the same hour, and the instruction on the screen has to be right for the unit in front of the operator, not for the unit that was there ten minutes ago.

The quality rule is part of the configuration, which is the part that the drawings never show. The German variant is tested at 1,500 volts and inspected for the keying of the connector. The rail variant gets the same test plus a vibration sweep and an X-ray check for voids in the potting, at three points per unit. The Vicenza variant skips the vibration and adds a four-hour burn-in, because the machine it goes into runs hot. A unit tested to the wrong rule is not a unit with a defect. It is a unit with a missing proof, and the missing proof is what an auditor finds six months later, on a record that says the test was done, because the test that was done was the wrong one.

And the fourth thing is the balance. A mixed-model line is balanced across the sequence, not within the unit. One hundred and four units in a shift of seven and a half hours is one every four minutes and twenty seconds, and that is the takt. But the variants do not cost the same number of seconds: the rail unit takes forty longer than the German one, and its fixture change takes ninety more. Put three rail units in a row and the line eats the slack of the units around them; spread them and the average holds. This is a scheduling problem, not a work-study problem, and it is the reason the sequence printout at Elmec has a signature on it.

## The Wrong Keying

Unit SN-8842 is a rail variant, and the harness will not seat. Marchetti pushes it once, looks at the connector, and looks again, because the connector is the wrong shape. Not broken: wrong. The keying on the housing is a pair of molded ridges that only let the correct plug in, and the ridges on this unit are in the position that belongs to the German variant.

She takes the unit off the fixture and walks it to the kitting end, where the reel of connectors is still on the shelf with its label facing out. The label says CN-5518, keying B, 312 pieces, received this morning at 06:40. The work instruction for the rail variant says keying A. The bin on the shelf is in the position where keying A lives, and it has been there since 06:40, and it has been feeding the line since 07:10.

Corrà is at the test station in ninety seconds, because Marchetti called her on the internal line and said four words: "Wrong keying. Whole reel."

"Stop the line," Corrà says.

The line supervisor stops the line. The conveyor runs on for a few seconds with nothing on it and then stops, and the sound of a stopped line in an electronics plant is the sound of a dozen people breathing and one fan.

"Where are the shipments?"

"Two on the dock," the supervisor says. "Vicenza and the German one. The rail one goes Friday."

"Nobody touches them."

At 14:13 the agent is already working, and what it does in the next twenty-five minutes is the reason this chapter exists.

The first thing is the trace. The reel CN-5518 arrived at 06:40 and was kitted at 06:55, and every unit that has used a connector from it, or is kitted to use one, is linked to the lot by a genealogy record that is written at the moment of assembly and not at the moment of shipment. The agent walks the link in both directions: from the lot to the units, from the units to the orders, from the orders to the customers, and from the units to the two pallets on the dock. It takes eleven minutes, and it produces a list of 312 units: 210 that have not yet reached the assembly station and can be re-kitted from stock, 40 that are built and can be reworked, and 62 that are potted in the rail enclosure and cannot be opened without destroying them.

The second thing is the stop. At 14:14 the two shipments on the dock are held, and the shipping system refuses to print the delivery notes, and a message goes to the warehouse manager's phone, because a hold that exists only in a database is a hold that a forklift driver can undo by being helpful.

Renzo, who runs the warehouse, is at the dock door at 14:16 with the delivery notes in his hand and an expression that Corrà has seen before, which is the expression of a man whose truck is booked for four o'clock and who has been told that the truck is not going.

"Two hours," he says. "I can hold them two hours."

"You can hold them until quality releases them."

"And if quality is at lunch?"

"Then they wait for quality to finish lunch."

The third thing is the substitution. There is stock of the correct connector, lot CN-5502, enough for 210 units, and the agent re-kits the line from it and re-sequences the day so that the units already built come back through the test station first, because the test is what proves the substitution, and the customer's date depends on the test, not on the build.

The fourth thing is the telephone. Three customers are called between 14:26 and 14:31, and none of them is told a story. The German customer is told that two pallets are held, that the units will be re-tested and shipped on Friday instead of Thursday, and that the fault is a connector that will not mate with their harness, which is the fault they would have found in their incoming inspection. The customer in Vicenza is told the same, with a date. The rail customer is told that 62 units are scrap and will be rebuilt, and that the date moves by four days, and that the rebuild is already on the line.

The fifth thing is the document. At 14:38 the work instruction for the rail variant goes to revision D, with the keying called out in a box instead of a line of text, and the receiving check for connectors gains a step: keying verified against the work instruction at goods-in, by photograph, before the reel goes on the shelf. That step is the one that would have prevented the whole afternoon, and it is the only part of the response that will still matter in a year.

## What the Trace Would Have Taken

A traditional MES would have caught the defect, and it would have caught it in the right place.

At 14:12 the failed unit would have been recorded against the test station, with a defect code, and the unit would have gone to a quarantine area with a red tag. The MES would have known that SN-8842 failed, and it would have known the test that failed, and it would have produced a non-conformance record with the serial number and the code. That is the correct behavior, and it is the behavior the plant paid for.

What it would not have known is the extent. The question at 14:13 is not *what is wrong with this unit*; it is *which other units have the same connector*, and that question requires a link from a component lot to a serial number, and the link has to exist for every unit, and it has to be queryable in the direction of the lot. In a plant where the genealogy lives in the MES for the board and in a spreadsheet for the connector and in another spreadsheet for the enclosure, the question is answered by three people opening three files and matching them by hand, and the answer arrives in three days, and by then the pallets have shipped.

So the traditional sequence is this. The line stops, the supervisor calls the warehouse, the warehouse says the pallets went out at 14:05, the quality manager opens the recall procedure, and the company spends the next three days reconstructing which of the 312 units have the wrong connector, while the customers install them. The recall costs €28,000 in freight and credit notes, and it costs something that does not appear in the accounts, which is the sentence in the customer's supplier scorecard that says *containment: three days*.

Here is the log.

```
14:12:07  SN-8842 fails final test: connector will not seat, keying B, WI says A
14:13:20  lot CN-5518, 312 pieces, received 06:40; bin position A, label B
14:14:30  action: both shipments held; delivery notes blocked at print
14:24:10  genealogy closed: 312 units; 210 to re-kit, 40 rework, 62 scrap
14:25:02  action: line re-kitted from CN-5502; rework and rebuild sequenced
14:26:40  calls: three customers, 2 to 4 min each; dates restated in writing
14:38:15  WI-214 rev D issued; QR-88 rev C adds keying check at goods-in
```

Seven lines, and the third is the one that saved the €28,000. The rest is what a good plant does; the hold is what a good system does, because the hold is the decision that has to be taken in the four minutes between the discovery and the truck.

The objection is the one that comes from the warehouse, and it is practical. A system that can block a delivery note is a system that can stop the company's revenue, and the warehouse manager has been in this business for twenty years and has seen what happens when a software hold is wrong: a truck sits at the gate, the customer's line stops, and nobody can find the person who can release the hold.

The answer is that the hold is not the agent's to release, and it is not the warehouse manager's to override. It belongs to the quality manager, whose name is on the release, and the release is a signature, and the signature takes ninety seconds because the quality manager is in the building and has a phone. The hold is cheap because it is reversible in ninety seconds, and the recall is expensive because it is not reversible at all. That asymmetry is the same one as in the batch plant, in a different currency: a held pallet costs a day, and a shipped defect costs a customer.

## The Arithmetic of 312

The arithmetic of the afternoon is small, which is exactly why it is worth doing, because the small numbers are the ones a plant can afford to get right.

The exposure is 312 units at €210 each, which is €65,520 of product that might have to be replaced. That is the number that would have been at risk if the trace had taken three days, and the number is not the loss; it is the size of the question.

The loss, in the event, is the rework and the scrap. Forty units are reworked at about €55 each, which is €2,200, and 62 units are scrapped at the material cost of about €90 each, which is €5,580, except that the agent's number for the scrap is €3,100, because most of the 62 are recovered: the module, the heatsink, and the enclosure come off and go back to stock, and only the board and the connector are lost. So the afternoon costs the plant about €5,300 in rework and scrap, plus the overtime on Friday to rebuild the 62, which is inside the week's budget because the line was going to run Friday anyway.

The counterfactual is the recall. A recall of the shipped units costs €28,000 in freight and credit notes, and that is the optimistic version, because it assumes the customers have not installed the units yet. If they have, the number includes a technician, a production stop at the customer's plant, and the kind of conversation that changes a supplier relationship.

Eleven minutes of trace against three days. Five thousand euros against twenty-eight. That is the arithmetic, and it is not the arithmetic of a heroic decision. It is the arithmetic of a query that could be answered because the data had been kept in the right shape.

## A Machine with Options

The idea that a factory can assemble a product to a customer's configuration, from standard modules, at a price and a speed that a bespoke product could never match, is usually dated to a Tuesday in August 1981.

On 12 August 1981, IBM announced the Personal Computer, the model 5150. It was not the first personal computer and it was not the best one, but it was the first one that a large company stood behind, and it was built in a way that changed manufacturing. The machine was a standard box with a set of slots, and the customer chose the memory, the disk drives, the display, and the adapter cards, and the factory assembled the chosen combination from modules that were made in volume. The options were few by modern standards, and the idea was enormous: the product was a platform, and the configuration was the order.

Three years later, in 1984, a student in Texas started a company that sold computers assembled after the order arrived, and the model spread until it became the default way to buy a machine. Dell's insight was not the computer. It was the sequence: hold the modules, take the order, build the unit, ship it, and let the customer's configuration be the only inventory you carry. It is the same insight as the one at Elmec, and it has the same weakness, which is that a plant that builds after the order has no finished-goods buffer to hide behind when a component is wrong. The buffer is the information.

Elmec's controller is a 5150 in a grey box. The modules are standard, the configuration is the order, and the plant has no warehouse of finished units to fall back on, because a finished unit for the German customer is a dead unit for the rail customer. What it has instead is a genealogy, a work instruction that changes with the serial number, and a quality rule that is different for each variant, because the rail variant's test includes a vibration step that the German one does not need.

At 16:40 the line is running again, and the sequence has been rebuilt around the 210 re-kitted units and the 40 that came back through the test station. Corrà signs a second printout, and Marchetti runs the first rail unit through the fixture, and the harness seats with a click that everybody in the room hears. The two pallets on the dock are still there, and they will be there until Friday, and the German customer has the date in writing.

Electronics can be reworked. A connector comes off a board, a board goes into a bin, a unit is rebuilt on Friday, and the loss is a number in a report and a lesson in a work instruction.

A bottle of water cannot be reworked. If something is wrong inside a sealed bottle on a pallet in a supermarket in Trentino, there is no rework, no substitution, and no Friday. There is a recall, and a camera crew, and a telephone that does not stop ringing.
