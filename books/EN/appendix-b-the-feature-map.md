# Appendix B --- The Feature Map


This appendix is the accounting. Every capability listed in the working brief behind this book --- the list a serious MES is expected to cover --- appears here, with a plain-language description and the chapter where the book treats it. The map is not a specification and it is not a scorecard. It is a way for the reader to move from a capability they care about to the part of the argument that discusses it.

A word about the shape of the list. The first part collects the capabilities that any manufacturing execution system is expected to have, whatever it makes. The second part collects the capabilities that change with the form of production: a glassworks and a pharmaceutical plant do not need the same MES, and the difference is not a matter of degree. The last section of the second part is the conclusion the list itself implies: there is no universal MES, only a portfolio of capabilities fitted to a company.

## Part I --- Cross-cutting capabilities

### Execution and production control

**Detailed planning and scheduling.** Turning orders into a granular sequence with material, capacity, machines, labor and priority. *Where:* Chapters 10 and 14.

**Assignment and dispatch of work orders.** Sending the right instruction to the right station, operator or work center. *Where:* Chapters 10 and 17.

**Work-in-progress management.** Real-time visibility of where every order and every component actually is. *Where:* Chapters 10 and 17.

**Resource and labor management.** Allocating machines, equipment, skills and workload without overloading either. *Where:* Chapters 10 and 26.


**Document and work-instruction control.** Delivering the correct drawing, procedure and instruction to each operation. *Where:* Chapters 12 and 26.

**End-to-end orchestration.** Coordinating orders, materials, resources, quality and machines as one flow. *Where:* Chapters 10 and 13.


### Quality and traceability

**In-process quality management.** Watching quality parameters in real time, from goods receipt to final test. *Where:* Chapters 14 and 19.

**Track and trace, genealogy.** Linking every component, by lot, serial or batch, to operations, machines, people and parameters. *Where:* Chapters 15, 18 and 19.

**Full reconstruction of product history.** Supporting recalls, regulatory compliance and root-cause analysis from the record. *Where:* Chapters 15 and 19.

**Predictive quality.** Detecting the preconditions or anomalous patterns before the defect appears. *Where:* Chapters 18 and 22.


**Correlation-based quality management.** Finding the relations between process parameters that precede a defect. *Where:* Chapters 22 and 25.


### System integration and orchestration

**Bidirectional ERP integration.** Receiving production orders and returning consumptions, progress, quality and costs. *Where:* Chapter 13.

**Connectivity to field systems (OT).** Interfacing with PLCs, SCADA, IoT sensors and machines. *Where:* Chapter 9.

**APIs and interoperability.** RESTful interfaces to PLM, supply chain, automation and other components. *Where:* Chapters 9 and 13.

**Production data hub.** One place where production data and documentation are collected and distributed. *Where:* Chapters 7 and 9.


**Configurability, low-code and no-code.** Adapting flows, rules and interfaces without a software project every time. *Where:* Chapters 8 and 21.

**Interoperability and composability.** Modular integration into complex IT and OT ecosystems. *Where:* Chapters 8 and 13.


### Data, analytics and performance

**Automated data collection.** Continuous acquisition of production, machine-state and process data. *Where:* Chapter 9.

**Real-time analysis.** Dashboards and reports updated fast enough to act on. *Where:* Chapters 10 and 25.

**OEE calculation.** Availability times performance times quality, computed automatically. *Where:* Chapters 10 and 14.

**Real-time dashboards and reports.** KPI, order status and production performance visible as they change. *Where:* Chapters 10 and 25.


**Advanced and predictive analytics.** Using history and models to say what is likely to happen next. *Where:* Chapters 22 and 25.

**Prescriptive and process analytics.** Identifying bottlenecks and prescribing the action that removes them. *Where:* Chapter 25.

**Process intelligence.** Mining the process as it is actually executed and comparing it with the design. *Where:* Chapter 25.

**Knowledge graph and data fabric.** Semantic links between orders, materials, machines, people and defects. *Where:* Chapter 25.


**Natural-language data access.** Asking the MES, the historian and the analytics in ordinary words. *Where:* Chapter 25.

**Automatic report and UI generation.** Producing the operational report or dashboard a question needs. *Where:* Chapters 12 and 25.


### Maintenance and asset management

**Maintenance management.** Planning preventive work, raising requests and recording interventions. *Where:* Chapters 14 and 20.

**Machine-state monitoring.** Detecting stops and their impact in real time. *Where:* Chapters 10 and 20.

**Predictive and prescriptive maintenance.** Forecasting a failure and naming the corrective action. *Where:* Chapter 20.


### Artificial intelligence, machine learning and agentic AI

**AI and machine-learning integration.** Automating configuration, optimizing processes and analyzing what comes next. *Where:* Chapters 8 and 22.

