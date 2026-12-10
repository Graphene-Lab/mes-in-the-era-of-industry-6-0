# Chapter 7 --- The Cloud Inside the Walls

Paolo Valli takes me down a service stair behind the tool crib at Officine Valli, in Brescia, at 11:20 on a Tuesday in February, and unlocks a steel door with a key he keeps on a hook in his office. The stair is narrow and the paint on the handrail has worn through to the metal in the middle, where forty years of hands have held it. At the bottom there is a landing, a fire extinguisher, and a smell I recognize immediately: cold concrete, dust, and the thin ozone of a battery room.

The room is about nine square meters. Four racks stand against the far wall, and the fans in them make a sound like a distant shower. Beside the racks there is an uninterruptible power supply the size of a wardrobe, with a small green screen that reports the load in a font nobody has updated since the nineties. Above the door, a red cylinder the length of my arm is bolted to the wall, and its gauge sits in the green. The temperature is twenty-one degrees, and it is the only room in the building where the temperature never changes.

On the door, at eye level, there is a laminated card. It has two names and two telephone numbers on it, printed in a large, calm typeface, the kind a person chooses when they expect the reader to be in a hurry. I have seen this card before, on the door of a closet at the end of a corridor in a glassworks in the province of Bergamo, and I have come to think of it as the most honest document in Italian manufacturing. It says, in eight words, that the memory of the company depends on two people who might be on holiday.

Paolo stands in the doorway with his hands in his pockets and lets me look. The first rack holds the ERP, the second holds the file server where the drawings live, the third holds a network-attached box with eight years of machine data on it, and the fourth holds the backups, which are also copied to a disk he takes home on Fridays. On top of the third rack there is a small gray box with a green light, and when I ask him what it does he says, "The remote assistance. The maintenance contract." He says it in the tone of a man describing the gas meter.

"How often do you come down here?" I ask.

He thinks about it. "Twice a year. When the accountant needs the backup, and when something breaks."

The room is the most valuable square meters in the company. The machines upstairs are worth more, in the way that a house is worth more than the deed to it, but the deed is what makes the house yours. Everything Officine Valli knows --- which tool cut which job, which customer pays late, which revision of which drawing went to which machine, what the last five years of spindle hours look like --- is in these four racks, behind a door that is locked with a key that hangs on a hook in an office where the cleaners also go.

That is the first fact of this chapter, and it is not a fact about technology. The knowledge of a factory lives in a room that nobody visits, and the reason nobody visits is that the room works. A room that works is a room that disappears.

## The Room Nobody Visits

There is an economics to this neglect, and it is worth stating plainly, because it explains why the next twenty years of manufacturing software will be fought over a basement.

A company like Officine Valli will spend two million euros on a machining center without a meeting, because a machining center makes chips and chips are revenue. It will spend thirty thousand euros on the room in the basement after three meetings, because the room makes nothing. The room is a cost center in the accounts and a condition of existence in reality, and the accounts have never had a line for conditions of existence. So the room gets the cheapest racks, the second-best switch, and a UPS that was sized for a smaller load in 2014 and has been beeping once a month ever since.

The neglect is rational, and it is also the reason the room is about to become the most contested space in the plant. Ten years ago the room was closed. It had one door, the key was on the hook, and the only way data left it was on a disk that Paolo carried to the accountant. Then, one fiber at a time, the room acquired a second door. The remote assistance box. The backup to a cloud service that the previous IT consultant set up and did not document. The dashboard that a vendor installed, which reads from the historian and writes to a server in Frankfurt. The email account that forwards production reports to three people's telephones.

Each of those doors was opened for a good reason, by a person who was solving a problem that afternoon. Nobody drew the building with all the doors on it. There is no drawing. That is the condition of the private factory in 2026: a room full of everything it knows, with a number of exits that nobody has counted, and a laminated card that tells you whom to call when one of them turns out to be a mistake.

The question this chapter asks is not whether the factory should have a cloud. It is where the cloud should be, and who holds the key.

## What the Recipe Is Worth

In June 2013 I was in a hotel in Bologna, on a job that had nothing to do with any of this, and I read the newspapers the way you read them in a hotel: late, in the bar, with the sound off on a television mounted too high. The story that week was the disclosures from a former contractor of the American National Security Agency, and the programs had names that sounded like furniture: PRISM, which had been running since 2007, and Section 702 of the Foreign Intelligence Surveillance Act, which had been law since 2008. The Guardian and The Washington Post published the documents. The following year the two newspapers shared a Pulitzer Prize for the work.

I remember the argument that followed, and I remember thinking that it was being conducted in the wrong currency. The argument was about email, about metadata, about who telephoned whom. Email is the least valuable thing a factory owns. An email leak is embarrassing for a week. It contains a negotiation, a complaint, a joke about a customer, and none of it is the company.

