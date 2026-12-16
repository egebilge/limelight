# Limelight

An Agent Skill for building product pages people can try. A visitor can shorten a pause in a recording, move a post to a different time or turn a conversation into a task. Limelight designs the page around that decision and shows what changes, using your product’s own typography, colors and components.

[Install](#install) · [Use](#use) · [Try Softcut](#try-softcut) · [What’s inside](#whats-inside)

![Softcut’s editor below the headline “Trim the pauses. Keep the rhythm.” The slider is set to 0.6 seconds and the waveform ends at 14.4 seconds.](examples/softcut.webp)

<sub>**Softcut**, a fictional audio editor. The light behind the headline follows the shape of a sound wave. Drag the slider and the five phrases move closer together. The demo runs offline with simulated audio.</sub>

## What Limelight does

- **Finds the first question.** For Softcut, it’s “How much shorter can I make this recording without cutting a word?” That question guides the headline, the control and the result.
- **Designs the first screen.** The headline, motion and main action all point to the same task. Softcut uses the waveform as a backdrop and puts the editor within reach.
- **Builds a working example.** The visitor changes a value and sees the effect. A single selection drives the interface, the diagram and the numbers below it.
- **Hands over control.** A short walkthrough shows one edit. Touch the control or focus it with the keyboard and the walkthrough stops at the current setting.
- **Explains the mechanism.** A labeled diagram shows what stayed fixed, what changed and why. On a narrow screen, the same explanation can become a sequence of steps.
- **Fits the existing site.** Limelight follows the project’s components, routes, translations and analytics. You can ask for one section, a whole page or a review before changing code.

## Where to use it

| Surface | Visitor’s question | What to show |
| --- | --- | --- |
| Launch page | What can I do here? | A headline and one useful action in the first screen. |
| Interactive demo | What happens if I change this? | A scheduling preview that moves a post when the visitor picks a time. |
| Technical explainer | What if that time is taken? | A diagram that follows the same post through a scheduling conflict. |
| Results | Did it work? | Both calendars showing the final publishing time. |
| Pricing | Which plan covers my usage? | A calculator that uses the product’s actual limits. |
| Onboarding | Can I undo this? | A reversible edit with the original state close at hand. |

## Install

**Claude Code plugin**

```text
/plugin marketplace add egebilge/limelight
/plugin install limelight@limelight
```

**Codex, Cursor and other agents that support Agent Skills**

```sh
npx skills add egebilge/limelight
```

**Manual install** — Copy the entire [`skills/limelight`](skills/limelight) folder into your agent’s skills directory. Keep `assets/study.html` in its original subfolder.

## Use

Describe the page and what a visitor should be able to do. In Codex, you can call the skill directly with `$limelight`.

> Use $limelight on our audio editor homepage. Let me shorten the pauses and see the new running time. Keep our type and color palette.

> Redesign just the first screen of our project planner. Show a message becoming an assigned task. Keep the original conversation one click away.

> Review our pricing page on a phone. Check the longest translation, try the calculator with the keyboard and flag anything that makes the plans hard to compare. Don’t change the code yet.

## Try Softcut

Open [study.html](skills/limelight/assets/study.html) on GitHub, choose **Download raw file** and open the saved file in your browser. Everything runs in that one file. You don’t need a server, an audio file or an API key.

1. Select **Try the editor** to focus the slider and take over the demo.
2. Set **Pause length** to **2.0 s**. Five phrases take 12 seconds and four pauses add 8 seconds.
3. Drag the slider or use the arrow keys to set **0.6 s**. The phrases stay intact and the recording gets **5.6 seconds shorter**.

![Softcut timeline comparison. Four pauses shrink from 2.0 to 0.6 seconds each. The same five phrases now finish at 14.4 seconds instead of 20.](examples/softcut-timing.svg)

<sub>Both rows use the same time scale. The mint sections represent speech. Only the gaps change.</sub>

Choose **Play demo** to resume the walkthrough. With reduced motion enabled, the example waits for you to start it.

## Design rules

1. **Show the result early.** The first frame should make sense before anything moves.
2. **Give each section its own question.** Let the demo show a choice, the diagram explain a constraint and the result confirm the outcome.
3. **Keep the example consistent.** Carry the same object and values through the entire page. Label simulated data.
4. **Let the visitor interrupt.** Keep their selection and keyboard focus until they choose to restart.
5. **Check the edges.** Test a short laptop screen, a narrow phone, the longest translation and the walkthrough with reduced motion enabled.

## What’s inside

```text
skills/limelight/
├── SKILL.md            Design, implementation and review instructions
├── agents/openai.yaml  Codex display name and suggested prompt
└── assets/study.html   Self-contained Softcut demo
.claude-plugin/
├── marketplace.json    Claude Code marketplace entry
└── plugin.json         Plugin metadata
```

Read the [skill instructions](skills/limelight/SKILL.md) or inspect the [demo source](skills/limelight/assets/study.html).

## License

MIT. The example images were made for this repository, and you may reuse them.
