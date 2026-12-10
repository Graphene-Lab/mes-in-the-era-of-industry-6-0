# Глава 27 --- When the Agent Is Wrong

The number on the screen said 72.42 millimeters, and the specification said 72.00 to 72.30, and the glass was 72.02.

It was twenty to ten on the morning of the fourteenth of May, at the cold end of the forming line at Vetreria Bosco, and the gauge that measures the rim diameter of every fourth tumbler had been drifting for six weeks in a way that no gauge ever admits to. The gauge was not broken. It was measuring, accurately, with a constant that had been correct in March and had stopped being correct in April, and the constant lived in the MES as a calibration offset, and the calibration offset had been updated by a laboratory in Bergamo on the second of May and sent to the plant as a certificate, which had arrived by email, and which a person had filed.

The agent held the lot. Lot 24-0514, seventy-two thousand tumblers for a chain of household goods stores, order SO-9104, delivery window the fifteenth of May. The envelope says that a lot outside tolerance is held, and it says so in one line, and the line had been written in a workshop in 2023 by five people who all agreed that a plant which ships out-of-tolerance glass to a retail chain deserves what it gets.

The hold was correct under the rule and wrong about the glass. It lasted thirty hours and forty minutes, and it cost the company forty-six thousand euros, and it shipped two days late, and it is the reason this chapter exists.

## The Thirty Hours

At 09:40 the gauge flagged the lot. At 09:41 the agent stopped the packing station and blocked the pallets at the label printer, which is the cheapest place to stop a pallet, because nothing has been printed and nothing has left.

At 10:10 the cold end stopped, and this is the part that nobody had thought through. A glass furnace cannot stop, so the line goes on making glasses whether or not there is anywhere to put them. The dispatch area holds about one shift of output. The held pallets were in it, and behind them the pallets that could not be labeled, and by ten past ten there was no floor left, and the line stopped with the furnace at temperature, which is the most expensive state a glassworks can be in.

At 11:00 Elia Gatti, who had come in at six and was on his second coffee, said the sentence that the review would return to. He said it to the shift leader and to the quality office, and he said it in the plain way of a man who has looked at ten million glasses: "The gauge is reading fat. The go-gauge passes. Something's wrong with the gauge."

He was right. The go-gauge at station five is a steel ring that a glass either passes through or does not, and it had passed every sample all morning, and the sample was one glass in fifty, recorded on a paper sheet. Nobody had a reason to disbelieve the gauge, because the gauge was the instrument and the go-gauge was a habit, and because the person who could have connected the two was standing at the cold end with a clipboard and no channel into the system.

At 16:20 the next day, a quality technician who had been asked to check the gauge by the maintenance manager, who had been asked by Gatti, found the certificate in the quality office inbox, dated the second of May, with a new offset of plus 0.02 millimeters where the system held plus 0.40. The system had been adding four-tenths of a millimeter to every measurement for twelve days. The lot was released at 18:10, re-inspected by hand at a rate of one glass in ten, and shipped on the seventeenth.

Here is the log, as it was read at the review.

```
05-14 09:40:12  gauge GD-3 rim 72.42 > USL 72.30; lot 24-0514 held
05-14 09:40:12  confidence 0.91; sources: GD-3 (last 400 readings), spec 72.00-72.30
05-14 09:41:30  action: packing stopped; 62 pallets blocked at label print
05-14 10:10:44  dispatch area full; cold end stopped; furnace at temperature
05-15 16:20:07  certificate 2025-05-02 found: offset +0.02, system holds +0.40
05-15 18:10:00  lot released after 10 percent manual re-inspection; zero rejects
```

Six lines, and the fourth is the one that cost the day. The agent did not stop the cold end. The plant stopped the cold end, because there was nowhere to put the glass, and the decision to keep the line running was nobody's, because nobody had been asked.

The arithmetic is worth following, because it is the arithmetic of every bad decision in this book.

Twenty-four hours of a stopped cold end is 48,000 glasses at €0.42 of contribution, which is €20,160. The manual re-inspection of 72,000 glasses, on overtime, over two shifts, is €6,900. Two trucks at premium rates to recover two days is €4,300. The customer's credit for the missed window is €12,000, which is generous of them and was negotiated by a sales director who did not enjoy it. Two changeovers out of sequence, to fill the schedule behind the stopped line, are €2,520. The total is €45,880, and the incident report rounded it to €46,000, which is the number that went to the owner and the number that this chapter will use.

## Three Failures, One Shape

The plant's first instinct, in the week after, was to say that the agent had failed. It had not. It had done exactly what it was told, with a fact that was false, and the fact had been false in a system that no one had checked. That is a failure of the plant's information, and the agent was the place where it surfaced, which is not the same as the place where it started.

To see why that distinction matters, it helps to look at three failures where the software was also doing what it was told, and where the cost was not €46,000.

