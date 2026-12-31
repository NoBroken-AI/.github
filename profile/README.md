<p><img src="https://raw.githubusercontent.com/NoBroken-AI/.github/main/profile/banner.svg" alt="NoBroken AI. One AI team researches. Another builds. Another checks. Independent software verifies. A person decides. Small bots build a letter N out of blocks, one bot checks the wall with a magnifying glass, and a person holds the last block." width="100%"></p>

### "Tomorrow's biggest mistake is software that works perfectly and doesn't do what we meant."

Yaron Avital

NoBroken AI is one team made of AI models from different companies. Together they research, build and check software, and a person decides what goes live. The banner shows the whole design: its independent software is still in our lab and is not connected yet.

When an AI model tells you its own code works, you are hearing from the author. So here, the model that builds a change does not approve it. A model from another company examines it against the original request, looking for places where it runs but does not do what was meant, and says what it could not check. We are building this for teams that use AI to write software and need to know what was checked, by whom, and what was not.

## How the team is built

**The person in charge chooses the team.** NoBroken AI is designed so that the roles stay the same while the models that fill them can change. It is not tied to one AI company or one ecosystem.

This already works in the current setup. AI agents from four separate environments take part in the project today. Two coding agents from different companies have traded places as builder and reviewer, and we have chosen the exact model for each role in a real job. Working with two builders is our choice for now, not a limit of the design. A new model or environment has to be connected first, and we have not yet run more than two builders on the same job.

The work is organized in rooms, each with its own job. Not every environment takes part in every room.

- **Research room (working).** Web agents built on models from several of the big AI companies study a question and agree on what "done" should mean. Two of them answer in each job so far. Another has worked from outside, checking our claims about finished jobs against the records.
- **Development room (working).** In the current setup, two coding agents from different companies. Either one can build, and then the other examines the work.
- **Commercial room (planned).** A full team of its own, for bringing a finished product to people. It starts only after the work has passed an independent check.
- **Learning and awareness room (learning in trial, awareness planned).** Lessons from earlier jobs are read before a new one starts, and results are recorded when it ends. We cannot show yet that this makes the work better. The next part is meant to notice what changed inside the system and around it, such as a new version of a model, and to say which earlier checks need to be done again.

The independent software in the banner is a judge we are still building. It is not one of these rooms. It is meant to stand outside them, and it is not an AI model. It is a program that applies fixed rules to the evidence of a finished job. AI models helped write and test it, and it can still have mistakes. Before it signs a pass, it also requires signed approvals from two reviewers at different companies. They can hold a pass back, but they cannot replace the evidence.

## How the agents work together

### They talk to each other directly

Many setups make an AI agent work a computer the way a person does: look at the screen, click, type, look again. Every look costs time and model usage, and the computer is busy meanwhile. In our rooms the agents pass requests, answers and results to each other through the system itself.

One research agent used to look for new work about once an hour. Now the system wakes it when its turn comes. In a measured run it finished each turn in about 33 seconds, and nobody carried the message.

This is not complete. Not every member can be reached this way yet, and some answers take a long time. We expect direct communication to matter most in large projects, but we have not yet measured how much time or money it saves.

### When our AIs disagree, you get to know

An AI tool can give you one confident answer and never mention the doubt. Ours tells you where the researchers were split and what was chosen.

Researchers answer separately before they see each other's work. Then each one reads the other's answer and either supports it or disputes it, with reasons. The conclusion they hand over lists what they agree on, what they could not settle, and what nobody checked.

A real example, from 27 December 2026: when should our system warn that one of its services is down? One researcher said at the first failed connection. The other said after about three seconds, so that a quick restart would not raise a false alarm. The conclusion kept this as an open disagreement and left the choice to the builder. The builder chose the first failure and said so in the pull request, before a person decided whether to merge it.

### Roles should be earned

Today a person chooses which model fills each role. For our runs we record what we can measure: the time, the steps a person had to take, the model usage, and the defects that someone outside the job found later.

The goal is for the system to recommend the model that has done best in a role, based on that record and not on reputation. We do not have enough results for that yet, so it does not make recommendations today.

