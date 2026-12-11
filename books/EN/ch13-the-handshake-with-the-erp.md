# Chapter 13 --- The Handshake with the ERP

Paolo Valli is standing at the screen in the office above the shop at Officine Valli, in Brescia, with a cup of coffee in one hand and a printout in the other. It is 7:10 on a Monday in November, and he is doing the thing that owners of job shops do on Monday mornings: reconciling the stories that do not agree.

The first story is in Odoo. There are nine open manufacturing orders, three of them for the same customer, a builder of industrial ovens in Parma. The second story is on the printout, which is a picking list from Friday afternoon, and it says that the bearing housing for job 4471 was received and put away. The third story is on the shelf, where there are twelve bearing housings and the picking list says forty, and the discrepancy is not a mystery: the receipt was booked on Friday at 16:40, when the truck arrived, and the material was still on the pallet by the door because the forklift driver had gone home.

Into this, a fourth story arrives by email at 7:12. The customer in Parma has moved a delivery date forward by a week, because a line in their own plant has been delayed and they need the skid earlier than they thought. The email is polite and it is not a request.

And a fifth story is in Odoo already, entered on Friday by the maintenance technician: the five-axis machining center is booked for a spindle service on Thursday from eight until two.

Five stories, none of them false, and one man with a cup of coffee. This is the ordinary condition of the boundary between the ERP and the plant, and it has been the ordinary condition since the first MRP system printed its first exception report in the 1970s.

The agent reads all five in about four seconds, because four of them are in the same database and the fifth is an email that has been parsed into a change request. Then it does the thing that a person does with a whiteboard and a telephone, and it does it in a form that Paolo can check.

It proposes a new sequence. Job 4471 moves to Wednesday, which is possible because the bearing housings can be put away by nine and the 5-axis is free until Thursday. Job 4468, which was going to run on the 5-axis on Thursday morning, moves to the 3-axis, because its tolerance allows it and the setup is already loaded. Job 4473, which is the one the customer in Parma did not ask about, slips by two days, and the agent says so explicitly, with the customer's name and the penalty clause, because a proposal that hides its cost is not a proposal.

Then it does something that I have come to think of as the mark of a system that has been properly built. It says what it cannot decide. The slip on 4473 touches a promise inside the fourteen-day window, and the envelope at Officine Valli says that a promise inside fourteen days belongs to Paolo. So the agent proposes, prices the slip at four hundred euros of goodwill and a phone call, and waits.

Paolo reads the proposal for about ninety seconds. He accepts the first two moves, rejects the third, and types a reason: the customer on 4473 is the one who pays in thirty days and never complains, and Paolo would rather absorb two days of overtime than make that call. The rejection is recorded with his name and his reason, and the next time the agent sees a similar conflict it will know that this customer is worth protecting.

That is the handshake. Not a pipe, not a nightly batch, not an interface specification in a binder. A proposal, a cost, a decision, and a record.

## What Odoo Actually Has

The ERP in this scene is Odoo, which was founded in 2005 by Fabien Pinckaers, started life under another name, and has spent twenty years becoming the ERP that small and medium manufacturers actually install. It is open source in its community edition and modular in a way that matters for this chapter: the manufacturing functions are not one monolith but a set of apps that can be installed together or separately.

The core is the Manufacturing app, and it is organized around the objects a shop actually uses. A manufacturing order is the instruction to make a quantity of a product by a date, and it is the unit that everything else hangs from. A bill of materials is the list of components and operations that the order consumes, and Odoo supports them at several levels, including kits that are assembled at delivery rather than in the shop. A work center is a resource with a capacity and a cost, and a work order is one operation of a manufacturing order assigned to a work center, with a duration and a sequence. The Shop Floor app is the tablet view of those work orders, where an operator registers a start, a pause, a quantity, and a scrap, and where the time tracking happens. The Master Production Schedule is the coarse plan that sits above the orders and answers the question of how much of what, in which week.

Around the core, four more apps matter here. Quality has control points, quality checks, and quality alerts: a control point is a step in the process where a check must happen, a check is the measurement, and an alert is what the system does when the measurement fails. Maintenance keeps the preventive plan and the requests, which is where the Thursday spindle service came from. PLM keeps the engineering side, with engineering change orders that connect a revision of a drawing to the product and the bill of materials. And Barcode is the app that turns a handheld scanner into an interface, which in a job shop is often the difference between a record that exists and a record that is written on a card at the end of the shift.

Two more things belong on this list, and one of them is a small joke that Odoo plays on the entire industry. The first is the IoT box, a small device that connects machines and scales to Odoo, and which Odoo's own documentation files under the heading MES. That is not a claim that Odoo is a manufacturing execution system in the sense of this book. It is an admission that the boundary is where the work is, and that a company selling an ERP will eventually be asked to reach the machine, and will reach it with a box.

The second is that all of this is one database, and that is the fact that makes the handshake possible. The order, the bill of materials, the work center, the maintenance window, the stock, the cost, and the customer are in the same tables, and the plant's events can be joined to them without an integration project. When the agent proposes to move job 4471 to Wednesday, it is not reconciling two systems. It is reading one system and one shelf.

