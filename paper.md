# The Misalignment Radar

**Showing an organisation where it disagrees with itself, without anyone in the chain of command reading anyone else's notes**

Sandro Vespucci, Azeon, Lecce, Italy  
Position note. Version 1.0, 5 December 2026. Licensed under CC BY 4.0.  
DOI: [10.5281/zenodo.24866818](https://doi.org/10.5281/zenodo.24866818)

*Declared interest: I build and sell the product described in section 4. Sections 5 to 8 describe a design that does not exist yet.*

**The question this note is written to ask.** In the Human Context Protocol a grant concerns one Context Subject and one client. If each person in a team gives the same aggregating client their own grant, can those grants, or a directive, bind that client to release to the rest of its operator only a statement derived from several subjects' entries, and never an entry? Section 14 sets the question against sections 3.11 and 3.12 of the draft and its guide G5.5.

---

## 1. Summary

Most tools that hold what an organisation knows are built to summarise it. This note describes something different: a layer whose job is to show where the organisation does not agree with itself.

Two kinds of disagreement matter, and they are not the same thing. The first is inside one person's work: what they said they would do, and what the record shows happened. The second is between levels: the people who do the work describe it one way, the people who decide describe it another, and both are telling the truth from where they stand.

The proposal has three parts.

1. **A node.** Each person has their own work memory, readable only by that person and the assistants they authorise. This part exists and has been in daily use since mid-2026. A node for an area, shared by the people in it, is designed and not built.
2. **A structure.** Every node has the same shape. An organisation is nodes inside nodes: a person, an area, the whole. Adding an area adds a node and redesigns nothing.
3. **A radar.** Between nodes, notes do not travel. Signals do, and only under rules: more than one voice, aggregated, carrying no name when they arrive, and not stoppable by the level they pass through.

The third part is the contribution. Most company software already lets the level above read everything below it. Field evidence shows that people observed from above hide part of what they do; I take as a working hypothesis, not a result, that the same holds for what they write. The radar is designed so that the uncomfortable thing can rise without the person who wrote it being exposed to their own chain of command.

That is a narrower promise than "nobody reads". A model reads the notes in order to aggregate them, the operator of the service holds them, and an independent channel receives some signals directly. Section 7 says who these parties are and what the design does and does not guarantee about them.

Parts 2 and 3 are a design. They have not been built or tested. Section 11 says exactly what is and is not in place.

## 2. The problem

Organisations adopting AI assistants find that an assistant multiplies whatever it is given. Where processes are defined and knowledge is written down, it helps. Where they are not, it produces confident answers on top of confusion.

Much of what makes an organisation work is not written anywhere. How an urgent order is really handled, who must be told and when, why a step exists: this lives in conversations and in people's heads. When someone leaves, it leaves with them.

There is a second, quieter loss. Even when things are written down, the people at the top rarely learn that the people doing the work see something differently. A new procedure is reported upward as an improvement. On the floor it is slower and more confusing. Neither statement is false. The second one is the early warning, and it is the one that tends not to arrive, because the levels it would pass through have reasons to soften it. This is a well-documented pattern, not a new observation; section 13 gives the sources.

A system that only summarises makes this worse. A summary of ten notes that disagree reads as one smooth paragraph.

## 3. What a misalignment is

Inside one person's work, a misalignment is **a contradiction between a declaration and a fact**.

- A *declaration* is something a person stated as an intention, a commitment or a decision.
- A *fact* is what the record shows happened: a message sent or not sent, a meeting held or not held, where the time went.

Five rules follow from that definition.

**The label must never be lost.** A declaration and a fact can sit in the same timeline, but each entry has to know which it is. If they become indistinguishable there are no longer two records to compare, and the radar is blind.

**A postponed task is not a misalignment.** Putting something off is usually a change of priority, and legitimate. A system that reports "this task is old" is a to-do list with a better name. It becomes a misalignment when the delay crosses a commitment the person made: "I will send the offer by Friday", and on Friday nothing has been sent.

**A declared deviation is a decision.** Priorities change. What the radar looks for is the change nobody declared. If a person moves a priority and says so, the baseline is rewritten and there is nothing to report. The radar always measures against the latest declared version.

**The baseline has to be falsifiable.** "I want the business to grow" cannot be contradicted by anything. "This quarter, new business goes to multi-site retail; professional firms are not a priority" can: if eight of ten new contacts are professional firms, something has drifted.

**It asks; it does not accuse.** The radar sees part of what happens, never all of it. A phone call or a conversation in a corridor is invisible to it. So it does not say "you did not do X". It asks "X was a priority; has something changed?" If the answer is yes, the baseline updates. If the answer is no, a real drift has come to light. A wrong question costs far less than a wrong accusation.

Numbers are outside the scope. Whether revenue matches the forecast is a question for the accounting system. The radar covers what the accounting system cannot hold: the system of record knows *how much*; the memory knows *how* and *why*.

**Between levels the object changes.** What is compared there is two accounts of the same thing, one from those who decide and one from those who do. Neither is a fact in the sense above. The rules about labels, about asking and about falsifiable statements carry over; the definition does not, and section 8 treats this second kind separately.

## 4. The node

The unit is a work memory that belongs to one person.

It holds the people and organisations that person deals with, the commitments made in both directions, appointments, documents, and facts. The AI assistants the person already uses can read it and add to it, each under its own revocable permission.

Four properties of the node matter for everything that follows.

- **Stated and inferred are kept apart.** What the person said is theirs. What a model derived is held as a proposal, with the evidence it rests on, and is not part of the memory until the person confirms it.
- **Every entry records where it came from**, and which assistant wrote it.
- **Nothing is overwritten silently.** A correction creates a new version and keeps the old one. An assistant cannot delete permanently.
- **The radar inside the node asks questions.** Where what was said and what was done appear to differ, the person gets an open question, not a verdict.

The first property is what makes the radar possible. A commitment a model extracted wrongly from an email, tracked as if the person had made it, would produce "you did not keep X" about an X never promised. That burns trust in minutes. The design rule is therefore that an extracted commitment is tracked only once the person has confirmed it. Today that rule is only partly in force: a commitment found in mail waits as a proposal, while one the system reads in the person's own diary is tracked directly, on the ground that the words are theirs. Section 11 lists this among the gaps.

This node is not a design. It is a hosted product, invitation-only, in daily use since mid-2026 by a small number of people. I do not report figures on its use here; section 11 says what could be reported.

## 5. From one node to an organisation

The same shape repeats at every scale.

```
Organisation
├── Area: Sales
│   ├── person
│   └── person
├── Area: Operations
│   ├── person
│   ├── person
│   └── person
└── Area: Administration
    └── person
```

Each person has a node. Each area has a node. The organisation has a node. They have the same structure and the same rules; only the scope changes.

Inside a node, knowledge moves from a fast layer to a slow one. What comes in every day (a note, a message, a short spoken account of the shift) stays in the fast layer. What is worth keeping is distilled into the slow layer: how a thing is done, what was decided and why, what was learned. The two are stored apart. Mixing them lets daily noise bury stable knowledge.

**Access follows the boundary of the node.** People in Sales can read the Sales node. They cannot read Operations. In implementation terms this is one isolated workspace per area, the same isolation that today separates one person's memory from another's. Whoever supervises an area is not a member of its node. Where that cannot be arranged, the design does not apply.

The question is what the node above can see.

## 6. What travels upward

The obvious answer is that the organisation's node can read every area's node. It is what a manager expects and what most software provides.

For this purpose it is the wrong answer. Field research on observability at work finds that people who know they are watched hide part of what they do, and work on organisational silence argues that people withhold concerns when speaking seems unsafe or pointless (section 13). I take from this a working hypothesis: if the level above can read everything, the memory fills with the version of events that is safe to be seen writing, and the early warning is what goes missing. It is a hypothesis about this design, not a result.

So the design is the opposite. **Notes stay in the node where they were written. What rises is a signal**: a short statement of a pattern that several notes share. A signal does carry content, in paraphrase. It does not carry the notes, their wording, or their authors.

A signal rises under five rules.

1. **Promotion by role.** Those who do the work capture what happens. Those who decide promote: of the things that have reached them, they choose what becomes shared knowledge in their own node. Promotion decides what a level keeps. It does not decide whether a signal continues upward; rule 4 does.

2. **A corroboration threshold.** One voice does not raise a signal. Several do. This filters the bad day and the personal grievance. It is weaker than it looks in one respect: people who share an area's node read each other, so their voices are not independent in the statistical sense.

3. **Aggregation.** The signal that arrives says "several people in Operations report that the new intake procedure is slower". It gives no count and no name. The level above receives the pattern and never the note. This protects the speaker only when the group is large enough; see section 12.

4. **Validate and contest, never suppress.** Each level a signal passes through may attach its own view: "we disagree, and here is why". No level may stop it. This is the rule meant to keep bad news from dying on the way up. A signal that arrives with a dissent attached is more useful than one that arrives clean, and far more useful than one that never arrives.

5. **An independent channel.** Some signals concern the chain of command itself, and some come from a single person in a position nobody else occupies, so they can never reach a threshold. For these there is a route that does not pass through the line.

The level above is not given a search box over the levels below. It is given what the aggregation has drawn from the levels below. In this version people do not approve each signal; whether they should is open.

## 7. Who reads what

The design removes one reader: the chain of command. It does not remove reading. Three parties still read, the system itself keeps track of authorship, and the design is only as good as what is said about them.

**The model that aggregates.** Recognising that three notes in different words describe one problem is a judgement made by a model over the notes themselves. The model reads everything in the area. The design requires that its output be only the signal, and that nobody above can query it about the notes behind a signal. How that judgement is audited without a person reading the notes is not solved (section 12).

**The operator of the service.** Whoever hosts the nodes holds the notes. In the product that exists today I am the operator. My access is limited by my own policy to metadata and counts, and calls are logged without content. Nothing technical prevents the operator from reading content. In an employer deployment the employer would normally be the data controller; whether an operator can refuse its own customer access to the notes is a legal question this note does not answer.

**The independent channel.** A signal from one person is identifiable by construction, so whoever receives it knows who sent it. In a structured company this role usually sits with HR, which is not outside the hierarchy. In a small firm the designated person is likely to be close to the owner. The channel is useful only if the person in it is trusted by those below, and the design cannot make that true. An external party, as in the confidential reporting schemes used in aviation, is the stronger form.

**The system itself knows the author.** Private recognition (section 9) and the reply that closes the loop both require the system to keep who wrote what. Anonymity here is toward the level above. It is a rule about what is disclosed, enforced by access control, and it is not an architecture in which authorship does not exist.

Stated plainly: the design aim is that no one in a person's chain of command can read that person's notes or learn who was behind a signal. It is an aim, not a guarantee. It rests on access control, on an operator bound by policy, and on a trusted channel, and it fails in small groups (section 12). A reader who needs more than that should treat the design as incomplete.

## 8. Divergence of perspective

With signals moving under those rules, the organisation's node could do the thing the title promises.

It holds what the top has declared: the priorities, the decisions, the account of how a change went. It receives what the areas report. Where the two differ, it shows the difference.

This is the second kind of misalignment from section 1. It compares two accounts, and neither is the record of what happened. The operator who says the new procedure is slower and the manager who says it improved efficiency can both be right: fewer errors downstream, more minutes at the desk. So the radar does not decide who is right. A system that picked a winner would often be wrong and would not be trusted. Its job ends at making the divergence visible to the people who can talk about it.

**The loop has to close.** Every signal that reaches a level gets a response from that level, and the response travels back down to the area it came from: we heard this, here is what we are doing, or here is why we are not. The literature on silence suggests that people stop speaking up when they conclude it changes nothing. If that holds here, a signal that rises and gets no answer teaches people not to send the next one, and the channel stops working.

## 9. Adoption

Everything above assumes people actually tell the system what happened. The design bets on three things. None has been tested in this setting.

- **Almost no friction.** Capture happens where people already are, in a few spoken sentences at the end of a shift, not in a new tool with a form.
- **A closed loop.** People keep contributing when they see that what they said changed something.
- **Private recognition of impact.** The system tells a person when their contribution led to an improvement. It tells them, not their colleagues.

Points, streaks and leaderboards are left out on purpose. They reward volume. My judgement, which I cannot support with a source, is that they would also make reporting bad news feel like losing. Public recognition remains a choice for a manager to make, never a rule of the system.

## 10. What it is not

- **Not the system of record.** Figures stay in the accounting and customer systems.
- **Not a way of capturing tacit knowledge.** It reaches what is unwritten but sayable. The expert's intuition that cannot be put into words stays out of reach, and should not be promised.
- **Not a tool for managers to watch people.** No level reads the notes of the level below, and a signal reaches it without a name, except through the independent channel. A deployment that removed either rule would be a different system.
- **Not exempt from labour and data-protection law.** A memory that compares a person's commitments with their messages, meetings and use of time processes data about how that person works. Used by an individual for their own work, it still holds data about clients and colleagues, and whoever uses it answers for that data (section 12, point 6). Introduced by an employer, it is likely to fall under the rules on monitoring workers (in Italy, article 4 of the Workers' Statute) and under the GDPR, whatever the design intends. The single-person channel of section 6 may in turn fall under whistleblowing law (in the EU, Directive 2019/1937). I am not a lawyer and this is not legal advice. Any organisational deployment needs that assessment first.
- **Not an arbiter.** It shows a divergence. People resolve it.

