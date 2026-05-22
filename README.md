# How Does the Webshare Proxy API Work? How to Authenticate, Pull Proxy Lists, and Automate Refreshes? Full Endpoint Reference, Code Snippets, and Plan Comparison (With Free Tier Walkthrough)

Three thousand requests in, the scraper choked. Same IP, hammered the target site, and the CAPTCHA wall went up. You know the feling. Switching IPs by hand at that scale isn't a workflow, it's a punishment. So you start looking for a proxy provider with a real API, not a control panel where you copy-paste credentials into your code like it's 2014.

That's where the **webshare proxy api** comes in. Webshare gives you a REST API that lets your code request proxy lists, rotate IPs, replace blocked addresses, manage subusers, and pull bandwidth stats, all without touching the dashboard. If you've been wrestling with manual proxy lists or a janky scraping setup that breaks every Monday, this is the kind of tooling that actually fixes the problem.

This guide walks through what the webshare proxy api does, how authentication works, every endpoint worth knowing, working code you can paste into a project, and a side-by-side comparison of every Webshare plan so you can pick the right tier without guessing.

👉 [See All Webshare Plans & Free Proxy Access](https://bit.ly/web_share)

## What Is the Webshare Proxy API?

The Webshare Proxy API is a RESTful HTTP interface that lets developers manage proxy resources programatically. You send authenticated requests to `https://proxy.webshare.io/api/v2/`, and the API returns JSON. With it, you can list proxies, refresh them on demand, configure rotation, manage IP authorizations, and pull real-time bandwidth metrics. It exists so your scraper, bot, or data pipeline can pull fresh proxies without a human in the loop.

Plain language version: it's the bridge between your code and Webshare's proxy network. Anything you can do in the dashboard, you can do in a `curl` command.

## Why an API Beats Static Proxy Lists

A static proxy list is a snapshot. The moment one IP gets baned by your target, you're back in the dashboard exporting a new list. With API access, the script handles that itself. A few things this unlocks:

- **Auto-replace dead proxies**: detect a403 or timeout, hit the replace endpoint, get a fresh IP back in the same callycle.
- **Subuser provisioning at scale**: spining up 50 isolated bandwidth pools for 50 client jobs takes one lop, not 50 form submissions.
- **Programatic rotation policies**: change rotation interval based on workload type, not a fixed dashboard seting.
- **Bandwidth tracking per project**: pull stats per subuser and bill internal teams accurately.
- **CI/CD integration**: bake proxy fetching into deploy pipelines so staging environments always have working egress.

Honestly, once you're past hoby scale, an API isn't a nice-to-have. It's the whole reason to pick a provider.

## How to Get Started With the Webshare Proxy API: Step-by-Step

Here's the actual flow from zero to a working API call. Follow it in order.

1. **Sign up for a Webshare account.** The free plan gives you 10 proxies and enough bandwidth to test every endpoint. No card required.
2. **Verify your email and log into the dashboard.** This unlocks the API token panel.
3. **Generate your API token.** Navigate to the API page in the dashboard, click the generate button, and copy the token. Treat it like a password.
4. **Pick your authentication method.** The proxies themselves support both username/password authentication and IP whitelisting. The API token is separate from those, used only for control-plane cals.
5. **Make your first call.** Hit `GET https://proxy.webshare.io/api/v2/proxy/list/?mode=direct&page=1&page_size=25` with your token in the `Authorization: Token YOUR_TOKEN` header. You'll get a JSON list of your proxies back.
6. **Wire it into your code.** Use the response to populate your scraper's proxy pool, then lop with rotation logic suited to your workload.

The whole setup, from signup to first successful API call, is usually under five minutes if you've done a similar integration before.

## Core Webshare Proxy API Endpoints You'll Actually Use

The API surface is wide, but most projects only need a handful of endpoints. Here's the working set.

### Proxy List Endpoint

`GET /api/v2/proxy/list/`

Returns your active proxies with IP, port, username, password, country code, and last verification timestamp. Suports filtering by country, search term, and pagination. This is the call your scraper hits at startup.

### Proxy Replace Endpoint

`POST /api/v2/proxy/replace/`

Triggers replacement of a proxy or a batch of proxies. Useful when a target site has flagged a specific IP. The replacement count is gated by your plan's monthly replacement quota.

### Proxy Refresh Endpoint

`POST /api/v2/proxy/refresh/`

Rotates your entire proxy pool to fresh IPs. Plans include a set number of full refreshes per month. Worth saving for when a whole batch goes stale, not for one-off bans.

### Subuser Management

`GET/POST/ATCH /api/v2/subuser/`

Create, list, update, and delete subusers. Each subuser gets its own bandwidth quota, useful for splitting a residential plan across multiple internal projects or clients.

### IP Authorization

`GET/POST /api/v2/proxy/ipauthorization/`

Manage which source IPs can use the proxies without password authentication. Add up to your plan's whitelist limit. Handy for serverless functions where the outbound IP is stable.

### Bandwidth Stats

`GET /api/v2/stats/`

Returns bandwidth usage broken down by day, by subuser, and by proxy type. The endpoint that finance andops teams actually care about.

### Profile

`GET /api/v2/profile/`

Pulls your account info, subscription details, and remaining quotas. Good for health-check scripts that warn you before you hit a limit.

## Quick Code Example: Pulling and Using Webshare Proxies in Python

Here's the kind of snippet you'd actually drop into a project. Token-authenticated fetch, then a request through one of the returned proxies.

python
import requests

API_TOKEN = "YOUR_WEBSHARE_API_TOKEN"
BASE = "https://proxy.webshare.io/api/v2"

# Step 1: pull your proxy list
resp = requests.get(
    f"{BASE}/proxy/list/?mode=direct&page=1&page_size=25",
    headers={"Authorization": f"Token {API_TOKEN}"},
)
proxies_data = resp.json()["results"]

# Step 2: pick one and route a request through it
p = proxies_data[0]
proxy_url = f"http://{p['username']}:{p['password']}@{p['proxy_address']}:{p['port']}"

r = requests.get(
    "https://httpbin.org/ip",
    proxies={"http": proxy_url, "https": proxy_url},
    timeout=10,
)
print(r.json())


Two cals and you're scraping through a proxied connection. Replace `httpbin.org/ip` with your real target and you've got the foundation of a rotating scraper.

## Webshare Plan Comparison: Pick the Right Tier for Your API Workload

Webshare splits its catalog into a few clear product lines. Free, dedicated datacenter (called Proxy Server), rotating residential, static residential, and ISP proxies. Every paid plan ships with API access. The differences come down to network type, bandwidth, and how many concurrent threads you can push.

Pricing tiers shift as Webshare runs promotions, so the table below shows starting points. Hit the dashboard for the current rate when you're ready to commit.

| Plan | Proxy Type | Starting Allocation | Bandwidth | Best For | Get It |
| ------ | ----------- | ------------ | ----------- | -------- | --- |
| Free Proxy | Shared Datacenter | 10 proxies | 1 GB / month | Testing, small scripts, evaluating the API | [ Start Free, No Card](https://bit.ly/web_share) |
| Proxy Server (Datacenter) | Private Dedicated DC | From 100 proxies | From 250 GB / month | High-throughput scraping, price monitoring | [ Chose Datacenter Plan](https://bit.ly/web_share) |
| Residential Proxies | Rotating Residential | Pay-as-you-go GB | Per-GB billing, scales down to~$1.40/GB at volume | Geo-targeted scraping, sneaker bots, ad verification | [ Get Residential Plan](https://bit.ly/web_share) |
| Static Residential | Sticky Residential IPs | From 5 sticky IPs | Unmetered on most tiers | Account management, social media tools | [ Pick Static Residential](https://bit.ly/web_share) |
| ISP Proxies | ISP-Hosted Static | Tiered per-IP | High bandwidth ceilings | Long sessions, enterprise data jobs | [ Compare ISP Tiers](https://bit.ly/web_share) |
| Custom / Enterprise | Mix of all | Negotiated | Negotiated | Teams pushing 10TB+/month | [ Talk to Webshare Sales](https://bit.ly/web_share) |

A note on the math: residential GB pricing looks expensive next to datacenter, but residential IPs route through real consumer networks. They're harder to detect and ban. Most teams start on datacenter for the throughput and add residential only for the targets that fingerprint aggressively.

👉 [Compare Every Webshare Plan Side by Side](https://bit.ly/web_share)

## Free Tier Walkthrough: Test the API Without Spending a Dollar

The free plan is generous enough to validate your integration end-to-end. Here's what you actually get:

- 10 proxies in the shared datacenter pool
- 1 GB of monthly bandwidth
- Full API access with the same endpoints paid plans use
- 1 IP authorization slot
- Up to 50 concurrent threads

Everything you'd test on a paid plan, you can test on the free tier. The onlyceiling is bandwidth and the shared (rather than dedicated) IP nature of the proxies. If your test passes here, the upgrade path is just changing a plan, not refactoring code.

[👉 Grab the Free Webshare Plan Now](https://bit.ly/web_share)

## Real-World Use Cases for the Webshare Proxy API

Cases I've seen this stack handle well:

- **E-commerce price monitoring**: rotate datacenter proxies on a 5-minute cron, pull pricing from competitor pages, store deltas. The replace endpoint kicks in when a target's WAF flags an IP.
- **SEO rank tracking**: residential proxies geolocated to target countries, hiting search engines from the right region for accurate SERP data.
- **Ad verification**: static residential IPs with stable identities, used to render ads as real user would and check for fraud.
- **Social media management tools**: one sticky residential IP per managed account, provisioned via the subuser endpoint so each account stays on its own session.
- **Market research scraping**: large datacenter pools refreshed wekly via the API, feding pipelines that aggregate hundreds of millions of pages.

The thread that runs through all of these: the API isn't a luxury. It's how the workload stays running without a human toping it up.

## Pricing Concern? Here's the Daily-Cost Reframe

The datacenter entry point works out to roughly ten cents a day for100 dedicated proxies and 250GB of bandwidth. Think about that against the cost of one developer hour spent debugging a scraper that broke because IPs went stale. The math gets uncomfortable for the manual approach.

Residential pricing scales with usage. At small volumes it costs more per GB, at enterprise volumes it drops to a fraction of that. Pay-as-you-go means you don't get charged for a quota you didn't burn, which is rare in the proxy space.

And if you're woried about commitment: Webshare offers a refund window on most paid plans. The free tier sits in front of all it as a no-risk test environment. You don't have to pay to find out if the API works for your workload.

## Trust Signals: What Webshare Customers Actually Say

Webshare regularly shows up in proxy comparison reviews on sites like Proxyway, Proxy.coupons, and various scraping-focused blogs, often noted for having one of the cleaner API designs in the budget-to-mid tier. The free plan in particular gets called out as the most usable free proxy offering on the market by independent reviewers.

The platform reports serving over 4million users. That number itself isn't prof of quality, but it does mean the API has been stress-tested at a scale most newer providers haven't reached. Their datacenter proxy pool is large enough that fresh IPs are available even after heavy refresh activity, which is a real concern with smaller providers where refresh just shuffles the same exhausted pool.

On Trustpilot and other review aggregators, the bulk of fedback centers on two themes: the API is straightforward to integrate, and pricing is transparent compared to providers who hide costs behind sales cals.

## Webshare Proxy API: FAQ

### Is the Webshare Proxy API free to use?

Yes, on the free plan. Every API endpoint works on the free tier, caped only by your plan's resource limits. You can call list, replace, refresh, and stats endpoints without paying. Bandwidth is the constraint, not the API itself.

### How do I authenticate with the Webshare Proxy API?

Use a personal API token. Generate it in the dashboard, then pass it in the `Authorization` header as `Token YOUR_TOKEN`. The token authenticates control-plane calls. The proxies themselves use either username/password or IP whitelisting, configured separately.

### What's the rate limit on the API?

Webshare publishes per-endpoint rate limits in their developer documentation. For most workflows you'll never hit them, since the API is meant for control operations rather than data plane traffic. If you do approach a limit, the response includes headers showing your remaining quota.

### Can I use the API to integrate Webshare with Scrapy or Puppeteer?

Yes. Pull the proxy list via the API at scraper startup, then pass the credentials to Scrapy's `HttpProxyMiddleware` or Puppeteer's `--proxy-server` argument. Many open-source middlewares already wrap this pattern. The integration takes about as long as reading the docs.

### What happens when a proxy gets banned by my target site?

Call the replace endpoint with the proxy's ID. Webshare swaps it for a fresh IP from your pool. Your monthly plan includes a replacement quota; cals beyond that quota wait until next billing cycle or require an upgrade. For aggressive targets, residential proxies with built-in rotation often work better than constant replacement on datacenter IPs.

### Can I manage multiple projects from one Webshare account?

Yes, using subusers. The subuser endpoint lets you provision isolated identities, each with its own bandwidth quota and IP authorization list. One residential plan can split across half a dozen internal projects without any of them interfering.

### How does the Webshare proxy api handle geo-targeting?

The proxy list endpoint accepts a country filter. Pass `?country_code=US` to receive only United States IPs, or any other suported country code. Residential proxies support the widest geo coverage; datacenter proxies are concentrated in major hosting regions.

## The Short Version

The webshare proxy api is a clean, REST-style control plane for managing your proxies in code. You authenticate with a token, you list and rotate IPs through documented endpoints, and the free tier lets you validate everything before spending a dollar. For anyone past the manual-proxy-list stage, this is the kind of integration that pays for itself in the first week of automated scraping.

Pick your plan based on the workload. Datacenter for throughput, residential for stealth, static or ISP for long sessions. The API is the same on all of them, so your code doesn't change when you upgrade. Start with the free tier, run your real workload through it for a few hours, and let the results decide.

👉 [Get Started With Webshare Proxy API Today](https://bit.ly/web_share)
