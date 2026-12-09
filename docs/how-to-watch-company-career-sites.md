# How to watch company career sites

Watch the career sites of chosen companies on Greenhouse, Lever, Ashby and Workday and get only the jobs that appeared since your last run.

## When to use it

Use this guide with [ATS Jobs Scraper](https://apify.com/redfoxscout/ats-jobs-scraper) when you want to do this job on a schedule or in a script instead of by hand. The repository [README](../README.md) shows how to start the Actor from curl, Python and JavaScript.

## Input

The example input is in [`examples/input.json`](../examples/input.json). These are its fields:

- `keywords`: Keep jobs whose title, department or team contains any of these words, e.g. engineer, data. Case-insensitive. Leave empty for all jobs.
- `postedWithinDays`: Keep jobs posted in the last N days. 0 = no limit. Jobs without a posting date are kept.
- `maxJobsPerCompany`: 0 = no limit.
- `maxResults`: Used when no companies are listed.

## Steps

1. List the careers page URLs or company websites to watch in `companies`, one per line, for example `https://jobs.lever.co/palantir` or `ramp.com`.
2. Set `onlyNewJobs` to true and give the watch a `monitorName`.
3. Run the Actor once. The first run returns every open job and stores what it has seen.
4. Schedule the Actor daily or weekly in the Apify Console with the same input. Later runs return only new jobs.
5. Add `keywords` or `locations` to narrow the watch to the roles you care about.

## Output

Each row has more fields than these columns; see `examples/output-sample.json` in the repository for a full row. Three rows from a real run:

| companyName | title | location | department | postedAt | url |
|---|---|---|---|---|---|
| Lambda | Software Engineer - Fleet Orchestration Data Platform | San Francisco Office (Fremont St) | Data Center Business | 2026-12-09T12:41:50.118Z | https://jobs.ashbyhq.com/Lambda/1cdab162-9107-4a6a-9b06-429… |
| Jobgether | Software Engineer 3, Search Backend | US | Security & IT | 2026-12-09T12:20:14.315Z | https://jobs.lever.co/jobgether/5753042b-4617-4489-9318-c22… |
| Okta | Senior Software Engineer- (System design & Java programming) | Bengaluru | SW Eng - Applications | 2026-12-09T12:11:26.000Z | https://www.okta.com/company/careers/opportunity/8462090?gh… |

The sample rows come from the input in ../examples/input.json, which searches the daily index by keyword and lists no `companies`.

**Price: $2 per 1,000 jobs. The free plan's $5 credit covers 2,500 jobs.** Companies that fail or have no matching jobs cost nothing.

Actor: [ATS Jobs Scraper on the Apify Store](https://apify.com/redfoxscout/ats-jobs-scraper). Back to the [repository README](../README.md).
