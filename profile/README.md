<p><img src="https://raw.githubusercontent.com/Net-It-AI/.github/main/profile/banner.svg" alt="Net.It.AI. One AI team researches. Another builds. Another checks. An independent one decides. Small bots build a letter N out of blocks, one bot checks the wall with a magnifying glass, and a person holds the last block." width="100%"></p>

Today, a person makes the final decision. The independent judge is built only in our lab and is not connected yet.

**When an AI model tells you its own code works, you are hearing from the author.**

Net.It.AI brings AI models from different companies together to research, build and review software. The model that builds a change does not approve it. A model from another company examines it against the original request, and a person decides whether the evidence is good enough to merge it. We are building it for teams that use AI to write software and need to know what was checked, by whom, and what was not.

## The day the tests passed and the answer was still no

In December 2026 we asked for something small: a status page that fits on one phone screen. One model built it, and its tests passed. The reviewer, from another company, refused it twice.

Nobody on the job had been able to open a phone-sized screen and look. The builder said so, and offered an estimate. The reviewer would not sign for an estimate. It also found that our request contradicted itself: it required a change in a file that it did not allow anyone to touch.

This is the record of that job, shortened:

| Question | Answer on record |
|---|---|
| Did the tests pass? | Yes, all 15, on the last draft |
| Does the page fit on one phone screen? | Not checked. No browser was available |
| Did the change stay within the permitted files? | No. It needed one more file |
| What did the reviewer decide? | Changes requested, on both drafts |
| Was it verified independently? | Not run |
| What was merged? | Nothing |

A later version was merged separately. What stayed with us is that a requirement can be perfectly clear in words and still be impossible to check. We have since built a check that asks two things of each requirement before work starts: who can measure it, and which files it needs. That check is still in trial.

## How a change is made

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Net-It-AI/.github/main/profile/path-dark.svg">
  <img src="https://raw.githubusercontent.com/Net-It-AI/.github/main/profile/path-light.svg" alt="Research: two bots look at the same open question. Build: a bot carries a block to the wall. Check: another bot inspects the wall with a magnifying glass. Decide: a person holds the last block next to its empty place." width="100%">
</picture></p>

1. **Research.** Two models from different companies answer the same question separately. Then each reads the other's answer and says where it agrees and where it does not. What they cannot settle stays in the conclusion as an open point.
2. **Build.** One model writes the change and its tests.
3. **Check.** A model from another company reviews it and sends it back when something is wrong. This can take several rounds.
4. **Decide.** A person approves the job before it starts, and decides at the end whether the result is merged.

Once the independent judge is connected, it will rule on whether the finished work passed. A person will still decide whether it goes in.

## What we do differently

A second model reviewing code is not a new idea, and neither is asking a person to click "approve". What matters to us is what those steps are allowed to mean.

- **Approval covers one exact text.** Before a development job starts, a person approves its precise wording. If the wording changes, it needs a new approval.
- **"Done" is not evidence.** A model saying that its work was verified changes nothing. We record which checks ran, on which version, and what was not tested.
- **Failed work stays on the record.** A blocked job is reported as blocked, with the reason.
- **Some tests stay hidden from the builder.** Someone else writes them before the work begins, so the builder cannot aim for them. We are trying this out now.

**If both models miss the same mistake, what catches it?** Possibly nothing. Two models can share a blind spot, and a person can miss it too. That is why we are trying hidden tests and building a separate judge.

## Who works here

- One researcher also writes the joint conclusion. It has to name every disagreement that is still open.
- A reviewer who took no part in a job checked its evidence against the records, and flagged where they did not show a complete link back to the original request.
- The review extends to our own words. The models on the team shaped this page, and marked the sentences that promised more than we can show.

## Where we are today

Net.It.AI is in private development, and we use it to build itself.

| Stage | What it covers |
|---|---|
| **Working** | Research by models from different companies. Building with one company's model and checking with another's, in both directions. Approval by a person before the job and before the merge. So far, only on internal questions and small changes to our own code. |
| **In trial** | Hidden tests, and the check on each requirement before work starts. |
| **Still being built** | The independent judge, and the full path from an idea to a released product. |

There is nothing to download yet, and we are not taking customers yet. When that changes, you will see it here.

## Talk to us

If you work on the same problem, or want to know when we open up, write to [netit@genesis-verifier.com](mailto:netit@genesis-verifier.com).
