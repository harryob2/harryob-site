# Web apps concept

Concept URL: https://harryob.co/apps/concept/

The existing `/apps/` page, homepage navigation, and shared stylesheet are unchanged.
The concept has an isolated Flask route, template, and stylesheet. Both its HTML
and HTTP response request `noindex, nofollow`; this is an indexing instruction,
not an access restriction. The preview contains only project descriptions and
links to public websites or an existing protected sign-in page.

## Content

The exact requested order is FYP, PPT narrator, IDA Training Grant, AnkGate,
MasterKi, MathGate, Time Log. Day Review is included within Time Log, not listed
as another app. No project launch dates are asserted.

Descriptions were checked against this repository's current and historical apps
pages, the historical FYP/PPT READMEs, `RETIRED-TOOLS.md`, related local project
documentation, the deployed Time Log README and Day Review MCP documentation,
and the active projects' public websites. Related Drive discovery found an IDA
project folder; private spreadsheets and customer records were not needed or read.
Private notes, recordings, activity records, account data, and credentials were
not copied into the preview.

## Hosting and availability

Checked on 2026-12-04 UTC with direct HTTPS requests and browser checks. These are
observations at review time, not continuous monitoring or promises of app access.

| Project | Verified URL / result | Existing hosting / action |
| --- | --- | --- |
| Personal site | `https://harryob.co/`, `/apps/`: 200 | Nginx to Flask/Gunicorn; new concept route only |
| FYP | `https://harryob.co/fyp/`: 410 | Explicitly retired; systemd unit masked; no runtime restored |
| PPT narrator | `https://harryob.co/ppt-narration/`: 410 | Explicitly retired; systemd unit masked; no runtime restored |
| IDA Training Grant | `https://idatraininggrant.com/`: 200; browser renders the application-software marketing page | Nginx serves the existing static release; contact service running |
| AnkGate | `https://ankgate.com/`, `/beta/`: 200 | Nginx to the running website service; stable beta APK link redirects to GitHub and resolves to 200 |
| MasterKi | `https://masterki.org/`: 200; browser renders marketing page | Nginx serves the existing static site; retired checkout directories were not restored |
| MasterKi web app | `https://masterki.org/app/`: 200 in Chrome; sign-in screen rendered with no JavaScript errors | Existing Nginx static release; no sign-in attempted |
| MathGate | `https://mathgate.co/`: 200; browser renders marketing page | Nginx static site; Android/iPhone source builds, not a store release |
| Time Log, including Day Review | Time Log `/v1/health`: 200, `{"ok":true}`; unauthenticated `/v1/answers`: 401; API root `/`: 404 by design | Existing Docker API behind Nginx; authentication preserved |
| Day Review (part of Time Log) | `https://days.harryob.co/` redirects to Cloudflare Access sign-in; local `/healthz`: 200, `{"ok":true}` | Existing Docker app behind Nginx and Cloudflare Access; private records not requested |

All active project sites and the Time Log/Day Review services were already
available. No application-service restoration was necessary. No retired service,
private workspace, firewall rule, authentication policy, or Nginx configuration
was changed. The personal-site service is restarted to load the new preview route.

One default Python HTTP request to MasterKi `/app/` returned 403; a subsequent
normal curl request and the Chrome browser both returned 200. This is a
client-dependent access result, not evidence that the origin needed restarting.

## Verification

- Flask smoke checks: homepage, existing apps page, concept, CV, advice,
  Quest for Certainty, and concept CSS return 200.
- Browser QA: desktop and mobile screenshots inspected; no horizontal overflow
  at 320, 375, 390, 620, 768, 1024, and 1440 pixels.
- Exact seven-project order asserted; internal project anchors resolve; the
  Time Log entry includes Day Review; no retired-runtime links are offered.
- Native archive disclosures, keyboard focus, project navigation, and reduced
  motion checked. Axe scan for WCAG 2 A/AA and 2.1 AA: zero violations.
- No JavaScript errors on the concept or MasterKi sign-in screen.
- Four public project landing pages rendered successfully in Chrome.
- `git diff --check` passes. Public preview response and existing apps-page
  preservation are checked after deployment.

## Limits

The retired tools cannot safely be made live under the existing retirement
decision; restoring them would require a separately reviewed replacement.
Day Review and Time Log remain private. Availability checks stop at their
authentication boundaries. No accounts were created, forms submitted, user
records retrieved, or signed-in product workflows tested. Phone apps were not
installed or tested on devices. Store listings and purchase flows were not
validated. No active service availability blocker was found.

The repository's existing deployment workflow resets this checkout to `main`
on deployment. The concept uses that workflow, with only the new preview route
added; the existing apps page is preserved in the same commit.