**Autonomous AI agents.** Accepting a goal, decomposing it, choosing tools, acting and adjusting the plan. *Where:* Chapters 5 and 10.

**Agent studio and multi-agent orchestration.** Distributing preconfigured or custom agents across complex workflows. *Where:* Chapters 10 and 27.

**LLM-assisted configuration.** Generating work instructions and configuration from existing documents. *Where:* Chapters 8 and 29.


**Model Context Protocol as AI governance.** Defining responsibility boundaries, human oversight and auditability. *Where:* Chapter 27.

**AI observability and transparency.** Tracing the sources of a decision and its margin of confidence. *Where:* Chapter 27.


### Digital twin and simulation

**Digital twin as a central data hub.** A living model of the process for continuous analysis and optimization. *Where:* Chapter 24.

**What-if simulation.** Testing alternative scenarios, product mixes and simulated failures. *Where:* Chapter 24.

**Golden batch replication.** Finding and reproducing the conditions of an optimal batch. *Where:* Chapter 24.

**Immersive training.** Digital-twin environments in AR and VR for complex procedures. *Where:* Chapter 26.


### IIoT, edge computing and advanced connectivity

**Edge processing for ultra-low latency.** Running models and control logic at the machine, not in the cloud. *Where:* Chapters 7 and 9.

**Unified namespace and streaming.** One coherent, real-time data layer between OT and IT, with one connection to the broker. *Where:* Chapter 9.

**5G and advanced industrial networks.** Private 5G, OPC UA and MQTT as the transport of the plant. *Where:* Chapter 9.

**Semantic context and knowledge graph.** Organizing data by relation, not only by the ISA-95 hierarchy. *Where:* Chapters 9 and 25.


**Cloud-native and containerized architecture.** Deployment on Kubernetes, high availability, simplified updates. *Where:* Chapter 7.

**Hybrid edge-cloud deployment.** Critical functions on premises, analytics in the cloud. *Where:* Chapter 7.


### Augmented reality, XR and operator support

**Step-by-step AR work instructions.** Visual instructions overlaid on the machine, with both hands free. *Where:* Chapter 26.

**Material navigation and localization.** Guiding the operator to the exact position of a component. *Where:* Chapter 26.

**AR process-data visualization.** Overlaying live data on the equipment or the part. *Where:* Chapter 26.

**Immersive XR training.** Training on complex procedures and emergency scenarios in extended reality. *Where:* Chapter 26.


### Software architecture, composability and low-code

**Cloud and SaaS architectures.** Scalability, remote access and lower start-up cost. *Where:* Chapter 7.

**Modularity and composability.** Implementing only the functions needed and integrating them into the existing ecosystem. *Where:* Chapter 8.

**Composability and microservices.** Assembling and reconfiguring independent services through open APIs. *Where:* Chapters 8 and 13.

**Low-code and no-code extensibility.** Letting business users change interfaces, flows and logic. *Where:* Chapters 21 and 29.


**Multi-site support and centralization.** Managing processes and master data across several plants. *Where:* Chapters 20 and 21.


### Security and governance

**Security by design.** Architectural security, domain segmentation and DevSecOps. *Where:* Chapters 7 and 27.

**Mutual TLS.** Mutual authentication between services. *Where:* Chapter 7.

**Cyber hardening and certification.** Conformity with IEC 62443-4-1 and simplified updates. *Where:* Chapters 7 and 27.

**AI governance and human oversight.** Guardrails, auditability and a trace of every decision. *Where:* Chapter 27.


### Sustainability and human-centric production

**Carbon and energy monitoring.** Consumption and emissions per process or per product. *Where:* Chapter 23.

**Context-aware energy optimization.** Energy intensity analyzed by batch, unit or shift, and acted on. *Where:* Chapter 23.

**Optimization based on human metrics.** Recommendations that account for wellbeing and cognitive load. *Where:* Chapters 23 and 26.

**Human digital twin with cognitive data.** Neuroergonomic planning from a model of the person's load. *Where:* Chapter 26.


**Cognitive-load reduction through contextual interfaces.** Showing less, at the right moment, in the right form. *Where:* Chapter 26.

**Inclusive and adaptive interfaces.** HMI that accommodates differences of age, ability and neurotype. *Where:* Chapter 26.


## Part II --- Capabilities by form of production

### A. Repetitive, high-volume production

**Takt time and line balancing.** Computing the rhythm demand imposes and checking that every station stays inside it. *Where:* Chapter 14.

**OEE oriented to downtime and changeover.** Concentrating improvement on stops and speed losses, not on product variability. *Where:* Chapter 14.

**Quality as process stability (in-line SPC).** Catching a drift before it produces scrap at volume. *Where:* Chapter 14.

**Predictive maintenance for line continuity.** Anticipating the failure that would stop the whole line. *Where:* Chapters 14 and 20.