The company is in the other room. It is the recipe: the temperature curve for the annealing lehr, the cullet ratio that keeps the furnace stable, the pressure at which the thread on a cap forms without a burr, the sequence of additions in a reactor that nobody outside the plant has ever written down in that order. It is the customer list with the prices and the payment behavior attached. It is the batch record, which in a pharmaceutical plant is a legal document and in a food plant is the difference between a recall and a bad afternoon. It is the yield curve on a power module line in Catania, which represents eleven years of experiments and is worth more, per megabyte, than anything else the company owns.

A recipe is different from a secret in one important way. A secret can be kept in one head. A recipe has to be written down to be used, and it has to be written down in a place where four hundred people can reach it, and the place where four hundred people can reach it is a database, and the database is in a room with a door.

This is why the question of the cloud is not a question about computers. It is the question of who can read the recipe, and the answer has to be available without a lawyer. That is what sovereignty means in a factory, and it has nothing to do with flags. It means that when a customer asks where the data is, and a regulator asks who has access, and an auditor asks what happened to the record between March and June, somebody in the building can answer in a sentence. If the answer requires a call to a vendor's legal department, the company has already lost something it cannot buy back.

## Three Attacks and What They Taught

The second reason the room matters is that the doors that were opened for convenience are also the doors that open from the outside.

I once sat in a tabletop exercise at a plant in the Veneto, in a meeting room with a projector and a plate of biscuits, where a consultant asked the room a simple question: the internet is gone for a week, what stops? The plant manager said the line runs. The maintenance manager said the line runs for four days if the spare parts are in the cabinet. The logistics manager said nothing for a while, and then said that by Wednesday nobody would know what to ship, because the shipping instructions came from the ERP, and the ERP was in Frankfurt.

That answer is the whole lesson. The plant can make things without the internet. It cannot decide what to make, for whom, at what price, and with what paperwork. The part of the factory that lives in the cloud is not the machines. It is the intention.

The history of the last fifteen years is a history of that intention being attacked.

In 2010 the world learned about Stuxnet, a piece of software that had reached into a uranium enrichment plant and told a set of centrifuges to run at a speed that would destroy them, while reporting to the control room that everything was normal. It was the first widely studied case of a weapon that attacked a control system rather than a computer, and it settled an argument that the automation industry had been having with itself since the 1990s. A control system is a target. The air gap is a story we told ourselves.

In June 2017, NotPetya went through a shipping company's network in a few hours. Maersk lost a large part of its information technology --- servers, terminals, the systems that book containers and print bills of lading --- and had to rebuild them from backups and from paper. The company's own estimate of the cost ran into the low hundreds of millions of dollars. What is instructive about NotPetya is not the malware. It is that the company's recovery depended on a single domain controller in a distant office that happened to be offline, and on the fact that somebody had tested a backup. The disaster plan was a room, a list of names, and a decision made by people who had rehearsed.

In May 2021 a pipeline company in the United States shut down five and a half thousand miles of pipe after a ransomware attack on its business network. The pipeline itself was not damaged. The billing system was. A ransom was paid, part of it was later recovered, and for several days drivers in the Southeast queued at filling stations because a country had built a physical supply chain on top of an invoicing system.

Three attacks, three lessons, and the third is the one that matters for a factory. The attack surface is not the machine. It is the connection between the machine and the intention, and that connection was added one convenience at a time, by people who were solving a problem that afternoon.

## The Shape of the Cloud

So the private industrial cloud begins, in practice, with a drawing that nobody has ever made: the map of every door out of the basement.

The architecture that follows from the map is not exotic. At the bottom, an edge gateway sits in the plant, on the OT side of a firewall, and speaks the languages of the machines: Modbus, OPC UA, whatever the PLCs will offer. The gateway buffers. It holds seventy-two hours of data on a local disk, and it holds the last good version of every recipe and every work instruction, so that if the link to the cloud fails at two in the morning, the line can still be told what to make. The gateway is the part of the cloud that lives inside the walls, and it is the part that must never depend on the part that does not.

Above the gateway, the private cloud: a small cluster, three nodes and a database, running in the basement or in a colo a few kilometers away, with a second copy in another building. Containers, orchestrated by Kubernetes, so that a service can be moved from one node to another without anyone noticing, and so that an update is a rolling replacement rather than a Saturday night. The cluster is not a fashion. It is a way of making a system that can be repaired by one person at three in the morning, which is the only test of infrastructure that has ever mattered.

Between the parts, mutual TLS. Every service presents a certificate, and every service checks the certificate of the one it is talking to, in both directions. This is a small technical fact with a large organizational consequence: there is no anonymous caller inside the system. A service that cannot prove what it is does not get an answer, which means that a compromised container cannot quietly ask the historian for eight years of furnace data.

Around all of it, segmentation, in the sense of IEC 62443, the series of standards for industrial automation and control systems security. The part that applies to a product like this is 62443-4-1, which is about how the software is built --- threat modeling, secure development, a process for patching --- and the part that applies to the plant is 62443-3-3, which is about zones and conduits and security levels. The vocabulary is bureaucratic and the idea is simple: the control network is a zone, the business network is another zone, and the only things that cross between them are the things somebody wrote down and approved.

