# Chapter 11 --- The Voice on the Line

In January 1878, in New Haven, Connecticut, a company opened an exchange with a switchboard, a battery, and a printed list of subscribers that fit on one page. Before that winter, if you wanted to speak to a man in another building, you used a speaking tube: a brass pipe with a whistle at one end, running through a wall, and you shouted into it, and the sound arrived at the other end thinner and angrier than you intended. The tube had one advantage over everything that came after it. It needed no power, no number, and no agreement about protocol. It also had one disadvantage, which is that it connected two rooms and nothing else.

The exchange changed the shape of the problem. It moved the connection out of the wall and into a room with a person in it, and that person had a job that had never existed before: to hold in her head the map of who was where, and to join two of them with a cable. *Number, please.* For the first time in the history of industry, a factory could reach a supplier, a customer, and a branch office in the same hour, and the reaching happened in real time, which is to say it happened at the speed of the thing being discussed.

It took the factory about forty years to notice what it had. The telephone arrived in the office before it arrived on the floor, and it stayed in the office for most of the twentieth century, because the floor was loud and the work had hands in it. The instrument that changed the floor was not the telephone. It was the intercom, the pager, and eventually the radio, and all three of them are the same idea: a channel that does not require a hand.

## The Loudest Room in the Plant

At Acque Alpina, in Trentino, the bottling hall runs at seventy-eight decibels. That is not a dangerous noise --- a hundred and twenty would be a jet engine --- but it is the noise of a place where you have to lean in to be heard, and it never stops, and after twenty minutes you stop noticing it and start feeling it in your jaw.

The operator on the filler is named Samuele. He wears gloves, because the bottles come off the rinser wet, and a cap, because the plant is a food plant and the cap is not optional, and over his ears there are two kinds of protection depending on the day. He has a tablet, which the plant bought two years ago, and the tablet is in a plastic bag because the bag keeps the water out and the bag also makes the touchscreen useless, so the tablet lives on a bracket at chest height and he reads it and does not touch it.

I watched him work for half an hour. In that half hour he did four things that required information. He checked the fill level on three bottles, because the filler had been drifting for two days. He walked eleven meters to the case packer to look at a fault light. He wrote a number on a clipboard with a pencil he keeps behind his ear, inside the cap. And he answered a question from a colleague by pointing.

That is the ordinary interface of a modern factory, and it is a museum. Gloves defeat a touchscreen. A cap defeats a headset. Seventy-eight decibels defeats a conversation. The tablet in the bag is a device designed for an office, wrapped in plastic, mounted at chest height, in a room where nobody can touch it, and the clipboard is a technology that has not changed since the nineteenth century and works perfectly.

The only channel that is free in that room is the voice. Samuele can talk while his hands are full. He can hear while he is walking. He can ask a question without stopping, and the answer can arrive in his ear, and the whole exchange can take four seconds and leave his hands where they were. Every other interface costs him something: a glove off, a walk, a pen, a screen he cannot press.

This is why the telephone is not a legacy system in a factory. It is the only interface that survived the twentieth century without being redesigned, and it survived because it is the only one that fits a person who is working.

## A Transaction with a Human Face

On a Tuesday in March, at 6:52 in the morning, the telephone on the desk in the glass box beside line two at Vetreria Bosco rings. It is the hotel supplier in Verona, the one who ordered twenty-four thousand tumblers for Friday, and the call is the same call that opens this book, one year later.

The difference is who answers it.

The receptionist is at her desk, but the call does not reach her, because the number the customer dialed is the sales line, and the sales line has a rule: calls from numbers on the customer list are answered by the agent, and calls from anywhere else go to a person. The customer's number has been on the list since the plant started using the system, and the list is maintained by Chiara Ferrero, who adds a number when she decides that a customer is worth answering at six in the morning.

The agent picks up on the second ring. The first sentence is fixed and it is not negotiable: it says that this is the automated assistant of Vetreria Bosco, that the call is recorded, and that the caller can ask for a person at any moment. Then it asks how it can help.

The customer asks whether Friday is confirmed. The agent already knows who is calling, because the number is on the list, and it already knows what the customer's open orders are, because the order book is in the same cluster as the telephone. It says: order SO-8841, twenty-four thousand tumblers, the 280-milliliter size, in the six-pack carton, promised for Friday, and it is on time; the line is running the order now and the last check was at 03:22.

Then the customer asks something new. The hotel group is opening a second property in April, and they need two thousand more pieces, the same specification, in three weeks. The agent does three things at once. It checks the capacity of the line in the week requested, which it can do because the schedule and the furnace and the shift pattern are in the same place. It checks the contract, which has a band for additional quantity and a price for it. And it checks the customer's payment history, which is good, and the credit limit, which has room.

