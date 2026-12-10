# Capitolo 8 --- The Tool Is the Trade

On a Monday in April I spend the morning at Vetreria Bosco, standing at the end of line two with a notebook, and on Thursday I spend the morning in a workshop outside Reggio Emilia where a company builds one special-purpose filling machine every quarter, three million euros each. By Friday I have two pages of notes that look, at first glance, as if they were written about two different planets.

At the glassworks the numbers arrive in a flood. Two thousand glasses an hour, three shifts, forty-eight thousand a day. Three hundred tags on the historian, most of them sampled once a second. The furnace reports its five zones every second, the forming machines report a gob weight every cycle, the lehr reports a temperature every ten seconds, and the inspection station rejects a glass and writes a reason code about eleven times a minute. The bottleneck moves. Chiara Ferrero walks the line with me and says, "It was the lehr at nine. Now it is station three. At eleven it will be the packing end, because the palletizer is old." Every twenty minutes the constraint is somewhere else, and every twenty minutes somebody has to notice.

At the machine builder the numbers arrive in a trickle. One machine, four thousand lines of bill of materials, a quarter of a year, a critical chain that runs through a hydraulic supplier in Parma. The data is not a signal. It is a date, a revision, a purchase order, a photograph of a manifold with a leak in it, and an email from a customer asking whether the eleventh week is still the eleventh week. The bottleneck does not move every twenty minutes. It moves when a supplier calls.

I asked the same four questions in both places, and I got opposite answers to all four. What is the cycle of a decision? At the glassworks, seconds to minutes. At the machine builder, days to weeks. How dense is the data? At the glassworks, a hundred thousand numbers an hour. At the machine builder, a few hundred documents per project and almost no telemetry at all. Who decides? At the glassworks, the shift leader and the furnace technician. At the machine builder, the project manager and the customer. What does a late decision cost? At the glassworks, a few hundred glasses and a customer who telephones. At the machine builder, a week of penalty payments on a contract worth millions.

Same questions. Opposite answers. Two companies, a hundred and fifty kilometers apart, both making things with their hands, and no software on earth could be configured to serve both without becoming a different product in each.

## Two Kinds of Second

The first thing a study has to establish is the unit of time in which the plant actually lives, because everything else follows from it.

At Vetreria Bosco the unit is the second. A glass leaves the IS machine every 1.8 seconds, and if a station falls behind by a tenth of a second the whole line loses rhythm, and a line that has lost rhythm makes glasses with a wall thickness that drifts. The plant's decisions are therefore about very short intervals: whether to slow the pull, whether to hold for nine minutes, whether to move a changeover from two in the afternoon to half past eleven. A system that answers these questions in fifteen minutes is not slow. It is irrelevant.

At the machine builder the unit is the week. A hydraulic unit that arrives three weeks late does not require a decision in the next second; it requires a decision in the next two days, and the decision is a negotiation with a customer, a re-sequencing of an assembly hall, and a phone call to a second supplier. A system that answers in fifteen minutes is not fast. It is premature, because the answer has to be agreed with three people who are not in the building.

This is why the phrase "real time" is one of the most misleading in manufacturing software. Every vendor promises it. What a plant needs is not the shortest possible latency. It is the latency that matches the decision, and the discipline of not answering faster than the organization can absorb. A glassworks that gets an answer in nine minutes is well served. A machine builder that gets an answer in nine minutes will ignore it, because the answer has not been discussed with the customer, and an ignored answer is worse than no answer: it teaches people that the system does not understand their work.

I wrote the two units of time at the top of my notebook, in the same column, and drew a line between them, because everything that came after depended on that line.

## The Decision Inventory

The second thing a study has to establish is what the plant actually decides, which is almost never what its procedures say it decides.

I have a page in the notebook that I have come to call the decision inventory. It has five columns: the decision, the person who makes it, how long it takes, what it costs when it is late, and what information the person wishes they had. It is a boring page. It is also the only page that has ever changed a project.

At the glassworks the inventory came out at forty-one decisions. Nine of them accounted for most of the money. The largest was not the furnace. It was the choice of which order to run when a drift forces a slowdown: three orders are in the queue, all three are promised, and the shift leader has to decide which customer gets the delay. She makes that decision about twice a week, it takes her eleven minutes, and when she gets it wrong the cost is a phone call from a customer and sometimes a credit note. The information she wished she had was not a temperature. It was the penalty clause in each of the three contracts.

At the machine builder the inventory came out at twenty-six decisions. The largest was the freeze date: the moment after which the design stops changing, so that the shop can build. The engineering manager makes it once per machine, it takes him a week of argument, and when he gets it wrong the cost is either a redesign in week eight or a customer who wanted a feature that was possible in week three. The information he wished he had was a list of which open changes would actually affect the frame that had already been ordered.

