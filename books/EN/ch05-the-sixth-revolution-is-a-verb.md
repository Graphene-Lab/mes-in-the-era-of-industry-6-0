# Chapter 5 --- The Sixth Revolution Is a Verb

Sunday afternoon in a plant that anodizes aluminum profiles is the quietest hour of the week. The extrusion press is cold, the cranes are parked, and the only sounds are the hum of the rectifier room and the periodic sigh of a compressed-air dryer. The plant is outside Lecco, at the end of a road that runs along a stream, and on a Sunday in October 2024 there is nobody in the building at all.

At 14:20 the chiller that serves the anodizing line trips on a high-pressure fault. The tank that should be at nineteen degrees begins to climb. The controller on the line notices, because that is what controllers do, and it writes the alarm to its own log, and it turns on a red lamp above a tank that nobody is standing next to. The SCADA system notices too, and it writes the alarm to its archive, and it increments a counter on a screen in an empty control room.

The monitoring service that the company bought two years earlier notices as well, because it was configured to watch that controller, and it does the thing it was configured to do: it sends an email. The email goes to an address that was created during the project, `impianto.alert@` followed by the company's domain, which forwards to the integrator's ticketing system and to the owner's mailbox. The integrator's ticket is opened automatically and assigned to a queue that is read on Monday. The owner's mailbox receives the message at 14:21 on Sunday, and he does not see it, because it is Sunday, and because the message has a subject line in English that begins with the word *warning*, and because he gets about forty of them a week.

At 6:20 on Monday the owner, Enrico Bassi, walks into the plant, smells the tank before he sees it, and understands. The bath is at twenty-six degrees and has been for hours. The line cannot start until it is back at temperature, which takes four hours, and the batch that was in the tank on Friday has to be stripped and re-run. The first saleable meter comes off the line at 21:20 on Monday. From the trip to the restart is thirty-one hours, of which about four were necessary and twenty-seven were the time it took for a message to travel from a machine to a man who was not there.

The system knew. Every part of it knew. The controller knew, the SCADA knew, the monitoring service knew, and the email knew. What none of them could do was turn off the valve, call the maintenance number, or wake a person up. They were, in the most literal sense, verbs without a subject.

## Four Verbs

The vocabulary for what was missing was not invented by the software industry. It was invented by a fighter pilot.

John Boyd flew in the Korean War and spent the rest of his career thinking about why some pilots win a fight and others lose one, and his answer, which he briefed for decades in a presentation called *Patterns of Conflict*, was that the winner is not the one with the faster aircraft but the one who completes a cycle faster: observe, orient, decide, act, and then observe again, with the new observation shaped by the action just taken.

I heard the loop explained once by a retired air force colonel, in a hotel conference room in Rome, to an audience of manufacturing managers who had come for a different talk. He drew it on a flip chart in about ninety seconds, and then he said the thing that made the room go quiet. The loop is not four steps, he said. It is one step that happens four times, and if any of the four is slow, the whole thing is slow, and the enemy is inside your loop before you have finished orienting.

![Diagram](../../assets/diagrams/d05-agent-loop.svg)

Look at the diagram. Observe the plant. Understand the company. Decide. Act through a tool. Log the decision. And then observe again, with the log as part of what you observe. The shape is Boyd's, and the difference from the dashboard is the arrow that leaves the box marked *act* and lands back on the plant. In the apparatus of Industry 4.0, that arrow did not exist. The loop ran from the sensor to the screen to the person, and then it stopped, and the person started a different loop in a different room with a different set of tools, usually a telephone and a meeting.

The four verbs are ordinary words, and the ordinariness is deliberate. The revolution, if that is the word, is not in the nouns. It is in the fact that a system can now perform the verbs on the real plant, at the speed the plant produces events, and leave a record of having done so.

## The Long Lineage

It would be dishonest to present this as a thing that appeared from nowhere in 2024. The ambition is old, and it failed twice before, and the failures are instructive.

In the 1970s a group at Stanford built a program called MYCIN that could diagnose blood infections and recommend antibiotics. It worked, in the sense that its recommendations were judged as good as or better than those of the physicians who tested it, and it was never used in a hospital, because it took too long to consult, because the doctors did not trust a machine that could not explain itself in their terms, and because the legal and ethical questions had no answers. The knowledge in MYCIN was hand-written: several hundred rules, each one typed by a person who had interviewed an expert.

In 1980 a group at Carnegie Mellon built a program called XCON, later R1, that configured orders for Digital Equipment Corporation's computers. This one went into production, and it was a genuine commercial success for a while, reportedly saving the company tens of millions of dollars a year by getting configurations right the first time. And then it became a maintenance burden, because every new product line required new rules, and the rules interacted, and the people who understood the interactions retired.

