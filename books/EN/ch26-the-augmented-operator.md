# Chapter 26 --- The Augmented Operator

The glasses are the size of sunglasses and they weigh less than a telephone, and Samuele Rota puts them on at ten past six on a Monday with the expression of a man who has been told they will help and does not believe it.

He is twenty-three and he has been at Vetreria Bosco for three weeks. Before that he worked in a warehouse, and before that he was at school, and the thing he knows about factories is what anybody knows: that the machine does the work and the people stand around it and occasionally press something. The packaging line has disabused him of that in eleven days. It has four changeover points, a film roll, a case erector, a set of divider plates that have to go in in the right order, and a laminated card on the frame that says, in eight steps and a diagram photocopied so many times that the arrows have become gray smudges, how to move from the thirty-centiliter case to the twenty-four.

Last Monday he did the changeover in fifty-five minutes, with Gatti standing behind him saying nothing, which is a form of pressure that has been perfected over thirty years. He got it right on the second attempt. The line lost eleven minutes of the fifty-five to a divider plate that was in the wrong slot, and eleven more to a walk to the office to find the changeover card, which was not on the frame because somebody had taken it to laminate it.

This Monday the card is still not on the frame, and it does not matter.

The glasses put the first step in the air beside the film roll: a picture of the roll, the direction of the web, an arrow, and four words. He does it. The glasses wait. When the roll is seated the next step appears, and the step after that appears only when the machine's own sensor agrees that the previous one is done, which means the instruction cannot run ahead of the work. At the divider plates the glasses show the slot, not the sequence number, because the plates are identical and the numbers are stamped on the underside where nobody can read them.

He finishes in twenty-two minutes, and the first case off the line is correct, and he stands there with the glasses pushed up on his forehead and a look that I have seen on the faces of people who have just been given a tool that is better than they expected.

Gatti writes the number on the board. The plant's best time for that changeover, by an experienced hand, is forty-one minutes. A man with three weeks in the building has just beaten it by nineteen, and the reason is not that he is quick. The reason is that he did not have to remember anything, and that he did not have to walk anywhere, and that he did not have to check his own work against a card that was not there.

## The Instruction That Cannot Drift

Augmented reality is older than the telephone in your pocket and much older than the phrase.

In 1990, an engineer named Tom Caudell was working at Boeing in Seattle on the problem of wire harness assembly, which is the problem of a person looking at a bundle of two hundred wires and a bundle of instructions and trying to keep the two in correspondence. The instructions were on paper, and the paper was thick, and the wires were in front of him. Caudell built a head-mounted display that put the instructions where the wires were, and he needed a name for what he had done, and the name he chose was augmented reality. The phrase is younger than the moon landing and older than the web browser, and it described a technology that would take another twenty years to become a product.

The idea underneath it was not new either. Pilots had been flying with head-up displays since the 1950s, projecting a reticle and a horizon into the windscreen so that the eye does not have to leave the sky to read the instrument. The lesson of the head-up display is the lesson of the whole field: the value is not the information, which was already on the panel. The value is that the information is where the attention already is.

The change at Vetreria Bosco is not the glasses. The glasses are a commodity; the device Microsoft announced in January 2015, and shipped to developers a year later, has been sold to factories, hospitals, and building sites ever since, with mixed results and a great deal of disappointment. The change is where the words in the air come from.

The old instruction was a document. It was written by an engineer, approved by a quality manager, printed, laminated, and hung on a machine. It was correct on the day it was written and it aged from that moment, because the process it describes goes on changing: a plate is redesigned, a torque is revised, a customer asks for a different divider, a supplier changes the film thickness. The document does not change with it, because changing a document requires a revision, an approval, a print, a laminate, and a walk to the machine, and nobody has time for that on a Tuesday.

So the plant accumulates a particular kind of debt, which is the difference between the process as it is and the process as it is written. In March, at this same plant, a valve was set in the wrong position because the technician had been trained on the 2016 revision of a procedure that had been revised in 2019. The instruction on the wall was not wrong. It was old, and old is a slower and more expensive kind of wrong.

The glasses at Vetreria Bosco do not display a document. They display a rendering of the same process model that the agent uses to schedule the line, the same one that the twin runs in the afternoon, the same one the graph walks when somebody asks why. There is one process, and the instruction is a view of it, and when the process changes the view changes, because there is nothing to reprint. That is the whole technical argument for AR in a factory, and it has nothing to do with the hardware.

## The Store and the Bolt

Two more uses in the same plant, and neither of them is a changeover.

The first is the mould store, at half past nine, which is a room that looks like a library for very heavy books. There are a hundred and forty mould sets on four levels of steel shelving, each set in a wooden cradle, each cradle labeled on the end with a code in a font that was chosen for a dot-matrix printer in 1994. Finding a set used to take about twenty minutes, and the twenty minutes were not the problem; the problem was that a man looking for set 4471 would find 4477 first, and 4477 is for a different article, and the difference is four-tenths of a millimeter in the blank mould, and the difference in the finished glass is a rim that fails the gauge.

