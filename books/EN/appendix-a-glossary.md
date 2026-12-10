# Appendix A --- A Glossary of the New Language

The vocabulary of manufacturing software is old, borrowed and badly translated. This glossary defines the terms as this book uses them, in plain language, with the chapter where the term does its work.

**Agent.** A software system that is given an objective, decomposes it into steps, chooses tools, acts, observes the result and adjusts the plan. In this book, an agent is not a chatbot with a longer prompt. It is a system with authority inside an envelope, a memory and a log.

**AgentBridge.** The host and the plugins that make an agent run inside a company. It runs on the company's own hardware, speaks the OpenAI API to clients, exposes MCP for interoperability, answers the telephone over SIP, and gives the agent compiled libraries as tools. It is the subject of Chapters 5, 7, 8 and 11.

**API gateway.** The single door through which a client reaches a system's services. It is where identity, rate limits and audit can be enforced once, instead of in every service. Chapter 13.

**As-built record.** The record of what was actually made: materials, parameters, machines, people, times, results. It is what an auditor asks for after the fact. The MES exists to produce it; the argument of this book is that producing it is not enough.

**ATO (assemble-to-order).** A form of production in which the product is built from standard modules after the customer's order fixes the configuration. Chapter 18.

**B2MML.** Business To Manufacturing Markup Language, the XML implementation of the ISA-95 vocabulary. It is how an ERP and an MES can exchange orders, schedules and reports without inventing a private dialect.

**Batch record (EBR and MBR).** The Master Batch Record is the approved recipe and its instructions; the Electronic Batch Record is the signed, continuous record of one execution of it. Chapter 15.

**BOM (bill of materials).** The list of parts that go into a product, arranged in levels. Read upward it describes the product; read downward it says what to buy and make. In engineer-to-order work it belongs to the order, not to the catalogue. Chapters 2 and 16.

**Changeover.** The work of moving a line or machine from one product, format or code to another. In high-volume production it is one of the largest controllable losses. Chapter 14.

**Critical Chain.** A planning method that protects the dates that matter by concentrating buffer on the chain of dependent tasks, rather than on every task. Chapter 16.

**Decision envelope.** The written boundary of what an agent may decide without asking: money, time, safety, customer promise. It is a business document, not a software setting. Chapters 6 and 27.

**Decision latency.** The time between the moment a fact becomes knowable and the moment a decision is taken. It is the quantity this book puts at the center of the economics. Chapter 28.

**Digital twin.** A living model of the plant, fed by the plant, used to try a decision before paying for it. Not a 3D picture. Chapter 24.

**Dispatch.** Sending the next work to a station, an operator or a work center, in the order the plan intends. Chapter 10.

**ECN (engineering change notice).** The formal act of changing a design, with the documents, the parts and the units already in production all brought into line. Chapter 16.

**Edge computing.** Processing at or near the machine, so that a decision can be taken in milliseconds and survive a broken link to the cloud. Chapters 7 and 9.

**ETO (engineer-to-order).** A form of production in which each order is a project with its own design, BOM, routing and history. Chapter 16.

**Genealogy.** The parent-child relation between materials, components and finished goods: which lot went into which batch, which component into which unit. Chapters 15, 18 and 19.

**Golden batch.** The batch whose conditions produced the best result, captured so that the conditions can be recognized and reproduced. Chapter 24.

**Historian.** The database that keeps time-stamped process data for years, at the frequency the plant produces it. It is a memory, not a judgment. Chapters 1 and 9.

**IEC 62443.** The family of standards for industrial automation and control-system security. It is the reference for segmentation, zones, conduits and hardening. Chapter 7.

**ISA-88 / IEC 61512.** The standard for batch control: recipes, procedures, units and the model that separates the product from the plant that makes it. It is the grammar behind the Master Batch Record. Chapter 15.

**ISA-95 / IEC 62264.** The standard that organizes the factory into levels, from the process at level zero to the ERP at level four, with manufacturing operations at level three. Published in 2000. Chapters 1 and 2.

**JWT.** JSON Web Token, a signed token that carries identity and permissions. It is how an agent can act as a user of an ERP without being given the database. Chapter 13.