## 11. Status

**In place, in daily use since mid-2026:**

- the single node: a person's work memory with separated stated and inferred content, proposals awaiting confirmation, provenance, versioning, per-assistant permission;
- isolation between nodes at the level of storage;
- the radar inside one node: open questions where what was said and what was done appear to differ.

**Partly in place:**

- confirmation before tracking, which covers commitments found in mail and not those read from the person's own diary;
- the declaration-or-fact label of section 3, which the component that forms the questions applies when it compares, and which is not yet a property stored on every entry;
- the comparison of declared priorities with where attention actually goes, which exists and is so far the least reliable of the question types.

**Designed, not built:**

- a node for an area, shared by the people in it;
- the movement of signals between nodes: threshold, aggregation, attached dissent, independent channel;
- the organisation's view of divergence, and the reply that closes the loop.

**No evidence is claimed for the organisational layer.** The use so far is by individuals. Whether people in an area keep writing honestly, whether thresholds hold, and whether replies come back are the things a first deployment in a real organisation would have to show.

**What could be reported from the single node,** as counts only: how many questions the radar has asked, how many the person answered, how many answers revealed a real drift and how many a change the person had not declared. These figures are not reported in this note.

## 12. Limits and open questions

1. **Small areas.** In an area of three people, "three people report" identifies everyone. This is the familiar problem of group size in anonymised data: a person is protected only when indistinguishable from enough others. Employee-survey tools handle it with a minimum number of respondents below which nothing is shown. Small firms are exactly where areas are small. Below the minimum, either signals merge with a neighbouring area before they rise, or everything goes through the independent channel. Which is right, and what the minimum should be, is not settled.

