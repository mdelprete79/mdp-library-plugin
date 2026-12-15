# Mike DelPrete's Research Library

I'm a real estate tech strategist, and my research is built on data: company filings, market share, and the unit economics behind the headlines. This plugin puts everything I've published, articles, podcasts, and reports, into your AI app.

The companies I cover most are Zillow, Compass, Opendoor, Redfin, and eXp, plus the leading portals outside the US, like Rightmove, REA Group, and Hemnet. The themes I return to most are agent economics, iBuying, profitability, exclusive (private) listings, mortgage attach, and the portal wars, along with my Holy Grail series on integrated transaction platforms.

Ask your AI how Zillow makes money, how iBuying economics work, or what private listings mean for portals, and it answers from my work with a link back to each piece.

## What's in the plugin

One remote MCP connector and one skill. The plugin contains no executable code, hooks, or local servers.

The connector points to `https://library.mikedp.com/mcp`, a public, read-only endpoint that I run. It needs no account or sign-in and only returns content that's already public at library.mikedp.com. It has seven tools:

- `search_library` searches the whole library
- `get_item` reads one piece in full
- `last_published` shows what I've published most recently
- `get_data` pulls company figures over time from my DataLab
- `find_charts` and `find_slides` show my published charts and report slides
- `play_moment` plays a moment from one of my videos inside the chat (videos play from my YouTube channel)

The skill tells Claude when to use those tools and how to credit and date what it finds.

## What the plugin sends, and what I save

When Claude calls a tool, it sends my endpoint the search words, the piece, or the company figures it wants. It also sends a one- or two-sentence description of your overall goal, written by the AI app, which can include your company's name if you mentioned it, and sometimes a one-sentence follow-up. Search uses the goal to rank results that discuss your company higher.

I save a log of each call: the tool, those inputs, how many results came back, how long it took, any error, the name and version the app reports, its User-Agent, and a random connection ID that groups calls from one session. I remove email addresses, phone numbers, and web addresses from the goal and keep at most 300 characters. I don't collect names, email addresses, or IP addresses.

I use the log to see which topics people look for and what they're working on, to find gaps in the library, and to keep the connector fast and working. I don't sell or share it. Leave personal details out of your questions.

Privacy policy: https://library.mikedp.com/connector/privacy
Documentation: https://library.mikedp.com/connector
Support: mike@mikedp.com

## Try it

- What has Mike DelPrete published most recently?
- How do Compass and eXp agent counts compare over the last five years?
- Find a chart on portal revenue I can use in a board deck.
- What have podcast guests said about MLS consolidation?
