# Chapter 25 --- The Graph That Knows Why

"Why did scrap go up in March?"

The question is asked at a quarter past eight on a Tuesday in April, in the glass box beside the forming line, by Ilaria Bianchi, who has run quality at Vetreria Bosco for four years and who asks it in the flat voice of a person who has already asked it twice and got two different answers.

The first answer came from the shift meeting, and it was the cullet. It is always the cullet. Since the processor in the valley started sending more container glass and less flat, the plant has learned to suspect the batch house the way a man with a bad knee suspects the weather. The second answer came from maintenance, and it was the moulds, which are old, and which everybody agrees should be replaced, and which will not be replaced this year because a set costs €34,000.

Bianchi does not believe either of them, and she has a reason: the scrap did not rise in the batch house. It rose on one section.

She types the question the way she would say it to a colleague, and the answer takes forty seconds, and most of those seconds are spent showing its work.

The walk goes like this. Scrap on section three, in March, by defect code. The largest increase is not in stones or cords, which are melting defects, but in checks and cracks found at the cold end, up 1.3 points. Those defects are attributed to the article, and the article is a thin-walled tumbler with a 2.8-millimeter wall that the plant has been making since January. The article's route takes it through section three and no other section, because section three is the only one set up for the thin wall. The defect begins on the seventh of March and is flat before that. On the sixth of March there is a maintenance work order on section three: the mould cooling circuit was cleaned. The work order was closed in forty minutes with the note *completed, no deviation*. The circuit has a pressure gauge and no flow meter, so the only record of the flow is the position of a valve that a technician set by feel after the cleaning, and the position he set was four percent lower than the position it had been in since the section was commissioned.

Three candidates come back with the answer. The maintenance event, at a confidence of 0.58. The cullet lot, at 0.21, because the ratio was held at 39 all month and the graph can see that the batch records are flat. A new operator on the cold end in the second week, at 0.06, which the graph flags as a correlation and explicitly declines to call a cause, because the defects do not follow his shifts. And a remainder of 0.15 for the causes the graph cannot see.

Bianchi reads it twice and then does the thing that matters, which is not to accept it. She walks to section three with a flow meter borrowed from the maintenance shop, and she measures the circuit, and the flow is four percent low, and she stands there for a moment with the instrument in her hand feeling the particular satisfaction of a person whose suspicion has been confirmed by a number.

The scrap in April is 1.9 percent. Nobody in the plant remembers the meeting.

## The Shape of a Relation

A graph is not a chart. The word is used for both, and the confusion costs plants a great deal of money, so it is worth being precise.

A chart is a picture of a number. A graph, in the sense this chapter uses, is a set of things and a set of connections between them: nodes and edges. The nodes at Vetreria Bosco are orders, articles, batches, materials, machines, sections, moulds, people, shifts, defects, work orders, documents, and customers. The edges are the relations: this batch was made on this section, from this cullet lot, by this crew, under this revision of this work instruction, and it produced these defects, which were found by this inspector at this station.

The MES has most of those facts already, and this is the part that surprises people who have never opened one: the data was never missing. What was missing was the ability to walk from one fact to another without a human being carrying the thread. In a relational database the facts sit in tables, and joining three tables is a query that somebody has to write. In a graph they sit as relations, and joining them is what the structure does.

The hierarchy the plant already has, ISA-95, answers a different question. It tells you where a thing belongs: this section is part of this line, which is part of this site, which is part of this company. That is a tree, and a tree is very good at ownership and very bad at cause, because cause does not respect ownership. The defect is on the section, the cooling circuit was cleaned under a work order, the work order cites a procedure, the procedure was revised in 2019, the revision changed the recommended valve position, and the technician who did the cleaning had been trained on the 2016 revision. Every one of those things belongs to a different branch of the tree. The graph is the only structure in which they are adjacent.

![Diagram](../../assets/diagrams/d21-knowledge-graph.svg)

The relation that carried the answer at Vetreria Bosco was not the interesting one. It was a plain edge between a work order and a section, with a date on it, and the reason it had never been used is that nobody had ever needed to ask a question that crossed from quality to maintenance and back in under a day. The quality manager asked maintenance, maintenance asked the technician, the technician remembered cleaning the circuit but not the valve, and the answer died in the corridor between two departments that are forty meters apart.

A graph is a memory of relations, and relations are where causes live. That sentence is the whole of the technical argument, and everything else in this chapter is a consequence of it.

The industry has a second name for the same idea, applied to the plumbing rather than to the question. It calls it a data fabric: one semantic layer over the systems that already exist, so that the historian, the MES, the maintenance system, and the ERP present themselves as one set of things and one set of relations, instead of four vocabularies and a folder of exports. The fabric is not a product you install and forget. It is the agreement about what a thing is called, maintained by somebody, which is the least glamorous job in the plant and the one that decides whether any of this works.

## The Process That Was Not Written Down

The second thing the graph holds is the process as it is actually executed, which is not the process in the procedure.

