# Ambition Ladder

An agent skill that rethinks a plan, estimate, roadmap or backlog for a world where coding agents make building 10 to 100 times cheaper, then names the checks that have to exist before each jump.

It is based on Addy Osmani's essay [Your Ambition is your Agent's Bottleneck](https://x.com/addyosmani/status/2128026328871952420) (December 2026). The skill summarises the essay's ideas in its own words and turns them into steps an agent can follow.

## The idea

Most teams use agents to run the old plan a little faster: "this was 90 days, with AI it's 30". The essay argues the 10x version of the goal is often within reach, but two estimates hold it back: yours, which remembers how long humans took to type the code, and the model's, which learned the same caution from human writing. Get past both and the limit stops being production. It becomes verifying the work, deciding whether it ships, and killing it when it doesn't. So the goal is not 10x output, which is just slop at scale, but 10x *checked* output.

## What it does

Give it an estimate, a roadmap, a backlog, a product debate, or a complaint like "our agents are only good for small stuff". It will:

- **Place you on a ladder** of 2x, 5x, 10x and 100x. Each stage says what has to change (tools, process, verification, decisions), where the bottleneck moves, what must exist before you climb, and how you know you've arrived.
- **Divide the estimate by 30** and ask what would have to be true to hit that. Everything in the way goes into one of three groups: real constraints to start today, habits sized for human-speed work to question, and missing checks to build.
- **Sort the backlog** by risk and by how easy each item is to verify, so automated checks carry the routine items and people spend their time on the risky ones.
- **Replace debates with a test funnel**: real prototypes, a day of internal use, five-user tests, a small cohort, then an A/B test.
- **Give every speculative feature** (an API, a mobile app, an integration) a keep metric and a kill date before it launches.
- **Ask what a new team would build** in your market, and what a startup built around agents would do to replace you.
- **Plan for the walls** agents don't remove: customer attention, slow decisions, the rest of the company, parallel work colliding, and taste.
- **Track three signals**: revert rate, time from evidence to decision, and whether failed experiments are killed on time. If reverts climb, go back and build the checks you skipped.
- **Start an `IMPOSSIBLE.md`** that logs what agents failed at, to rerun when a better model ships.

It uses your team's own history where it can (past estimates against actuals, why past agent changes were reverted), states its assumptions when you haven't given data, and writes in plain words rather than the essay's labels. Shipping, deploys, customer contact and spending stay with you.

## Install

Claude Code:

```
/plugin marketplace add salismt/skills
/plugin install ambition-ladder@salismt-skills
```

Other agents (Codex, Cursor, OpenCode and others):

```bash
npx skills add salismt/ambition-ladder
```

Or copy `skills/ambition-ladder/` into `~/.claude/skills/`.

Then ask, for example: "PM scoped SSO at a quarter. With agents can we pitch 6 weeks?" or "How should we rethink our Q1 roadmap now that agents write most of our code?"

## Tests

`skills/ambition-ladder/evals/` holds three test cases in the layout `claude plugin eval` reads: an SSO estimate, a five-item roadmap rewrite, and a team whose agent work is reverted a third of the time. Each has 9 or 10 graded checks. Run them from the skill folder:

```bash
claude plugin eval . --allow-tools Write,Edit,Bash
```

In development, the current version passed 29 of 29 checks, one run per test. The checks come from the essay, so they measure fit to its ideas, not overall quality.

## Structure

```text
skills/ambition-ladder/
├── SKILL.md              the ladder, the moves, output format, rules
├── assets/IMPOSSIBLE.md  template for logging what agents couldn't do yet
└── evals/                three test cases with graders
```

## Credits

The ideas are Addy Osmani's, from the essay linked above, which builds on Felix Rieseberg's *How to be more ambitious: a tutorial for humans with models*. This repository is an independent adaptation and is not affiliated with or endorsed by either author.

## License

MIT