2. **Auditing the aggregation.** Someone has to be able to check that the model grouped notes correctly and did not invent a pattern. Checking by reading the notes reopens the door the design closed. Checking only the outputs may not be enough.

3. **Continuous or periodic.** A radar that reports as things happen is more timely and easier to trace back to a person. A periodic one is safer and slower.

4. **Who writes the reply.** Written by hand by the person responsible, or drafted by the system for them to approve. The first is more credible. The second is more likely to happen.

5. **Shared vocabulary.** People name the same thing differently. Concepts have to be reconciled as they rise without flattening the differences that are the signal.

6. **The people described.** A work memory is mostly about other people: clients, suppliers, colleagues. They have no role in it and no view of it. This is true of one node and more serious with many. I have raised the single-node case as an open issue against the Human Context Protocol draft (hcp-spec issue 66); the organisational case inherits it.

## 13. Related work

The individual pieces of this design are not new. What follows is what I know it rests on; it is not a survey.

- **Organisational silence.** Morrison and Milliken (2000) argue that employees collectively withhold information about problems when they believe speaking up is unsafe or futile. Rosen and Tesser (1970) named the reluctance to pass on bad news the MUM effect.
- **Psychological safety.** Edmondson (1999) finds that learning in work teams goes with members' shared belief that it is safe to take interpersonal risks.
- **Espoused theory and theory-in-use.** Argyris and Schön (1974) distinguish the account people give of how they act from the pattern that actually governs their behaviour. The declaration-versus-fact definition in section 3 is close to this, applied to a record that a system holds.
- **The transparency paradox.** Bernstein (2012), in a field experiment on a factory floor, found that observed workers concealed their practices and that a modest increase in group privacy improved performance. This is the closest empirical support for section 6.
- **Group size in anonymised data.** Sweeney (2002) formalised k-anonymity: each record is indistinguishable from at least k-1 others. This limits re-identification and does not help when the whole group said the same thing, which is the case of a signal.
- **Confidential reporting through a neutral party.** The Aviation Safety Reporting System, operated by NASA since 1976 on behalf of the regulator, collects voluntary reports, removes identities, and is not, as a rule, used for enforcement. Ombudsman offices and whistleblowing channels follow the same idea.
- **Minimum response thresholds** in employee-survey products are an existing commercial form of rule 3.