![Diagram](../../assets/diagrams/d07-private-cloud.svg)

The reason all of this is worth the trouble is a property that the industry calls data gravity, a phrase that has been in circulation since about 2010. Data is heavy. It accumulates where it is produced, and it gets heavier as it accumulates, because every new analysis wants the history that is already there. A model is light. The model that reads a furnace curve is a few gigabytes; the curve itself, from fourteen hundred sensors sampled once a second, is a hundred and twenty million numbers a day, and eight years of it is a room.

So there are two ways to bring them together. You can send the data to the model, which means a leased line, a legal agreement, a copy you no longer control, and a monthly bill that grows with the history you keep. Or you can send the model to the data, which means a download and an update. The first is what the last decade of industrial software did, because it was easier to sell a subscription than to install a cluster. The second is what a factory does when it has understood that its history is the asset.

The IT/OT boundary, in this architecture, is not an IT preference. It is a safety boundary. On one side, a system that can stop a machine. On the other, a system that can send an email. The two must be able to exchange a specific, enumerated set of messages, and nothing else, because the failure mode of a control network is measured in injuries and the failure mode of a business network is measured in invoices. Every architecture diagram I have seen that ignored this distinction eventually acquired it, usually after an incident.

## The Objection About Competence

The objection is the strongest one in the chapter, and it comes from the best IT director I know, over a coffee, with the particular flatness of a man who has cleaned up after other people's projects.

"Our basement is not a cloud. A public cloud has more security engineers than we have employees. If you put the factory's data in a room with a key on a hook, you have not made it sovereign. You have made it a target with a lock that a cleaner can open."

He is right about the room. A badly run basement is worse than a well-run public cloud, and most basements are badly run, because the person who runs them is also running the ERP, the telephones, and the printer on the second floor. The failure mode of the private cloud is not attack. It is neglect: the backup that has never been restored, the certificate that expired in March, the switch with the amber light that everybody has decided to ignore.

Three things answer the objection, and none of them is a slogan.

The first is that the question is not where the wires are. It is who holds the keys and who can be compelled to hand them over. A public cloud provider is a company in a jurisdiction, subject to that jurisdiction's law, and a factory's recipe is a business record that a court can order produced. That is not a criticism of the provider. It is a description of the arrangement, and a plant manager who has not read it has not made a decision; he has accepted a default.

The second is that the private cloud, done properly, is not something a factory builds alone. It is a small number of hardened patterns, installed and maintained by someone who does it every week, with the plant's name on the contract and the plant's people in the runbook. The pattern is not "we will do it ourselves." The pattern is "we will own it and someone competent will run it," which is exactly how the plant treats its furnaces, its compressors, and its fire suppression.

The third is the honest one, and it is the one my friend was really asking for. A private cloud is only sovereign if it is tested. The card on the door is not enough. Once a quarter, somebody restores a backup into an empty cluster and checks that the furnace history is there. Once a month, somebody reads the list of certificates and sees which one expires next. Once a year, somebody tries to reach the historian from a laptop in the parking lot and fails. Without those three rituals, the room in the basement is a belief, and a belief is not an architecture.

What follows from all this is not that every byte must stay home. Some data may leave, and some should: a diagnostic bundle, an anonymized benchmark, a model update. The boundary is drawn per datum, not per ideology, and the drawing is a business document with a date on it. That document is the actual product of the private cloud. The racks are just where it is kept.

## The Hub

There is a last reason the cloud belongs inside the walls, and it is the reason this chapter sits at the beginning of Part II rather than in a section about infrastructure.

The agent needs four things in the same room. It needs to know what the machine did, which is telemetry. It needs to know what the customer asked, which is the order. It needs to know what the law and the customer require to be written down, which is the specification and the record. And it needs to know what it decided last time, and why, and what happened, which is memory.

In a plant that has bought four systems from four vendors, those four things live in four places, and the integration between them is a project that takes eighteen months and produces a report nobody trusts. In a private cloud, they live in one database, with one clock, and the join between them is a query. That is not a small convenience. It is the difference between a system that can correlate a furnace drift with a cullet ratio and a system that can only print both numbers on the same page.

The agent's memory, in this architecture, is a table. It has a timestamp, a subject, an observation, an action, a reason, and an outcome, and it sits in the same cluster as the orders and the telemetry, so that the question "has this happened before, and what did we do" is answered in milliseconds rather than in a meeting. That table is the most valuable thing in the room, more valuable than the racks, and it is the reason the room needs a lock that a cleaner cannot open.

Paolo locks the door behind us and hangs the key back on the hook. On the stairs he tells me that the cylinder was recertified last year, and that the UPS beeps because the battery is at eighty percent, and that he will replace it in the spring. Then he says something I write down: "It is strange. The most important room in the company, and I think about it twice a year."

The room is where the factory keeps what it knows. But knowledge in a locked room is only a record. To turn it into action, the agent needs a way to reach into the plant and move something, and that requires a different kind of object: not a database, and not a model, but a tool.

That is the next chapter.
