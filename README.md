# SkySlope API integration and MCP server: connect SkySlope to ChatGPT, Claude and any AI agent

**SkySlope API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your SkySlope account.** SkySlope has no official MCP server and no ChatGPT or Claude app; API keys come from your broker or admin, and the Forms API is for partners (checked 26 Nov 2026). Cotlet.dev connects your own signed-in SkySlope account to any AI agent, so you ask in plain words and the AI helps you manage transaction files, checklists and DigiSign.

## What you can ask

> Which of my files have rejected or missing checklist documents? List what each file needs.

> List contingency, escrow close and other key dates in my open files for the next 2 weeks, with the property address.

> Find DigiSign envelopes not signed after 48 hours and resend a reminder after my OK.

> List all pre-contract and pending files by agent with expected close date.

> Put all contacts from my SkySlope files in a sheet with role and property.

## What real estate agents and brokers ask their AI to do in SkySlope

From real estate agents and brokers' posts on Reddit, forums, review sites and the SkySlope help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Rejected or missing checklist documents | "Which of my files have rejected or missing checklist documents? List what each file needs." | Daily |
| Key dates for the next two weeks | "List contingency, escrow close and other key dates in my open files for the next 2 weeks, with the property address." | Daily |
| Resend unsigned DigiSign envelopes | "Find DigiSign envelopes not signed after 48 hours and resend a reminder after my OK." | Daily |
| Pre-contract and pending files by agent | "List all pre-contract and pending files by agent with expected close date." | Weekly |
| Contacts from my files in a sheet | "Put all contacts from my SkySlope files in a sheet with role and property." | Your own endpoint, called from a sheet or n8n |
| Upload documents to the right file | "Upload these 3 PDFs to the file for 12 Elm St under Inspection." | When you ask |
| New Forms file from MLS and my template | "Create a Forms file for 88 Pine Rd from MLS, apply my buyer offer template and stop before sending." | When you ask |
| Closed files with commission | "List files closed this month with sale price and commission." | Monthly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## SkySlope API

SkySlope's Transaction Management API uses keys a broker or admin creates, and its Forms API is for partners (checked 26 Nov 2026). With Cotlet.dev you build your own SkySlope API: show your AI agent a job once in your signed-in SkySlope account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/skyslope

Endpoints you can build in a few minutes (none of them exists until you build it):

- `checklist-missing-docs`: Files with missing or rejected documents
- `open-files`: Address, status and agent
- `key-dates`: Contingency and close dates in the next N days
- `pending-envelopes`: DigiSign envelopes waiting for signatures
- `files-by-agent`: Pre-contract and pending files per agent
- `closed-files`: Price and commission
- `file-contacts`: Contacts from files with their role
- `upload-document`: A PDF added to a file after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/checklist-missing-docs`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its SkySlope tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"skyslope":{"command":"uvx","args":["skyslope-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t skyslope-mcp .
docker run -i --rm -e COTLET_API_KEY skyslope-mcp
```