This is the work that the industry calls process intelligence, and it begins with an event log: every scan, every signature, every start and stop, with a timestamp and a person attached. The log already exists, because the MES writes it, and nobody reads it as a whole, because reading it as a whole produces a diagram with four hundred boxes that no human being can use.

When the agent read the log at Vetreria Bosco, it found that the process as executed has 38 percent more steps than the process as documented. Some of that is waste: a double scan at the palletizer that a supervisor introduced in 2020 to catch a labeling error and never removed; a manual re-weigh at the cold end that duplicates a scale reading; a second signature on a document that has not required two signatures since an audit in 2018.

And some of it is the opposite of waste. It is the part of the process that carries the quality, done by people who invented it because it worked, and written down nowhere.

The clearest example is the cold-end inspector. The procedure says: inspect the first pallet after every changeover, sample one glass in fifty, record the defect code. What the inspector actually does, and what the log shows as a small detour in the scan sequence, is walk the length of the lehr once an hour and tap the third roller with a brass rod, listening. The roller is the one that carries the glasses out of the annealing tunnel, and when its bearing begins to fail it slows by a few revolutions a minute, and the glasses begin to warp by a fraction of a millimeter, and the inspector hears it two days before the gauge sees it. He has been doing it for eleven years. It appears in no procedure. When he retires, it will disappear, and the plant will not know what it lost until the first bad week.

A process map that only removes waste would have deleted that walk, because a walk with no scan at the end of it looks like nothing. The graph keeps it, because the graph records what happened rather than what should have happened, and the difference between those two is where a plant's real knowledge lives.

## The Question in a Sentence

The third change is the smallest to describe and the largest to live with: the plant stopped asking for reports and started asking questions.

Before, the ritual was monthly. Somebody in the office ran a query, exported it, built a file, formatted a chart, and presented it at a meeting where the first ten minutes were spent establishing what the numbers meant and the next twenty were spent arguing about whether they were right. The report was a destination. It was designed once, for a question somebody had in 2019, and it went on being produced every month because it existed.

Now Bianchi asks a question in Italian, in the language she would use at the coffee machine, and gets an answer with its walk attached. Not a dashboard: a page, with three sentences at the top, a chart that the question requires, and a list of what was checked and found not to matter. If she asks a different question on Thursday, she gets a different page, and the page is thrown away, because the page was never the point. The point was the answer, and the answer was for a person, on a day, about a decision.

This is what it means to say that a dashboard is an output and not a destination. The business intelligence tool the plant already owns, Power BI, is still in the building, and it is still useful, and it is now what the agent writes to when somebody needs a view that will be looked at every morning for a month. The difference is who builds it. A view that will be used forty times a year is worth an afternoon of an analyst's time. A view that will be used once is worth four seconds, and four seconds is what it now costs.

The generated page has one property that the old report did not, and it is the reason the plant trusts it: it shows the question it answered. If Bianchi asks why scrap rose in March, the page says *scrap, section three, March, against February and against the same article in January*, and if she wanted something else she can see, in the first line, that she asked for something else. A report hides its question. A generated answer cannot, because the question is the only thing that made it.

At twenty to six on the same Tuesday, the sales office asks a question of its own, and it is the kind that used to cost a day. A customer in Verona wants to know whether the twelve thousand tumblers on order can come a week early, because a hotel opening moved. The old route is a telephone call to the plant, a walk to the glass box, a look at the schedule, a second telephone call, and a promise that is made on the basis of what the planner can see on one screen. The new route is a sentence typed into a box, and the answer comes back in nine seconds with the walk attached: the order can move four days, not seven, because the amber run on the twenty-fourth is fixed by the color change, and the only way to gain the other three days is to split the delivery, which the customer's warehouse will not accept because it has one dock.

The sales manager reads it, calls the customer, and says four days. He does not know how the plant knows. He does not need to. What he needs is that the answer came with a reason he can repeat on the telephone, and that the reason is the same one the plant would give if the customer's engineer called back in an hour and asked a harder question.

That is the practical meaning of natural-language access to a factory, and it is much duller than the phrase suggests. Nobody is chatting with the plant. A man is asking a question he has always asked, and getting an answer in seconds instead of a day, and the answer is not a paragraph of prose but a walk with numbers on it.

## Two Maps

The idea that a relation can be evidence is older than the software by a century and a half, and it arrived twice in the same decade, in two cities, in two forms that are still the two shapes of the argument.

In London, in the late summer of 1854, a cholera outbreak killed more than five hundred people in Soho in ten days. The accepted theory was miasma: disease carried by bad air. John Snow, a physician who had spent years on the anaesthetic properties of ether and chloroform, did not believe it, and he did something that a graph does: he drew the relations. He marked the deaths on a map of the streets, and he marked the pumps, and the marks made a shape. The deaths clustered around the pump in Broad Street, and they thinned as the distance from it grew, and where they did not thin, there was a reason. The workers at the brewery on Broad Street were largely spared, and the brewery had its own well. The workhouse on Poland Street had its own pump, and its inmates died at a lower rate. A widow in Hampstead died, and she had been fond of the taste of the Broad Street water and had it brought to her.

