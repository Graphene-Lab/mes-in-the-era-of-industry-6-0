# Chapter 6 --- Execute or Decide

A plant that makes plastic caps for bottles is a warm, loud place at 2:40 in the morning, with the lights down. The presses run in a row, each one closing on its mold with a thud that you feel in the floor before you hear it, and the air smells of hot polypropylene and the faint sweetness of the granulate in the hoppers. A cap takes about four seconds to be born. Forty-eight of them are born at once, in a mold the size of a suitcase, and they fall into a box with a sound like hail.

At 2:40 the screen on press twelve shows a red cell. The cell is labeled *cycle drift*, and it means that the time between mold close and mold open has been creeping up for about twenty minutes, which means the melt is thickening, which means the thread on the cap is being formed at a pressure the process does not like. The operator on the floor is named Gabriele, he is twenty-nine, he has three presses to watch, and he has seen this cell before. He looks at it, looks at the box filling with caps, and does the thing the plant has taught him to do: he walks to the end of the row to find the shift leader.

The shift leader is named Elisa. She is on the telephone with the warehouse, because a truck arrived at the wrong gate, and by the time Gabriele finds her and explains, and she comes back down the row to look at the trend, eleven minutes have passed. They look at the screen together. The trend is still climbing. Elisa does the arithmetic that the screen cannot do: the mold change is at five, the order is due Thursday, stopping the press for a check costs about forty minutes, and the drift might close itself, as it did in September. They decide to keep running and check the caps at the end of the shift.

At seven, the quality check finds that nine hundred caps have a thread diameter at the bottom of the tolerance band. They are not scrap, exactly. They are a batch that a customer might reject, and the plant will spend the morning deciding whether to ship them with a concession note. Elisa writes the episode in the shift book, in three lines, and the three lines are the only trace it will leave.

Two hundred kilometers away, in the same group, a plant with the same presses, the same molds, and the same MES is running the same product on the same night. At 2:41 its press twelve shows the same red cell, because the data model is the same and the trend is the same. And at 2:41 the agent reduces the cycle by three percent, which lowers the melt pressure at the gate, and holds that setting for eleven minutes, and watches the trend flatten, and at 2:58 it writes a note for the shift leader who arrives at six: press twelve, cycle drift, corrected by slowing three percent, forty caps to the concession bin, order 4471 still on Thursday.

Nobody is woken. Nothing dramatic happens. The difference between the two plants is nine hundred caps and a morning of argument, and it is not a difference in intelligence, because both systems saw the same thing at the same moment. It is a difference in where the seeing and the doing were located.

## Five Rungs

The vocabulary for this difference comes from cars, and it is worth borrowing carefully because it is the clearest taxonomy anyone has built for the problem.

In 2014 an engineering society, SAE International, published a standard that classified driving automation into six levels, from zero, where the human does everything, to five, where the vehicle does everything everywhere. The levels were revised in 2021 and the details have been argued over ever since, but the shape of the ladder is now common property. What matters about it is not the cars. It is that the industry accepted a definition of autonomy in which the question is not *how much can the machine do* but *who is responsible when it does it*.

The same ladder, with the pedals removed, describes a factory.

At level zero, the system executes. It receives a route and follows it: this order, this machine, this sequence, this standard time. This is the traditional MES, and it is not a criticism. Executing a route correctly, at the scale of a plant, is a genuine achievement, and the systems that do it are the reason a modern factory can promise a delivery date at all.

At level one, the system recommends. It watches the plant and proposes: run 8120 before 8121, because the die is late. A person accepts or refuses. Most of the analytics sold to industry in the last decade lives here, and it is a frustrating place to live, because a recommendation that arrives at the wrong moment is worse than no recommendation at all.

At level two, the system decides and reports. It acts inside a narrow, well-understood domain, and it tells a person what it did afterward. The correction at 2:41 in the second plant is level two: a small action, taken without asking, reported before the shift leader has her coat off.

At level three, the system decides inside an envelope, and the envelope is negotiated in advance. It can act across a wider range of situations, including ones nobody anticipated, as long as the action stays inside the limits: this much money, this much time, this much risk to a customer promise, nothing that touches safety. Outside the limits it stops and asks. The person is not in the loop; the person is on the loop, watching the loop rather than turning it.

At level four, the system owns the outcome. It runs a process end to end, including the exceptions, and it is measured on the result rather than the compliance. A person can still revoke it, and the revocation is the point: authority that can be taken away is different from authority that cannot.

![Diagram](../../assets/diagrams/d06-autonomy-ladder.svg)