Then it reads the answer back, because reading back is the whole of the design. Two thousand pieces, same specification, six-pack carton, delivered the week of the fourteenth of April, at the contract price for additional quantity, with the same terms. Is that correct?

The customer says yes, and then says something that a form would not have captured: that the second property is a conversion of an old mill, and that the opening date has already slipped twice, and that if the glasses arrive early they will sit in a corridor. The agent records that as a note against the order, because a note is a thing a scheduler can read, and it says that it will confirm the date by email before the end of the morning, and that the confirmation will include a photograph of the carton, because the customer asked for one the last time.

The call lasts four minutes and eleven seconds. Before it ends, the PDF is in the customer's inbox: order confirmation, quantity, specification, date, price, terms. The transcript is in the record. The change is in the schedule, and the schedule has been re-drawn, and the note about the corridor is attached to the order where the shipping clerk will see it.

In the first chapter of this book, the same call produced a yellow sheet of paper on a desk. The paper said: *SO-8841 --- customer asks if Friday confirmed. Please call.* It was accurate, and it was late by the amount of time it took a woman to walk back from the line.

## The Bridge

The mechanism that answers the telephone is called, in AgentBridge, the SIP bridge, and it is worth describing accurately, because telephony is the part of this book where the gap between what people imagine and what the software does is widest.

SIP is the Session Initiation Protocol, published as RFC 3261 in 2002, and it is the language that telephone systems have spoken to each other for twenty years. It does not carry the voice. It carries the invitation: who is calling, whom they are calling, what kind of media they would like to exchange, and how to hang up. The voice travels beside it, in a stream negotiated by a protocol called SDP, and the negotiation is where most telephony bugs live.

The bridge is a SIP user agent. That means it is, from the point of view of the plant's telephone system, a telephone: it registers with an extension, it has a number, it can be called, and it can call out. Nothing in the PBX needs to be replaced. The plant keeps the number it has printed on its letterhead, and the bridge sits behind it, and the receptionist can transfer a call to it with the button she already uses.

Before the call reaches the agent, there are two gates. The first is the allow-list: a table of numbers that are permitted to reach the agent directly, maintained by a person, reviewed when a customer is added or removed. The second is a PIN, entered on the keypad, for the people inside the company who call from a number that is not on the list --- a technician on a mobile, a shift leader calling from home. The PIN is a DTMF sequence, the same tones the first exchange used, and it is checked before the agent hears anything. A caller who fails the PIN twice is transferred to a person, and the failure is logged.

The bridge handles one call at a time. This is a design decision and not a limitation of the software, and it is worth defending. A voice agent that handles three calls at once is a conference call, and a conference call with a machine is a place where nobody can be sure who was told what. One call at a time means one conversation, one transcript, one record, and a queue for the second caller that behaves like a busy line, which is a thing every human being already understands.

The audio is negotiated in order of quality. Opus first, because it is the best codec available for speech at low bitrate, wideband and fullband, and it survives a bad network with more grace than anything older. Then G.722, the wideband standard from the 1980s that most office telephony still supports. Then G.711, the narrowband standard from 1972 that carries a voice in sixty-four kilobits per second and will still be working when the last SIP server is turned off. The order matters because the plant's link to the outside world is a business line, not a studio, and a call that degrades to G.711 is a call that still works.

![Diagram](../../assets/diagrams/d11-phone-call.svg)

The speech recognition is Whisper, released by OpenAI in 2022, running locally, on the same cluster as everything else. It transcribes in chunks, and the chunks are short, because the agent has to be able to interrupt and be interrupted. The speech synthesis is Kokoro, a small open model released in 2025, eighty-two million parameters, which runs on a CPU and sounds, in Italian, like a careful person reading a document rather than like a machine. It is not a human voice and it does not pretend to be. It is clear, it is slow enough to be understood over a bad line, and it can pronounce the word *bicchiere* correctly, which is more than most systems of its generation could do.

And the agent behind the bridge is the same agent that answers the API. This is the part that matters most and is easiest to miss. The telephone is not a separate product with its own logic and its own memory. It is a channel into the same loop: the same tools, the same order book, the same decision log, the same envelope. When the agent agrees to two thousand additional pieces at 6:54, it is the same agent that at 03:12 reduced the pull rate on zone four, and it will be the same agent that at eleven o'clock notices that the carton for the new order is not in stock. A company with one agent and four channels has one memory. A company with four agents has four opinions.

## Going Out

The telephone rings in both directions, and the outbound call is where the design earns its keep, because an outbound call is a decision that has already been made, arriving at a person who has to act on it.