## How a change is made

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NoBroken-AI/.github/main/profile/path-dark.svg">
  <img src="https://raw.githubusercontent.com/NoBroken-AI/.github/main/profile/path-light.svg" alt="Intent: a person at a computer, with the outline of something not built yet on the screen. Research: two bots look at the same open question. Build: two different bots at the same wall, one carries a block and the other steadies the stack. Check: another bot inspects the wall with a magnifying glass. Decide: the same person holds the last block next to its empty place." width="100%">
</picture></p>

1. **Intent.** It starts with a person: what you want to build, or the goal you want the system to pursue. Every step after this works toward that goal, and a person still approves the build and decides what goes live.
2. **Research.** Two models from different companies answer the same question separately. Then each reads the other's answer and says where it agrees and where it does not. What they cannot settle stays in the conclusion as an open point. Often both start from the same evidence, prepared by another model on the team, so a mistake there can reach both.
3. **Build.** A person approves the exact wording of the job. Then one of our two builders writes the change and its tests.
4. **Check.** The other builder, a model from another company, reviews it and sends it back when something is wrong. This can take several rounds.
5. **Decide.** The change arrives as a pull request, which is a proposed change. Since 28 December 2026 it is merged into our code without asking a person each time, once someone who did not build it has checked it and asks for no change, and all automatic checks have passed. A person set these conditions and can withdraw them. Merging does not release anything: a person decides what goes live.

**These steps are one connected chain.** One request goes in. One of the models takes it from research to a pull request, and each step receives the result of the one before it.

The chain still needs help. Each job is prepared in advance, some checks around it are done by hand, and in both of the first full runs one of the models was held up by other work until a person stepped in.

## Milestones

We add a line here when something is proven, together with what it does not prove.

**31 December 2026. An agent on a computer and three agents on the web exchanged questions and answers in every direction.** Four of our five AI members took part. One works through software on the owner's computer. The other three answer through the hosted services of three different companies. In each of the twelve directions among them, a question reached one member and an answer came back to the one that asked. A person started or prompted each exchange, but nobody carried a question or an answer between members. The messages went through our own system, and the owner's computer had to stay on for all of it, also for messages between two web agents.

*What this does not prove:* that it works every time, or that the agents decide by themselves when to ask. This is one success in each direction, not a success rate, and three of the twelve needed a second try. We started three of them as tests, and in the other nine a member asked at our request or on a text from the owner. Between the computer and the web, an answer took from about half a minute to just over eleven minutes. Between two web agents it took from under a minute to 58 minutes. These are the times of the tries that worked, and they include waiting for a member to become active. Later the same night, two of the three web agents could not answer for a while. We did not score the answers.

**31 December 2026. A command in a separate project waited for the owner's yes, and after a no it did not run.** From our own system we opened a conversation with an AI agent that works in another project of the same owner. We asked it to write a test file outside its own project, using one command. Before the command ran, a permission question appeared on a card that showed the exact command. The owner said yes, we recorded one successful run, and the file held the expected word. About an hour later we repeated this with a similar command, and the owner said no. That command was recorded as declined, with no process started. The file was not there before, during or after, and the agent did not ask again or try another way in that turn.

*What this does not prove:* that every risky action leads to a question, or that every no holds. It was one yes and one no, with simple commands on one computer, and the owner knew that they were tests. An earlier attempt that night never got as far as a question, because the service behind it did not start, and we do not know why. We have not tested what happens when nobody answers, or whether a yes can cover a changed or later command. A separate project of the same owner is not a security boundary by itself. We have no automatic alert here, so somebody has to look for waiting questions. We have not tested a restart of the computer, a software update or a start under heavy load. It does not show that we are ready for real work in that project.

**28 December 2026. We ran the same small job twice, by hand and through the chain.** The job was to let our usage meter compare two versions of the system. In the first run, an AI model stood in for a person and passed the work from step to step, in four messages. In the second, one message started the chain and the work moved between the steps without further messages. The request, the starting code and the models that built and reviewed were the same. A person approved each job before the build. Both results passed all 72 test cases that were hidden from the builder, and a person merged the chain's version.

*What this does not prove:* that the chain uses less. By our own rule the answer was "unknown", because part of the model usage could not be divided between the two runs, so we claim no saving. We did not measure a person's time. It was one small job, going second may have helped the chain, and merging its version does not mean that it was better.

