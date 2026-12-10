# Chapter 9 --- The Shape of the Data

In the bottling hall at Acque Alpina, in Trentino, there is a screen at the end of the line that Irene Dallago calls the wall of numbers. It is a large monitor mounted at eye level beside the palletizer, and it shows about forty values in a grid, each one with a tag name, a current value, and a small colored square that is green unless something is wrong. Twenty-four thousand bottles an hour pass in front of it. The line is loud, the light is white, and the screen is the only thing in the hall that does not move.

I spent an afternoon in front of it with a printout of the historian's tag list, which is four hundred pages long, and I played a game that I recommend to anyone who wants to understand why integration projects fail. I pointed at a tag and asked what it measured. Most of the time Irene knew. Sometimes she did not, and she called the maintenance technician, and he knew. Twice we had to call somebody who had retired.

The tag that ended the game was called `AI_1047`. It sat in the middle of a group of analog inputs on the carbonation line, and its value was zero. It had been zero for a long time. Irene thought it was a pressure transmitter. The maintenance log, which is a spreadsheet maintained by the technician and last reconciled in 2019, said that the transmitter on that loop had been replaced in 2018 and the new one had been wired to a different input, and that the old channel had been left in the program because removing it required a download, and a download required a shutdown, and the shutdown had never been scheduled for that reason.

So `AI_1047` had been writing a zero every second since 2018. The historian had kept every one of them. Eight years, at one sample per second, is about two hundred and fifty million zeros, and they were stored with the same care as the temperature of the pasteurizer, compressed in the same archive, backed up on the same disk, and copied every Friday to a disk that somebody takes home.

I asked the obvious question. "Why does the historian keep it?"

"Because nobody told it not to," Irene said.

That is the condition of industrial data in one sentence. The factory is not short of data. It is short of meaning, and the two are not the same shortage.

## Eight Years of Zeros

The zeros are funny for about a minute, and then they are not, because they are a symptom of a structural problem that costs more than any single project in this book.

A historian is a machine for keeping numbers. It is very good at it. It does not know what a number is. It knows that a tag exists, that it has a name, that it has a data type, that it has a timestamp, and that a value arrived. It will keep the value whether the transmitter is alive, dead, disconnected, or reporting a fault code as a number. It will keep it whether the tag has been renamed in the PLC, in which case it keeps the old name and the new values, or whether the same physical signal has been mapped to two tags, in which case it keeps both and they disagree by a calibration offset that nobody remembers.

I have seen a plant where the same flow meter was mapped to three tags, and the three were used by three different reports, and the reports had disagreed for four years. The disagreement had been noticed, discussed, and resolved by a rule of thumb: use the one from the production report, because it is the one the customer sees. That rule is a decision, and it was made by nobody, and it lives in the head of a planner who is retiring next year.

The cost of this is not the storage. Storage is cheap, and two hundred and fifty million zeros cost less than the coffee machine. The cost is in every analysis that has to be told, by a person, which of the forty thousand numbers can be trusted. That conversation happens in every plant, every week, and it is the reason a data scientist who joins a manufacturer lasts about a year. The data is there. It just does not mean anything, and the person who knows what it means is the person who is about to retire.

## The Pound and the Newton

On the morning of 23 September 1999, a spacecraft called Mars Climate Orbiter arrived at Mars after nine months of flight and did not pass above the atmosphere as planned. It went into it. The mission was lost, and the cost was a hundred and twenty-five million dollars.

The cause, when it was found, was a unit. The thruster data that one contractor supplied to the navigation team was in pound-force seconds. The navigation software that consumed it expected newton-seconds. The two numbers differ by a factor of about four and a half, and the error, applied to every small thruster firing over nine months of coasting, accumulated into a trajectory that was off by enough to kill the spacecraft. It was not a failure of physics, or of engineering, or of anybody's competence in their own domain. It was a failure at the boundary between two domains that had each done their work correctly and had not agreed on what a number meant.

I have thought about that mission more than any other event in the history of software, because the industrial version of it happens every day, quietly, in a spreadsheet nobody owns.

The glassworks buys cullet by the ton and the furnace is charged by the kilogram, and the conversion is 1,000, and it is correct, and it is written in three places. The bottling line measures syrup in liters per hour and the recipe is in grams per liter, and the density is a function of temperature, and the function is in a binder. A machine builder's supplier quotes a casting weight in kilograms and the design is in millimeters and the density of cast iron is 7.2 grams per cubic centimeter, and the person who knows that is the one who has been there longest. None of these is a disaster. Each of them is a place where a number can be wrong by a factor, and the factor is invisible, because the number looks like a number.