Between 1985 and 1987, a radiotherapy machine called the Therac-25 injured six patients in the United States and Canada, and at least three of them died. The machine had two modes, a low-energy electron mode and a high-energy X-ray mode, and a turntable that rotated the correct target into the beam. In certain sequences, when an operator edited the prescription quickly, the software accepted the change before the turntable had moved, and the machine delivered a high-energy electron beam without the spreader that made it safe, and the patient received a dose many times the intended one. The console displayed a code, and the code was one the operators had seen before, and the machine's own message said *malfunction* and then, on some occasions, allowed the treatment to continue.

The detail that made the Therac-25 a case study rather than an accident is that the earlier machine, the Therac-20, had hardware interlocks that made the same error impossible. The interlocks were removed from the 25 because the software was now going to handle it. The software had been written for the 20, where the interlocks existed, and it inherited the assumption without inheriting the protection.

In October 2018 and March 2019, two Boeing 737 MAX aircraft crashed, Lion Air flight 610 out of Jakarta and Ethiopian Airlines flight 302 out of Addis Ababa, and 346 people died. The system involved was called MCAS, and its purpose was to make an aircraft with large engines mounted forward behave in pitch like the aircraft it replaced. MCAS read a single angle-of-attack sensor. When that sensor failed, the system pushed the nose down, repeatedly, and the pilots could not see what was doing it, because there was no light in the cockpit that said MCAS, and they had not been trained on it, and the manual did not describe it. They countered with the stabilizer trim cutout, as they had been taught, and the system came back.

On the first of August 2012, in the New York equities market, a broker called Knight Capital deployed new software to eight servers. Seven received it. The eighth kept an old version, in which a feature that had been dormant for years was still live, and the feature began to send orders that nobody had intended. In about forty-five minutes the firm lost 440 million dollars, and it did not survive as an independent company. The cause was not a bug in the new code. It was a deployment that had a boundary, and the boundary was in the wrong place.

Three failures, three industries, three decades, and one shape. In each of them, a system was given authority that the people around it could not see, could not check, and could not take back in time. The Therac's interlocks were removed because the software was said to cover them. The MAX's authority was hidden from the pilots who had to fly it. Knight's test environment and its production environment were separated by a habit rather than by a wall.

The shape has a name in the safety literature, and the name is not *software error*. It is *authority without visibility*. A system may be wrong, and a wrong system that a person can see is an incident; a wrong system that a person cannot see is a catastrophe, because the person's competence, which is the last line of defense, has nothing to work with. The Therac operator saw a code and had no way to know what it meant. The MAX pilot saw an aircraft pitching down and had no way to know why. The Knight engineer went home believing that eight servers had the new code.

The Vetreria Bosco hold is the mildest of the four and the most instructive, because nothing was hidden and nobody died. The agent said what it was doing, why, and with what confidence. The failure was that the confidence was about the measurement and not about the instrument, and that the plant had no way to put a man's sentence --- *the go-gauge passes* --- into the same place as the number.

## The Five Controls

The review took place on the twenty-eighth of May, in the meeting room beside the sales office, with five people: Ferrero, Gatti, Bianchi, the maintenance manager, and the engineer who had built the model. It lasted two hours and forty minutes, and it produced five changes, and they are the five controls that this book will defend for the rest of its life.

![Diagram](../../assets/diagrams/d22-governance.RU.svg)

The first is the envelope, which is the list of what the agent may decide alone. It did not change in its principle and it changed in one clause. A lot may no longer be held on a single instrument. A hold requires corroboration: a second measurement, from a different instrument, within sixty minutes, and if the second instrument disagrees, the hold becomes a human decision and the line keeps running while it is made. The clause cost nothing to write and would have saved €46,000, which is the definition of a good control.

The second is the two-key rule, which is the list of what needs a person. Any action with a cost above €5,000, any action that stops the line for more than an hour, and any action that touches a customer promise now requires a second key: a named human, notified within fifteen minutes, who can approve, modify, or refuse. The rule is not a veto on the agent. It is a requirement that a decision with a large price has two people in it, which is what the plant already did for a bank transfer and had never done for a stopped line.

The third is the decision log, which is what the agent must be able to explain. The log already existed. What changed is what it must contain: the sources, with timestamps; the confidence, and what the confidence is about; the alternatives that were considered and why they were rejected; and any human dissent, recorded as a dissent and not as noise. That last item is the one the review cared most about, because Gatti's sentence at eleven o'clock had been the correct answer and had left no trace. The plant now has a button at the glass box that writes a dissent into the log, with a name and a time, and the agent must acknowledge it before it acts on the same subject again.

The fourth is the kill switch, which is how to stop it. There was one, in the sense that the shift leader had the authority to override the agent, and it failed in the way that these things fail: the authority was real, the button was a menu item three levels deep in a screen that the shift leader did not use, and nobody had ever practised. It is now a physical button beside the MES terminal, red, labeled in Italian, and it does one thing: it puts the agent into advise-only mode for the rest of the shift, with no argument and no confirmation. The plant drills it twice a year, on a Tuesday, for four minutes, the way it drills the fire alarm.

