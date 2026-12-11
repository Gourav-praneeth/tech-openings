# Tech Openings

A reference for finding tech jobs, discovering employers, and adding their careers pages to job-search tools. Give an AI assistant [`resources.yml`](resources.yml) when you want it to select sources by role, audience, or task. The YAML is the catalog's source of truth.

## Choose the right resource

| What you want to do | Resource | Personal review |
| --- | --- | --- |
| Find internships and new-grad openings | [SearchTern](https://searchtern.net/jobs) | Unreviewed |
| Browse a curated list of U.S. new-grad SWE roles | [SpeedyApply 2027 SWE list](https://github.com/speedyapply/2027-SWE-College-Jobs/blob/main/NEW_GRAD_USA.md) | Needs review |
| Search across employers using filters | [HiringCafe](https://hiringcafe.com/) | Needs review |
| Find roles with compensation and level context | [Levels.fyi Jobs](https://www.levels.fyi/jobs) | Unreviewed |
| Discover roles through AI matching | [Jobright](https://jobright.ai/) | Unreviewed |
| Track employers and prepare applications for review | [career-ops](https://career-ops.org/) | Verified |

**Verified** means the maintainer has used the resource and currently uses or recommends it. **Needs review** marks a resource the maintainer explicitly wants to try. **Unreviewed** means no personal assessment is recorded. These labels reflect personal experience.

## Company careers pages and ATS platforms

Ashby, Greenhouse, Lever, Workday, and iCIMS are applicant tracking systems (ATS) that can host employer-specific careers pages. Start from the employer's official careers site and save the link that lists its open roles. Use the employer's direct board or careers page in career-ops. A vendor homepage identifies only the platform, and a posting URL identifies only one opening.

| ATS platform | Example company board pattern | What to confirm |
| --- | --- | --- |
| Ashby | `https://jobs.ashbyhq.com/{company_slug}` | The slug belongs to the employer. |
| Greenhouse | `https://job-boards.greenhouse.io/{board_token}` | The board token and host match the employer's link. |
| Lever | `https://jobs.lever.co/{company_slug}` | Preserve the employer's regional host, if applicable. |
| Workday | `https://{tenant}.{instance}.myworkdayjobs.com/{site}` | Get all three parts from the employer's external careers site. |
| iCIMS | `https://careers-{tenant}.icims.com/jobs/search?ss=1` | Use the actual employer-linked portal. Hostnames can vary. |

Braces indicate placeholders. All five platforms are unreviewed in this catalog.

## Use these resources with career-ops

Use discovery sites and curated lists to find employers. In your active `portals.yml`, `tracked_companies` holds individual employers and their direct listings pages. `job_boards` holds multi-employer sources with a supported provider or feed. Treat an aggregator link as discovery input unless your installed version documents a provider for it. This catalog is a separate YAML file.

Check for an existing company by name, known aliases, and board URL before adding it. Where available, `node discover-ats.mjs "<Company>"` previews ATS matches. Confirm ownership against the employer's careers site. Use the exact careers URL as a Workday hint and start from the employer-linked portal for iCIMS. After an edit, run `node validate-portals.mjs` to check the config and use `node audit-portals.mjs --company "<Company>" --summary` to inspect what the scanner can read. Check command availability in your installation. [ATS discovery guide](https://github.com/career-ops-hq/career-ops/blob/main/modes/discover.md) · [Portal validation guide](https://github.com/career-ops-hq/career-ops/blob/main/docs/KEEPING_PORTALS_LIVE.md)

### Import companies from a list or search site

```text
In my career-ops workspace, find employers matching <roles, seniority, locations>
using <source URL, pasted results, or resource IDs and a link to resources.yml>.
Use aggregator URLs as leads. Verify each employer's direct careers page or ATS
board and retain the source URL. Check my active portals.yml for duplicates by
name, alias, or board URL. Preview ATS discovery and show the proposed additions.
After I approve, add confirmed employers to tracked_companies and run
node validate-portals.mjs. Summarize added, skipped, and unresolved employers.
Leave application submission to me.
```

### Add one company or job link

```text
In my career-ops workspace, resolve <company name or job URL> to the employer's
direct listings page or its Ashby, Greenhouse, Lever, Workday, or iCIMS board.
Use any aggregator link only as a lead. Verify ownership and flag uncertain
matches. Check my active portals.yml by name, alias, and board URL. Preview the
tracked_companies entry, add it after I approve, and run node validate-portals.mjs.
Report what was added, skipped, or unresolved. Leave application submission to me.
```

### Audit existing sources

```text
In my career-ops workspace, validate the active portals.yml and run a read-only
portal audit. Review tracked_companies and job_boards separately. Flag duplicate
employers, aggregators filed as employers, and unsupported sources. Distinguish
unreachable boards from boards with zero current openings. Verify replacements
against the employer's official careers site. Report added (none), skipped, and
unresolved entries with evidence and suggested fixes. Leave submission to me.
```

## Add a source to the catalog

1. Search [`resources.yml`](resources.yml) for the site name and canonical URL. Update the existing entry when a new link points to the same resource.
2. Add the reusable URL under `url`. Keep useful posting links or other deep links under `encountered_urls`.
3. Assign a stable, unique `id`, a `type` and `audience` from existing entries, and a personal `review_status`. Record the date and explain how to use the source. For ATS platforms, include a typical employer board pattern.
4. Update the relevant table in this README.