I have put the ladder in the book because it makes an uncomfortable fact visible. Most factories that describe themselves as automated are at level zero or level one, and the ones at level two are usually at level two in a single function, such as an alarm, while the rest of the plant runs at zero. The rungs are not a maturity model, in which everyone is expected to climb to the top. They are a description of where the authority sits, and different processes deserve different answers. A furnace should probably never be at level four. A report generator has no reason to be at level one.

## The Envelope

The envelope is the most important document in an agent-run factory, and it is not a software setting. It is a page, or a set of pages, that a plant manager signs, and it says four things.

It says what the agent may do without asking. At the caps plant, that is: adjust a cycle time by up to five percent, adjust a hold time by up to ten percent, scrap up to two hundred pieces without a second signature, resequence work orders within the same week if no customer promise is affected, and send a standard document to a customer.

It says what the agent may do and must report. That is: any adjustment between five and eight percent, any scrap between two hundred and one thousand pieces, any resequencing that touches a promise inside a fourteen-day window. These actions happen, and then a person reads them, and the reading is not optional.

It says what requires a second key. That is: any change to a customer's delivery date, any purchase above two thousand euros, any deviation from a validated process in a regulated product, any action that affects a batch already released to the warehouse. A second key means a person, named, with the authority to say yes, and the record shows both names.

And it says what is forbidden, absolutely, in any circumstance. That is: overriding a safety interlock, disabling a guard, running a machine outside its validated operating limits, releasing a batch that has failed a specification, and acting on a person's medical or personal data. The forbidden list is short, and it is short on purpose. A long list of prohibitions is a sign that nobody has thought about the envelope; it is a way of avoiding the decision by forbidding everything.

The four dimensions of the envelope are money, time, safety, and the customer promise, and every clause is an answer to one of them. How much may it spend? How much time may it take, or give away? What may it do near a person? What may it do to a promise the company has made to someone outside?

Writing the envelope is hard, and it is hard in a way that is good for the company. It forces a management team to say, out loud, what it actually trusts its own shift leaders to do, which is a question most plants have never answered explicitly.

I sat in one of those meetings at the caps plant, in a room with a whiteboard and a coffee machine that had been asked to do too much. There were five people: the operations manager, the quality manager, and the three shift leaders, who had been pulled off nights for the afternoon and were not pleased about it. The question on the board was how much scrap the agent could accept without asking. The operations manager said two hundred pieces, because that was the number in the procedure. The first shift leader said fifty, because on his shift a bad mold was usually a bad mold and two hundred was a lot of caps. The second said five hundred, because stopping a press for a check cost forty minutes and he would rather lose five hundred caps than forty minutes of a Thursday. The third said nothing for a while, and then said that it depended on the customer, and that the procedure had never made that distinction.

The forty minutes that followed were worth more than the software. At the end of them the operations manager discovered that his three shift leaders had been operating with three different thresholds for years, that none of them matched the procedure, and that the difference had never appeared in any report because the reports counted scrap, not decisions. The envelope they signed that afternoon had a table in it with a customer column, and the table came from the shift leaders, not from the vendor.

## Ten Functions

The table is the argument of this chapter in compressed form. It compares what a traditional MES does with what an agent-run MES does, across the ten functions that occupy most of a plant's decision time. The right-hand column is not a promise about every plant. It is a description of what becomes possible when the system that knows is also the system that acts.

| Function | Traditional MES | Agent-run MES |
|---|---|---|
| Schedule | A finite-capacity plan, generated nightly or weekly, then frozen until the next run | A plan that is re-drawn when reality disagrees, with the cost of each change made explicit |
| Dispatch | Work orders queued to a station or printed for a tray | A sequence chosen against the line's live state, with the reason given to the operator |
| Quality | SPC charts, holds, deviation records, and a disposition meeting | Parameters correlated before the defect appears, a batch held early, evidence attached to the release |
| Maintenance | Work requests, a preventive calendar, and a backlog | A predicted intervention placed into the production plan, with the part ordered and the window reserved |
| Traceability | An as-built genealogy that answers a query with a list of lots | A reconstruction that answers a question in language and proposes the scope of a recall |
| Documents | Templates, printed records, and signatures collected afterward | The record, the certificate and the delivery note generated at the moment of the event, in the customer's format |
| ERP | A nightly exchange of orders and confirmations, reconciled the next morning | A loop closed per event, with differences reconciled and exceptions escalated with a recommendation |
| Voice | Nothing. A telephone on the desk, answered by whoever is nearest | Calls answered and placed, specifications read back, and the conversation recorded as an event |
| Analytics | Dashboards and reports that describe what happened | Questions answered in language, with the proposed action and its cost attached |
| Exceptions | An alarm, a person, a meeting, and a note in the shift book | Handled inside the envelope, or escalated outside it with a recommendation and a deadline |