Now the picker wears the glasses and the shelf lights up. Not the bin: the shelf, the cradle, the exact position, and a line of text with the article, the set number, and the last date it was used. The pick takes four minutes, and the mistake of taking 4477 for 4471 has not happened since February, because 4477 is not lit.

The second is at twenty past two, on the forehearth, where Piero Rossi is retorquing the electrode holders during a planned stop. He has done this several hundred times. He does not need the glasses, and he wears them anyway, because the torque value for this holder was changed in 2023 from 45 newton-meters to 52 after a cracked holder, and because the procedure has eleven steps and he is fifty-eight and does not intend to be the man who skipped step seven.

The interesting part is not the overlay. It is that the agent is on the voice channel with him, and it is listening. He says "done" and the glasses mark the step, and the log records the time and the value, and when he says "this one's stiff" the agent does not answer with a procedure. It writes a line: *step 6, holder 4, resistance above the last four interventions*, and it opens a work order for the next stop, and it says nothing else, because a system that talks while a man is working with a torque wrench is a system that has misunderstood its job.

That is what process data in AR actually looks like when it is done well: not a wall of numbers floating over the machine, but one number, in the place where the hand is, at the moment the hand is there.

## The Load, Not the Person

The fourth use is the one I did not expect to find in a glassworks, and it is the one that will matter most in ten years.

Amina Belkacem works the packing station on the afternoon shift. She is twenty-seven, she has been at the plant for two years, and she is fast: her cases per hour are in the top three on the shift. She is also dyslexic, and the packing station runs on codes. The case label carries an eight-character alphanumeric string that identifies the article, the customer, and the pallet configuration, and the screen asks her to confirm the string before the case is closed. She has learned to do it, the way a person learns to do anything that is badly designed for them: by memorizing the six strings that matter and by checking the others twice, which costs her about four seconds a case and a small, constant, unacknowledged fatigue.

The new interface does not give her bigger text. It gives her fewer things. The string is gone from the screen, replaced by a picture of the glass, the customer's mark, and two colors that mean the two configurations that run on her station. The confirmation is a single press, and the error it prevents is the same error the string prevented. Her rate goes up by six cases an hour, and the four seconds come back, and the thing she notices is not the speed. It is that she stops checking twice.

This is what the industry calls an inclusive or adaptive interface, and the phrase makes it sound like a matter of font size. It is not. It is a redistribution of the load: the system carries the part of the task that the person is worst at, and the person keeps the part they are best at, which in Amina's case is hands and pace and the ability to see that a case is not square before the machine does.

The same idea, applied to the whole person rather than to one screen, is what the literature calls the human digital twin, and the phrase is misleading enough to be worth correcting. It is not a scan of a person, and it is not a model that predicts what a worker will do. It is a model of the load the person is carrying: the cognitive load of the task, the physical load of the shift, the heat, the noise, the number of decisions per hour, the number of interruptions. Some of those numbers come from the process, like the wet bulb globe temperature in a dyehouse. Some come from the interface itself, like the number of confirmations a station demands in an hour. Put together, they say something a plant has never been able to say: that this station is fine for eight hours and that one is not, and the difference is not the weight of the box.

ISO 9241-210, the standard for human-centered design of interactive systems, was written for software and says, in the plain language that standards use when they are good, that a system should be designed around the people who use it and evaluated by them. A factory has been doing the opposite for a century, designing the person around the machine, and calling the result a job.

The same load model is what makes extended-reality training worth its cost, and it is worth being precise about what that training is for. It is not for teaching a procedure that can be taught on the machine. It is for the events that cannot be rehearsed on the machine, because rehearsing them means breaking something: a furnace power failure at temperature, a cooling water line that bursts beside a control cabinet, a gob that jams the shear with the line running. Once a year the plant drills the fire evacuation, and it has never drilled the furnace, because the last time somebody simulated a furnace trip on the real plant it cost eleven hours and a rebuild of the working end.

In the headset, the drill happens four times in an afternoon and nobody is hurt and nothing is broken. The value is not that the men learn the sequence, which is four steps and written on a card. The value is that they learn what it feels like: the alarms arriving in an order, the voice on the radio asking for a decision, the thirty seconds in which nothing is happening and everybody is waiting for somebody to say something. A drill in a headset is not a drill, and nobody should pretend otherwise. It is the rehearsal before the drill, and the plant has discovered that the rehearsal is where the hesitation goes away.

## The Arithmetic of a Changeover

The numbers here are small, and it is worth putting them on the table before somebody in a meeting makes them large.

Nineteen minutes of a packaging line at 2,000 glasses an hour is about 630 glasses, and at the contribution a glass carries, that is €266. The plant does that changeover six times a week, so the year is €83,000 if every changeover is done by a new man with glasses, which it will not be, because most changeovers are done by people who have done them four hundred times. The honest number is closer to €20,000, and €20,000 does not pay for a project.