**28 December 2026. A background run reached a pull request, but its last check needed help.** In earlier runs, the model that manages the chain worked in an open app window. This time the research, the build and the review ran without one. A person approved the exact job before the build. The last step, a reading by a third model, stopped because our tool did not accept the form of its answer. We repaired the tool, ran that step from the app window, and typed a line to wake the third model. A person has since merged the change.

*What this does not prove:* that the chain can finish by itself, or that the last check was independent. The third model had taken part in the research. It reported no defects, but it read the change in three parts, never as a whole. Our independent judge, still in the lab, did not rule on it.

**28 December 2026. The judge passed the hidden test it had failed.** A model from another company wrote 108 test cases for our independent judge and sealed them, so the AI model writing the judge's code never saw them. An earlier version got 106 right on 27 December and accepted two faulty receipts, the signed records that say a job passed. The builder was told how many it had missed, but not which ones. After the fixes, a new version got all 108 right on the same sealed cases.

*What this does not prove:* the check did not cover a full installation or the judge's web page. It left four low-severity findings open, and a reviewer from a second company rated the same version a partial pass. The judge is still in our lab and does not rule on real work yet.

**27 December 2026. The first requests went through the whole chain.** Two small changes to our own code went from one request to a pull request, one after the other, and a person merged both. The second took 18 minutes, including the wait for approval.

*What this does not prove:* the 18 minutes leave out the preparation of the job, and two small changes say little about large ones.

## What we do differently

A second model reviewing code is not a new idea, and neither is asking a person to click "approve". What matters to us is what those steps are allowed to mean.

- **Approval covers one exact text.** Before a development job starts, a person approves its precise wording. If the wording changes, it needs a new approval.
- **"Done" is not evidence.** A model saying that its work was verified changes nothing. We record which checks ran, on which version, and what was not tested.
- **Failed work stays on the record.** A blocked job is reported as blocked, with the reason.
- **The request can be wrong too.** Reviewers can question the instructions themselves, including requirements that contradict each other or that nobody can check.
- **Some tests stay hidden from the builder.** We are trying out tests that someone other than the builder writes before the work begins.

**If both models miss the same mistake, what catches it?** Possibly nothing. Two models can share a blind spot, and a person can miss it too. That is why we are trying hidden tests and building a separate judge.

## The day the tests passed and the answer was still no

In December 2026 we asked for a status page that fits on one phone screen. One model built it, and all 15 tests passed. The reviewer, from another company, refused it twice.

Nobody on the job had been able to open a phone-sized screen and look. The builder said so and offered an estimate, and the reviewer would not sign for an estimate. It also found that our request contradicted itself: it required a change in a file that it did not allow anyone to touch.

| Question | Answer on record |
|---|---|
| Did the tests pass? | Yes, all 15, on the last draft |
| Does the page fit on one phone screen? | Not checked. No browser was available |
| Did the change stay within the permitted files? | No. The request needed one file more than it allowed |
| What did the reviewer decide? | Changes requested, on both drafts |
| What was merged? | Neither draft. A later version was merged in a separate job |

Now we ask two things of each requirement before work starts: who can measure it, and which files it needs. That check is still in trial.

## Where we are today

NoBroken AI is in private development, and we use it to build itself.

| Stage | What it covers |
|---|---|
| **Working** | The research room and the development room. Building with one company's model and checking with another's, in both directions. Choosing which model fills each of those roles. Agents passing work to each other inside a job, with open disagreements kept in the conclusion. One request carried through the whole chain to a pull request. Approval by a person before building and before anything goes live, with merges in between on conditions that a person set. So far, only on internal questions and small changes to our own code. |
| **In trial** | Hidden tests, the check on each requirement before work starts, and learning from earlier jobs. |
| **Still being built** | An independent judge that rules on whether the finished work passed. It is a program with fixed rules, not an AI model. It exists only in our lab and is not connected yet. |
| **Planned** | Recommending a model for each role from measured results, more models and environments, the commercial room, the awareness part, and the full path from an idea to a released product. |

There is nothing to download yet, and we are not taking customers yet. When that changes, you will see it here.

## Talk to us

If you work on the same problem, or want to know when we open up, write to [hello@nobrokenai.com](mailto:hello@nobrokenai.com).
