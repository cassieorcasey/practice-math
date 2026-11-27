# practice-math

A Claude skill for math practice that gives one hint or step per turn instead of the answer, so you work through the method yourself.

Also in Indonesian: [`latihan-matematika`](latihan-matematika/SKILL.md).

## Example

```
User: Solve 2x + 6 = 14.
AI:   Let's work through it together. The goal is to isolate x.
      What should happen to the +6 on the left side first?
```

[EXAMPLES.md](EXAMPLES.md) has seven example sessions, including a calculation with a mistake, a proof by induction and a word problem. [problems/PROBLEMS.md](problems/PROBLEMS.md) has 36 practice problems in six topics, with an [answer key](problems/ANSWERS.md).

## Install

Install one of the two skills, not both. They contain the same rules.

**Claude apps.** Zip the `practice-math/` or `latihan-matematika/` folder and upload it as a custom skill in Claude's settings.

**Claude Code.** Copy the folder into your skills directory:

```bash
git clone https://github.com/cassieorcasey/practice-math.git
mkdir -p ~/.claude/skills
cp -r practice-math/practice-math ~/.claude/skills/
```

The folder name must match the `name` field in its `SKILL.md`.

## Design decisions

- **Recompute before judging.** The skill is told to redo each of your steps before calling it right or wrong, because approving plausible-looking work teaches wrong methods.
- **Hints in three rungs.** A mistake is located first, then named by type, then pinpointed. You make the fix.
- **Pólya's four stages** from *How to Solve It*: understand, plan, carry out, look back.

## Limitations

- These are instructions to a language model, so it can still make arithmetic mistakes or break a rule. There are no automated tests.
- To see a full solution, type `show solution` or `I give up` (Indonesian: `buka solusi` or `menyerah`) after at least one attempt.

## License

[MIT](LICENSE)