Neither of those decisions is in any MES feature list. Both of them are the reason the plant would buy one.

The inventory is also a filter, and this is the part that saves money. A plant with forty-one decisions does not need forty-one automations. It needs the nine that carry the money, and it needs them to be right, and the other thirty-two can stay where they are, in the shift book and in people's heads, because the cost of getting them wrong is small and the cost of automating them is not. I have watched projects die of ambition: a scope of two hundred decisions, a budget for twenty, and a delivery that satisfies nobody. The inventory is how you find the twenty.

## What a Tool Is

There is a reason the word in the title is *tool* and not *module* or *connector*, and it comes from the workshop rather than from software.

A joiner's toolbox contains a plane, a chisel, a marking gauge, a try square. Each of them is a shape that fits a hand and a task. None of them is general. A chisel is a bad hammer and a hammer is a bad chisel, and the reason a joiner owns both is that the work is made of different moments, and each moment has a shape. The craft is not in the wood and it is not in the arm. It is in the fit between the tool and the moment, and a joiner who has to make do with a general tool is a joiner who is slower than his grandfather.

The tool I am describing is called, in AgentBridge, a plugin, and mechanically it is the least impressive object in this book. It is a compiled .NET assembly, a file with a `.dll` extension, dropped into a folder called `Tools/`. The host watches the folder. When a new assembly appears, the host loads it, reads its public methods, and derives from them the interface the agent will use: the name of the tool, the parameters it takes, the types it returns, the description the model will read when it decides whether to call it. There is no registration file, no schema to maintain, no service to start. The time between dropping the file and the agent being able to call it is about thirty seconds.

That is the whole trick, and it is worth being precise about why it matters. The interface is derived from the code, which means the code is the single source of truth. There is no second document to fall out of date, no YAML schema that says a parameter is a string when the method takes an integer, no protocol hop between the agent and the function it wants to run. The agent calls the method in the same process, in the same memory, with the same types, and the call takes microseconds rather than the tens of milliseconds of a network round trip. When the plant's engineer changes a parameter, the agent sees the change at the next load, because there was never a copy.

![Diagram](../../assets/diagrams/d08-plugin-anatomy.IT.svg)

Around every call there is a sandbox. The tool declares what it may touch --- which database, which file path, which network address --- and the host enforces the declaration. A tool that tries to open a connection it did not declare fails, and the failure is logged with the same timestamp as the call. This is not a security feature bolted on at the end. It is what makes it possible to let a plant's own engineer write a tool: the blast radius is written on the first page of the source.

I watched the sandbox being tested by a man who had never written a plugin before. His name is Elia, he is twenty-six, he is the second maintenance technician at the glassworks, and he had been given the job because he was the only person in the building who could read a PLC program without swearing. He sat at a laptop in the office beside line two, with the fan on because the window does not open, and wrote a tool that returns the last time a mold was changed on any of the four forming machines. It took him two afternoons, most of which he spent on the database query rather than on the tool.

The tool declared that it needed read access to one table and nothing else. When Elia, testing it, left in a line that opened a file on the plant's shared drive, the call failed with a message that named the file and the declaration, and the failure appeared in the log next to the successful calls. He read the message, deleted the line, and dropped the assembly into `Tools/` again. Thirty seconds later the agent could answer a question that had previously required walking to the machine and looking at a laminated sheet clipped to the guard.

That is the entire training program for a tool author, and it is shorter than the training program for the MES terminal next door. It is short because the failure is legible. A system that tells you exactly what it refused and why can be learned by a person with a specific problem and two afternoons. A system that fails with a stack trace and a support ticket cannot.

A tool, in this sense, is not a small program that does everything. It is a shape for one decision. At the glassworks I counted eleven tools in the first release: read the furnace zones, read the cullet ratio by batch, read the takt time by station, propose a pull-rate change, propose a changeover move, read the three open orders with their penalties, write a note for the shift leader, call the furnace technician, and two more that I have forgotten. None of them is clever. Together they are the difference between a system that can see the drift and a system that can do something about it.

## Speaking the Plant's Language

The last thing a study has to establish is the vocabulary, and it is the one that consultants skip because it looks like a detail.

Every plant has its own words. At the glassworks, a batch of cullet is not "recycled material"; it is *rottame*, and it is classified by color and by source, and the classification matters because green cullet in a flint batch is a defect. A shift is not "shift A"; it is *mattina*, *pomeriggio*, *notte*, and the night shift has its own conventions about who calls whom. A reject is not "quality failure"; it is one of nineteen reason codes, and the nineteenth, *altro*, is where everything goes when nobody wants to choose.

