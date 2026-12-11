# Chapter 29 --- How a Factory Becomes an Agent-Run Factory

The first week costs nothing, and that is the most important thing about it.

It is the eighth of January, ten to eight in the morning, and two engineers are standing in the car park at Vetreria Bosco with a paper notebook between them. No software has been installed. No server has been ordered. The private cloud that will hold the data does not exist yet, and the tool that will read the plant does not exist yet, and the agent that will decide does not exist yet, and none of that is a problem, because the first week is not about any of them.

The notebook has four columns, drawn by hand with a ruler: the time, the decision, who made it, and how long it took from the moment the information was available to the moment somebody acted. The fourth column is the one that will be empty for most of the week, because nobody in the plant knows the answer and nobody has ever been asked.

The two engineers are Tommaso Rea, whom this book has already met, and a young woman from the systems integrator in Bergamo whose name is Federica Nava. They have been told to follow the plant and write down what they see, and not to explain anything to anybody, and not to suggest anything, and to be in the building for the shift change at six in the morning and the shift change at two in the afternoon and the shift change at ten at night.

By Friday they have 214 decisions.

Sixty-one of them are the same decision, made sixty-one times: the cullet ratio for the next batch, which is nominally 38 percent, which the batch house adjusts by eye and by habit, and which nobody has ever written a rule for because everybody knows. Nineteen of the 214 have no rule at all, not even a habit: they are made fresh every time by whoever is standing there, and the same person makes them differently on a Tuesday and a Friday. Forty-four of them are made by people who do not have the authority to make them and are made anyway, because the person with the authority is at home.

And eleven of them are not decisions at all. They are the absence of a decision: a number that was known, a question that was never asked, an action that everybody assumed somebody else had taken. The engineers wrote them in the notebook with a dash in the third column, and the dash is the reason the project was approved.

![Diagram](../../assets/diagrams/d23-ninety-days.svg)

## The Week That Installs Nothing

The study is the part of the ninety days that everybody wants to skip, and it is the only part that cannot be skipped, because everything after it is a consequence of what it finds.

The method is not complicated. You follow the plant. You stand at the cold end for a shift and you write down every time somebody makes a choice that changes what happens next. You do it on three shifts, because the night shift makes different decisions from the day shift and the difference is not in any procedure. You ask, for each one, three questions: what information did you need, when did you have it, and what would it have cost if you had been wrong.

At the end of the week you have a list, and the list is the project. Not a requirements document, which is a list of what somebody would like, but a decision inventory, which is a list of what the plant actually does. The two documents are never the same, and the gap between them is where most factory software has failed for thirty years: the requirements document describes the plant the buyer imagines, and the inventory describes the plant that is running.

The inventory at Vetreria Bosco had three kinds of entry, and the three kinds correspond to the three things an agent can be given.

The first kind is a decision with a rule that is already known and simply not written down. The cullet ratio is one. The rule exists in the head of the batch house foreman, it is right most of the time, and it has never been written because writing it would mean defending it. These decisions are the cheapest to transfer, because the plant has already agreed on the answer; it has just never recorded the agreement.

The second kind is a decision with a rule that is written down and wrong. The changeover sequence is one: the procedure says the mould set is ready when it comes out of the store, and the men who do the changeover know that a set which has been in the store overnight needs twenty minutes in the warm-up oven before it can be used, and the procedure has never mentioned the oven because the oven was installed in 2011 and the procedure was written in 2004. A rule that is written and wrong is more dangerous than a rule that is unwritten, because it has authority.

The third kind is a decision with no rule at all, which is made by a person, well or badly, and which is where the plant's real judgment lives. These are the last to be transferred, and some of them never should be.

The week costs about €9,000, mostly in two people's time, and it produces a document of eleven pages that the plant will use for three years. It is the best return on investment in the whole programme and it is the part that a vendor will try to compress into two days of workshops, because a vendor is paid for software and the study is not software.

## One Page

The second week produces the tool, and the tool is smaller than anybody expects.

The plant's data is already there, in a historian, in the MES, in the maintenance system, in the ERP, and the job of the tool is not to collect it. The job of the tool is to expose the twenty or so things the agent needs to know and the six things it is allowed to do, in the plant's own language, with the plant's own names. The list of capabilities is a portfolio, not a checklist: the plant selects the twenty that carry its form of production and leaves the rest on the shelf, and the selection is the strategy.

The twenty things are dull: the pull rate, the zone temperatures, the cullet ratio of the current batch, the article on the line, the station cycle times, the changeover plan for the next twelve hours, the mould sets and their warm-up state, the maintenance work orders open on the line, the technician on call, the customer dates for the orders in the next week. The six things are the ones that matter, and they are written on one page, and the page is the envelope.

The first three decisions the agent is allowed to make are on that page, and they are the three that the study found to be cheap, frequent, and reversible.