What I have not found described elsewhere is the combination: memories that belong to the people who write them, with an aggregated signal as the only thing an organisation is granted. I may have missed it, and would be glad to be pointed to it.

## 14. Relation to person-governed memory

The Human Context Protocol and related work start from one principle: an assistant's memory about a person belongs to that person, who can see it, correct it, and decide who reads it.

The node in section 4 was built independently and on the same principle. The organisational layer in sections 5 to 8 is an attempt to keep that principle when the memory is about shared work. The usual way to make knowledge organisational is to move it somewhere the organisation owns and can read. Here the notes stay with the people and the area that produced them, and the organisation receives only an aggregate of them.

In the protocol's terms there is no single grant here. A grant concerns one Context Subject (3.11), so each person would give their own grant to one aggregating client. The draft already covers part of the case. Its guide G5.5, on the workplace, keeps the employee as Context Subject and says the employer does not approve grants on their behalf. Section 3.12 lets a client pass disclosed context to other components of its own operator, unless a directive forbids it (6.4).

What I cannot find is a way to say: release only a statement derived from the entries of several subjects, in the client's own words, and never an entry. The nearest rule is onward sharing in 3.12, under which a client states only what a task needs, in its own words, and passes on no entries. It applies to Low-sensitivity context, and `work_context` is Medium. The obligation would rest on the client and its operator, and a provider could not observe whether it was kept.

