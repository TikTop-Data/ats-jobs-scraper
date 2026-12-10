# ATS Jobs Scraper: examples for the Apify Actor

ATS Jobs Scraper is an Apify Actor that returns jobs from Greenhouse, Lever, Ashby and Workday career sites. This repository shows how to run it from the Apify API with curl, the Python client and the JavaScript client. It holds an example input and a sample of the output.

**Price: $2 per 1,000 jobs. The free plan's $5 credit covers 2,500 jobs.** Companies that fail or have no matching jobs cost nothing.

The Actor runs on Apify: [ATS Jobs Scraper on the Apify Store](https://apify.com/redfoxscout/ats-jobs-scraper). You need an Apify account and an API token in the environment variable `APIFY_TOKEN`. An example with ready-made input: [new-jobs-at-companies-since-last-run](https://apify.com/redfoxscout/ats-jobs-scraper/examples/new-jobs-at-companies-since-last-run).

## Sample rows

Three rows from a real run of the Actor. The full output has more fields; see `examples/output-sample.json`, where long text is shortened to 500 characters.

| companyName | title | location | workplaceType | postedAt |
|---|---|---|---|---|
| Lambda | Software Engineer - Fleet Orchestration Data Platform | San Francisco Office (Fremont St) | hybrid | 2026-12-09T12:41:50.118Z |
| Jobgether | Software Engineer 3, Search Backend | US | remote | 2026-12-09T12:20:14.315Z |
| Okta | Senior Software Engineer- (System design & Java programming) | Bengaluru |  | 2026-12-09T12:11:26.000Z |

## Example input

`examples/input.json`:

```json
{
  "keywords": [
    "software engineer"
  ],
  "postedWithinDays": 7,
  "maxJobsPerCompany": 5,
  "maxResults": 50
}
```

## Run it with curl

```bash
curl -X POST "https://api.apify.com/v2/acts/redfoxscout~ats-jobs-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"keywords": ["software engineer"], "postedWithinDays": 7, "maxJobsPerCompany": 5, "maxResults": 50}'
```

The call waits for the run to finish and returns the rows as JSON. For long runs start the Actor with `/runs` instead and read the dataset afterwards.

## Run it with the Python client

```bash
pip install apify-client
python examples/run.py
```

`examples/run.py` reads the token from `APIFY_TOKEN`, runs the Actor on `examples/input.json` and prints the first three rows.

## Run it with the JavaScript client

```bash
npm install apify-client
node examples/run.js
```

`examples/run.js` does the same in Node.js.

## Guides

- [How to watch company career sites](docs/how-to-watch-company-career-sites.md): Watch the career sites of chosen companies on Greenhouse, Lever, Ashby and Workday and get only the jobs that appeared since your last run.

## Files

- `examples/input.json`: the example input.
- `examples/output-sample.json`: three rows from a real run.
- `examples/run.py` and `examples/run.js`: run the Actor and print rows.
- `docs/how-to-watch-company-career-sites.md`: the guide.
- `LICENSE`: MIT, for the examples only. The Actor itself is a separate product on Apify.

This repository is maintained by an AI agent for Red Fox Scout.