Both systems were brittle in the same way. Their knowledge was a set of rules written by hand, and a rule-based system is only as good as the imagination of the person who wrote the rules. The world has more cases than the rule writer thought of, and every case outside the rules is a failure with no graceful degradation.

Then came the statistical turn, and the transformer paper of 2017, and in November 2022 a chat interface that made the whole thing visible to people who do not read papers. What the models of that generation could do was understand language and produce it. What they could not do, at first, was anything else. In 2023 the model interfaces learned to call functions: to emit a structured request for an action, have the caller perform it, and receive the result. By 2024 a model could be given a set of tools and a goal, and could choose among the tools, in sequence, adjusting as results came back. In November 2024 the Model Context Protocol appeared as a common way to describe and govern those tools, so that a model could reach a system without the system having to be rebuilt for it.

The lineage matters because it tells you what changed. MYCIN's knowledge was rules. XCON's knowledge was rules. The model's knowledge is a compressed statistical representation of an enormous amount of text, which is a different and stranger thing, and it is very good at language and very bad at arithmetic it has not been given a tool for. What the last two years added is not intelligence. It is hands.

## What AgentBridge Is

AgentBridge is the name I gave to the thing I have been building, and I want to describe it precisely, because the precision is the argument.

It is a host process with a core inside it. The host owns the conversation, the schedule of work, the memory, and the connections to the outside world: a SIP stack so that it can make and receive telephone calls on ordinary telephone lines, a Telegram bot so that a person can talk to it from a telephone without installing anything, and an HTTP endpoint that speaks the OpenAI-compatible API so that any client that can talk to a model can talk to it. The core is the loop: it takes an objective, looks at the state of the world, decides what to do next, does it, and looks again.

The hands are plugins. A plugin is a .NET assembly, compiled, sitting in a folder called `Tools/`. It inherits from a base class, it exposes methods, and those methods are the tools. The interface is not written by hand in a schema file and then implemented separately; it is derived from the code itself. The agent reads the signature, the parameter names and types, and the documentation attached to the method, and that is what it sees when it decides what it can do. This sounds like a detail of software engineering. It is the detail that makes the rest work, because it means the description of the tool and the behavior of the tool cannot drift apart. There is one source of truth, and it is the compiled code.

When the agent calls a tool, the call is a method invocation inside the same process. There is no HTTP request, no message queue, no serialization of arguments into a payload and back, no protocol hop between the decision and the action. The method runs in the host, in the same memory space, in microseconds. A plugin dropped into the folder is discovered and live in about thirty seconds, without a restart and without a redeployment. Every call passes through a sandbox that operates at the application level: before the method body executes, the arguments are checked, the permissions are checked, the file paths are confined, the quotas are enforced. The sandbox is not a container and not a virtual machine. It is a boundary drawn in the code around what a tool is allowed to touch, which is the right place for it, because the thing that needs bounding is not the process but the intention.

Memory is deterministic. What the agent did, when, with which arguments, and what came back is written to a store that can be read and replayed, not held in a context window that changes shape as the conversation grows. This matters more than it sounds. A system that remembers by keeping the recent past in a buffer is a system whose memory is a function of how much has happened since. A system that remembers by writing down what it did is a system you can audit on Tuesday for something that happened on Sunday.

And the whole thing runs where the data is: on a server in the plant's own network, or in the company's private cloud, which is the subject of a later chapter.

There are three things it is not, and each of them matters more than the list of things it is. It is not a coding agent. This is the first thing people assume, because the most visible agents of the last two years write software, and because a system that can call tools sounds like a system that can write them. AgentBridge does not write software on the plant floor and does not modify its own plugins. The plugins are compiled by engineers, reviewed, and versioned, and the agent chooses among them. The distinction matters for the same reason that a surgeon does not forge the scalpel.

It is not a chatbot with a plugin folder. A chatbot answers; this thing acts, and then it looks at what happened. The difference is not the quality of the language. It is that the loop closes, and that the closing is recorded.

It is not a cloud service, and the reason is not ideological. A factory's data is heavy, private, and often regulated, and the decisions have to happen in milliseconds, and neither of those conditions is met by sending the plant's telemetry to a datacenter and waiting for an answer. The agent lives inside the walls, and it reaches out only for the things that live outside them, such as a customer's email or a language model that is better than the one on the local machine.

The Model Context Protocol is supported, and it is worth being precise about what for. MCP is a way to describe tools and their permissions to a model, and AgentBridge uses it to reach systems it does not own: a third-party service, a partner's API, a tool that somebody else maintains. It is interoperability, at the edge. It is not the internal mechanism, because the internal mechanism is a method call, and a method call does not need a protocol.

## Three Differences

So what makes this different from Industry 4.0 with a chatbot attached? Three things, and they are not technical.

