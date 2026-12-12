---
layout: post
title: "Google Analytics MCP: Ask Claude About Your GA4 Traffic"
author: Lukasz Ciesluk
permalink: "/google-analytics-mcp-claude/"
tags: [ai]
description: "Connect Google Analytics 4 to Claude Code with the official Google Analytics MCP server and query your GA4 traffic."
related:
  - "/sensitive-data-guard-claude-skill/"
  - "/spaceship-dns-with-github-pages/"
---

The **Google Analytics MCP server** is an official, open-source server from Google that lets AI assistants such as Claude read your Google Analytics 4 (GA4) data through the Model Context Protocol (MCP).
## What the Google Analytics MCP Server Can Do

The server (package `analytics-mcp`, version 1.1.0 at the time of writing) is **read-only**. It exposes the GA4 Admin API and Data API as tools Claude can call:

| Tool | What it does |
|---|---|
| `get_account_summaries` | Lists your GA accounts and properties |
| `get_property_details` | Shows the settings of one property |
| `run_report` | Runs a standard GA4 report: any dimensions, metrics, filters and date ranges |
| `run_realtime_report` | Shows who is on the site right now |
| `get_custom_dimensions_and_metrics` | Lists the custom fields defined on a property |
| `list_google_ads_links` | Shows linked Google Ads accounts |

Because it only reads data, it cannot change your property settings, filters or tracking.

## How to Set Up the Google Analytics MCP Server with Claude Code

### Step 1: Enable the APIs

In a Google Cloud project, enable the **Google Analytics Admin API** and the **Google Analytics Data API**.
### Step 2: Sign In with gcloud

Create Application Default Credentials with read-only Analytics access:

{% highlight bash %}
gcloud auth application-default login \
  --scopes https://www.googleapis.com/auth/analytics.readonly,https://www.googleapis.com/auth/cloud-platform
{% endhighlight %}

This writes an `application_default_credentials.json` file to your gcloud config folder. Your own Google account must have access to the GA4 property.

### Step 3: Install the Server

Install it as a standalone command with [pipx](https://pipx.pypa.io/):

{% highlight bash %}
pipx install analytics-mcp
{% endhighlight %}

### Step 4: Register It in Claude Code

Add it as a user-level MCP server, pointing it at the credentials file and your Cloud project:

{% highlight bash %}
claude mcp add analytics-mcp --scope user \
  -e GOOGLE_APPLICATION_CREDENTIALS="<path-to>/application_default_credentials.json" \
  -e GOOGLE_PROJECT_ID="<your-project-id>" \
  -- analytics-mcp
{% endhighlight %}

### Step 5: Check It Works

Restart Claude Code, run `/mcp` to confirm `analytics-mcp` is connected, then ask: *"List my Google Analytics properties."*

The credentials file grants access to your analytics data, so keep it out of Git repositories and never paste its contents into a chat.

## Example Questions to Ask Claude

I tried it on this blog, which runs on GitHub Pages with GA4. These are the kinds of questions that worked well:

- **"How many visitors did my blog get in the last 7 days, compared with the week before?"**
- **"Which posts were most viewed this week?"**
- **"Which cities did readers of my eFront posts come from?"**

## Using Claude to Spot Bot Traffic in GA4

The most useful result was finding fake traffic. A sudden jump in weekly visitors looked like good news until Claude dug into it:

- Most of the new visits came from **Singapore and China** with **zero seconds of engagement time**.
- All of the Singapore visits reported the **same browser, operating system and screen resolution** (1280×1200, not a real monitor size). That is the fingerprint of a headless browser, not of many different people.
- A referral site sent regular "visitors" to old posts, and none of those visits had any engagement. That is classic **referral spam**.

Well-known AI crawlers such as GPTBot and ClaudeBot usually do not run JavaScript, so they rarely appear in GA4 at all. Bots that do show up are typically scrapers driving a real browser.## Limitations

- **Read-only:** Claude can tell you to exclude internal traffic, but you still have to change the setting yourself in the GA4 admin panel.
- **City is the finest location:** GA4 does not record districts, postcodes or IP addresses, and city is estimated from the IP.
- **Data delay:** Standard GA4 reports can lag by up to a day. Use the realtime report for current activity.

## References

- [Google Analytics MCP server on GitHub](https://github.com/googleanalytics/google-analytics-mcp)
- [Google Analytics Data API documentation](https://developers.google.com/analytics/devguides/reporting/data/v1)