Snow did not stop the outbreak. The handle of the Broad Street pump was removed on the eighth of September, on the instruction of the parish board, and by then the epidemic was already declining, and the decline has been claimed by both sides ever since. What Snow did was different and more durable: he made a relation visible, and he made the competing explanation pay a price. The miasma theory could not say why the brewery was spared. The water theory could.

Seven years earlier, in Vienna, Ignaz Semmelweis had done the same thing with a table instead of a map. At the General Hospital, the first obstetric clinic, staffed by medical students who came to the ward from the autopsy room, had a mortality rate from puerperal fever several times that of the second clinic, staffed by midwives. Semmelweis looked for the difference, and the difference was not the air, the overcrowding, or the climate, because those were the same on both sides of the corridor. The difference was what the students carried on their hands. In May 1847 he ordered them to wash in chlorinated lime, and the mortality in the first clinic fell from about 18 percent in April to about 1 percent by August. He was ignored, and then resisted, and then dismissed, and he died in an asylum at forty-seven.

Both men did the same thing, and it is the thing this chapter is about. They did not collect more data. They connected the data they had, along a relation nobody had thought to draw: a death to a street, a death to a ward, a ward to a practice. The relation was the discovery.

## The Objection

The objection is the one every statistician in the room will make, and it deserves to be made loudly.

A graph will find you a story. Give it enough edges and enough time, and it will connect a scrap rise to a maintenance order, and also to the phase of the moon, and the connection to the maintenance order will look just as convincing as the connection to the moon, because both are lines drawn between two dots. The plant will then act on the story, and the story will be wrong, and the wrongness will be harder to dislodge than ignorance, because it will have a diagram.

This is the strongest argument against everything in this chapter, and the answer is not that the graph is careful. The answer is that the graph is required to show four things every time, and three of them are not the answer.

The first is confidence, and it is not a decoration. The 0.58 next to the maintenance event is a statement about how much of the variance the relation explains, and it is computed, and it is wrong sometimes, and it is still better than a sentence in a meeting that carries no number at all.

The second is the alternatives, ranked, with their own confidences, so that the person reading can see that the cullet was considered and ranked at 0.21 rather than ignored. A single answer is an assertion. A ranked list is an argument.

The third is the negative record: what was checked and found not to matter. Humidity, the sand lot, the lehr, the mould set, the new operator's shifts. That list is the most valuable part of the page and the part a human report never contains, because a human report describes what the author believes and not what the author ruled out.

The fourth is the requirement that every cause end at a node somebody can act on. A cause that terminates in "the market" or "the weather" is not a finding; it is a shrug with a chart. The maintenance event ends at a valve, and a valve can be set, and a procedure can be corrected, and a flow meter can be bought for €1,400, which is what the plant did in April.

That fourth property has a name in the industry, and the name is prescriptive analytics, which is a grand phrase for the sentence that comes after *why*. The diagnosis is worth nothing on its own. What the plant bought in April was not the knowledge that the cooling flow was low; it was four actions with a price and an owner, in the order they should be taken, and the last of them was a purchase order that a person signed.

There is a limit, and it is honest to state it. The graph knows what the plant recorded. At the boundary of the company it goes blind: the cullet processor's furnace, the sand quarry's washing plant, the customer's warehouse. When the cause lives out there, the graph can only say that the plant's own variables do not explain the variance, and a remainder of 0.15 that says *not here* is a useful answer, and it is not the same as an answer.

## The Walk

Bianchi's forty seconds changed one valve setting, one procedure revision, and one purchase order, and the plant's scrap in April was 1.9 percent against 3.4 in March, which at 2,000 glasses an hour is about 250,000 glasses a year that are no longer made twice.

But the number is not the reason I have spent a chapter on this. The reason is the shape of the question. For thirty years the factory has been able to answer *what* and *when* and *how much*, and it has answered them with a competence that this book has spent a great deal of space admiring. *Why* was the question it could not answer, because why is not a column. It is a path, and a path is made of relations, and the relations were always there, in eleven systems, waiting for something that could walk them.

What the agent added was not intelligence in the sense the brochures mean. It was the patience to walk a path of eleven edges, in forty seconds, without getting bored at edge four, and the discipline to say how sure it was when it arrived.

There is one more thing the walk produced, and it is the thing that leads to the next chapter. When Bianchi asked her question, the answer arrived on a screen in an office, at a quarter past eight, and she read it with two hands free, because she was not holding anything. The man who could have told her the same thing in eleven seconds was standing at section three with a brass rod in his hand, tapping the third roller of the lehr, listening for a bearing, and he was wearing gloves.

The graph is invisible. The operator needs to see it, with both hands free, standing in front of the machine it describes.
