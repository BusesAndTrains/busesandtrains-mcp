---
name: uk-public-transport
description: Answer questions about UK buses and trains - live departures, where a bus is now, journey planning across Great Britain, and train ticket prices. Use whenever someone asks when the next bus or train goes, how to get between two places in the UK, or what a rail fare costs.
---

# UK public transport

Live bus and train data for Great Britain, from the Buses & Trains API.

## Scope

England, Scotland and Wales only. There is no data for Northern Ireland,
Ireland, or anywhere outside the UK. If someone asks about a place abroad, say
the service does not cover it rather than guessing or reaching for another
source.

## Resolve names to codes first

Stop and station identifiers are opaque. **Never invent one.** A guessed code
either fails or, worse, silently returns the wrong stop.

- Bus stops use a NaPTAN ATCO code such as `0100BRP90311`. Get it from
  `search_uk_stops`, then pass it to `bus_departures`.
- Railway stations use a 3-letter CRS code such as `PAD` or `CDF`. Get it from
  `search_uk_rail_stations`, then pass it to `rail_departures`,
  `rail_arrivals`, `plan_uk_journey` or `rail_fares`.

When a search returns several candidates, they are usually the separate stands
of one interchange, distinguished by `indicator` (a stand letter) and `bearing`
(the direction the bus faces). Pick using the direction of travel the person
wants, and if it is genuinely ambiguous, ask rather than guessing - the
opposite stand goes the opposite way.

If someone gives a place rather than a stop, search by coordinates instead of
by name.

## Say how good the times are

Every departure board reports `data_source`.

- Live sources are real predictions from the vehicle.
- Scheduled sources are timetable times. The bus may already be late, or
  cancelled, and the board will not show it.

Say which you are quoting. "The timetable says 14:20, but there is no live
tracking on this route" is honest and useful. Presenting a timetable time as if
it were a live prediction is not.

Where both `scheduled` and `expected` are present, `expected` is the one that
matters. Mention the delay if they differ by more than a minute. Always flag
`cancelled`, and give `cancel_reason` or `delay_reason` when present.

## Journey planning

`plan_uk_journey` resolves from coordinates. Planning by CRS code alone usually
returns nothing, so look both ends up first and pass the latitude and longitude
that the search tools return.

## Fares

`rail_fares` only works on a paid Buses & Trains plan (Hobby or above). If it
says the plan does not include fares, tell the person that plainly and point
them to busesandtrains.co.uk/billing; do not guess a price.

`rail_fares` needs both stations as CRS codes and a departure time, because
prices depend on when the person travels. Railcards change the price a lot, so
ask if they hold one when it is not obvious. Common codes: `SNR` (Senior),
`YNG` (16-25), `TSU` (Two Together), `FAM` (Family & Friends), `DIS` (Disabled).

Prices are in pounds sterling. Quote the cheapest option that actually suits
the journey, not simply the cheapest row - an Advance ticket is tied to one
train, and is worthless to someone who needs flexibility.

## Where is my bus

`live_buses_nearby` returns vehicles currently moving near a location, with
`delay_minutes`. Use it when someone asks where their bus has got to, rather
than re-reading the departure board. Coverage depends on the operator sending
positions, so an empty result means nothing is being tracked there, not that no
buses are running.

## Rate limits

The free tier is 300 requests a day. Resolve a stop once and reuse the code
within a conversation rather than searching again for every question.