**Format and code changeover management.** Making the change fast, coded and free of setting errors. *Where:* Chapter 14.

**Flow traceability rather than project traceability.** Genealogy at lot or time-band level, without serializing every piece. *Where:* Chapters 14 and 19.


### B. Process and batch production

**Recipe and Master Batch Record.** The approved specification: materials, equipment, parameters, sampling, instructions. *Where:* Chapter 15.

**Electronic Batch Record.** A continuous, digitally signed record of every event in the batch life. *Where:* Chapter 15.

**Non-conformity and automatic hold.** Blocking a batch the moment a parameter leaves its validated range. *Where:* Chapter 15.

**Lot and critical-component traceability.** Linking raw-material lots, process parameters and finished-product characteristics. *Where:* Chapter 15.


**Fixed capacity and plant bottlenecks.** Planning batches inside the real availability of reactors and lines. *Where:* Chapter 15.

**LIMS and laboratory integration.** Taking analytical results into the batch record, traceably. *Where:* Chapter 15.


### C. Project-based and engineer-to-order production

**One-order-one-BOM.** A bill of materials specific to the order, revised as the project evolves. *Where:* Chapter 16.

**Project lifecycle by phase, subassembly and operation.** Tracking progress by engineering, fabrication, assembly and test. *Where:* Chapter 16.

**Engineering Change Management in real time.** Making a design change operative at once, with document-to-part traceability. *Where:* Chapter 16.

**Finite-capacity planning and project conflicts.** Allocating scarce resources by priority, deadline, dependency and risk. *Where:* Chapter 16.


**Real-time project cost control.** Attributing materials, labor, subcontracting and energy to the project, and seeing the drift early. *Where:* Chapter 16.

**Technical documentation as a single source of truth.** Drawings, specifications and test procedures linked to the unit under construction. *Where:* Chapter 16.

**Critical Chain management.** Protecting critical dates under structural uncertainty rather than optimizing line rhythm. *Where:* Chapter 16.

**Native unit serialization.** Every machine or plant is a serialized entity with a complete history. *Where:* Chapter 16.


### D. Job-shop and high-mix, low-volume production

**Variability per job and per resource.** Performance distinguished by job, by machine and by the combination. *Where:* Chapter 17.

**Detailed routing and frequent setups.** Complex sequences, external operations, structured setup and tool changes. *Where:* Chapter 17.

**Finite-capacity scheduling under fragmentation.** Allocating different jobs to shared resources under precedence, tooling and setup constraints. *Where:* Chapter 17.

**Job and serial traceability.** Reconstructing the history of every piece or job, including outsourced operations. *Where:* Chapter 17.


**Documentation per code.** Delivering the correct drawing, NC program and instruction to each operation. *Where:* Chapter 17.

**Visibility on fragmented WIP.** Seeing where each job is in a flow that is not a line. *Where:* Chapter 17.


### E. Assemble-to-order and configured production

**Configuration translated into work instructions.** Turning ERP-level options into variant-specific instructions, setups and sequences. *Where:* Chapter 18.

**Serialized components and component-level genealogy.** Tracing the critical component, not only the lot, for conformity and recalls. *Where:* Chapter 18.

**Frequent engineering changes and short life cycles.** Absorbing new revisions quickly and shortening new-product introduction. *Where:* Chapter 18.

**Mixed-model line balancing.** Running different variants in sequence without losing the rhythm. *Where:* Chapter 18.


**Variant-level quality control.** Applying the tolerances and acceptance rules that belong to that configuration. *Where:* Chapter 18.


### F. The MES as a tailored suit

**No universal MES.** The same capabilities carry different weight in different forms of production. *Where:* Chapter 8.

**Selection by form of production.** High volume wants stability, takt and in-line SPC; project work wants BOM-by-order, cost and change control. *Where:* Chapters 14 to 18.

**A portfolio, not a checklist.** Choosing and weighting capabilities instead of buying the whole catalogue. *Where:* Chapters 8 and 29.


## What the map shows

Read down the third column and a pattern appears. The capabilities are not distributed evenly. A small number of chapters --- 8, 9, 10, 13, 25 and 27 --- carry the architecture, because the architecture is where the capabilities are made possible. The ten factories carry the rest, because a capability is only real when a plant uses it on a bad night.

The map also shows what the list cannot show: none of these capabilities, alone, decides anything. A schedule is a proposal. A trace is a memory. An OEE is a score. The decision is the act that turns them into production, and the act is what this book has been about.

The two architectural entries that the first edition left implicit are now treated in their own sections: *Agent studio and multi-agent orchestration* in **One Agent or Several** (Chapter 10), and *Composability and microservices* in **The Parts That Can Be Replaced** (Chapter 13). The index points there because the distinction between one agent and several, and between a plugin and a service, is architectural, not cosmetic.
