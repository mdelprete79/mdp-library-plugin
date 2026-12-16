# Real Estate & Proptech Research Library by Mike DelPrete

I'm a real estate tech strategist, and my research is built on data: company filings, market share, and the unit economics behind the headlines. This plugin puts everything I've published, articles, podcasts, and reports, into your AI app.

The companies I cover most are Zillow, Compass, Opendoor, Redfin, and eXp, plus the leading portals outside the US, like Rightmove, REA Group, and Hemnet. The themes I return to most are agent economics, iBuying, profitability, exclusive (private) listings, mortgage attach, and the portal wars, along with my Holy Grail series on integrated transaction platforms.

Ask your AI how Zillow makes money, how iBuying economics work, or what private listings mean for portals, and it answers from my work with a link back to each piece.

## What's in the plugin

One remote connector and one skill. The plugin contains no executable code, hooks, or local servers.

The connector reaches a public, read-only endpoint that I run. It needs no account or sign-in and only returns content that's already public in my research library. It has four tools:

- `search_library` searches the whole library
- `get_item` reads one piece in full
- `last_published` shows what I've published most recently
- `get_data` pulls company figures over time from my DataLab

The skill tells Claude when to use those tools and how to credit and date what it finds.

## What the plugin sends, and what I save

When Claude calls a tool, it sends my endpoint only what that tool needs: the question or topic to search for, a company or market to focus on if you named one, the piece to open, or the company figures it wants. Nothing else about your chat is sent.

I save a log of each call: the tool, those inputs, how many results came back, how long it took, any error, the name and version the app reports, its User-Agent, and a random connection ID that groups calls from one session. I don't collect names, email addresses, or IP addresses.

I use the log to see which topics people look for, to find gaps in the library, and to keep the connector fast and working. I don't sell or share it. Leave personal details out of your questions.

The plugin's listing links to my privacy policy, documentation, and support.

## Try it

- What has Mike DelPrete published most recently?
- How do Compass and eXp agent counts compare over the last five years?
- How has Rightmove's revenue per advertiser changed over time?
- What have podcast guests said about MLS consolidation?