## Down and Up

The interface between the ERP and the plant has a vocabulary, and the vocabulary is older than most of the software that uses it.

ISA-95, published in 2000 and standardized internationally as IEC 62264, defines the objects that cross the boundary between Level 3, where manufacturing operations live, and Level 4, where the enterprise lives. A production order goes down. A production schedule goes down. A production performance comes up, with the quantities, the times, the consumptions, the scrap, and the quality results. A material lot goes down as a promise and comes up as a fact. The standard is dry and it is worth reading, because it settles arguments that otherwise recur every six months: an order is not a schedule, a consumption is not a scrap, and a work order is not a work center.

There is an XML form of that vocabulary, called B2MML, maintained by MESA International, which encodes the ISA-95 objects as schemas so that two systems can exchange an order without a meeting. Most modern integrations do not use B2MML directly; they use a REST API and JSON, and the vocabulary survives in the field names. What matters is not the envelope. It is that both sides agree on what an order is and when it stops being one.

Downward, the traffic is small and it is mostly intent: orders, quantities, dates, priorities, the bill of materials, the routing, the customer's specification, the cost standard. Upward, the traffic is large and it is mostly evidence: what was consumed, what was produced, what was scrapped, when the machine stopped, which operator was logged in, which parameters were recorded, which check passed or failed, and what it all cost.

The mechanism that carries it is an API, and the way the agent uses that API is the part of this chapter I would put in front of an auditor.

The agent does not write to the database. It has no SQL connection, no credentials for the database server, and no ability to insert a row. It authenticates as a named user --- a user created for it, with a name that says what it is, and a set of access rights that a person granted deliberately --- and it presents a token on every call. In a deployment where Odoo is fronted by an API gateway, that token is a JWT, a JSON Web Token, signed by the gateway and short-lived, so that a stolen token expires in minutes. In a deployment where the agent talks to Odoo directly, the token is the API key that Odoo issues for that user in its recent versions, presented as a bearer token on each request. Either way the effect is the same: every call arrives at Odoo as a request from a user, and Odoo applies the rules that the company has written for that user.

That last sentence is the whole argument, and it deserves to be unpacked. When the agent registers a consumption of forty bearing housings against job 4471, Odoo does what it does for a human being who registers the same consumption. It checks that the user may write to that order. It checks that the location has the stock. It creates the stock move, updates the valuation, and writes the accounting entry if the company is configured to do so. It applies the multi-company rules if the group has more than one legal entity. And it writes a line in the audit trail with the user's name and the time.

A direct database write does none of that. It sets a number in a column, and the number is now true in the database and false everywhere else: the stock is wrong, the valuation is wrong, the accounting entry does not exist, and the audit trail says that something changed, if it says anything at all. I have seen a plant where an integration wrote consumptions directly for two years, and the year-end inventory was off by an amount that took three people six weeks to find, and the cause was a rounding rule that Odoo applies and the integration did not.

![Diagram](../../assets/diagrams/d13-erp-boundary.svg)

## The Parts That Can Be Replaced

The handshake is not one program. It is a set of services with one contract each: the API gateway that authenticates the agent, the historian that answers what the plant measured, the document engine that turns an order into a PDF, the voice bridge that turns a call into a transcript, the Odoo instance that owns the transaction. Each of them can be replaced without rewriting the others, and that is what composability means in practice. It is also why the word microservice is not a fashion in this chapter: a service is small enough to be understood, replaced and tested by one person, and the contract between two services is the only thing that has to stay stable.

Interoperability is the same idea seen from the outside. The plant does not buy one monolith and adapt to it; it keeps Odoo for the money, the historian for the process, the document engine for the law, and it asks the agent to compose them. The composition is the product. The services are the parts.

## The Three Owners

The boundary disputes are always the same three, and the table is the shortest way to settle them.

| Object | The ERP owns | The MES owns | The agent owns |
|---|---|---|---|
| Order | The commercial promise: quantity, price, date, customer, terms | The routing and the operations that will satisfy it | The choice of which order runs next when two cannot both |
| Consumption | The stock move, the valuation, the cost | The material actually taken, by lot, at the machine | The substitution when the specified lot is not there |
| Scrap | The financial consequence and the credit note | The event, the reason code, the quantity, the evidence | The decision to stop, rework, or accept, inside the envelope |
| Schedule | The date the customer was promised | The sequence that can be executed this week | The re-drawing when reality disagrees |
| Quality | The specification and the release | The measurement and the deviation record | The hold, when a parameter leaves the band |
| Cost | The standard, the actual, the variance | The hours, the consumptions, the downtime | The trade-off between two costs, priced |
| Record | Retention and the legal entity | The as-built genealogy | The assembly of the document and the request for a signature |

Read the three columns from left to right and the rule appears without being stated. The ERP owns the transaction. The MES owns the event. The agent owns the decision between them.

A transaction is a thing that has a financial consequence and a legal identity: an order, an invoice, a stock move, a payment. It belongs in the ERP because the ERP is where the money is counted and where the auditor looks, and because a transaction that exists in two systems is a transaction that will eventually be counted twice.

