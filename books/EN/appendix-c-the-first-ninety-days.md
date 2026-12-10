# Appendix C --- The First Ninety Days

A plant that decides to move from an MES that records to an agent that decides does not begin with a purchase order. It begins with a study, and the study is cheap, and it is the only part of the project that cannot be recovered if it is done badly. This appendix is the shortest honest version of the method. It is written for the person who will have to run it.

## The ten rules

1. **Study the company before you choose the tool.** A plant that makes two thousand glasses an hour and a plant that makes one machine every three months do not need the same decisions, and therefore do not need the same software.
2. **Inventory the decisions, not the data.** For each decision: who takes it, how often, with what information, how long it takes, and what it costs when it is late. The list is usually between forty and eighty items. It is the real specification.
3. **Choose three decisions for the first envelope.** They should be frequent, measurable, reversible and expensive when late. A changeover, a re-sequence, a quality hold. Not a capital expense, not a safety interlock, not a customer contract.
4. **Write the envelope on one page.** Money, time, safety, customer promise. What the agent may do, what needs a second key, what is forbidden. If it does not fit on one page, it is not an envelope; it is a policy manual.
5. **Build the smallest tool that can act.** One plugin, the company's own formats, the three decisions. Resist the four-hundred-page requirements document; it freezes the company at the moment of the study.
6. **Run in shadow mode for at least two weeks.** The agent decides, a human acts, and the two decisions are compared. The first disagreement is the most valuable document the project will produce.
7. **Measure the decision, not the software.** Time from event to decision, time from decision to action, cost of the action, cost of the counterfactual. If the numbers do not move, the project has not started.
8. **Give the shift leader the envelope, not the agent.** The informal authority of the shift leader is where the plant's real knowledge lives. If the agent threatens it, the plant will defeat the agent quietly.
9. **Keep a human on the loop for the exceptions.** The agent escalates what it cannot decide. The escalation list is a living document; review it every month.
10. **Review at day ninety, and be willing to remove a decision from the envelope.** Autonomy is earned and can be withdrawn. A plant that cannot withdraw it has not designed governance; it has designed a dependency.

## The study, in one week

**Day one.** Walk the plant with the production manager. Ask one question at every station: what do you decide here, and what do you need to decide it? Write the answers down in the plant's words, not in software words.

**Day two.** Sit with the planner for a full planning cycle. Watch what the system proposes and what the planner changes. Every change is a decision the system could not take, and every change is a candidate for the tool.

**Day three.** Sit with the quality manager and the maintenance planner. Ask for the last ten non-conformities and the last ten unplanned stops. For each, reconstruct the timeline: when did the first signal appear, when did someone notice, when was the decision taken, what did it cost.

**Day four.** Read the data. Not the dashboards: the tags, the protocols, the historian, the sample rates. Count how many tags have an owner, a unit and a meaning. The number is usually lower than the plant expects, and it determines the size of the integration.

**Day five.** Write the decision inventory and the first envelope. Present both to the plant manager and the owner in one hour. If they disagree with the inventory, the inventory is wrong, because they know the plant and you do not.

## The three prompts that start a plant

The first prompt is a question: *What is late, and why?* It teaches the agent to read the order book, the schedule and the plant, and it produces an answer a human can check against what they already know.

The second prompt is a proposal: *What would you do?* It asks for a decision, with alternatives and costs, without the authority to act. This is the shadow mode in its purest form, and it is where the envelope is tested.

The third prompt is an instruction: *Do it, and tell me.* It is the first transfer of authority, and it should be given for one decision, for one week, with a review at the end. If the review is good, the envelope grows. If it is not, the decision goes back to a human and the reason is written down.

## The pilot scorecard

Six numbers, measured before the pilot and at the end of it, in the same units and from the same source. If a number cannot be measured before the pilot, it cannot be claimed after it.

| Measure | What it counts | Typical target |
| :--- | :--- | :--- |
| Decision latency | Minutes from the first signal to the decision, for the three decisions in the envelope. | Down by half |
| Rework and scrap | Units or kilograms per thousand, with the reason codes unchanged. | Down 10 to 20 percent |
| Schedule adherence | Orders finished on the promised date, without a manual override. | Up 5 to 10 points |
| Overtime | Hours paid outside the plan, by cause. | Flat or down |
| Escalations | Decisions sent to a human, by reason, per week. | Stable or falling, never zero |
| Overrides | Decisions a human reversed, with the reason. | Falling, and each one reviewed |

The last two are the ones that tell the truth. A pilot with no escalations has an envelope that is too narrow or a log that is incomplete. A pilot with no overrides has either a very good agent or a plant that has stopped checking.

## The review meeting

Ninety minutes, five people, one page. The page has the six numbers, the three decisions, the overrides and the escalations. The meeting answers four questions, in this order.

1. Which decision did the agent take better than we would have, and what is the evidence?
2. Which decision did it take worse, and what did we learn about the envelope?
3. Which decision should move into the envelope next, and which should move out?
4. What did the plant stop doing, and who noticed?

The fourth question is the one that predicts whether the change will survive. A plant that has stopped doing something --- stopped printing the shift report, stopped calling the technician at three in the morning, stopped reconciling two spreadsheets --- has changed a habit, and a changed habit is the only proof that a system has been adopted. A plant that has added a system and changed nothing has bought a dashboard with a subscription.

## The questions to ask a plant manager

- Which three decisions, if they were taken four hours earlier, would have saved the most money last year?
- What do you know at 6:40 in the morning that the system does not?
- Which reports do you print, sign and file, and who reads them?
- When the line stops, who decides what to do, and how do they know?
- Which customer promise would you break before you broke a safety rule?
- What would you never let a system decide, even if it were right every time?
- Who in this plant will lose authority if this works, and what will they gain?

The last question is the one that decides the project. The technology is the easy part. The transfer of authority is the work, and it is done one decision at a time, in the open, with a log and a reason.
