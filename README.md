# alphadecay

AlphaDecay is a paper-trading hackathon prototype. Its options trading agent writes down why it wants a trade before placing it, then checks the position against that reason at each market check.

![The judged paper position as reported by the broker, as of September 3, 2026.](docs/public/competition-record.png)

## What happened in the competition

**Snapshot as of September 3, 2026**. At 10:45:02 AM ET that day, AlphaDecay approved and filled one SPY call debit spread on the judged Alpaca paper account. The reason for that trade was frozen before the order went out. The recorded checks after the fill authorized no action, leaving the position open in this snapshot. This snapshot has no published closure.

The dated, step by step record of that trade is [COMPETITION_RECORD.md](docs/public/COMPETITION_RECORD.md). It is built only from what the product stored: the approval, the order it sent, the broker's fill, the account check afterwards, and the scheduled checks through that snapshot.

## How decisions get made

Fixed rules decide whether to enter, hold, close, roll, or stand aside. The AI model does not choose the action or set the risk. Its only job is to label the evidence, in a fixed format, so the rules can read it. If a quote, account fact, or broker state is missing, the rules choose to do nothing.

## See it in 60 seconds

1. Open the [live demo](https://alphadecay.onrender.com) and choose **Open Replay**.
2. Select **Time decay takes over** to follow one sample spread from its saved reason to a `ROLL` decision. **Record details** shows how the record ties the inputs to the decision.
3. Switch to **The quote is too old to act on** and watch the same rules return no action.

Replay runs on fixed sample data, so it works without any account and never represents a broker fill.

To run the same workflow locally, use [Run and test](#run-and-test). The [reproducibility guide](docs/public/REPRODUCIBILITY.md#replay) also shows how to compare the replay API with its fixtures.

## What Alpaca does here

| Alpaca surface | Job in AlphaDecay | Proof |
|---|---|---|
| Trading API | Reads the paper account, market, options, orders, and positions. Sends the one approved paper order and checks the broker's answer. | [Competition record](docs/public/COMPETITION_RECORD.md) and the [development receipt](docs/public/PROVIDER_REHEARSAL_PROOF.json) |
| MCP server | Answers read only research calls that the application selects. | The receipt's `mcp` section and the [MCP boundary tests](backend/tests/provider_evidence/test_mcp_boundary.py) |
| CLI | Checks the paper endpoint from outside the app. | [CLI receipt](docs/public/CLI_PROOF.json) |

The development receipt comes from a rehearsal account and is separate from the judged trade.

## What this is not

Paper trading only. There is no live trading setting. Alpaca paper fills are simulated, and the free options feed is indicative rather than the official exchange feed. Replay is invented data. One paper outcome does not show an edge or predict live performance. The only supported structure is a defined risk vertical spread. This is not investment advice.

## Run and test

Requires Python 3.12 and Node.js 24. The lock files pin the rest (uv 0.12.3, npm 11.13.0).

```bash
uv sync --python 3.12 --frozen --all-groups
npm ci
npm run build
uv run --python 3.12 uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000` and choose **Open Replay**, then follow the scenarios above. For the API equivalent, see the [replay fixture test](backend/tests/integration/test_replay_api.py): `THETA_TAKEOVER` returns `ROLL`; `STALE_QUOTE` returns `NO_ACTION` with execution disabled.

```bash
uv run --python 3.12 pytest -q && npm test -- --run
```

The test layout is [backend tests](backend/tests/) and [frontend tests](frontend/src/); [repository checks](docs/public/REPRODUCIBILITY.md#repository-checks) explains coverage and PostgreSQL-dependent skips.

## What's under the hood

- Every decision is stored with the exact inputs that produced it, so any decision can be replayed and checked later.
- After every broker write, the whole account is checked again, not just the order that was sent.
- A market data watch stops trading when the feed goes quiet.

Architecture, API examples, receipts, research, setup, and privacy details are in the [For reviewers](docs/public/README.md) index.

Released under the [MIT License](LICENSE). Package licenses and retained terms are in [Third-party notices](THIRD_PARTY_NOTICES.md).
