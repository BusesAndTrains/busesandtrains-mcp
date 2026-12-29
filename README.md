# Buses & Trains MCP

An MCP server exposing live UK public transport data to Grok Bot: bus and train
departures, live vehicle positions, multi-modal journey planning and rail fares
across England, Scotland and Wales.

Backed by the [Buses & Trains API](https://busesandtrains.co.uk).

## Tools

| Tool | Purpose |
|------|---------|
| `search_uk_stops` | Resolve a place name or coordinates to a NaPTAN ATCO code |
| `bus_departures` | Live bus departures from one stop |
| `search_uk_rail_stations` | Resolve a station name to a 3-letter CRS code |
| `rail_departures` | Live train departures from a station |
| `rail_arrivals` | Live train arrivals at a station |
| `plan_uk_journey` | Multi-modal journey plan |
| `rail_fares` | Ticket prices, with railcard discounts (paid plans only) |
| `live_buses_nearby` | Buses currently moving near a location |

## Scope

Great Britain only. Every tool taking coordinates rejects anything outside the
UK bounding box before spending an API request on it.

## Endpoint

`https://api.busesandtrains.co.uk/mcp`, over streamable HTTP.

The server ships inside the Buses & Trains API itself, at
`PocketInfrastructure/BusesAndTrainsAPI/app/mcp_server/`. This repository holds
only the plugin bundle.

## Installing in Grok Bot

Get a free key at [busesandtrains.co.uk](https://busesandtrains.co.uk), then add
the plugin under App Settings → Plugins and set `BAT_API_KEY`.

`rail_fares` needs a paid Buses & Trains plan (Hobby, GBP 5 a month, or above).
On a free key it returns an error saying so; every other tool works on the free
plan.

Callers authenticate with their own key as a bearer token. The free tier allows
300 requests a day; MCP protocol traffic is not metered, so one tool call costs
one request.
