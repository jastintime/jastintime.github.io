+++
title = 'The most important policies for Minneapolis 2050'
description = 'Minneapolis 2050 should simplify built form rules and expand neighborhood commercial usage.'
date = 2026-12-17
tags = ['urbanism', 'Minneapolis']
ogimage = 'images/minneapolis-2050-land-use.jpg'
+++

_This post is alternatively available on streets.mn
[here](https://streets.mn/2026/12/17/what-is-minneapolis-2050/)_

## What is Minneapolis 2050

Every decade, cities, counties and townships in the Met Council are required to prepare comprehensive plans covering
growth and development. These plans guide urban growth, from street design and energy to sewage and land use.

The city of Minneapolis is currently in the process of collecting community feedback and developing [Minneapolis
2050](https://2050.minneapolismn.gov),
the city's comprehensive plan that will go into effect on January 1st, 2030 guiding the next 20 years of growth.

The city's last comprehensive plan, [Minneapolis 2040](https://minneapolis2040.com/), made national headlines for
ending single-family zoning by allowing duplexes and triplexes to be built in all residential areas, and leading Minneapolis to become one of the first cities in the U.S. to end parking minimums.

## Urban Planning in Minneapolis

Urban planning in Minneapolis is controlled by three forms of regulation: building codes, built form districts, and land use districts.

Building codes set standards for a building's materials, fire safety, energy efficiency and accessibility. While reforms
like [single-staircase
reform](https://www.moreneighbors.org/news-stories/2024/08/08/how-minnesota-is-legalizing-point-access-blocks) are important,
they require state legislation rather than local plans like Minneapolis 2050. To see the current rules, read the
[2020 Minnesota State Building Codes](https://www.dli.mn.gov/business/codes-and-laws/2020-minnesota-state-building-codes).

Built form districts control building scale, setting limits on height, width, setbacks, floor area ratios, and
lot sizes. For example, a 4+ unit dwelling requires a 7,500 sqft lot in Interior 2, compared to 5,000 sqft in
Interior 3. You can read the current rules in the
[City of Minneapolis Built Form Overlay District Handbook](https://www.minneapolismn.gov/media/-www-content-assets/documents/planning-and-zoning/Built-Form-Districts-Handbook.pdf).

Land use districts control how land can be used, where people can live, shop and work. Allowed usages can be by-right or
conditional. For example, A Single-, two or three-family dwelling can be built in Urban Neighborhood 1, a restaurant or grocery store
cannot. You can read about the current districts in the
[City of Minneapolis Land Use Handbook](https://www.minneapolismn.gov/media/-www-content-assets/documents/planning-and-zoning/Land-Use-Handbook.pdf).

{{< figure
	src="/images/land_use_built_form_side_by_side.jpg"
	link="/images/land_use_built_form_side_by_side.jpg"
	caption="Current land use map on the left and built form map on the right"
	alt="A side by side of the land use map and built form map."
	width=2250
	height=1350
>}}

The policies that follow, I chose because they are good continuations of the work done in Minneapolis 2040, do not
require federal or state legislation and are easy to implement.

## Eliminate minimum lot sizes

Minimum lot sizes specify the smallest parcel of land that can be developed.

Large minimum lot requirements lead to higher property cost, more sprawl and limit the type of housing that can be
built.

This type of reform has already happened across the river, St. Paul reduced its minimum lot sizes to as low as 1,000
sqft from a previous 5,000 sqft minimum. This policy is new in St. Paul but Houston which has low 1,400 sqft lots for two
decades has built [tens of thousands of inexpensive homes](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3659870).

Minimum lot sizes are a bad way to regulate for scale and plenty of cities do without them. Instead of reducing them,
they should be eliminated and lot splitting requirements reduced.

Lots smaller than 5,000 sqft are currently illegal in Minneapolis but plenty have survived by being grandfathered or
through zoning variances.

| Built Form District | % below 5000 sqft |
|---------------------|-------------------|
| Core 50             |              10.0 |
| Corridor 3          |              21.2 |
| Corridor 4          |              28.0 |
| Corridor 6          |              23.9 |
| Interior 1          |              15.7 |
| Interior 2          |              21.1 |
| Interior 3          |              28.5 |
| Parks               |              15.9 |
| Production          |               9.3 |
| Transit 10          |              25.3 |
| Transit 15          |              18.6 |
| Transit 20          |              16.0 |
| Transit 30          |              22.8 |
| Transportation      |              14.4 |

{{< details summary="How i got this data" >}}
 Data from [Future land use and Built Form 2040](https://opendata.minneapolismn.gov/datasets/cityoflakes::future-land-use-and-built-form-2040/) on October 17th 2026.

 With the following sqlite query used to get the table above
```sqlite
.separator ","
.mode csv
.import Future_Land_Use_and_Built_Form_2040.csv landuse

.headers on
.mode markdown
SELECT
Built_Form AS "Built Form District",
ROUND(100.0 * SUM(CASE WHEN Acres * 43560 < 5000 THEN 1 ELSE 0 END)/ COUNT(Acres), 1)
AS "% below 5000 sqft"
FROM landuse
GROUP BY Built_Form
ORDER BY Built_Form;
```
{{< /details >}}

Zak Yudhishthu wrote a comprehensive article, [Minneapolis needs to reduce minimum lot sizes](https://streets.mn/2026/05/19/minneapolis-needs-to-reduce-minimum-lot-sizes/) on the various advantages of minimum lot reform.

## Eliminate setbacks

Setbacks are the minimum distance that a building must be from property lines.

A lack of setbacks is the most notable trait of traditional urban form. Buildings sitting side to side can still be
found on old American main streets and in historic cities like Philadelphia, New York City and Boston.

Setback requirements are intended to prevent the spread of fires, control crowding, and maintain access to public
utilities. Setbacks are a blunt tool for these goals, and better options exist like fire-resistant building materials or
running utilities in the public right-of-way. Worse, they leave American cities feeling hollow: buildings stay spaced
apart instead of meeting at the street, wasting valuable land.

Minneapolis already eliminated setbacks along its commercial corridors, expanding this to the whole city makes duplexes, triples and rowhomes far easier to build.

## Commercial zoning everywhere

Two years ago at a community engagement event for the [Northside Greenway](https://www.minneapolismn.gov/government/projects/northside-greenway-project/)
I overheard a Northside resident say "Why should we[North residents] care about a bike lane when what we really need are
coffee shops, ice-cream shops and restaurants like South Minneapolis".

This comment has stayed with me because I don't think enough is done to advocate for more commercial opportunities.

The largest reason North cannot have as many community amenities as South Minneapolis is because it's illegal.
[Countless businesses were destroyed to build highways in North Minneapolis](https://streets.mn/2024/02/14/how-freeway-construction-reshaped-two-neighborhoods/)
and what remained was mostly residential only. The thriving businesses that were supported by North were razed, and the few commercial lots
that remain demand large monopoly rents. Limiting commercial usage to only 4% of the city, drastically increases the
cost of starting a business.

Instead of walking to businesses located in their own community, people have to drive to the few commercial corridors.

Prior to the restrictive zoning codes adopted all throughout the U.S, it was common for business owners to start right
from home. A new restaurant could be built out of your first floor, or through a front yard addition. If you failed, you
could go back, buildings were built with this adaptive use in mind.

Currently in Japan, you will find single family homes where the first floor is a shop, or the basement is a gym.
First floors are turned into a book store, turned back to living rooms and once more turned to a flower shop. That dynamism
that is characteristic of urban life, has been allowed to flourish throughout the rest of the world and would be a big
step in improving small business opportunities in Minneapolis.

The Twin Cities still have a few grandfathered-in, front yard businesses. Catzen Coffee, in Saint Paul is located
between two single family homes. These front yard businesses were and should be the low-cost entry to starting a
business. Go to Catzen Coffee, look at how it integrates into its environment and imagine the opportunities if this
was legal again.

Making it legal is a first step, rules around what a "commercial property" looks like need to be simplified.
Currently our commercial corridors have requirements around frontage and where the commercial usage must be located,
what percentage must be commercial. These rules make it much harder to adapt current single-family homes to commercial
usage and back, in the way that was common in the U.S and is still common internationally. Don't impose a rule that
commercial must be on this floor, or take up this amount of space, let people make that choice. ADU(Accessory Dwelling
Units) could be adapted to allow housing non-family members and to allow commercial usage. Accessory Commercial Units,
can once more become a common way to start a business.

Reaching the Minneapolis 2040 goal of drastically reducing car trips, is not possible if we do not expand where
commercial usage is allowed. Nothing more can be done to decrease car trips for people who live away from commercial
corridors than to bring commercial usage into their neighborhood.

The zoning code already has mechanisms for controlling what type of businesses are allowed. This would expand light
commercial usage to the whole city. Bookstores, flower shops, restaurants, ice-cream shops, gyms, coffee shops,
grocery stores, barbershops are some of the light commercial usages that blend well into neighborhoods that I would like
to see expanded to the whole city.

John Pattison of Strong Towns wrote an
[article](https://archive.strongtowns.org/journal/2022/8/16/where-are-all-our-front-yard-businesses) on the type of
front yard businesses that he would love to see. Front yard businesses reform can't be mentioned without About
Here's [wonderful video](https://www.youtube.com/watch?v=wzBL85kTwwo) on the topic.

## Reduce zoning districts

Eliminating setbacks, minimum lot sizes and allowing commercial usage everywhere would make many of the Minneapolis 2040
districts similar. Combining districts makes the zoning code easier to understand, spreads out development and is much
more predictable.

### Land Use Districts

The current 15 land use districts are divided into 6 categories, Urban Neighborhood, Residential Mixed-Used, Commercial
Mixed-Use, Downtown, Production and Transportation. These are abbreviated with a number next to them, indicating
the intensity of use. UN1, UN2, UN3 are the three Urban Neighborhood districts and despite the numbers indicating
increasing intensity, they have nearly identical land use restrictions. Expanding commercial use would make these
distinctions no longer valid.

For the land use districts, expanding commercial usage to the whole city can be achieved by replacing UN1, UN2, UN3,
RM1, RM2 and RM3 with CM1, the Neighborhood Mixed-Use District. CM1 already includes appropriate land-use to ensure
small-scale neighborhood businesses. RM3 and some of the other districts have uses that aren't allowed in CM1, these
should be added to CM1 to avoid making these usages illegal. The SZ split zoning overlay district would be eliminated,
as it exists primarily to prevent the spread of commercial zoning. The TP Transitional parking overlay district should
be eliminated as well, we don't need to subsidize parking more. CM1 should have no restrictions on what a "commercial"
building looks like, to allow adaptive reuse of current single-family homes and to allow new developments to be made
with adaptive reuse in mind. You can see what uses are allowed in the Neighborhood Mixed-Use District(CM1) in page 14
through 18 of the [City of Minneapolis Land Use Handbook](https://www.minneapolismn.gov/media/-www-content-assets/documents/planning-and-zoning/Land-Use-Handbook.pdf)

Concerns over commercial use nuisances can be addressed through policy that directly addresses those nuisances instead
of outright banning those uses. Noise restrictions, operating hour restrictions and other such policies can be used
instead of banning uses outright.

{{< figure
	src="/images/minneapolis-2050-land-use.jpg"
	link="/images/minneapolis-2050-land-use.jpg"
	caption="Proposed Minneapolis 2050 land use"
	alt="Minneapolis 2050 Land use Map, similar to Minneapolis 2040 but CM1 replaces UN1, UN2, UN3, RM1, RM2 and RM3, eliminating exclusively residential zoning"
	width=1175
	height=1350
>}}

The University Area overlay district should be eliminated, it adds small requirements that are already addressed
elsewhere such as bicycle parking requirements. The Downtown Housing and Downtown parking overlay districts should be
eliminated, the expansion of downtown parking is better controlled by policies outside of Minneapolis 2050, such as
a land value tax. The Harmon area overlay district should be eliminated, it limits heights in downtown, one of the most
important parts of the city. The remaining overlay districts should remain but the restrictions should be reassessed to
make sure they aren't too restrictive.

The remaining use districts CM2, CM3, CM4, DT1, DT2, PR1, PR2 and TR1 are mostly fine. Combining CM2, CM3, CM4 could be
possible but CM3 and CM4 come with strict requirements that I wouldn't want to see expanded. DT1 and DT2 are in a
similar situation. PR1, PR2 and TR1 are perfectly fine.

### Built Form Districts

The built form districts are much more pedantic, there are FAR ratios, maximum heights, setbacks, maximum lot coverages,
maximum impervious surface requirements, lot dimension requirements.

A large goal for Minneapolis 2050 should be getting rid of redundant regulation and regulating for scale in a way that
is easy to understand.

Interior 1 and 2 should be replaced with Interior 3 and Corridor 3 replaced with Corridor 4 to reduce zoning districts.

Taking inspiration from [Cambridge, MA](https://www.cambridgema.gov/cdd/projects/zoning/multifamilyhousing): eliminate unit caps, FAR ratios, minimum lots, and regulate buildings [by the number of stories above grade](https://www.abettercambridge.org/multifamily_housing).

Minneapolis nearly doesn't have unit caps. Dwellings with more than four units are allowed everywhere except
UN1 and TR1. Eliminating unit caps can be achieved by merging "Single-, two or three-family dwelling" and
"Multiple-family dwelling, four units or more" land uses into simply "dwellings".

FAR ratios are a ratio between the area of the lot and the total floor area. For example, a FAR ratio of 1 would allow
a one-story building covering 100% of the lot as well as a two-story building covering 50% of the lot. Not only are FAR
ratios hard to understand and don't match people's intuitions about scale, they are redundant. Height restrictions
are a much better mechanism for controlling scale and match the intuitions that people have, no one has ever
complained about a new building having a FAR ratio of 3.0 instead of 2.0, but they have over a six story building
instead of a four.

To encourage infill, ADU restrictions should be eliminated. Allow selling and renting ADUs as well as commercial usage.
ADU's should fall under the same zoning restriction as the principal unit.

Allowing further lot division would enable the easy construction and financing of missing middle housing, such as
row-homes and multiplexes. Oregon's [Senate Bill 458](https://olis.oregonlegislature.gov/liz/2021R1/Measures/Overview/sb458) serves as good inspiration for this policy
and similarly would require state legislation. This legislation allows the splitting of missing middle housing into
separate lots, enabling them to be sold and owned individually. This eliminates HOA or condo requirements for new middle
housing.

Allow alley facing construction, and eliminate the limit of [one principal unit on a lot](https://library.municode.com/mn/minneapolis/codes/code_of_ordinances?nodeId=MICOOR_TIT20ZOCO_CH550DEST_ARTIILOCO_550.230LION1PRRESTPEZOLO).

Currently Interior 3 allows 2.5 stories for 1-2 unit dwellings while allowing 3 stories for other uses. Built use
districts for Minneapolis 2050 should have one single height maximum to make adaptive reuse easier.

Alongside eliminating minimum lot sizes and setbacks, this would leave maximum heights and maximum lot areas as the main
built form zoning tool for the city.

Maximum heights and maximum lot areas are by far the easiest zoning tools for people to understand, they match the
intuitions that people have over scale and don't penalize middle density construction.

The map looks nearly the same and the scale of neighborhoods is largely untouched compared to Minneapolis 2040 with the
policy that I've listed here. The policy would result in a wider variety of homes, thinner row-homes, small
multiplexes at scales that are already found in many neighborhoods and more options for infill.

{{< figure
	src="/images/minneapolis-2050-built-form.jpg"
	link="/images/minneapolis-2050-built-form.jpg"
	caption="Proposed Minneapolis 2050 built form"
	alt="Minneapolis 2050 built form map, similar to 2040 but Interior built districts are combined as well as Corridor 3 and Corridor 4."
	width=1175
	height=1350
>}}


## What candidates supported in the 2025 Minneapolis Housing Questionnaire

An important part of democratic accountability is holding politicians to the promises that they made.

For the 2025 elections, [Neighbors for More Neighbors](https://www.moreneighbors.org/) gave a questionnaire to running
candidates. Ward 4 and Ward 13 City Councilors did not answer the survey.

> Will you vote for zoning changes to allow local, low-impact small businesses (e.g. coffee shops, restaurants, corner stores, etc.) to be built in residential neighborhoods throughout our entire city?

Everyone who answered the survey answered yes.

> Will you vote to create an accessible catalog of free or low-cost, pre-approved home plans for the City of Minneapolis?

The mayor and all answering councilors except Pearll Warren and Elizabeth Shaffer answered yes. Pearl Warren abstained
due to wanting local talent to be prioritized as opposed to out-of-state developers dominating the catalog. Elizabeth
Shaffer abstained "I look forward to learning more about this issue."

> Will you vote to change city built-form restrictions so that new triplexes could be built if they stayed consistent with existing forms?

The mayor and all answering councilors except Elizabeth Shaffer and Jamison Whiting voted yes. Elizabeth Shaffer said
maybe and Jamison Whiting abstained due to not supporting the wholesale removal of restrictions across the city.

> Will you vote to change zoning restrictions to encourage the development of 3-bedroom units–in multi-unit buildings–for growing Minneapolis families?

The mayor and all answering councilors except Jamison Whiting said yes. Jamison Whiting abstained due to wanting an overlay
district to support this scale of development where it makes sense.

> Will you vote for zoning reforms in Minneapolis to support more homes on all land within a half-mile of major transit stops, including LRT, BRT, and ABRT lines?

The mayor and all answering council members except Michael Rainville and Jamison Whiting answered yes. Jamison Whiting
abstained due to needing clarification on major transit stops as well as wanting zoning changes to align with local
neighborhood context. Michael Rainville responded  "No We need to increase the heights allowed close to major transit corridors as well as increase condo ownership next to major transit corridors".

>  Will you support using city resources to establish locally-owned housing–sometimes referred to as social housing–that is permanently affordable, protected from private market forces, publicly owned, and under democratic governance by the tenants?

The mayor and all answering council members answered yes except Jamison Whiting. Jamison Whiting abstained due to not
being in favor of city ownership as the main model but did support community-based and nonprofit ownership.

The other questions don't fall into Minneapolis 2050 or are open ended. The [2025 Minneapolis Housing Questionnaire](https://www.moreneighbors.org/2025-minneapolis-housing-questionnaire/) has all the questions and answers.

## Making this a reality

The unintended consequences of our zoning code carry an enormous cost. Housing and neighborhood spaces that people would
make no fuss about are effectively outlawed by a web of overlapping tools. Meaningful reform requires a zoning code that
people can easily understand; we have to distill our zoning code to the absolute minimum that achieves the scale and use
that people want.

The policy I've shared here seeks to match the goals and values laid out in Minneapolis 2040; a city that increases
opportunities for all its residents, full of abundant, affordable housing and vibrant neighborhood amenities accessible without a car.

You can learn more about Minneapolis 2050 on the [city website](https://2050.minneapolismn.gov/). The city will start
developing the plan in 2027 and collecting feedback, with the plan finalizing in 2028. There are hundreds of
opportunities to express your vision and give elected officials feedback on what you would like to see in Minneapolis
2050. If you'd prefer to join a group advocating for Minneapolis 2050, [Neighbors for More Neighbors](https://www.moreneighbors.org/)
did wonderful work supporting Minneapolis 2040 and I have no doubt that they will continue that work for Minneapolis 2050.