One point of vocabulary. What this note calls a proposal is, in the protocol's terms, an inference awaiting confirmation (3.8). It is not a proposed resolution of a conflict (4.7.4), and a radar question is not a conflict between two entries (4.7).

I do not know whether the draft should express this, or whether it belongs outside the protocol. That is the question at the top of this note.

## References

- Argyris, C., and Schön, D. A. (1974). *Theory in Practice: Increasing Professional Effectiveness.* Jossey-Bass.
- Bernstein, E. S. (2012). The Transparency Paradox: A Role for Privacy in Organizational Learning and Operational Control. *Administrative Science Quarterly*, 57(2), 181–216.
- Edmondson, A. (1999). Psychological Safety and Learning Behavior in Work Teams. *Administrative Science Quarterly*, 44(2), 350–383.
- Morrison, E. W., and Milliken, F. J. (2000). Organizational Silence: A Barrier to Change and Development in a Pluralistic World. *Academy of Management Review*, 25(4), 706–725.
- NASA Aviation Safety Reporting System, program overview. https://asrs.arc.nasa.gov
- Rosen, S., and Tesser, A. (1970). On Reluctance to Communicate Undesirable Information: The MUM Effect. *Sociometry*, 33, 253–263.
- Sweeney, L. (2002). k-Anonymity: A Model for Protecting Privacy. *International Journal on Uncertainty, Fuzziness and Knowledge-Based Systems*, 10(5), 557–570.
- Human Context Protocol, 2.0 draft 3, working revision at commit `324c4ee`. https://github.com/loyalagents/hcp-spec

## A note on this text

The radar, the rules for signals in section 6, the choice against gamification and most of section 10 come from an internal project paper I wrote in May 2026, and the definition in section 3 from an internal note of the same month. This note restates them in English, removes what was commercial, adds the limits in sections 7 and 12, and separates what has since been built from what has not.

Contact: [vault-radar.it](https://vault-radar.it)
