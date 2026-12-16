# Limelight

An Agent Skill for building cinematic product pages with interactive demos, expressive motion and responsive diagrams. It works with new products and existing sites, from the first headline through the interactive demo, technical diagrams and final action. It uses the project's own brand, components, language and stack.

![Softcut demo with a waveform and a slider set to 0.6 seconds. A 20 second recording takes 14.4 seconds after the edit.](examples/softcut.webp)

The [interactive example](skills/limelight/assets/study.html) is a fictional audio editor. Open the HTML file locally. Watch the timeline move, then drag the slider or use the arrow keys to take over. Five phrases stay intact while four pauses change length. The waveform and the time saved update together. The example runs offline with no dependencies.

## Install

### Claude Code

```text
/plugin marketplace add egebilge/limelight
/plugin install limelight@limelight
```

### Codex and other Agent Skills clients

```sh
npx skills add egebilge/limelight
```

For a manual installation, copy the whole [skill folder](skills/limelight) into your agent's skills directory. Keep the assets alongside `SKILL.md`. The plugin and the direct install provide the same skill.

## Try it

> Use $limelight on our audio editor homepage. Let visitors change the length of a pause and see the revised running time. Keep our type and color palette.

> Redesign just the first screen of our project planner. Show a message becoming an assigned task and keep the original conversation one click away.

> Review our pricing page on a phone. Turn the list of plan limits into an interactive example using our actual allowances.

## What the skill covers

- Identify a question the visitor can answer by doing something.
- Pair a concise promise with a working, clearly labeled example.
- Use motion to show the first action. Hand control to the visitor on interaction and respect reduced motion.
- Give each section a distinct question to answer. Keep shared examples consistent across the demo, diagrams and results.
- Check the whole page on narrow and wide screens, with a keyboard and with longer translations.

The [instructions](skills/limelight/SKILL.md) are framework independent. A short launch section can use one pattern. A complete redesign can use the whole sequence.

## License

[MIT](LICENSE) © 2026 Ege Bilge