The second number is the error. Last Monday's divider plate in the wrong slot cost eleven minutes of line time and a case of twenty-four that had to be opened, emptied, and repacked, and the case was found at the palletizer, which is the cheapest possible place to find it. The same error found at the customer would have cost a credit note and a telephone call, and the plant has had that telephone call twice in five years. Two events in five years is not a business case either. It is a reason to be careful, and being careful is what the laminated card was for.

The third number is the one that decides it, and it is not in the plant's accounts because it is paid in a currency the accounts do not have. A new operator at Vetreria Bosco reaches competence on the packaging line in about four months, and for three of those months he is paired with an experienced hand who is not doing her own job. Six hires a year, three months each, is eighteen months of a skilled person's attention, and the attention is the scarcest thing in the building. With the glasses, the plant's own estimate, after two quarters, is that the ramp is eight weeks. The difference is not €266 a changeover. It is four months of a mentor's year, returned to the line.

There is a fourth number, and I have left it for last because it is the one that makes the other three look like what they are. The plant has 140 mould sets and a store with bad light and labels from 1994, and the twenty minutes spent finding a set was never the cost. The cost was the set that was found instead, and the four-tenths of a millimeter, and the rim that failed the gauge three days later in a warehouse in Bologna, and the conversation with a customer who does not want to hear about a mould number. That cost does not appear in any month. It appears in a year, in a customer's scorecard, and in the price the plant can ask.

## The Objection

The objection comes from Gatti, and it is not about technology.

"They stop looking at the machine."

He is right, and the evidence is not in dispute. A person wearing a display that carries the instruction has less attention for everything the instruction does not mention: the sound of a bearing, the color of a flame, the smell of a hot mold, the vibration under a hand. The plant's best inspector, the man with the brass rod, is the purest example of the opposite: his whole skill is attention to what is not on any screen. Put glasses on him and you may lose the thing you most wanted to keep.

There is a second objection, more practical, from the maintenance shop: the hardware does not survive. A glass plant is hot, dusty, and full of airborne glass. The lenses scratch, the batteries last four hours against an eight-hour shift, the frames do not fit under a face shield, and a device that costs a thousand euros and lives in a locker will be dropped. The first version tried at Vetreria Bosco showed fourteen fields of process data and was taken off after a week, and the engineer who built it wrote in his notes that the operators had rejected it. They had not rejected it. They had rejected fourteen fields.

The answer to both objections is the same, and it is a design rule rather than a reassurance: the overlay must subtract. An instruction that shows a man what to do next has removed something from his head, and the removal is the point. An overlay that shows him the pressure, the temperature, the OEE of the station, and the schedule has added something to his head, and addition is what a factory already does too well.

So the rule at Vetreria Bosco is one line, in the air, at the place where the hand is. The second rule is that the glasses come off for the jobs that need ears. The inspector with the brass rod does not wear them, and the plant wrote that down, which is the only way a rule survives a change of shift leader.

And the third answer is about what the plant does with the time it gets back. Samuele's changeover is nineteen minutes faster than the best hand in the building. The nineteen minutes are not a saving on a spreadsheet; they are nineteen minutes in which the line is making glasses. The reason to want them is not the glasses. It is that Gatti, who spent those nineteen minutes standing behind a new man saying nothing, can spend them standing behind a different man on a different problem, which is the only thing a shift leader is actually for.

## The Last Meter

There is a distance in every factory that no architecture diagram has ever shown, and it is the last meter: the space between a decision that has been made and a hand that has to carry it out.

Everything in this book so far has been about closing the distance between the event and the decision. The cloud put the data where the model could reach it. The tool taught the agent the plant's language. The loop let it decide at the frequency the plant needs. The voice let it speak to a man with gloves on. The twin let it rehearse, and the graph let it explain. All of that ends at the last meter, and the last meter is a person standing in front of a machine with a tool in their hand, and nothing that happens in a datacenter has any effect until that person does the right thing in the right order.

For a century the factory closed that distance with paper, training, and the memory of the person who had done it before. All three are good, and all three have the same failure: they are copies, and copies drift. The card on the frame is a copy of the procedure, the training is a copy of the procedure, and the memory is a copy of the procedure filtered through eleven years of habit. When the process changes, the copies do not, and the plant pays for the difference in a valve set to the wrong position or a divider plate in the wrong slot.

AR is not a better copy. It is the removal of the copy, which is a different thing and a better one. The instruction is not a document about the process. It is the process, shown to a person, at the place where the process is happening.

None of it helps if the process the agent is showing is wrong. A system that can put an instruction in the air in front of a man's eyes is a system that can put the wrong instruction there, at speed, with a confidence that the man has been trained to trust. Every gain in this chapter depends on the agent being right, and the agent will not always be right, and the plant that has just taught a new operator to stop checking twice has made itself, in a small and specific way, more dependent on that.

What happens when the agent is wrong is the next chapter, and it begins with a number on a screen that was correct about the measurement and wrong about the glass.