The Mars orbiter is the version of this that made the newspapers. The factory version is a batch of 2,400 kilograms that was charged with 2,400 pounds, which is a batch of 1,089 kilograms, and the reactor did not overflow, and the yield was low, and the investigation took three weeks and ended with a note in a procedure. That is the ordinary cost of a missing unit: not a spacecraft, just a bad month.

## Four Protocols and a Namespace

The factory has been solving the transport problem for forty-five years, and it has solved it well. The problem it has not solved is the meaning problem, and the difference between the two is the difference between a postal service and an address book.

Modbus appeared in 1979, from Modicon, and it is the reason a 1985 machine can still be read by a 2026 system. It is a protocol of astonishing economy: a register number, a function code, a value, a checksum. It has no concept of a tag name, a unit, or a timestamp. It has a number and an address, and everything else is a convention that two engineers agreed on once, in a room, and wrote down in a document that is now in a drawer.

OPC appeared in 1996 and put a name on the register. It was built on the Windows technologies of the time, and it did for the 1990s what Modbus had done for the 1980s: it made the data reachable by software that was not the machine's own software. Then, in 2006, OPC UA arrived, standardized later as IEC 62541, and it did three things at once. It moved the protocol off Windows. It added security, so that a client could authenticate and a message could be encrypted. And it added an information model, which is the part that matters here: OPC UA does not just carry a value, it carries the type of the thing the value belongs to, and the type can have a structure, and the structure can say that this is a temperature in degrees Celsius belonging to a zone of a furnace.

MQTT arrived in 1999, from a problem in oil pipelines, and it is a publish-and-subscribe protocol: a device publishes to a topic, and anyone who has subscribed to that topic receives it. It is light, it survives bad networks, and it is the reason a sensor with a battery can report for a year. On top of it, the Eclipse Foundation published a specification called Sparkplug, which adds a state model and a topic structure, so that a subscriber can know not only that a value arrived but whether the device that sent it is online, and what kind of device it is.

Four protocols, four eras, and a plant will have all four running at once, because machines last thirty years and protocols do not. That is not a problem to be solved; it is a condition to be managed. The management tool is a naming convention, and the industry has settled on a name for it: the unified namespace.

The idea is simple enough to state in a sentence and hard enough to do that most plants never finish. Every asset gets one path. Every signal gets one name inside that path. The path is built from the plant's own hierarchy --- site, area, line, machine, component --- and it is the same path in the PLC, in the gateway, in the historian, and in the agent. There is one name for the pasteurizer outlet temperature, and it is the same name in the dashboard, the batch record, and the query the agent writes at three in the morning.

The reason this is hard is not technical. It is that the naming convention forces the plant to decide what its assets are. Is the pasteurizer one asset or four? Is the second filling head a component of the filler or an asset in its own right? The answer depends on what you want to ask, and what you want to ask depends on what you want to decide, which brings us back to the decision inventory and the nine decisions that carry the money.

![Diagram](../../assets/diagrams/d09-data-path.svg)

## Three Layers of Meaning

So the shape of the data has three layers, and a plant that has only the first one is a plant with a historian and no memory.

The first layer is the signal: a number, at a time, from a channel. This is what Modbus gives you, and it is what the historian stores, and it is necessary and insufficient.

The second layer is the tag: a name, a unit, a type, a range. This is what OPC UA gives you, and it is what the unified namespace organizes. A tag is a promise that the number means something specific: this is a temperature, in degrees Celsius, of the outlet of the pasteurizer, and it is expected to be between 72 and 78, and if it is 400 the transmitter is broken rather than the milk.

The third layer is the relation: this tag belongs to this asset, this asset was running this order, this order belongs to this customer, this batch consumed this lot of cullet from this supplier. This is the layer that a hierarchy cannot hold, because a hierarchy is a tree and the world is a graph. The pasteurizer belongs to the line, and the line belongs to the site, and that is a tree. But the batch that ran on the line on Tuesday consumed material from three lots, one of which was also used on a different line on Monday, and that is a graph, and no amount of indentation will make it a tree.

This is what people mean when they say knowledge graph, and the phrase has been ruined by vendors who use it to mean a database with a different logo. The useful definition is modest: a set of objects and a set of named relations between them, queryable in both directions. Which batches used cullet from this supplier? Which machines touched this lot? Which customers received product made on the night shift of 14 March? A hierarchy answers the first question only if you already know where to look. A graph answers it because the relation is a thing that exists, with a name, and can be traversed from either end.

