+++
title = 'The most important policies for Minneapolis 2050'
description = 'Minneapolis 2050 should eliminate minimum lot sizes and setback rules while expanding neighborhood commercial uses.'
date = 2026-12-02
tags = ['urbanism']
ogimage = 'images/minneapolis-2050-land-use.png'
+++

## What is Minneapolis 2050

Every decade cities, counties and townships in the Met Council are required to prepare comprehensive plans covering
growth and development. These plans cover topics like land use, build forms, energy, sewage, street design and other
policy important to growth and development.

The city of Minneapolis is currently in the process of collecting community feedback and developing [Minneapolis
2050](https://2050.minneapolismn.gov),
the city's comprehensive plan that will go into effect on January 1st, 2030 guiding the next 20 years of growth.

The last comprehensive plan by the city [Minneapolis 2040](https://minneapolis2040.com/), made national headlines for
ending single-family zoning by allowing duplexes and triplexes to be built in all residential areas, as well as being
one of the first cities in the U.S to end parking minimums.


## Urban Planning in Minneapolis

Urban planning in Minneapolis is controlled by three forms of regulation. Building codes, built form and land use districts.

Building codes place requirements on the types of materials that can be utilized for a building, fire and energy
efficiency requirements, accessibility and other regulations on buildings. Building code reform such as
[single-staircase
reform](https://www.moreneighbors.org/news-stories/2024/08/08/how-minnesota-is-legalizing-point-access-blocks) is
important but will not be covered here, as it's not covered by local plans like Minneapolis 2050 and requires state
legislation. The state building code is available at [2020 Minnesota State Building
Codes](https://www.dli.mn.gov/business/codes-and-laws/2020-minnesota-state-building-codes).

Built form regulations controls the scale and placement of buildings, these are regulated through width and height requirements,
setbacks, floor area ratios and lot sizes. The city currently has 13 built form districts which allow different types
of buildings and sizes throughout the city. For example Interior 1 allows 4+ unit dwellings on lots larger than 9,000
sqft while Interior 2 allows them on lots larger than 7,500 sqft.  The current built form districts are covered in the [City of Minneapolis Built Form Overlay District Handbook](https://www.minneapolismn.gov/media/-www-content-assets/documents/planning-and-zoning/Built-Form-Districts-Handbook.pdf).

Land use districts regulate the types of allowed land use throughout the city, where people can live, shop and other
land use questions. The Minneapolis land use map splits the city into 15 distinct use districts. Allowed usages are
further split into "by-right" and conditionally allowed. For example currently A Single-, two- or three-family dwelling
can be built in a UN1 zoning district, a restaurant or grocery store cannot. The current land use districts are
covered in the [City of Minneapolis Land Use
Handbook](https://www.minneapolismn.gov/media/-www-content-assets/documents/planning-and-zoning/Land-Use-Handbook.pdf).

{{< figure
	src="/images/land_use_built_form_side_by_side.jpg"
	link="/images/land_use_built_form_side_by_side.jpg"
	caption="Current land use map on the left and build form map on the right"
	alt="A side by side of the land use map and built form map."
	width=2250
	height=1350
>}}

The policies that follow, I chose because they are good continuations of the work done in Minneapolis 2040, do not
require federal or state legislation and are easy to implement.

## Eliminate minimum lot sizes

Minimum lot sizes specify the smallest parcel of land that can be developed for a particular type of housing.

Larger lot sizes lead to higher property cost, more sprawl and limit the type of housing that can be built.
Eliminating these requirements would allow a wider variety of housing to be built and is an easy lever that the city can
pull to reduce the cost of housing.

This type of reform has already happened across the river, St. Paul reduced its minimum lot sizes to 1,000 or 1,500 sqft
depending on the neighborhood from a previous 5,000 sqft. This policy is relatively new in St. Paul but Houston which
has had low 1,400 sqft lots for two decades has built [tens of thousands of low cost
homes](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3659870).

Minimum lot sizes aren't a good mechanism for regulating for scale and plenty of cities do well without them, instead of
reducing them we should eliminate them.  Lot splitting must be expanded to allow larger lots to be split.

Despite smaller lots being illegal, plenty have survived by being grandfathered or through a zoning variance.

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

Zak Yudhishthu wrote a comprehensive article, [Minneapolis needs to reduce minimum lot sizes](https://streets.mn/2026/05/19/minneapolis-needs-to-reduce-minimum-lot-sizes/) on all the various advantages of minimum lot reform.


## Eliminate setbacks

Setbacks are the minimum distance that a structure must be from property lines or the street.

The lack of setbacks is one of the most notable traits of traditional city form, buildings sitting side to side can be
found in old American main streets, any historic city internationally and in the American cities that have kept much of
their historic form such as Philadelphia, New York City and Boston.

Setback requirements are used to prevent the spread of fires, preventing crowding, and maintaining access to public
utilities. Setbacks aren't a good mechanism for these aims and other much better mechanism are available, such as
building material requirements for fire prevention or placing utilities in the public right-of-way. Setbacks contribute
to the empty feeling that a lot of American cities have compared to their international counterparts, as a lot of the
land is left unused.

Minneapolis currently requires no setbacks in its commercial corridors. Eliminating setbacks everywhere complements
smaller lots and makes duplexes, triplexes and row homes much more viable to construct.

## Commercial zoning everywhere

Two years ago at a community engagement event for the [Northside Greenway](https://www.minneapolismn.gov/government/projects/northside-greenway-project/)
I overheard a Northside resident say "Why should we[North residents] care about a bike lane when what we really need are
coffee shops, ice-cream shops and restaurants like South Minneapolis".

This comment has stayed with me because I don't think we do enough in advocating for more commercial opportunities
when we talk about zoning.

One of the largest reasons North cannot have as many community amenities as South Minneapolis is because it's illegal.
[Countless businesses were destroyed to build
highways in North Minneapolis](https://streets.mn/2024/02/14/how-freeway-construction-reshaped-two-neighborhoods/) and what remained was
largely residential only. The thriving businesses that were supported by North were razed, and the few commercial lots
that remain demand large monopoly rents. Limiting commercial usage to only 4% of the city, drastically increases the
cost of starting a business.

Restricted commercial zoning requires people to go to the few commercial corridors, largely by car to run their errands
and shop, instead of having them located inside their own neighborhoods.

Prior to the restrictive zoning codes adopted all throughout the U.S, it was  common for  business owners to start
their business right from their homes. A new restaurant would be tried by building a front yard addition, or by
converting your first floor to a restaurant. If you failed, all you had to do was convert it back, with many homes built
with this in mind. In Main Streets all throughout the country you can still see the housing on top of all the businesses
where aspiring business owners would sleep.

Currently in Japan, you will find single family homes where the first floor is a shop, or the basement is a gym.
First floors are turned into a book store, turned back to living rooms and once more turned to a flower shop. That dynamism
that is characteristic of city life, has been allowed to flourish throughout the rest of the world and would be a large
step in improving small business opportunities in Minneapolis.

The Twin Cities still has grandfathered in front yard businesses. Catzen Coffee, in Saint Paul is located between two
single family homes. These front yard businesses were and should be the low-cost entry to starting a business that make
living in a city wonderful. I recommend everyone go to Catzen Coffee and look at it from the outside, look at how it
integrates into its environment and imagine the opportunities we could make possible if building this again was legal.

Making it legal is a first step, rules around what a "commercial property" looks like need to be simplified.
Currently our commercial corridors have requirements around frontage and where the commercial usage must be located,
what percentage must be commercial. These rules make it much harder to adapt current single-family homes to commercial
usage and back, in the way that was common in the U.S and is still common internationally. Don't impose a rule that
commercial must be on this floor, or take up this amount of space, let people make that choice. We could expand
ADU(Accesory Dwelling Units) which currently only allow housing a family member, to allow housing anyone and to allow
commercial usage. Accessory Commercial Units, small additions to homes were a common way to start a business.

Reaching the Minneapolis 2040 goal of drastically reducing car trips, is not possible if we do not expand where
commercial usage is allowed. Nothing more can be done to decrease car trips for people who live away from commercial
corridors than to bring commercial usage into their neighborhood.

The zoning code already has mechanisms for controlling what type of businesses are allowed. This would expand light
commercial usage to the whole city. Bookstores, flower shops, restaurants, ice-cream shops, basement gyms, coffee shops,
grocery stores, barbershops are some of the light commercial usages that blend well into neighborhoods that I would like
to see expanded to the whole city.

John Pattison of Strong Towns wrote an
[article](https://archive.strongtowns.org/journal/2022/8/16/where-are-all-our-front-yard-businesses) on the type of
front yard businesses that he would love to see. Front yard businesses reform can't be mentioned without About
Here's [wonderful video](https://www.youtube.com/watch?v=wzBL85kTwwo) on the topic.

## Reduce zoning districts

Eliminating setbacks, minimum lot sizes and allowing commercial usage everywhere would make a lot of the Minneapolis 2040
districts similar. Combing districts makes the zoning code easier to understand, spreads out development and is much
more predictable.

The current 15 land use districts are divided into 6 categories, Urban Neighborhood, Residential Mixed-Used, Commercial
Mixed-Use, Downtown, Production and Transportation Zoning. These are abbreviated with a number next to them, indicating
the intensity of use. UN1, UN2, UN3 are the three Urban Neighborhood districts and despite the numbers indicating
increasing intensity, they have nearly identical land use restrictions. Expanding commercial use would make these
distinctions no longer valid.

For the land use districts, expanding commercial usage to the whole city can be achieved by replacing UN1, UN2, UN3, RM1,
RM2 and RM3 with CM1, the Neighborhood Mixed-Use District. CM1 already includes appropriate land-use to ensure
small-scale neighborhood businesses. CM1 should be amended to avoid downzoning any current usage, RM3 and some of the
other districts have usage that isn't in CM1, this should be added to CM1 to avoid making these usages illegal. The SZ
split zoning overlay district would be eliminated, as it exists primarily to prevent the spread of commercial zoning.
The TP Transitional parking overlay district should be eliminated as well, we don't need to subsidize parking more.
CM1 should have no restrictions on what a "commercial" building looks like, to allow adaptive reuse of current
single-family homes and to allow new developments to be made with adaptive reuse in mind.  The [City of Minneapolis Land
Use
Handbook](https://www.minneapolismn.gov/media/-www-content-assets/documents/planning-and-zoning/Land-Use-Handbook.pdf)
has a couple tables at the end that list the allowed uses in the Neighborhood Mixed-Use District(CM1).

{{< figure
	src="/images/minneapolis-2050-land-use.jpg"
	link="/images/minneapolis-2050-land-use.jpg"
	caption="Proposed Minneapolis 2050 land use"
	alt="Minneapolis 2050 Land use Map, similar to 2040 but CM1 replaces UN1, UN2, UN3, RM1 and RM2"
	width=1175
	height=1350
>}}

The University Area overlay district should be eliminated, it adds small requirements that are already addressed
elsewhere such as bicycle parking requirements. Downtown Housing and Downtown parking overlay districts should be
eliminated, the expansion of downtown parking is better controlled by other policy outside of Minneapolis 2050, such as
a land value tax. The Harmon area overlay district should be eliminated, it limits heights in downtown, one of the most
important parts of the city. The remaining overlay districts should remain but the restrictions should be reassessed to
make sure they aren't too restrictive.

The remaining use districts CM2, CM3, CM4, DT1, DT2, PR1, PR2 and TR1 are mostly fine. Combining CM2, CM3, CM4 could be
possible but CM3 and CM4 come with strict requirements that I wouldn't want to see expanded. DT1 and DT2 are in a
similar situation. PR1, PR2 and TR1 are perfectly fine.

The built form districts are much more pedantic, the distinctions between them are kinda minor but involve a bunch of
numbers being slightly different. Many of these should be combined but coming up with all the correct numbers is quite
cumbersome. Interior 1 and 2 can be replaced by Interior 3, Corridor 3 can be replaced by Corridor 4.

I'm not as satisfied with these built form changes as I am with the land use changes. Minneapolis 2050 built form
districts should generally try to reduce the amount of districts and the amount of details. Currently Interior 3 allows
2.5 stories  for 1-2 unit dwellings while allowing 3 stories for all other uses, combing this into a single maximum
height would be great.

The remaining districts are mostly fine but could be further combined to upzone transit corridors and downtown.

{{< figure
	src="/images/minneapolis-2050-built-form.jpg"
	link="/images/minneapolis-2050-built-form.png"
	caption="Proposed Minneapolis 2050 built form"
	alt="Minneapolis 2050 built form map, similar to 2040 but Interior built districts are combined"
	width=1175
	height=1350
>}}


## What candidates supported in the 2025 Minneapolis Housing Questionnaire

An important part of democratic accountability is holding politicians to the promises that they made.

For the 2025 elections, [Neighbors for More Neighbors](https://www.moreneighbors.org/) gave a questionnaire to running
candidates. Ward 4 and Ward 13 City Councilors did not answer the survey.

> Will you vote for zoning changes to allow local, low-impact small businesses (e.g. coffee shops, restaurants, corner stores, etc.) to be built in residential neighborhoods throughout our entire city?

Every candidate on City Council that answered the survey and the mayor answered yes.

> Will you vote to create an accessible catalog of free or low-cost, pre-approved home plans for the City of Minneapolis?

The mayor and all answering councilors except Pearll Warren and Elizabeth Shaffer answered yes. Pearl Warren abstained
due to wanting local talent to be be prioritized as opposed to out-of-state developers dominating the catalog. Elizabeth
Shaffer abstained "I look forward to learning more about this issue."

> Will you vote to change city built-form restrictions so that new triplexes could be built if they stayed consistent with existing forms?

The mayor and all answering councilors except Elizabeth Shaffer and Jamison Whiting voted yes. Elizabeth Shaffer said
maybe and Jamison Whiting abstained due to not supporting the restriction beings removed wholesale across the city.

> Will you vote to change zoning restrictions to encourage the development of 3-bedroom units–in multi-unit buildings–for growing Minneapolis families?

The mayor and all answering councilors except Jamison Whiting said yes. Jamison Whiting abstained due to wanting overlay
district to support scale of development where it makes sense.

> Will you vote for zoning reforms in Minneapolis to support more homes on all land within a half-mile of major transit stops, including LRT, BRT, and ABRT lines?

The Mayor and all answering council members except Michael Rainville and Jamison Whiting answered yes. Jamison Whiting
abstained due to needing clarification on major transit stops as well as wanting zoning changes to align with local
neighborhood context. Michael Rainville's responded no but his answer seems to be a yes, "No We need to increase the
heights allowed close to major transit corridors as well as increase condo ownership next to major transit corridors".

>  Will you support using city resources to establish locally-owned housing–sometimes referred to as social housing–that is permanently affordable, protected from private market forces, publicly owned, and under democratic governance by the tenants?

The mayor and all answering council members answered yes except Jamison Whiting. Jamison Whiting abstained due to not
being in favor of city ownership as the main model but did support community-based and nonprofit ownership.

The other questions don't fall into Minneapolis 2050 or are open ended. [2025 Minneapolis Housing Questionnaire](https://www.moreneighbors.org/2025-minneapolis-housing-questionnaire/) has all the questions and answers.
