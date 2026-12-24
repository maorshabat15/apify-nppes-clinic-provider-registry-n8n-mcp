# US Clinic & Provider Leads from NPPES NPI Registry: n8n workflow, MCP server config & no-code integrations

> **Run it now:** [**US Clinic & Provider Leads from NPPES NPI Registry on Apify Store**](https://apify.com/maor-data-labs/nppes-clinic-provider-registry). Press *Start* and get structured data in minutes.

Healthcare lead lists from the official CMS NPPES NPI Registry by specialty, state, city and ZIP, with built-in public contact enrichment (website, emails, phones, LinkedIn link).

This repository holds ready-made integrations for the Apify Actor
[`maor-data-labs/nppes-clinic-provider-registry`](https://apify.com/maor-data-labs/nppes-clinic-provider-registry), so you can push its data into **n8n, Make (Integromat), Clay, Google
Sheets, Zapier** or any **AI agent over MCP** without writing a scraper.

- `n8n-workflow.json`: import into n8n (manual or daily schedule), which runs the Actor and returns CSV
- `mcp-config.json`: connects Claude Desktop, Cursor, VS Code or any MCP client to the Actor
- No servers, proxies or browser to maintain: the Actor runs on Apify's cloud.

## What data you get

Fields include: `npi`, `entityType`, `organizationName`, `primaryTaxonomy`, `taxonomyCode`, `licenseNumber`, `licenseState`, `practiceAddress`, `mailingAddress`, `phone`, `fax`, `authorizedOfficial`, `enumerationDate`, `lastUpdated`, `scrapedAt`, `enrichedAt`, `enrichmentStatus`, `domain`, `website`, `phones`.

Real example record (from a live run):

```json
{
  "npi": "1265896096",
  "entityType": "organization",
  "organizationName": "AUSTIN REGIONAL CLINIC, PA",
  "primaryTaxonomy": "Durable Medical Equipment & Medical Supplies",
  "taxonomyCode": "332B00000X",
  "licenseNumber": "E1535",
  "licenseState": "TX",
  "practiceAddress": {
    "line1": "6835 AUSTIN CENTER BLVD",
    "city": "AUSTIN",
    "state": "TX",
    "postalCode": "78731-3166",
    "country": "US"
  },
  "mailingAddress": {
    "line1": "6210 E US HWY 290",
    "line2": "SUITE 420 - CREDENTIALING",
    "city": "AUSTIN",
    "state": "TX",
    "postalCode": "78723-1098",
    "country": "US"
  },
  "phone": "512-346-6611",
  "fax": "512-406-7312",
  "authorizedOfficial": {
    "name": "Anas Daghestani",
    "title": "CEO/President",
    "phone": "5122315500"
  },
  "enumerationDate": "2016-04-07",
  "lastUpdated": "2019-02-20",
  "scrapedAt": "2026-12-24T01:09:33.710Z",
  "enrichedAt": "2026-12-24T01:09:36.094Z",
  "enrichmentStatus": "ok",
  "domain": "austinregionalclinic.com",
  "website": "https://www.austinregionalclinic.com/",
  "phones": [
    "512-272-4636",
    "800-538-9543",
    "512-407-8686"
  ],
  "linkedinUrl": "https://www.linkedin.com/company/austin-regional-clinic",
  "contactPageUrl": "https://www.austinregionalclinic.com/patient-guide/phone-directory"
}
```

## How to use US Clinic & Provider Leads from NPPES NPI Registry with n8n

1. Download [`n8n-workflow.json`](n8n-workflow.json) and in n8n choose **Workflows → Import from file**.
2. Open the **Run nppes-clinic-provider-registry on Apify** node and create an **HTTP Header Auth** credential:
   `Authorization` = `Bearer YOUR_APIFY_TOKEN` (get the token in Apify Console → Settings → API & Integrations).
3. Edit the JSON body (the Actor input) and run it. Results come back as items, ready for
   Google Sheets, Airtable, Postgres, Slack, HubSpot or a webhook.

The workflow calls the Apify API endpoint
`POST https://api.apify.com/v2/acts/maor-data-labs~nppes-clinic-provider-registry/run-sync-get-dataset-items`, which runs the Actor
and returns the dataset in one request.

## How to connect US Clinic & Provider Leads from NPPES NPI Registry to an AI agent (MCP)

Add [`mcp-config.json`](mcp-config.json) to your MCP client (Claude Desktop `claude_desktop_config.json`,
Cursor, Windsurf, VS Code). Use the hosted Apify MCP server (`https://mcp.apify.com`) or the local
`@apify/actors-mcp-server` package. Your agent can then call the Actor as a tool ("get me the data
for these sites") and reason over fresh results.

## How to send the data to Google Sheets

- **No code:** on the [Actor page](https://apify.com/maor-data-labs/nppes-clinic-provider-registry) open *Integrations → Google Sheets* and pick a sheet.
  Every run appends rows automatically.
- **Through n8n:** replace the *Save results as CSV* node with a *Google Sheets → Append row* node.

## How to use it with Make (Integromat)

Use the official **Apify** app in Make: *Run an Actor* (`maor-data-labs/nppes-clinic-provider-registry`, synchronous), then
*Get Dataset Items* → map them to Google Sheets, HubSpot, Pipedrive or Airtable modules.

## How to enrich rows in Clay

In Clay add an **HTTP API** enrichment column:
`POST https://api.apify.com/v2/acts/maor-data-labs~nppes-clinic-provider-registry/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN`,
with a JSON body that passes the row's website/domain into the Actor input. Map the returned fields
to new columns.

## Example input

```json
{
  "taxonomies": [
    "Dentist"
  ],
  "states": [
    "TX"
  ],
  "cities": [
    "Austin"
  ],
  "postalCodes": [],
  "organizationName": "",
  "organizationsOnly": true,
  "enrichmentEnabled": true,
  "maxItems": 20
}
```

## Pricing

Pay per result: **$5.00 per 1,000 results**, and you only pay for data you get. See current pricing on the [Actor page](https://apify.com/maor-data-labs/nppes-clinic-provider-registry).

## FAQ

**Do I need to code?** No. Use the Apify Console, n8n, Make, Clay or Google Sheets.
**Is the data public?** Yes. The Actor reads only publicly available, structured sources, with no login.
**Can I schedule it?** Yes. Use Apify Schedules, or the daily trigger in the n8n workflow.

---
Built and maintained by [maor-data-labs on Apify](https://apify.com/maor-data-labs).
Repository: `apify-nppes-clinic-provider-registry-n8n-mcp`. MIT licensed.