At the machine builder, a subassembly is not a "component"; it is a *gruppo*, and the word carries an implication about who is responsible for it. A change is not an "ECO"; it is a *variante*, and there are two kinds, one that the customer pays for and one that the company absorbs, and the difference is the whole argument.

A tool that speaks the vendor's language forces the plant to translate itself. I have seen this happen, and it is expensive in a way that never appears in a project budget. The operator reads "quality failure" on a screen, thinks "that is not what this is," picks the closest code, and the data becomes a lie that everyone has agreed to tell. Six months later the quality manager runs a Pareto chart and finds that the top reason for scrap is *other*, at thirty-one percent, and nobody can say what it is, because the system did not have a word for it.

The tool is where the vocabulary lives. Its parameters are named in the plant's words, its reason codes are the plant's nineteen, its shifts are *mattina* and *pomeriggio* and *notte*. This sounds like cosmetics. It is not. It is the difference between a system that records what happened and a system that can be asked a question in the language the answer will be used in. When the agent decides to slow the pull rate, it does not write "adjustment applied to process parameter." It writes what the shift leader would have written, in the shift book, in the words the plant uses, and that is why the shift leader reads it.

## The Objection About Scale

The objection is practical and it comes from anyone who has run a software business. *If every company gets its own tool, there is no product. There is a consultancy with a compiler. No two plants run the same software, support is a nightmare, and the bill never ends.*

It is a serious objection, and the honest answer has three parts.

The first is that the alternative also never ends. A four-hundred-page requirements document is not free. It takes a year to write, it is obsolete the day it is signed, and it produces an implementation that the plant cannot change without calling the vendor. I have read those documents. They are written in the passive voice, they describe a company that does not exist, and their real function is to protect both sides from the argument they should be having. The tailored tool costs less than the document, because the document is a description of a tool and the tool is the tool.

The second is that the tool is small because the host is large. The eleven tools at the glassworks came to about nineteen hundred lines of code. The machine builder's came to twenty-three hundred. That is not a product; it is a page of arithmetic. What makes it possible is that everything difficult --- the model, the memory, the scheduler, the voice bridge, the document engine, the sandbox, the audit log --- is in the platform, shared by every customer, maintained once. The scale is in the host. The fit is in the tool. A company that tried to do this without a shared host would be writing a factory operating system for every customer, and it would die, and it would deserve to.

The third part is the discipline, and it is the part I would put in a contract. A tool that grows past a certain size is a sign that the study was wrong, not that the tool needs to grow. My rule of thumb is two thousand lines and twenty tools for a first release, and a quarterly revision of two days thereafter. If a plant needs more than that, the problem is not the tool. It is a process that nobody has decided, and the tool is being asked to decide it by accident, in code, without a meeting. That is how bespoke software becomes a prison: not by being tailored, but by being tailored to a process that was never designed.

So the answer to the objection is that the tailored tool is not the opposite of a product. It is the last mile of a product, and the last mile is where all the value and all the cost have always been. A suit off the rack fits nobody and costs little. A suit made to measure fits one person and costs more. What the industry has been selling for thirty years is a suit off the rack with a tailor's telephone number, and the telephone number is the consultancy that never ends.

## The Seam

There is one more thing to say about tools, and it is the reason they belong in the anatomy of a decider rather than in a chapter about integration.

A tool is a seam. On one side is the company: its words, its formats, its rules, its history, its idea of what a shift is. On the other side is the agent: a general reasoner with a memory, no local knowledge, and no hands. The tool is the only place where the two meet, and because it is the only place, it is also the place where the boundary can be inspected. You can read the tool. You can see what it can touch. You can change it without changing the agent, and you can change the agent without changing the tool, and the seam holds.

This is the practical meaning of the phrase in the title. The trade is not the software. The trade is knowing which nine decisions carry the money, what the plant calls them, and what a person would have done. The tool is where that knowledge is written down in a form a machine can execute. A company that has done the study can build the tool in a month. A company that has not done the study will spend a year building a tool for the wrong nine decisions, and it will be a very good tool.

At the glassworks, the first tool I watched being dropped into the folder was the one that reads the cullet ratio by batch. It appeared in the folder, and half a minute later it returned a number that the shift leader had been estimating by eye for years. She looked at it, and then she said the thing that every plant says when the data finally arrives in its own language: "That is not what I thought it was."

The tool reads data. But data, before it is read, has to have a shape, and most of the shape in a factory is wrong. The next chapter is about the shape.