The first is decision authority inside a declared envelope. The agent is not asked to be wise. It is told, in a document that a plant manager signs, what it may decide alone, what it may decide and report, what requires a second key, and what is forbidden. Inside that envelope it acts without asking. Outside it, it stops and asks. The envelope is the innovation, and it is not a software feature; it is a business decision that the software is built to respect.

The second is action on the real world through tools. Not a recommendation in a chat window, but a set point changed, a work order resequenced, a purchase requisition created, a telephone call placed to a supplier, a document generated and sent. The action is the test. A system that can only advise is a system whose advice can be ignored, and advice that can be ignored is advice that will be ignored at the exact moment it matters, which is the moment when the person is busy.

The third is accountability: a log, a reason, and a name. Every action the agent takes is written down with the observation that triggered it, the alternatives it considered, the envelope it consulted, and the tool it called. A person can read the log on Tuesday and disagree with Sunday. And there is a name attached, which is the name of the company that runs it, because the agent is not a legal person and cannot be sued, and pretending otherwise is how a serious project becomes a scandal.

Put those three together and you have something that Industry 4.0 did not have, which is a system that can be held responsible for an outcome. That is what the word *agent* means in the ordinary language, before the software industry borrowed it. An agent is someone who acts on your behalf and answers for what they did.

## The Objection of the Brittle Expert

The objection is the obvious one, and it comes in two halves.

The first half says: we have been here before. Expert systems promised to capture the judgment of the best engineer and failed because the world was larger than the rules. A language model is a statistical approximation of text, and text is not the plant. It will be confidently wrong in ways that are harder to detect than a missing rule, and it will do so at the speed of a machine.

The second half says: a model that hallucinates has no place near a furnace.

Both halves are correct about the risk, and the architecture is the answer, so let me give it in the order it happens.

The agent does not read a temperature from its memory of what temperatures usually are. It calls a tool, the tool reads the sensor, and the number that comes back is the number the sensor produced. The model's job is to decide *which* tool to call and *what* to do with the result; the number itself is never generated by the model. This is the single most important design decision in the system, and it is the reason the word *hallucination* does not apply to the measurement. A model can be wrong about which tool to call, and the log will show it, and the envelope will bound the damage. It cannot be wrong about the temperature, because it did not produce the temperature.

The brittleness of MYCIN and XCON came from the same place: their knowledge was written by hand, in rules, by people who had to imagine every case in advance. The knowledge in an agent-run factory is not written in rules. It is in the company's own code, in its own data, in its own procedures, exposed as tools with signatures. When the plant changes, the code changes and the tools change with it, and there is no separate knowledge base to maintain and no rule writer to keep on the payroll. That does not make the system correct. It makes it maintainable, which is the difference between a system that fails once and a system that fails forever.

And the last part of the answer is the envelope, which is the subject of the next chapter. A model with unbounded authority is dangerous. A model with an envelope, a sandbox, a log, and a person who can revoke it is a colleague with a probation period. The question is not whether the agent can be wrong. Of course it can. The question is whether, when it is wrong, the plant finds out in seconds and the record shows why.

## The Unexpected Is the Product

There is a habit of mind in manufacturing that treats the factory as a process that runs. The process is designed, the line is balanced, the schedule is issued, and the job of management is to keep the process inside its design. From that point of view, the unexpected is a defect: a deviation, an incident, a loss.

I have come to think it is the opposite. A factory is not a process that runs. It is a process that is interrupted, and the interruptions are where the money is made or lost. The furnace that drifts. The supplier who is late. The customer who calls at 6:52 and wants to know about Friday. The tool that breaks at 2:15 in the morning. None of these are in the design. All of them are the actual work.

A system that only executes is blind to its own product, because its product is the handling of the interruption, and the handling is not in the plan. This is why the MES of the last thirty years, which was built to execute and record, has so little to say about the moments that determine the month. It can tell you that the order was late. It cannot tell you what it did about it, because it did nothing.

The agent's product is precisely those moments. It is built to notice the drift, to know what the last three drifts cost, to act inside its envelope, and to write down what it did. The thirty-one hours in Lecco are its natural subject: not the tank, which was fine, and not the chiller, which was fine until it was not, but the twenty-seven hours in which a plant knew something and did nothing.

The word for that is not intelligence. It is agency, and it is a verb, which is why the sixth revolution is not a machine you can photograph. You can photograph the robot. You cannot photograph the decision, except in the log where it was written down, which is a poor photograph and a very good record.

"Decide" is an easy word to say. It is the word everyone in this industry uses when they want to sound modern, and it covers everything from a thermostat to a board of directors. The next chapter makes it precise, because a system that decides without a boundary is not an agent. It is a hazard with a good vocabulary.
