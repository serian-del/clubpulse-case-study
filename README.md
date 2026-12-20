# ClubPulse: case study

**A 24-hour chat concierge for golf club websites.** Live site: [clubpulse.golf](https://www.clubpulse.golf)
<!-- Add docs/screenshot-widget.png (the chat open on a club page) and uncomment: ![The ClubPulse chat on a club website](docs/screenshot-widget.png) -->

## The problem

Golf clubs get the same questions again and again: what are the green fees, can I hire a buggy, what's the dress code, is there a tee time on Saturday. A lot of those questions arrive in the evening or from visitors in other time zones, when nobody is in the office. Each one that goes unanswered is a round, a lesson or a membership enquiry that might go somewhere else.

Most clubs are small businesses. They can't staff a phone line round the clock, and they don't want a complicated software project.

## What it does

A club adds one line of code to its website. A chat button appears in the club's own colours, with the club's own name for the assistant. Visitors can ask anything, and it answers from information the club has approved:

- green fees, rental prices, membership options, facilities, opening hours and local rules
- live weather at the course
- booking questions are sent to the club's existing booking page. It never pretends to have booked anyone, and it never guesses which tee times are free, because it can't see the tee sheet
- if someone wants a callback, it takes their name and contact details and records them as a lead for the club
- the club gets a private dashboard: number of conversations, leads, busiest hours, how much happens after hours, and the topics people ask about most

## The business side

I co-founded ClubPulse with Yuvraj Jaswal. We're now offering free pilots to a small group of "founding clubs" in exchange for feedback, with a founding rate that stays fixed for as long as they remain customers.

**Pricing.** One plan with everything in it, quoted per club and billed monthly with no long contract. Our first proposal, to a golf resort in Portugal, was a fixed monthly price after a free pilot. We chose one plan over tiers on purpose: club managers aren't software buyers, and a single price is easier to say yes to. Quoting per club lets a small nine-hole club pay less than a resort course.

**What it costs us to run.** Each reply uses Claude Sonnet 4.5, which costs $3 per million tokens in and $15 per million tokens out. A typical reply is about 2,500 tokens in (the club's information plus the conversation so far) and up to about 250 out, so roughly one cent per message. A club with 30 conversations a day of four messages each costs about $1.30 a day, or around $40 a month. Hosting and the database are close to free at this size. So even at a modest monthly price the margin is high, and the real cost of the business is our time: setting up each club and keeping its information up to date.

**Protecting the downside.** Because we pay per message, a bad actor could in theory run up our bill. That's why every club has a hard cap of 500 messages a day. At the cap, the worst case is about $5.50 a day for that club, which is still well below what the club pays.

**Market.** There are thousands of golf clubs across the United Kingdom, Ireland and Portugal alone, most with small teams and websites that only list information. We're starting with clubs that get a lot of international visitors, because that's where out-of-hours enquiries matter most.

## Key decisions and trade-offs

- **The club approves every answer source.** The assistant only uses information the club gave us and is told never to invent a price. If it doesn't know, it offers to take details for a callback. That's less impressive than an assistant that "knows everything", but a wrong green fee would cost the club's trust and ours.
- **No live tee times.** Connecting to every club's booking system would take months and differs at every club. Sending people to the existing booking page works today and doesn't change how the club runs.
- **Locked to the club's own website.** Each club has a list of approved web addresses, and the widget refuses to run anywhere else, so nobody can copy a club's code onto another site. I'm honest that this check relies on information the browser sends, so it stops casual copying rather than a determined attacker. The daily cap is what limits the cost in the worst case.
- **Limits per visitor.** Ten messages a minute and forty an hour per visitor, so one person can't spam it.
- **Secret keys stay on the server.** The visitor's browser only ever sees the club's name and colours. The keys for the AI model and the database are only used on the server.
- **Private dashboards.** Each club's statistics are behind its own access key.
- **Guest data.** We store conversations and any contact details people choose to give, only to run the service for that club. Data is hosted in Ireland, and the proposal commits to a data processing agreement before go-live, as the General Data Protection Regulation requires.

## How it was built

I built ClubPulse with Claude as my coding partner. I decided what the product does, how it looks, how it's priced and how it's protected: the per-club daily cap, the website lock, the rule that it never invents prices or claims a booking. Claude wrote most of the code to those decisions, and I tested it, questioned it and changed it until it worked the way a club manager would expect.

Built with Next.js, hosted on Vercel, with a Supabase database and Anthropic's Claude for the replies. Around 1,800 lines of code.

## What I learned

- Pricing is a product decision, not something you add at the end. Choosing one plan changed what the website said and how we pitched.
- Paying per use changes how you think about security. Abuse isn't just a nuisance, it's a direct cost, so a spending cap is as important as a password.
- Clubs care far more about "will it say something wrong in our name?" than about clever features. The approval step before go-live answers that.

## What I'd do next

- Move the rate limits and daily cap into the database. That way they hold across every copy of the server the hosting service runs.
- Use prompt caching. The club's information is the same in every message, and caching it would cut the input cost by up to 90%.
- Send the dashboard access key in a request header instead of the web address, so it doesn't end up in browser history or logs.
- Put tests around the parts that matter most: the website lock, the limits and the lead capture.
- Turn the pilot measures (conversations, after-hours share, leads) into a simple monthly report the club receives automatically.

## The code

The code is kept private because ClubPulse is a live business with a co-founder. I'm happy to walk through it in an interview, including the chat endpoint, the website lock and the spending caps.
