# Petit Pois

**An AI has reviewed your work. Do you know what it missed?**

[Français](README.fr.md)

Petit Pois is a skill for Claude. It reviews a training module against what the client asked for. Before that, it hides mistakes in a copy of the module and has it reviewed by agents that are not warned. You see what was caught, and what was missed.

In the fairy tale, a pea hidden under the mattresses shows who is a real princess. Here, a hidden mistake shows what a review can and cannot see.

## Try it with nothing to prepare

You don't need any documents of your own. The skill comes with a sample module that has six hidden mistakes.

1. Install the skill (see below).
2. Ask: `Run the Petit Pois demo`
3. Compare the report with the [list of hidden mistakes](skills/petit-pois/examples/defauts-connus.en.md).

Can you find all six before the skill does? Read the [client's request](skills/petit-pois/examples/demande-client.en.md), then the [module](skills/petit-pois/examples/module-exemple.en.md).

## What you get

This is the start of a real report, from the demo:

> **Demonstration: 6 flaws found out of 6** 🟩🟩🟩🟩🟩🟩
>
> **1. The refund limit is wrong**
> Passage: "which a sales assistant can give alone up to €50. Above that, the manager decides."
> Why: The client's rule is €20. The module teaches people to give refunds they are not allowed to give.

[Read the full report](docs/rapport-demo.en.md). It also has a table of what each activity lacks, questions for the client, and three passages to check yourself.

The sample is easy: Claude without the skill also found all six. The demo shows what the report looks like, not that the skill does better.

## How it works

1. **It writes a checklist** from the client's documents, without looking at the module. Each item quotes the sentence it comes from. If there is no such sentence, the item becomes a question for the client.
2. **It hides mistakes** in a copy of your module. Your original is never changed.
3. **It has the copy reviewed twice** by agents that don't know about the mistakes: once with the checklist, once activity by activity.
4. **It reviews your real module** the same way, and lists the mistakes it missed in the copy so you can check those points yourself.

Steps 2 and 3 need separate agents, as in Claude Code. In an ordinary conversation, the skill still reviews your module, but says that the test was not run. It can then help you run it with a second conversation.

You make the final decision. The skill gives no grade.

## Install

**On claude.ai:** download the [Petit Pois ZIP file](https://github.com/RaniaDesigning/petit-pois/archive/refs/heads/main.zip) (do not unzip it), open [claude.ai/plugins](https://claude.ai/plugins), select **Add**, then **Upload plugin**. Code execution must be turned on in your settings.

**In Claude Code:**

```
/plugin marketplace add RaniaDesigning/petit-pois
/plugin install petit-pois@petit-pois
```

**With the skills command line** (it can also install to other agents, such as Cursor or Codex, where Petit Pois has not been tried):

```
npx skills add RaniaDesigning/petit-pois
```

## Use it on your own module

Give the agent two things: the client's documents (request, brief, meeting notes) and your module. Then ask:

`Review this module against the client's request with Petit Pois`

Remove personal or confidential information first. The skill has no server of its own, but your files are processed by the AI service you use.

## What we know so far

Few tests have been run, all with one Claude model (Sonnet). On two copies of a real training module, each with 15 hidden mistakes:

| | Petit Pois | Claude without the skill |
| --- | --- | --- |
| First copy | 9 of 15 (1 run) | 8 to 9 of 15 (3 runs) |
| Second copy | 14 of 15 (1 run) | 10 to 11 of 15 (2 runs) |

This is too little to say that Petit Pois finds more. An earlier version also corrected its own checklist after the test. That brought no gain, so the step was removed.

## What it cannot do

- **It does not catch everything.** Doing well on hidden mistakes does not prove it will find every real one.
- **Missing things are the hardest to notice, and results vary a lot.** It found 2 of 8 omissions in one copy, 7 of 8 in the other.
- **False alarms have not been measured.** Check each remark before you act on it.
- **It does not settle teaching debates.** Two good designers can disagree.
- **It has been tried on training modules only, and with Claude only.**

## Where the idea comes from

Planting mistakes to test a reviewer is not a new idea. Petit Pois was inspired by research in this area, especially [Mubric](https://arxiv.org/abs/2609.37322) (Yang et al., 2026, preprint), which uses planted defects to improve the grading of AI answers. Petit Pois uses them to show the limits of a training module review.

## Help it improve

Have you seen a mistake slip through in a real module? [Tell us about it](https://github.com/RaniaDesigning/petit-pois/issues/new/choose). You don't need to write code. See [CONTRIBUTING.md](CONTRIBUTING.md).

Created by [Rania Werda](https://raniawerda.com), instructional designer. [MIT License](LICENSE).