Read the right-hand column from top to bottom and notice that it is not a list of features. It is a list of verbs: re-draw, choose, correlate, place, reconstruct, generate, close, answer, propose, handle. Each of them is something the plant already does, every day, by hand, at a speed that is set by how fast a person can walk.

## The Objection About the Machine

The objection is the one I hear most often, and it is usually said quietly, by somebody with thirty years in the plant, after the meeting has ended and the slides are off. *I don't want a machine deciding.*

I have learned not to argue with it, because it is not an argument about machines. It is a statement about trust, and trust is earned by evidence rather than by architecture. So let me try to answer it with evidence instead.

The first piece of evidence is that the factory already delegates. It delegates to a scheduler, who is a person following a rule that was written years ago by somebody who is no longer there. It delegates to a shift leader, who decides at 2:45 with incomplete information and a telephone in her hand. It delegates to a habit: the way we always run the mold change, the sequence we always use on Thursdays, the supplier we always call. None of these delegations is written down, none of them is auditable, and all of them are decisions that the plant has already handed to something other than the person who is nominally responsible.

The question is therefore not whether to delegate. It is whether the delegate can explain itself, be interrupted, and be held to account.

A habit cannot explain itself. A rule can explain itself only in the terms in which it was written, which are usually obsolete. A shift leader can explain herself, and this is precisely her value: she can tell you why she did it, she can be interrupted in the middle of doing it, and she can be held to account afterward. That is the standard the agent has to meet, and it is a higher standard than the one we apply to the schedule.

The second piece of evidence is about the alternative. When the system does not decide, the decision does not disappear. It moves to the person with the least information and the least time, which is usually the operator on the floor at 2:40 in the morning, who is now making a judgment about melt pressure with three presses to watch and no record of what happened the last time. That is not a safer arrangement. It is an arrangement in which the risk is real and the record is missing.

And the third piece is the envelope itself. A machine that decides inside limits a plant manager wrote, with a log a person can read, and a switch a person can throw, is not the same kind of thing as a machine that decides. It is closer to a new employee with a probation period and a clear job description. The fear that the objection expresses is a fear of unaccountable authority. The answer is not to withhold authority. It is to make it accountable, which is a thing we know how to do, because we do it with people.

There is a real risk on the other side, and I want to name it because it is the one the objection is actually pointing at. Lisanne Bainbridge described it in 1983: the more a system automates, the more the human being is left with the residual, the rare, the hardest case, and the less practice they have at it. A plant that puts its agent at level three and its people at level zero has not solved the problem. It has moved the difficulty to the one moment when a person is needed most. The answer, which the previous chapter argued at length, is that the human being keeps the envelope and the exception, and is given the rehearsal and the explanation that keep the skill alive. The agent takes the loop. The person takes the boundary.

## The Witness and the Supervisor

There is a sentence I have used in every meeting about this subject for three years, and I will put it here because it is the shortest version of the argument.

The traditional MES is a witness. The agent is a supervisor.

A witness is valuable and blameless. It saw what happened, it can be called to testify, and nobody expects it to have intervened. When a batch is recalled, the MES can tell you which lots are affected, and that is a genuine good, and it is the good that the last thirty years of manufacturing software was built to deliver. But a witness cannot be blamed for what it saw. If the plant ran the wrong sequence and shipped the wrong caps, the MES will produce a perfect record of the mistake, and the record will be used in the meeting where somebody else is blamed.

A supervisor is a different role. A supervisor notices, decides, acts, and explains. A supervisor can be interrupted, can be overruled, and can be wrong. When the shift goes badly, the supervisor is in the room where the question is asked, and the answer is expected to be specific: what did you see, what did you do, why, and what would you do differently. That is an uncomfortable role, and it is the role that the factory has always given to a person, and it is the role that a system can now hold, badly at first and then better, provided the envelope is written and the log is kept.

The move from witness to supervisor is the whole of Industry 6.0, and it is smaller and larger than it sounds. Smaller, because nothing about the plant changes: the presses, the molds, the caps, the customers are all the same. Larger, because the question *who decided this* finally has an answer that is not a shrug, and the answer comes with a time, a reason, and a name.

At the plant in Lombardy, the note that the agent left for the shift leader at six o'clock was eleven lines long. It said what it had seen, what it had done, what it had not done, and what it wanted her to check. She read it in about a minute, initialed it, and went to look at press twelve. That is not a revolution. It is a Tuesday, and it is the first Tuesday in thirty years on which the plant knew at 2:41 and acted at 2:41, and the record of both survived until morning.

To judge a supervisor, you have to see the body: the hands, the memory, the voice, the paper it produces, the way it talks to the ERP. Part II opens that body, piece by piece, beginning with the room where its data lives, which is not a room anyone visits.