The first is the pull-rate hold. The agent may reduce the pull rate by up to eight percent for up to fifteen minutes when a zone drifts, and it may not touch a burner, and it may not do it more than twice in an hour without a person. The second is the changeover. The agent may move a changeover by up to four hours, in either direction, if the move recovers line time and does not break a customer date. The third is the technician. The agent may call the on-call technician and authorize up to €2,000 of work, and it must leave a message with a name and a time if the call is not answered.

Three decisions, one page, and a paragraph at the bottom that says what the agent may never do, which is longer than the rest of the page. No burner management. No safety interlock. No change to a validated recipe. No shipment. No customer promise beyond the date already in the ERP. No money beyond €2,000. No action on a lot that has not been measured by two instruments, which is the clause that came later, in May, and which this chapter will come back to.

The page is signed by Ferrero, by the owner, and by the shift leaders, and it is posted in the glass box, and it is the only document in the project that anybody on the floor ever reads. That is not a criticism of the other documents. It is a design rule: if the envelope does not fit on one page, it is not an envelope, it is a policy, and a policy is something people nod at.

## Shadow

The third week is the one that changes minds, and it changes them by doing nothing.

Shadow mode is simple to describe and hard to live through. The agent receives everything, decides everything it is allowed to decide, and writes down what it would have done. A human being then does the job as usual, without looking at the agent's answer until the end of the shift. At the end of the shift, the two are compared.

For three weeks, nothing the agent decides has any effect. The plant runs exactly as it ran before. And every evening, at half past ten, Rea and Nava and Gatti sit in the glass box and read two columns: what the plant did, and what the agent would have done.

The first week produces 96 decisions and 88 agreements. The eight disagreements are the document that the project will be remembered for, and the most valuable of them is on the ninth day.

The agent proposed moving Thursday's changeover from two in the afternoon to half past eleven, to recover the forty minutes lost to a drift on Wednesday night. It was right about the schedule: the move recovered the time and did not break a customer date, and the arithmetic was clean. It was wrong about the moulds. The set for the incoming article had come out of the store at nine that morning and was still in the warm-up oven, and the oven's schedule was on a paper tag tied to the cradle, and the tag was not in any system, and the agent did not know the oven existed. Moving the changeover to half past eleven would have put a cold mould set on the machine, and a cold mould set produces glasses with a seam that fails the gauge, and the plant would have found out at the cold end with 900 glasses already made.

Gatti said no, in the meeting, in one sentence: "The moulds aren't warm."

The clause that came out of it is the best sentence in the envelope: no changeover may be scheduled before the warm-up tag time plus twenty minutes, and the tag is scanned. The clause cost a barcode printer and two days of a technician's time, and it closed a hole that had been open since 2011, and nobody had ever fallen into it because the men who do the changeover had the oven in their heads.

That is what shadow mode is for. It is not a test of the agent. It is a test of the plant's own record, conducted by a system that has no shame about asking the question that people are too polite to ask, which is: where is that written down?

## The Two Operators

The sixth week is the pilot, and by the twelfth the agent has authority over the three decisions on the page, and the plant has two opinions about it, and both of them are right.

Samuele Rota, who is twenty-three and has been at the plant for four months, trusts it completely, and his trust is the kind that should worry a plant manager. He does what the glasses tell him and he does not check, because the glasses have never been wrong in his experience, and his experience is four months long. He is the operator the vendor will put in the case study.

Elia Gatti, who has been at the plant for twenty-two years and who has the authority to stop the line, does not trust it, and his distrust is the kind that a plant manager should treasure. He reads the log every morning. He checks the pull rate against the zone temperature by hand, twice a week, for no reason he can articulate. He has overridden the agent eleven times in three months, and nine of the eleven overrides were unnecessary, and he knows it, and he keeps overriding, and the two that were necessary are the reason he is allowed to keep doing it.

The plant needs both of them and it needs them in that proportion: one person who will use the tool at its speed, and one person who will not believe it, and a log that records both. A plant with only the first is a plant that will be surprised. A plant with only the second is a plant that has bought an expensive dashboard.

The change management is the hard part of the ninety days, and it is hard for a reason that no project plan contains. The agent does not threaten the operator's job. It threatens the shift leader's informal authority, and the informal authority is where the plant's real knowledge lives.

A shift leader is the person who knows that the moulds need twenty minutes, that the cullet ratio should be 39 in a wet February, that the technician will come at ten to seven if you tell him the line is running. That knowledge is his position, and it is not written anywhere, and a system that writes it down and acts on it has, in a small and real way, taken something from him. He will not say so, because it sounds small, and it is not small.

The answer is not to reassure him. The answer is to give him the envelope. The shift leader is the person who writes the page, and the person who can change it, and the person who is called when the agent wants a second key. He does not lose authority to the agent; he moves up one level, from making the decision to setting the terms on which it is made. That is a promotion, and it has to be described as one, in front of the owner, or it will not be believed.