At the machine builder outside Reggio Emilia, the agent calls a supplier in Parma about a hydraulic power unit that is three days late. It does not ask how things are going. It says: the unit for machine 214, promised Tuesday, is now Thursday, and Thursday puts the assembly hall in conflict with another project, so I need either the unit on Wednesday or a firm date for Friday. It offers the two options in the order the project can absorb them. It asks the supplier to confirm which one, and it waits, and it writes down the answer, and it sends the confirmation by email while the person is still on the line, so that the promise is in writing before the call ends.

At the glassworks, the agent calls the furnace technician at five in the morning about a bearing temperature on the lehr. It gives the reading, the trend, the last time the bearing was greased, and the window in which the line can stop without touching the order. It asks for a check at seven. The technician says yes, and the agent says that the gate will be open and that the spare is on the shelf in cabinet B, and the technician laughs, because the spare is not in cabinet B, and corrects it. The correction is recorded, and the next time the agent calls about a bearing it will say cabinet C, because a correction that is written down is a correction that happened.

At the glassworks again, in the afternoon, the agent calls a customer about a delay. This is the hardest call in the set, because it is the call that human beings avoid, and the avoidance is expensive: a customer who is told on Tuesday can replan; a customer who discovers on Friday cancels. The agent says what has happened, what it has done, what the new date is, and what it will do to make the new date. It does not apologize more than once. It does not blame a supplier. And it offers the customer a choice, because a customer who chooses is a customer who is still in the relationship.

Every one of those calls ends the same way: a transcript in the record, a summary in three lines, and a document, if the call produced a promise. The transcript is not a convenience. It is the evidence that the promise was made, and it is the reason a customer service argument at the end of the month can be settled in a minute instead of a week.

## The Objection About the Voice

The objection comes in two forms, and they are both about honesty.

The first is from the customer side. *A synthetic voice on a sales call is a lie. People will hang up, and the ones who do not hang up will be angry when they find out.*

The second is from the floor. *I am covered in syrup and wearing gloves, and you want me to have a conversation with a machine. I would rather walk eleven meters.*

The first objection is answered by the first sentence of every call, which says what the caller is talking to, and by the offer of a person, which is not a formality: the transfer works, and the log records every transfer with the reason. There is a real cost to disclosure. Some customers will hang up, and some of them will be the ones the plant most wants to keep. I have listened to recordings of both kinds of call, and the pattern is not what I expected. The customers who hang up are usually calling about something that requires a person, and they are right to hang up, and the plant has lost nothing except four seconds. The customers who stay are usually calling about an order, and an order is a transaction, and a transaction with a human face is exactly what they wanted.

The honest limit is this: the agent is good at calls that have a shape. An order query, a date, a specification, a delivery address, a price from a contract. It is bad at the call where the customer is upset about something that happened three months ago and wants to be heard. The design response is not to make the agent better at consolation. It is to detect the shape early --- a raised voice, a complaint word, a request for a person --- and transfer, with the context attached, so that the person who picks up knows what the last four minutes were about. A machine that knows when to leave is worth more than one that never does.

The second objection is easier and it is the one I take more seriously, because it comes from the person the system is supposed to help. The answer is that the agent is a channel and not a replacement, and the test of a channel is whether it costs the person less than the alternative. Samuele does not have to talk to the agent. He can press a button on the bracket and get a person, and he does, about once a shift, usually about the palletizer. The other thirty times a shift he asks the agent a question that used to require a walk, and the walk was eleven meters each way, and the answer was sometimes wrong because the person he asked was also guessing.

There is one more thing to say about the floor, and it is not an objection but a condition. A voice interface in a noisy plant has to be built for a noisy plant: a microphone that rejects the line, a synthesis that is slower than a conversation, a vocabulary of twenty words rather than two hundred, and a confirmation for anything that matters. The failure mode of a voice system is not misunderstanding. It is a confident misunderstanding, in which the agent hears *forty* and acts on *fourteen*, and the reason the read-back exists is that a person will catch that, and a screen will not.

## The Confirmation

The call ends at 6:56, and the PDF arrives at 6:56 and eleven seconds, and at 6:57 the schedule has a new line in it, and at 7:05 Chiara comes into the office and reads a note that says the customer called, that the order is confirmed, that two thousand pieces have been added for the week of the fourteenth, and that the customer is worried about the corridor.

She reads it in the order she now reads things: the note first, the screen second. The note is four lines. It took the agent four minutes to make it true, and it will take the plant three weeks to deliver it, and the difference between those two numbers is the whole of this chapter.

Every call ends with a document. That is not a coincidence of design; it is what a call is for. A conversation that produces a promise has to produce a piece of paper, or the promise is a rumor. And the paper, in a factory, has a history of its own: it is the thing that arrives late, gets signed by somebody who was not there, and is filed in a binder by a person whose job is to chase it.

The next chapter is about the paper, and about why making it at the moment it becomes true is a different thing from making it afterward.
