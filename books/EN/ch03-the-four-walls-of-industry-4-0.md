# Chapter 3 --- The Four Walls of Industry 4.0

The Hanover trade fair in April 2011 smells of new carpet and hot electronics. It is a city of halls the size of aircraft hangars, connected by walkways, and on the second day the crowd has the particular gait of people who have been on their feet since nine and are still pretending to be interested. In one of the automation halls a small crowd has gathered around a demonstration that is, by the standards of the fair, almost silent: a row of five machines, a conveyor, and a metal workpiece about the size of a shoebox, moving from station to station.

The workpiece has a tag on it. At each station a reader wakes up, the machine reads what the tag says, and the machine does the operation the tag asks for. Drilling. A change of tool. A measurement. Then the workpiece moves on, and the next machine reads it again, and the screen above the line draws a little history of the object: where it has been, what has been done to it, what remains.

A young engineer in a company polo shirt is explaining this to a group of visitors, and he has the rhythm of a man who has said it two hundred times since Tuesday. The workpiece carries its own instructions. The machine does not need to be told by a central computer what to do. If you introduce a new variant, you do not reprogram the line; you give the workpiece a different memory.

One of the visitors asks what happens if two workpieces arrive at the same machine at the same time.

The engineer smiles. The demonstration has one workpiece. He says something about the line controller, and about the next release, and moves the conversation to the screen, which is showing a very attractive animation.

I stand at the back of that crowd for a while. What the engineer has built is real, and it is clever, and it points at something true: the factory's memory could live in the object rather than in the office. But the question from the visitor is the right one, and the answer is not on the screen. Forty workpieces and one grinder is not a demonstration problem. It is the problem. Somebody, or something, has to decide which workpiece goes first, and why, and what happens to the other thirty-nine while they wait. A workpiece can carry its instructions. It cannot carry the conflict.

That was the spring in which the phrase Industrie 4.0 entered the world, and the phrase was better than the demonstration, because the phrase promised a factory that could think about itself.

## The Report

The fair is a place where ideas are launched, but a launch is not a program. In October 2012 a working group was set up under the German research ministry's sponsorship, with people from industry, academia, and the unions, and it was given a name that sounds bureaucratic and was in fact exactly right: a working group on the future of industry. Its chairmen were Henrik Kagermann, Wolf-Dieter Lukas, and Wolfgang Wahlster, and the group's job was to say what German manufacturing should look like in 2020 and beyond.

The report was handed over on 8 April 2013, at the fair, to the Chancellor. It is a short document by the standards of such things, and it makes four claims that matter. First, that the country's industrial base is the source of its prosperity and should not be abandoned for services. Second, that the internet of things and services will let machines, products, and people communicate. Third, that the factory of the future will be organized around cyber-physical systems, in which the physical process and its digital model are one thing rather than two. Fourth, and most quoted, that the product itself will carry its identity and its history, and will tell the machines what to do with it.

Read those claims again and notice what is missing. There is a great deal about communication, about information, about the product knowing itself. There is nothing about who decides. The report's factory is one in which everything is connected and everything is legible, and the decisions are made by the same people as before, only better informed. That is not a criticism of the report, which was a research policy document and did what it set out to do. It is an observation about the decade that followed. The vocabulary of Industry 4.0 was a vocabulary of visibility, and the industry built what the vocabulary described.

The most quoted of those claims --- the product that carries its own instructions --- had an afterlife that is worth following for a paragraph, because it shows how an idea can be true and still not scale. In the years after the report, a number of plants put a tag on the fixture rather than on the product: the fixture travels with the batch, the tag remembers the batch, and the machine reads the fixture. It works, and it is cheaper than tagging every piece, and I have seen it running well in a plant that machines cylinder heads.

What it does not do is survive a reset. The fixture's memory is written by a person at the start of the run and read by machines for the rest of it, and when the maintenance department resets a fixture after a repair, the memory goes with it. In the plant I am thinking of, the operator's workaround was a strip of masking tape on the fixture with the batch number written in marker, renewed every shift. The tape was the backup. It was also, in the honest sense, the memory of record, because it was the only version that survived a reboot.

An idea can be correct about the object and wrong about the plant. The plant is not a collection of objects with memories. It is a system of conflicts between objects that want the same machine at the same time.

## The Wall of Dashboards

In 2019 I spent two days in a plant outside Piacenza that presses and welds brackets for agricultural machinery. It is a good plant, well run, with a manager named Ferruccio Sala who had come up from the tool room and who could read a press the way a doctor reads a chest.

Ferruccio was proud of his data, and he had a right to be. Over four years the company had put fourteen hundred sensors on the line, built a data lake, and hired an integrator to fill it. The plant had a production meeting every morning at nine in a room with four large monitors on the wall, and the monitors carried sixty dashboards between them: OEE by line, by shift, by machine; energy per ton; scrap by reason code; first-pass yield; on-time delivery; the status of every open order; a chart of press tonnage against die temperature that somebody had built for a customer audit and nobody had looked at since.