The agent needs all three layers, and it needs them for a reason that is easy to miss. It does not need them to draw a chart. It needs them to make an inference that a human makes without noticing. When the furnace drifts and the cullet ratio is high, a person in the plant thinks: the cullet came from the batch that was crushed on Monday, and the Monday cullet had more green in it, and green cullet changes the melting behavior. That chain has four links, and every link is a relation, and the agent can only follow it if the relations are written down. If they are not, the agent has a temperature and a number and no way to join them, and it will do what the MES did: raise an alarm and wait.

There is a fourth thing in the shape, and it is time. A sample is a value at an instant. An event is a change of state with a beginning and an end: the machine stopped at 03:12 and started at 03:21. Most plants store samples and derive events, and the derivation is where the arguments happen, because a stop of nine minutes and a stop of nine minutes and one second are the same stop to a person and two different records to a report. The agent needs the event, because the event is what a decision is about, and the event needs to be stored with its reason and not only its duration.

The last piece of the shape is the one that turns data into a teacher. In a plant that makes the same product well, some batches are better than others, and the difference is not a mystery: it is a set of conditions that were present and were not recorded as important. The industry calls the best of them the golden batch, a term that comes from fermentation and has spread to everything. A golden batch is a labeled example, and a labeled example is what a model needs. The plant has been generating them for years, in the historian, unlabeled, next to two hundred and fifty million zeros.

## The Objection About Forty Thousand Tags

The objection is the one I hear from every IT manager who has been through this before, and it is entirely reasonable.

*Semantics is a luxury. We have forty thousand tags, six thousand of them live, and no budget to name them. You are asking us to spend two years on a naming project before we get a single decision. And the knowledge graph is a vendor's diagram that becomes a database nobody queries.*

Both halves are right, and both halves have an answer that is not "do it anyway."

The first answer is that you do not name forty thousand tags. You name the assets, and then you name the signals that the decision inventory depends on. At Acque Alpina, the inventory came out at thirty-three decisions, and the signals those decisions need came to about four hundred. Four hundred tags with a unit, a range, and a relation is a month of work for two people, not two years. The other five thousand six hundred can stay in the namespace with a generated name and no declared meaning, and that is honest: they are available for a future question and nobody has claimed they mean anything yet.

The second answer is that the graph has to earn its place by answering a question the hierarchy cannot. At the glassworks, the question was: which batches in the last ninety days used cullet from the supplier whose material changed in March? That question has no answer in a tree, and it took eleven minutes to answer in a graph, and the answer changed a purchasing decision. If a plant cannot name a question like that, it should not build a graph. It should build the namespace and stop, and the money it saves is real.

There is a third answer, and it is the one I would insist on. The shape of the data is not a project with an end. It is a habit that the plant keeps, the way it keeps a calibration schedule. Every new machine adds tags. Every new customer adds a relation. If nobody owns the shape, it decays, and in five years the plant will have a second `AI_1047`, and it will be a different transmitter, and the zeros will be new.

## What the Agent Needs

I want to close with the thing that the agent actually does with all this, because the shape is easy to mistake for an aesthetic preference.

At three in the morning, at the glassworks, the agent sees a drift on furnace zone four. It has a temperature, which is a signal. It has a zone, which is a tag with a unit and a range. It has the batch that was charged half an hour earlier, the cullet ratio of that batch, the supplier of that cullet, the order that is running, the customer who is waiting, and the last four times this happened, with what was done and what it cost. Those are relations, and they are the difference between an alarm and a decision.

None of that is possible if the batch is a string in a comment field, the cullet supplier is a name in a purchase order that was never joined to the batch, and the zone is called `AI_1047`. The agent is not magic. It is a reasoner with a memory, and a reasoner without a shape is a machine that produces confident sentences about nothing.

At Acque Alpina, before we left the hall, Irene asked the maintenance technician to schedule the download that would remove `AI_1047` from the program. He said he would, in the summer shutdown. Then he said something better: "But we should check how many others are like it."

They checked. There were sixty-one. That is the number I would put on the first page of any data project: not forty thousand tags, not eight years of history, but sixty-one channels that are writing a number nobody has looked at since 2018. The plant does not need a bigger lake. It needs a smaller lie.

Now the agent can see the plant, and the plant can be asked a question in its own words. The next question is what the agent watches, and how often it decides, and what it does at three in the morning when nobody is awake to be consulted.
