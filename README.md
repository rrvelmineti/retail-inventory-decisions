# Retail Inventory Decision Dashboard

How much spare stock is worth holding? I built this project to answer that for an online gift
retailer. I set reorder points for its 50 best-selling regular products, tested them against a year
of **real demand**, and charted the trade-off between running out of stock and paying to hold more of it.

I spent my career on the data side at Ally and TCS, and I wanted to practise the other half of the job:
turning the numbers into a decision a store manager can act on.

I also added two AI features. Gemini drafts SQL for plain-English business questions, and it can
reword the manager's weekly update. I don't trust either on its own: the SQL is compared with a
hand-checked answer, and a reworded update is thrown away if it contains a figure that isn't in the
verified facts.

The sales data is real. The retailer as a client, and the engagement around it, are a practice
scenario I wrote up as an implementation case ([playbook](docs/implementation-playbook.md)).

The data is [UCI Online Retail II](https://doi.org/10.24432/C5CG6D): about 1.07 million real
transactions from Dec 2009 to Dec 2011 (CC BY 4.0). Stock levels, costs and lead times are
modelled assumptions. They live in a client settings file
([config/client_settings.json](config/client_settings.json)) and are explained in
[data/README.md](data/README.md).

Client documents: [business requirements](docs/business-requirements.md) ·
[UAT plan and sign-off](docs/uat-signoff.md) · [finance summary](docs/finance-summary.md) ·
[onboarding report (sample)](docs/onboarding-sample-report.md) · [implementation playbook](docs/implementation-playbook.md)

Working docs: [problem statement](docs/problem-statement.md) · [user stories](docs/user-stories.md) ·
[UAT log](docs/uat.md) · [Power BI dashboard](docs/powerbi-guide.md) · [SQL verification log](docs/sql-log.md)

## The implementation case

The problem: a store manager sets stock levels by feel, and every sales question has to wait for an
analyst.

I treated it like a client engagement. The retailer's own sales export is mapped by column name, every
row is checked, only clean rows load, and rejected rows go back to the client with line numbers. Costs,
lead times and service levels sit in a client settings file that is checked before every run.

The reorder policy is tested on a year of real demand, with a **finance view** of the cash tied up in
stock at each service level. A Power BI dashboard sits on top, and plain-English questions are answered
by AI-written SQL that the user approves before it runs.

The paperwork is part of the project too. There is a business requirements document and a UAT plan.
Every requirement is traced to a test, and a test fails if one isn't.

**Result.** AI-written SQL answered **9 of 10** verified business questions correctly first time, and the
go-live gate said **GO** (7 Nov 2026, `gemini-3.5-flash-lite`). I traced the one miss to a vague
question and corrected it ([log](docs/sql-log.md)).

**Rolling it out safely.** The AI SQL has to pass a go-live gate on 10 verified business questions
(`python -m evaluation.go_live`). During a pilot, every question, approval and user rating is logged
(`python -m inventory.pilot`), and any answer marked wrong becomes a new verified question. The full plan
is in the [implementation playbook](docs/implementation-playbook.md).

## The answer

I set reorder points from **2010** demand, then ran each policy day by day on **2011**
demand it had never seen:

| Service level | Fill rate | Stockout days | Lost units | Holding cost | Lost margin | Total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 80% | 94.8% | 320 | 38,936 | £12,743 | £13,145 | £25,888 |
| 90% | 96.3% | 182 | 28,230 | £14,056 | £9,286 | £23,343 |
| 95% | 97.0% | 134 | 22,621 | £15,168 | £7,210 | £22,378 |
| **98%** | **98.0%** | **101** | **15,459** | **£16,370** | **£5,117** | **£21,488** |
| 99% | 98.4% | 78 | 12,491 | £17,188 | £4,249 | £21,437 |

**Recommendation: 98%.** For cheap, high-margin gift items, a lost sale costs more than holding
an extra unit, so total cost keeps falling as the buffer grows. Going from 98% to 99% saves only about
£50 more a year, but costs £818 more in holding cost and puts £3,466 more stock on the shelf. That is
where extra buffer stops paying for itself.

**For finance:** moving from 95% to 98% ties up **£5,097** more cash in stock and saves **£890 a year**
after holding cost, a 17% yearly return on the extra cash. The step from 98% to 99% returns only 1.5%,
below finance's 10% hurdle, so I stop at 98%. The [finance summary](docs/finance-summary.md) is
generated from the backtest and has sign-off lines.

On the last day of the data, 9 December 2011, **22 of 50 products** were at or below their
reorder point at the 95% level. That is expected in the pre-Christmas peak.

## How it works

```
client export ──> map + check every row ──> clean rows in platform format    (new client)
UCI workbook ──> clean ──> daily demand ──> reorder policies (2010) ──> 2011 backtest ──> finance view
                                                  ▲                        │
                              client settings (checked before every run)   │
                          SQLite (read-only) <── CSV tables ──> Power BI dashboard
                               │
        plain-English question ─> Gemini drafts SQL ─> safety check ─> run ─> compare with verified answer
```

| Step | What happens | AI or code |
| --- | --- | --- |
| Onboard | Map the client's columns by name, check every row, reject bad rows with line numbers, load the rest in the platform's format | Code |
| Settings | Costs, lead times and service levels from `config/client_settings.json`, every problem listed before anything runs | Code |
| Clean | Remove cancellations and their original lines, postage and fee codes; flag one-off bulk orders | Code |
| Reorder points | Average demand × lead time + safety stock (z × std dev × √lead time) | Code |
| Backtest | Serve each day's real demand from stock, lose unmet demand, reorder at the reorder point | Code |
| Finance view | Cash tied up in stock at each level; each step up judged against finance's hurdle return | Code |
| Ask a question | Gemini drafts SQL from the schema description only; you see it and approve it before it runs | AI + human |
| Weekly update | Code writes the summary from verified figures; Gemini may rewrite it, but any figure not in the facts gets it rejected | Code, optional AI |
| Dashboard | Power BI project generated from code: reorder now, trade-off, stock over time, sales trend. Open `powerbi/RetailInventory.pbip` | Code |

## Run it

Python 3.10+:

```
python -m pip install -r requirements.txt
python -m inventory.settings               # check the client settings before any run
python -m inventory.policy                 # reorder policies and the 2011 backtest
python -m inventory.finance                # working capital by service level -> docs/finance-summary.md
python -m inventory.db                     # build the SQLite database from data/processed
python -m inventory.summary                # this week's update for the manager
python -m evaluation.sql_eval              # run the 10 verified business queries
python -m unittest discover -s tests -v
```

With a Gemini API key (PowerShell: `$env:GEMINI_API_KEY="..."` and `$env:GEMINI_MODEL="..."`):

```
python -m inventory "Which products sold most in November 2011?"   # AI drafts SQL, you approve it
python -m evaluation.sql_eval --gemini     # score AI SQL on the 10 questions, write docs/sql-log.md
python -m inventory.summary --gemini       # AI-written weekly update, figure-checked
python -m evaluation.go_live               # GO / NO-GO / NOT READY for AI SQL, with a sign-off line
```

**Pilot.** Each question asked with `python -m inventory` is logged, along with whether the SQL was run
and the user's rating (right, wrong or unsure). Add `--user <name>` to record who asked.

```
python -m inventory.pilot                       # adoption, approval rate, accuracy as rated
python -m inventory.pilot --candidates new.json # answers marked wrong, as draft evaluation questions
```

**Onboarding a new client's sales export.** The sample in `examples/client/` has the client's own
column names, UK dates and 24 planted problems ([answer key](examples/client/answer_key.json)).

```
python -m inventory.onboard examples/client/sales_export.csv                 # report, clean rows, rejects
python -m inventory.onboard next_month.csv --mapping data/onboarding/mapping.json   # reuse the mapping
```

On the sample, it rejects all 17 bad rows and no good ones, loads the 4 returns as cancellations and
flags 3 double-exported lines. It then says **Not ready**, because 2.8% of rows were rejected and the
agreed limit is 1%. The clean rows go through the platform's own cleaning step unchanged.
[Sample report](docs/onboarding-sample-report.md).

**Dashboard:** open `powerbi/RetailInventory.pbip` in Power BI Desktop and choose Anonymous when asked how to connect to GitHub. See [docs/powerbi-guide.md](docs/powerbi-guide.md).

To rebuild from the original workbook, see [data/README.md](data/README.md).

## An example weekly update (written by code)

> Week of 2011-11-28 to 2011-12-04: 22,078 units sold for £33,524 (units up 24.8%, revenue up
> 29.2% on the week before). Top sellers: Small Popcorn Holder (3,275 units); Red Harmonica In
> Box (1,120 units); Jumbo Bag Red Retrospot (1,040 units). Stockouts: 2 products ran out on 4
> product-days, losing 1,202 units of sales. 22 products are at or below their reorder point...

## Where I used AI, and where I didn't

I used AI to draft SQL. Turning "which products ran out most often?" into a correct join is where it
saves an analyst time. It sees the schema description only, never data rows. The query runs on a
read-only database: one SELECT, with a time and row limit, and the database itself refuses writes.

To decide whether to trust an answer, I wrote a hand-checked query for each of the 10 business
questions. The AI's result is compared with it, and the outcome is logged in
[docs/sql-log.md](docs/sql-log.md), with the verified query as the correction when the AI is wrong.

The reorder logic and costs use no AI. They have to be exact and explainable, so code computes them.

The weekly update can be reworded by AI but not invented by it. Every number in an AI summary must
already be in the verified facts, or the summary is discarded.

## How I used AI to build this

An AI assistant drafted the problem statement and user stories from a short brief. My edits are
recorded in the review log in [user-stories.md](docs/user-stories.md).

For the build, I set the finish line first (what done means, what is out of scope), then worked with
an AI coding assistant in small steps, running each step before moving on.

The AI got some things wrong, and these are the ones I caught and how:

- The first version of the answer comparison was too complicated to trust. I replaced it with a simpler
  rule and tested it on cases that must match and must not match.
- The weekly summary first chose a week the data did not fully cover (data ends on a Friday), which
  exaggerated a 22% drop. It now uses only complete weeks.
- The figure checker rejected the code's own summary, because "down 22.5%" is stored as −22.5. I fixed
  it and added a test that the code-written summary always passes its own check.
- The Power BI dashboard is generated as code (TMDL and PBIR). Every JSON file is validated against
  Microsoft's published schemas, and I proved the checker by planting four mistakes and confirming each
  was caught.
- A first check of the data found an 80,995-unit order that was cancelled the same day. Keeping it
  would have distorted demand, so cancelled originals are now removed.

## Limits

Stock, costs and lead times are modelled, not measured. The trade-off depends on those assumptions,
especially the 40% margin and the 25% holding rate.

I chose the products by 2010 volume, so 2011 demand is lower on average (regression to the mean). The
backtest is still fair, because the policies never saw 2011.

There is no forecasting. Policies use a single yearly average, so seasonal peaks drive the stockouts.
At the 95% level, September to December account for 58% of stockout days and 53% of lost units. A
seasonal reorder point is the obvious next step.