At nine o'clock on the Tuesday I sat in on the meeting. There were five people: Ferruccio, the quality manager, the maintenance planner, the logistics coordinator, and the shift leader from the night. The dashboards glowed. And then the shift leader said that order 8120 had to run before 8121, because 8121 needed a die that was still in the tool room waiting for a repair, and the repair had been promised for eleven.

Nobody looked at the wall. Ferruccio went to the whiteboard, drew two boxes, wrote *8120* in the left one and *8121* in the right, and asked the maintenance planner how long the die repair would really take. The planner said two hours, maybe three. Ferruccio said three, then, and moved the box on the right down the board.

The dashboards had not been wrong. They had shown, in beautiful detail, that 8121 was the more urgent order by delivery date, and that the press was available, and that the material was in stock. What they had not shown was that the die was in the tool room, because the die repair lived in the maintenance system, which had its own database, which had never been joined to the production dashboards. And even if it had been joined, the dashboards would have shown a die in repair. They would not have told Ferruccio to run 8120 first. That required knowing what the customer would accept, what the tool room could actually deliver, and what the cost of a late order was in a relationship that had lasted eleven years.

This is the ordinary experience of the decade. The plant had more information about itself than at any time in its history, arranged on a wall, refreshed every thirty seconds, and the decision was still made with a marker pen by a man who had come up from the tool room. He was not ignoring the data. He was doing the thing the data could not do.

## The Integration Tax

The dashboards cost more than the monitors. They always do.

I have sat through enough of these projects to know the shape of the bill. The first phase is the sensors, and it is the easy phase, because a sensor is a product you can buy. The second phase is the connection, and it is where the money goes. Twelve machines, in one case I remember, from four manufacturers, three vintages, and two generations of fieldbus. Eighteen months of work. A gateway per machine family. A tag list that grew to six thousand rows in a spreadsheet maintained by a contractor, in which the same physical signal appeared three times under three names because three people had mapped it.

The third phase is the middleware, and the fourth is the reports, and the fifth is the discovery that the reports have owners, or rather that they do not. In the plant I am thinking of, an update to the historian changed the timestamp convention from local time to UTC. A report that fed the quality department's monthly review started showing the night shift's data under the previous day. Nobody noticed for six weeks, because the report was generated automatically and read by a person who assumed it was right. It was found by an auditor, who asked why the reject rate on the twenty-ninth of February was higher than the reject rate on the twenty-eighth of March, and could not be given an answer.

That is the integration tax, and it is paid in three currencies: money, time, and trust. The money is visible and gets approved. The time is invisible and gets absorbed by whoever is nearest. The trust is the expensive one. Every plant that has been through a project like that has a manager who now says, quietly, that the data is not to be relied on, and who has gone back to walking the line at seven in the morning because the line does not lie to him.

## Pilot Purgatory

In 2018 McKinsey published a finding that has been quoted in every industrial conference since: roughly seventy percent of industrial digital pilots stall. The phrase they used for the condition was *pilot purgatory*, and it is a good phrase because it captures the specific misery of the thing. The pilot succeeds. The dashboard is beautiful. The steering committee is pleased. And then nothing happens, because the pilot was designed to prove that the data could be collected, and it proved it, and collecting data was never the problem.

The Boston Consulting Group, looking at the same landscape in 2015, made a related observation when it pointed out that the gains depended less on how much technology a company installed than on the organization that had to absorb it. That sentence is easy to read past. It says that the value was in the reorganization, and the technology was the occasion.

I have seen the pilot that ends in purgatory, and it looks like this. A plant installs vibration monitoring on its twelve most critical motors. The system works. It predicts a bearing failure three weeks before it happens, and the maintenance planner replaces the bearing, and the line does not stop. Everyone is delighted. And then the system predicts another failure, and the planner is on holiday, and the replacement is scheduled for the following month, and the motor fails on a Thursday. The system was right twice and the plant was organized to use it zero times. The project is not renewed.

The technology was not the failure. The failure was that nobody had decided who acts on a prediction, within what time, with what authority to move a production order out of the way. The prediction was information. The decision was still a person's, and that person was on holiday.

## The Layers and the Pyramid

The Germans gave the decade a reference architecture, and it is worth understanding because it shows exactly where the thinking stopped.

RAMI 4.0, published as a DIN specification in 2016, is a three-dimensional model. One axis is the hierarchy of the plant, from the product to the connected world. One axis is the lifecycle, from design to recycling. The third axis is the one that concerns us: a stack of layers. At the bottom, the asset: the machine, the motor, the furnace. Above it, integration: how the asset is connected. Above that, communication: the protocols and the network. Above that, information: the data and its meaning. Above that, functional: the functions the system can perform. And at the top, business: the commercial context in which all of it happens.