The same idea is fifty years old and comes from the plant that everybody quotes and nobody copies. At Toyota, in the decades after the war, Taiichi Ohno built a line where any worker could pull a cord and stop it. The cord was not the innovation; the innovation was what happened next, which was that the team leader came, and the problem was fixed, and nobody was blamed. A cord that stops a line and gets the puller shouted at is a cord that nobody pulls. The andon works because the authority to stop is distributed to the person closest to the problem and the support is guaranteed.

The agent is an andon that pulls itself. It notices, it stops what needs stopping, and it calls the person whose job is to come. What it must never become is a cord that stops the line and leaves the shift leader to explain it in the morning.

W. Edwards Deming, who taught the Japanese the statistical control of process in 1950 and spent the rest of his life telling American managers that they had misunderstood it, put the argument in a sentence that every plant manager should have on the wall: the overwhelming majority of troubles belong to the system, not to the person. A worker cannot fix a process that was designed to produce the defect. If that is true, then the systemic decision belongs to the system, and the person is freed for the decision that is genuinely theirs, which is the one the system has never seen before.

## Three Sentences

The transition has a vocabulary, and it is three sentences long, and the plant moves through them in order.

The first is: *what is late, and why*. It is a question, and it carries no authority at all. Anybody can ask it, and the answer costs nothing, and the answer is the first thing a plant discovers about itself: not that things are late, which everybody knew, but the reason, which is usually not the reason in the meeting. At Vetreria Bosco the first answer was that 61 percent of lateness came from four decisions, all of them in the batch house, none of them on the critical path the plant had been arguing about for two years.

The second is: *what would you do*. It is a proposal, and it carries the authority of an opinion. The agent answers with an action, a reason, a confidence, and a cost, and the human decides. This is the sentence of the pilot, and it is the sentence that most plants should stay in for longer than they want to, because it is where the plant learns what the agent knows and the agent learns what the plant will accept.

The third is: *do it and tell me*. It is an instruction, and it carries authority. The agent acts, and it reports, and the report is not a courtesy; it is the price of the authority. A plant that says *do it* without requiring the *tell me* has not transferred authority, it has abandoned it.

The three sentences are also the ladder from the sixth chapter, in the only form a plant manager will ever use. L0 is a system that executes. L1 is *what would you do*. L2 is *do it and tell me*. L3 is *do it inside the envelope and tell me when you are outside it*. L4 is a plant that owns the outcome, and almost nobody is there, and the ones who say they are have usually confused a good quarter with a system.

The objection to all of this is that ninety days is a fiction, and that a real plant takes two years, and that the timetable is the kind of thing a consultant puts in a proposal to make the first invoice look like progress.

The objection is right about the two years and wrong about the ninety days, because they are not the same thing. Ninety days is not the time to change a factory. It is the time to make the first transfer of authority, and to make it small enough that it can be reversed. A programme that takes two years to reach its first transfer has spent two years without evidence, and a programme without evidence is a programme that survives on the sponsor's belief, and sponsors change jobs.

There is one honest qualification. The ninety days assumes the plant has data: a historian, an MES, a maintenance system, an ERP that can be read. A plant without them needs a phase zero, and phase zero takes as long as it takes, and no timetable should pretend otherwise. The plants in this book all had the data. That is why they were in this book.

## Day Ninety

The review is on the eighth of April, in the meeting room beside the sales office, and it lasts two hours, and it produces one page.

The median decision latency is four minutes, from three hours and forty. The scrap rate on the thin-walled article is 1.9 percent, from 3.4. The overall equipment effectiveness is 74.5 percent, from 71.4, and the gain is almost all in quality and in performance, and none of it is in availability, which is the number the plant had been chasing for two years. Two changeovers a week are being moved by the agent, and the plant has stopped losing Thursday afternoons to them. The cullet ratio has a written rule for the first time since the plant was built, and the rule is 39 in a wet month and 41 in a dry one, and the batch house foreman wrote it, and it is his.

The page also has a column that the plant did not expect, which is the list of things that did not move. The furnace is still the bottleneck and will be until the rebuild. The palletizer still stops twice a week for a sensor that nobody has replaced. The customer in Verona is still waiting for a date that the plant cannot promise, because the promise depends on a trucking company that does not share its data. And Gatti still overrides the agent about once a week, and the review's recommendation, in writing, is that he should keep doing it.

The last line of the page is the one that Ferrero reads twice. It says that the envelope is now the plant's document and not the vendor's, that it has been amended four times in ninety days, and that the four amendments are the most valuable thing the project produced, because each one is a place where the plant discovered something about itself that it had been doing by habit.

The room empties. Ferrero stays for a moment with the page in her hand, and I ask her the question I have asked at every plant, which is what she would tell a plant manager who was starting on Monday.

She thinks about it longer than I expect.

"Don't start with the technology," she says. "Start with the four decisions you make every day and can't explain. Then find out who makes them when you're not there."

The first ninety days end there, with a page, four amendments, and a shift leader who still overrides the system once a week and is right twice a season.

One year later, at 6:38 in the morning, the telephone on the wall will be quiet, because the call that used to arrive at 6:40 has already been answered.