The fifth is the review, which is how the plant learns. Once a month, for an hour, five people look at the ten decisions with the lowest confidence, every hold, and every override, and ask one question: was this right? The chair is not the engineer who built the agent, because a man cannot audit his own model, and the minutes go to the owner, who reads them, which is the only reason anybody else takes them seriously.

## What the Agent Must Show

The controls are the skeleton. What makes them work is a property that the industry calls observability, and that a plant manager would call being able to see the working.

Three things have to be visible for every decision, and the Vetreria Bosco hold failed on all three in the same way.

The sources: which instrument, which record, which document, with a timestamp and an identifier. The agent's log said *GD-3, last 400 readings*, which was true and insufficient, because it did not say that the calibration constant attached to GD-3 was a record with a date, and that the date was older than the certificate in the quality office.

The confidence: 0.91, which sounded like a strong number and was a statement about the spread of the last four hundred readings. It was not a statement about whether the instrument was telling the truth, and the agent had no vocabulary for that distinction, because nobody had given it one. A confidence that does not say what it is confident about is a number that flatters itself.

The alternatives: what else could have been done. Re-measure with the go-gauge. Ask the laboratory. Wait an hour. The agent considered none of them, because none of them was a tool it had.

That last point is where a protocol that most plants have never heard of becomes a governance instrument. The Model Context Protocol, published in November 2024, is a way of declaring what an agent may touch: each capability is a server with a name, a scope, and a credential, and the agent can only call what it has been given. At Vetreria Bosco the historian is exposed read-only, the labeling system is exposed with a hold permission, and the calibration records are a third server that the agent did not have until June, which is why it did not look. The boundary is not in the prompt and not in a policy document. It is in the list of servers, which a person can read, and which says in plain language what the agent is able to do and, by omission, what it is not.

The protocol does not make an agent safe. It makes the question askable. A plant that cannot list the tools its agent can call cannot answer the only question a regulator, an auditor, or a frightened shift leader will ask, which is: what can it do to us?

The last instrument is the red team. Once a quarter, two people who did not build the system spend a day trying to make it do something wrong: a false certificate, a stale record, a plausible email, a sensor that reports a number that is internally consistent and externally false. The exercise at Vetreria Bosco in September produced four findings, three of them minor, and one that mattered: the agent would accept a calibration certificate from any sender, because the certificate was a document and the document was a fact. It now accepts one from two named addresses and checks the certificate against the laboratory's register.

## The Objection

The objection is not that the agent was wrong. It is that the response to the error was to add six rules, a button, a monthly meeting, a protocol, and a red team, and that a system which needs all of that is a system that has become slower than the thing it replaced.

There is a version of this objection that is correct, and it is the version where the controls are applied to everything. A hold that requires two instruments, a second key, a dissent channel, and a review is a hold that takes an hour, and if every decision in a plant took an hour the plant would stop. The answer is that the controls are not uniform. They are graduated by the price of being wrong, which is the same principle as the envelope and the same principle as the autonomy ladder. A pull-rate adjustment of four percent for nine minutes needs a log and nothing else. A hold on a customer lot needs a second instrument and a name. A decision to stop the furnace needs three people and a signature.

The second version of the objection is the honest one, and it comes from Gatti, in the corridor, after the review. "So I'm supposed to trust it again."

He is not, and the chapter would be dishonest if it pretended otherwise. Trust is not the mechanism, and a plant that runs on trust in a system has simply moved the problem. The mechanism is that the error is bounded, visible, and reversible: bounded by an envelope that says what the agent may not do, visible in a log that a person can read in a minute, reversible by a red button that has been pressed in a drill. The plant did not decide to trust the agent. It decided that a system which can be wrong in a way that is visible, logged, and correctable within an hour is a better bet than a system whose errors are distributed among habits and never written down.

There is one more thing to say, and it is the thing that the review said quietly and did not put in the minutes. In the three years before the agent, the plant had two bad shipments caused by the same gauge and the same human judgment: a lot released that should have been held, found at the customer, credited. Neither of them produced a meeting, because neither of them was anybody's fault in particular, and a failure that belongs to everybody is a failure that belongs to nobody. The agent's error produced a two-hour review, five controls, and a red team. That is not a reason to be wrong. It is a reason to prefer an error that leaves a document.

Ferrero kept the agent. She kept it with conditions, and she said the sentence that I have heard from every plant manager who has made this decision and never from one who has not: "If we turn it off, we go back to being right by accident."

Being wrong has a price. So does being slow, and the price of being slow is paid every day, in small amounts, by people who never see the invoice. The next chapter puts both on the same spreadsheet and tries to add them up.