**Kill switch.** The control that stops an agent's authority immediately, without negotiating and without waiting for a graceful shutdown. It is the last of the five controls in Chapter 27, and the one that must be tested before it is needed.

**Knowledge graph.** A memory of entities and relations --- order, material, machine, person, defect, document --- that lets a question walk from a symptom to a cause. Chapter 25.

**Little's Law.** The relation between work in progress, throughput and cycle time: WIP equals throughput times cycle time. It turns a production habit into an arithmetic promise. Chapters 10 and 28.

**MCP (Model Context Protocol).** A standard way for a model to reach tools and data outside itself. In AgentBridge it is an interoperability channel, not the internal architecture, and in this book it is also a governance boundary: it defines what the agent may touch. Chapters 5 and 27.

**MES (manufacturing execution system).** Software that tracks and documents the transformation of raw materials into finished goods, at level three of ISA-95. The acronym was coined in the early 1990s. Chapters 1 and 2.

**MES-Tool.** The per-company plugin that gives the agent hands in that company's own data formats, protocols and documents. It is built after a study of the company, not before. Chapter 8.

**MOM (manufacturing operations management).** The collective name for the systems at ISA-95 level three: MES, laboratory systems, warehouse systems, maintenance systems. It is what the standard calls the layer before it becomes a product. Chapter 1.

**mTLS (mutual TLS).** A connection in which both sides present a certificate, so that a service knows not only that the channel is encrypted but who is at the other end. Chapter 7.

**OEE (overall equipment effectiveness).** Availability times performance times quality. Defined by Seiichi Nakajima in 1982 as part of total productive maintenance. The claim that 85 percent is "world class" is a myth worth retiring. Chapters 10 and 14.

**OODA loop.** Observe, orient, decide, act: John Boyd's description of how a fighter pilot, or a factory, turns a changing situation into action faster than the other side. Chapter 5.

**OPC UA.** The platform-independent industrial communication standard, published in 2006 and standardized as IEC 62541. It is how a plant exposes its data with a name and a type, not just a number. Chapter 9.

**PLC (programmable logic controller).** The industrial computer that closes the control loop at level one, invented in 1969 to replace relay panels. It is fast, deterministic and deliberately narrow. Chapter 2.

**Plugin.** In AgentBridge, a compiled .NET assembly in the `Tools/` folder whose methods become the agent's tools. It is loaded in process, its interface is derived from the code, and it can be added while the system runs. Chapter 8.

**RAG (retrieval-augmented generation).** A pattern in which a model is given a selection of documents before it answers. It is useful, and it is not the same as a deterministic memory: the selection is a second inference, and it costs tokens and time. Chapter 5.

**RAMI 4.0.** The German reference architecture for Industrie 4.0, published as DIN SPEC 91345 in 2016. It gives the stack a vocabulary, not a decision. Chapter 3.

**Red teaming.** Deliberately attacking a system, or its rules, to find the case in which it fails before a customer does. Chapter 27.

**SCADA (supervisory control and data acquisition).** The system at level two that supervises a process and presents it to an operator. It is a control room, not a decision-maker. Chapter 1.

**SPC (statistical process control).** The use of control charts, introduced by Walter Shewhart in 1924, to distinguish a process that is varying from a process that has changed. Chapter 14.

**Takt time.** The rhythm imposed by demand: available production time divided by the quantity the customer requires. The German word for the beat of a metronome. Chapter 14.

**Tool.** In this book, the unit of capability an agent is given: a method, a library, a permission. A tool is not a script and not an endpoint; it is a function the agent can call and whose result it can see. Chapters 5 and 8.

**UNS (unified namespace).** One coherent naming and data layer across OT and IT, so that every signal has one path and one meaning. Chapter 9.

**WIP (work in progress).** The material that has entered production and has not yet become finished goods. Its quantity is a promise about time. Chapters 10 and 17.

**21 CFR Part 11.** The United States regulation, issued in 1997, for electronic records and electronic signatures in regulated manufacturing. It is why an electronic batch record has an audit trail and a signature. Chapter 15.
