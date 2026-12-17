# ExplorOFF open park data

Free, regularly updated data for planning trips to US national parks: the 2027 fee-free days, upcoming permit and lottery dates, the guides and outfitters each park has authorized, and the guided trips you can book on [ExplorOFF](https://exploroff.com/tours).

Each file is a plain CSV. Every row links to its official source, so you can check it yourself. The date in `UPDATED` is the last time it was rebuilt.

## Files

| File | What's in it | Source |
|---|---|---|
| `national-park-free-days-2027.csv` | The 5 days in 2027 when national parks waive the entrance fee | [NPS passes page](https://www.nps.gov/planyourvisit/passes.htm#free_entrance_days). Explained in our [2027 free days guide](https://exploroff.com/hiking-guides/national-park-free-days-2027) |
| `permit-dates.csv` | Upcoming opening, deadline and results dates for 28 high-demand permits and lotteries, including The Wave, Angels Landing, Half Dome, Mount Whitney, the Enchantments and the Kalalau Trail | recreation.gov's published dates where the agency lists them, otherwise computed from the agency's own booking rule. The `date_from` column says which |
| `nps-authorized-guides.csv` | Companies the park has authorized to guide there, with the activities they're authorized for | Each park's official list, linked in `official_list`. Yellowstone and Capitol Reef so far |
| `guided-trips-on-exploroff.csv` | Guided trips from independent local guides that you can book on ExplorOFF, with where, how long, how hard and the price | The guides' own listings on [exploroff.com](https://exploroff.com/tours) |

## A few things to know

- Agencies change permit dates. Always confirm on the official page in each row before you plan around a date.
- `nps-authorized-guides.csv` copies the park's own list as published. If a company isn't on it, check the park page linked in the row. Parks update these lists through the year.
- Prices in `guided-trips-on-exploroff.csv` are what the guide listed on the date in `listed_on`. The trip page has the current price and open dates.
- Free days cover the entrance fee only, and only for US citizens and permanent residents. Reservations, camping, permits and tours still cost what they normally do.

## Get alerts instead

[ExplorOFF National Park Permit Alerts](https://exploroff.com/permit-alerts) emails you before a permit window opens. It's free.

## Use and credit

You can use, share and adapt this data, including commercially, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit "ExplorOFF (exploroff.com)" with a link. The underlying government data (NPS, recreation.gov) is public. This dataset isn't affiliated with or endorsed by the National Park Service.

Found a mistake? Open an issue.
