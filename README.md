# Research Deadlines Hub

A hub for academic conference deadlines and research grants relevant to human-AI interaction research. An n8n workflow collects and refreshes the data. A static website on GitHub Pages displays it.

Live site: https://alyshain.github.io/deadlines-hub/

Built for AI-402/502 at Grand Valley State University. The inspiration is the [HCI Deadlines](https://hci-deadlines.github.io/) site.

## How it works

1. A Schedule Trigger starts the workflow daily.
2. Source pages are read from a Google Sheet (Sources tab) and processed one at a time in a loop.
3. HTTP Request nodes fetch each page, an HTML node extracts the main text and links, and Wait nodes space out requests.
4. An AI Agent node (Groq, openai/gpt-oss-120b) with an HTTP Request tool and a Google Sheets lookup tool extracts structured fields: name, deadlines, location, eligibility, funder and official link.
5. Grants come from the official Grants.gov API instead of scraping.
6. Code nodes normalize every deadline to UTC, remove past or implausible dates, and detect new entries and changed deadlines by comparing against the stored rows.
7. A Switch node routes entries by type (conference or grant) into the Conferences and Grants tabs of the Google Sheet, with a last checked date and the official page link.
8. An IF node sends a digest email when there are new or changed entries, with the soonest deadlines first.
9. To update the website, the Conferences and Grants tabs are exported and saved as `data.json` in this repository, and GitHub Pages redeploys the site. This step is manual for now.

## Repository files

| File | Purpose |
| --- | --- |
| `index.html` | Filterable single page site (search, type and topic filters, days left, add to calendar) |
| `data.json` | Data the site displays, updated by the workflow |
| `research_deadlines_hub.workflow.json` | The n8n workflow, importable |

## Data sources

- Conference seed data: the open [hci-deadlines conf-database](https://github.com/hci-deadlines/conf-database) (MIT license).
- Conference pages: official conference sites listed in the Sources tab.
- Grants: the Grants.gov API.

Always confirm dates on the official page linked from each entry. Extracted data can contain errors.

## Responsible crawling

- Each source's robots.txt and terms of use were checked before it was added.
- Requests are spaced out with Wait nodes, one page at a time, with a clear User-Agent.
- Official APIs and open datasets are preferred over scraping where they exist.
- Sources that block automated access were removed.

## Limitations

- Some pages rely on JavaScript or block bots and return no usable text.
- The language model can miss or misread dates, so each entry links to its official page for verification.
- Grants.gov closing times are assumed to be 11:59 PM Eastern.

## Author

Alyshai Nadeem, M.S. Data Science and Analytics, Grand Valley State University.