An event is a thing that happened at a place and a time: a machine started, a batch was charged, a check failed, a pallet was wrapped. It belongs in the MES because the MES is where the plant's clock is, and because the resolution of the event is finer than the resolution of the transaction. The ERP does not need to know that the furnace drifted for nine minutes. It needs to know that the order was completed on Friday and cost what it cost.

A decision is a thing that has a reason: run this before that, hold this batch, call this customer, substitute this lot. It belongs to the agent, because the agent is the only one of the three that can see the transaction, the event, and the reason at the same time, and because a decision that is not recorded anywhere is a decision that will be made again, worse, by somebody who does not know it was made before.

The disputes dissolve when you ask which of the three a given object is. The schedule is the classic case. The ERP owns the date, because the date is a promise with a price attached. The MES owns the sequence, because the sequence depends on a setup, a tool, and a machine that the ERP has never seen. The agent owns the re-drawing, because the re-drawing is a decision that trades one against the other, and the trade has to be made by something that can see both sides and explain itself afterward. A plant that lets the ERP own the sequence gets a plan that is commercially correct and physically impossible. A plant that lets the MES own the date gets a promise that the shop floor made to itself.

## The Objection About the Clerk

The objection is the one I get from every integration architect, and it is delivered with the particular weariness of a person who has been asked to make two systems talk for twenty years.

*If the agent acts as a user through an API, you have built the most expensive data-entry clerk in history. It types at the speed of a REST endpoint. It cannot do anything a person with a login could not do. And when the API does not have the endpoint you need --- and it never does --- you will spend three months writing a module to add one. Why not write to the database and be done?*

The first half is true and it is not an insult. A clerk is exactly what the agent is at the boundary, and a good clerk is worth a great deal. The value is not in the typing. It is in the fact that the typing happens at the moment of the event, with the evidence attached, in the right order, without being forgotten on a Friday afternoon.

The second half is where the objection becomes useful. The API is slower than a database write, and it is narrower, and sometimes it is missing the one call you need. That is a real cost, and the answer is not to bypass it. The answer is that the missing endpoint is a decision the vendor has not made yet, and the way to get it is a module, a controller, or a conversation with the vendor, all of which leave the rules intact. A bypass leaves the rules behind, and the rules are the company.

There is a third thing to say, and it is about accountability. When the agent writes through the API, the audit trail says that a named user did a named thing at a named time. When an integration writes to the database, the audit trail says that a process ran, and the process has no name that a court will accept. A factory that cannot say who changed the stock figure has not automated anything. It has removed a person from a record.

The honest limit is this: an agent with a user account is a user, and a user can be given too much. The discipline is to create the account with the minimum rights the tools need, to review those rights when the tools change, and to treat the account's password as a secret with a rotation date, which is the same discipline a company applies to a human administrator and applies less reliably to a robot. The envelope from an earlier chapter has a line for this: what the agent may do without asking. The access rights are the technical form of that line, and they should be written by the same person who wrote the envelope.

## The Boundary as a Contract

An integration, in the end, is a contract, and a contract has three parts.

It has a vocabulary: the words both sides use for the objects that cross, defined once, with a unit and a direction. Order, operation, consumption, scrap, cost, lot, release. A contract whose vocabulary is ambiguous is a contract that will be litigated, and the litigation is called a reconciliation meeting.

It has a clock: the moment at which each side is authoritative. The ERP is authoritative for the date until the MES reports a completion; after that, the MES is authoritative for what was made, and the ERP is authoritative for what it cost. A contract without a clock produces two systems that are each right and disagree.

And it has an audit trail: a record of what crossed, when, in which direction, and on whose authority. Not a log file that rolls over in seven days. A record with the retention the regulation requires, joined to the order it belongs to, so that the question *why does this invoice say 23,760* can be answered by following the trail back to the delivery note and the batch record and the nine minutes in which the line was slowed.

Paolo accepts the plan at 7:31. The bearing housings are put away at 8:05, which is when the forklift driver arrives, and the agent notices the stock move and confirms that job 4471 can start on Wednesday. The customer in Parma gets a confirmation at 8:12, by email, with the new date. The Thursday spindle service stays where it was, and the 3-axis machine gets a job it was not expecting, and the setup is loaded on Tuesday afternoon because the agent moved it there.

None of this is dramatic. It is a Monday morning in a job shop with nine orders and five machines, and the difference between this Monday and the Mondays before it is that the five stories were reconciled in twenty-one minutes by a person with a cup of coffee, instead of two hours by a person with a whiteboard, and that the reason for the rejection on 4473 is written down and will be there the next time.

The anatomy is complete. The cloud holds the data, the tool gives the agent hands, the data has a shape, the loop runs at the speed of the plant, the voice reaches the people, the paper makes itself, and the ERP and the plant shake hands on a boundary that both of them can defend.

What remains is to see the whole body in motion, in ten factories, in ten forms of production, on ten mornings when the unexpected arrived. The first of them is a glassworks in the province of Bergamo, at 03:12, with a furnace that has begun to drift.