Six layers, each with a defined job. It is a good model, and it is a model of a stack, not of a decision. The functional layer describes what the system can do. It does not say what the system is allowed to do. The business layer describes the commercial context. It does not say who acts inside it. The architecture told the industry how to build the nervous system of a factory, in more detail than anyone had managed before, and it left the question of agency to the business layer, where it has remained ever since, in the form of a committee.

![Diagram](../../assets/diagrams/d03-visibility-vs-agency.svg)

The diagram is the whole argument of this chapter in two halves. The first half is the apparatus of Industry 4.0: sensors feed a historian, the historian feeds dashboards, and the dashboards feed people, who decide. The second half is the shape of something else: perceive, decide, act, record, and then perceive again, with the record feeding the next perception. The first loop has a human being in it at the point where the loop closes. The second loop closes on itself, and the human sits above it, not inside it.

The difference is not intelligence. It is where the arrow turns. In the first picture, the data flows upward and stops at a person. In the second picture, the data flows through a decision and comes back out as an action on the same plant that produced it. The distance between those two pictures is the distance between knowing and doing, and it is measured in hours, in meetings, and in the three and a half minutes it takes a shift leader to walk from the office to zone four.

The machine, the edge, and the cloud that made this possible are the subject of another book, *The Sixth Industrial Revolution*, and I will not repeat its argument here. What matters for this one is that by 2019 the plumbing existed. The sensors were cheap. The networks were fast. The historians could store years of data at a resolution of seconds. The factory had eyes everywhere, and a memory that would have astonished Wedgwood, and it still could not move its own hand.

## Four Walls

Why not? The question deserves a better answer than *the technology was not ready*, because by the middle of the last decade the technology was ready enough. What stood between the dashboard and the action was not a chip. It was four walls, and each of them is real.

The first is latency, and it is the most easily measured. A dashboard refreshes in thirty seconds. A shift leader walks the line every forty minutes. A furnace drift that will cost four hundred glasses needs an answer in ninety seconds. The information arrives in time and the decision arrives late, and the gap is not a failure of the network. It is a failure of the organization, which has arranged its decisions around the speed at which a person can move.

The second is semantics. The ERP calls it an order, the MES calls it a lot, the line calls it a job, the customer calls it a delivery, and the quality department calls it a batch, and none of these words maps cleanly onto the others. At Piacenza the same bracket was counted three ways: the ERP counted pieces, the MES counted press strokes, and the customer counted boxes of forty-eight. Two strokes make a piece, because the bracket is formed in two operations, so a report that mixed strokes and pieces was wrong by a factor of two, and one that mixed pieces and boxes was wrong by a factor of forty-eight. For a while the plant had a monthly report that was wrong by a factor of ninety-six, and the reason nobody caught it was that the number it produced was plausible. Every integration project spends most of its budget on this wall, and the wall is not technical. It is the fact that a factory speaks several languages and has never needed a dictionary, because the people who speak them also sit in the same room.

The third is liability, and it is the wall that nobody puts on a slide. If the software decides to scrap a batch, who signs the record? If the software decides to slow the line and the order is late, who tells the customer? If the software is wrong and a product reaches the market, who answers? The plant manager's signature is on the batch record because the law says a person's signature must be there, and the person who signs wants to have decided. That is not stubbornness. It is the structure of accountability in a regulated industry, and any system that wants to act has to fit inside it.

The fourth is fear, and I want to defend it, because it is usually dismissed as conservatism and it is not. The manager who says he will not let a computer run his furnace is not afraid of computers. He is afraid of a specific and reasonable thing: that the computer will do something he cannot explain, at a moment when he is not there, and that he will be the one who has to explain it afterward. Every automation failure he has seen in thirty years has confirmed this fear. The software that froze at three in the morning and lost the shift's data. The expert system that recommended a recipe that ruined a batch. The robot that was commissioned in a way nobody could reproduce. He is not against agency. He is against unaccountable agency, and he has never been offered any other kind.

The objection to this chapter is that I am being unfair to a decade that delivered real value. And it did. Plants that connected their lines found money in places nobody had looked: a compressor running at weekends, a chiller oversized by forty percent, a changeover that took ninety minutes when forty would do. OEE moved by a few points in plants that had been flat for years. Energy per ton came down. Those are not small things, and this book does not stand without them, because the agent that decides in the chapters to come is standing on the sensors and the historians that Industry 4.0 installed.

But visibility is not agency, and the difference is not a matter of degree. A dashboard is a question. A historian is a memory. Neither of them is a judgment, and a factory full of questions is still a factory that waits for an answer. The decade built the most complete picture of the industrial process ever made, hung it on a wall, and then turned to the people in the room and asked them what to do.

Industry 5.0 arrived to answer that question by putting the human back at the center. It named the right goal, and it left the decision exactly where it was.