Tools: `skyslope_guide`, `skyslope_status`, `skyslope_open`, `skyslope_read`, `skyslope_click`, `skyslope_type`, `skyslope_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install skyslope-mcp        # or run it once: uvx skyslope-mcp connect
skyslope-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 skyslope_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 skyslope_agent.py status    # is SkySlope ready in your Cotlet.dev account
python3 skyslope_agent.py guide     # SkySlope screens and sign-in link
python3 skyslope_agent.py read      # open SkySlope, read the page, close the browser
python3 skyslope_agent.py tools     # list Cotlet.dev tools
python3 skyslope_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in SkySlope

These are real jobs SkySlope users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in SkySlope account.

### Checklists and compliance

#### Which of my SkySlope files have rejected or missing checklist documents, and what does each file need?

Yes. SkySlope marks documents as rejected or missing on each file's checklist. With Cotlet, ChatGPT or Claude opens your open files in your signed-in account, reads each checklist and lists what every file still needs.

Ask your agent: "Go through my open SkySlope files and list every rejected or missing checklist document with the property address."

As an API endpoint: Yes. Save the checklist check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to send the list to your transaction coordinator.

### Dates and DigiSign

#### How do I see contingency, escrow close and other key dates in my open SkySlope files for the next two weeks?

Yes. With Cotlet, your agent reads the dates in your open SkySlope files and in Tasks and Reminders and gives you one list for the next two weeks, sorted by day, with the property address.

Ask your agent: "List contingency, escrow close and other key dates in my open SkySlope files for the next 2 weeks, with the property address."

As an API endpoint: Yes. Save the date list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get it by email.

#### Can AI find DigiSign envelopes in SkySlope that nobody signed after 48 hours and resend the reminder?

Yes. DigiSign has a Send Reminder button on each envelope. With Cotlet, an automation checks every hour in the cloud for envelopes unsigned after 48 hours and resends the reminder to the signer. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Find SkySlope DigiSign envelopes not signed after 48 hours, list the signer for each and resend a reminder after my OK."

As an API endpoint: Yes. Save the unsigned-envelope list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier. Resending waits for your OK.

### Pipeline and reports

#### How do I list all pre-contract and pending SkySlope files by agent with the expected close date?

Yes. SkySlope's Pending report is run by admins and brokers over a date range. With Cotlet, your agent reads the pre-contract and pending files your login opens and groups them by agent with the expected close date.

Ask your agent: "List all pre-contract and pending SkySlope files by agent with expected close date and put them in one table."

As an API endpoint: Yes. Save the pipeline read as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to refresh a Google Sheet.

#### How do I list the files closed this month in SkySlope with sale price and commission?

Partly. SkySlope's Closed report is for admins and brokers, and agents see their own files. With Cotlet, your agent reads the files closed this month that your login opens and lists sale price and commission for each.

Ask your agent: "List the SkySlope files closed this month with address, sale price and commission in one table."

As an API endpoint: Yes. Save the closed-file read as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier.

#### Can I get SkySlope data into a sheet without the API order form?

Yes. SkySlope's API keys come from your broker or admin, and its reports are run by admins and brokers. With Cotlet, your agent reads the files your own login opens and writes them to a Google Sheet. Nothing is added until you say yes.

Ask your agent: "Read my open SkySlope files with address, status, agent and close date and add them as rows to my Google Sheet."

As an API endpoint: Yes. Save the file read as an endpoint in Cotlet and call it daily from n8n, Make or Zapier to keep the sheet current.

### Contacts and CRM

#### How do I put all the contacts from my SkySlope files in a sheet with role and property?

Yes. With Cotlet, your agent opens each file in your signed-in SkySlope account, reads the contacts with their role and the property, and adds them as rows to a Google Sheet. Nothing is added until you say yes.

Ask your agent: "Read the contacts in my open SkySlope files and add each as a row in my Google Sheet with name, role, email, phone and property."

As an API endpoint: Yes. Save the contact read as an endpoint in Cotlet that returns contacts with their role, and call it from n8n or Make when you want a fresh list.

#### Does SkySlope integrate with Follow Up Boss, and how do I keep deal status in sync?

Yes. SkySlope's integrations page lists its CRM partners, so check it first. With Cotlet, an automation reads file status every hour in the cloud and updates the person in Follow Up Boss, both signed in in your Cloud Browser. Nothing is changed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Read the status of my open SkySlope files and note it on each client in Follow Up Boss. Show me the list before you change anything."

As an API endpoint: Yes. Save the file-status read as an endpoint in Cotlet and call it daily from n8n or Make to update Follow Up Boss.

### Documents and Forms

#### Can AI upload PDFs to the right SkySlope file and checklist item, like three PDFs for 12 Elm St under Inspection?

Yes. With Cotlet, your agent opens the 12 Elm St file in SkySlope, picks the Inspection item on the checklist and uploads the PDFs you give it. Nothing is uploaded until you say yes.

Ask your agent: "Upload these 3 PDFs to the SkySlope file for 12 Elm St under Inspection. Show me where each one goes first."

As an API endpoint: Yes. Save the upload as an endpoint in Cotlet that takes a file address and a PDF, and call it from n8n or Make after your OK.

#### Can AI create a SkySlope Forms file from MLS data and apply my buyer offer template?

Yes. With Cotlet, your agent starts a Forms file for the address from MLS, applies your buyer offer template and stops before anything goes out. Nothing changes until you say yes.

Ask your agent: "Create a SkySlope Forms file for 88 Pine Rd from MLS, apply my buyer offer template and stop before sending."

## Questions from SkySlope users

**Does SkySlope have an API?**

SkySlope's Transaction Management API uses keys a broker or admin creates, and its Forms API is for partners (checked 26 Nov 2026). With Cotlet.dev you build your own SkySlope API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/skyslope

**How do I connect SkySlope to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to SkySlope once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no SkySlope API key.

**Is there a way to use Claude with SkySlope?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own SkySlope account.

**Is there a SkySlope MCP server?**

SkySlope has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own SkySlope account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can I get SkySlope data into a sheet without the API order form?**

SkySlope API keys come from a broker or admin (checked 26 Nov 2026). Your AI reads your files, key dates and contacts in your signed-in SkySlope account and puts them in a sheet, or you build an endpoint for n8n or Make.

**Can AI resend my DigiSign reminders for me?**

Yes. Your AI finds DigiSign envelopes that are still unsigned after 48 hours and sends a reminder for each after your OK.

## Find it on

- [SkySlope on Cotlet.dev](https://cotlet.dev/integrations/mcp/skyslope?utm_source=github&utm_medium=readme&utm_campaign=skyslope&utm_content=find)
- [PyPI package skyslope-mcp](https://pypi.org/project/skyslope-mcp/)
- [Odel](https://odel.app/modules/cotlet/skyslope)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/skyslope/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/skyslope?utm_source=github&utm_medium=readme&utm_campaign=skyslope

Start free: https://cotlet.dev/signup?app=skyslope&utm_source=github&utm_medium=readme&utm_campaign=skyslope
