# Overview
The Fall 2022 group focused solely on the Boston-Washington Megaregion. 

Our main goal was
to find data and filters that showed a clearly connected, clearly bounded BosWash megaregion,
from which we could apply these methodologies to other megaregions. QGIS was used to map
and filter the data. The findings are grouped into 3 categories: highway, freight, and census.

# Highway
The highway category focused on the US highway system and roadway-related transportation,
such as bus transit and methods of travel.

## Data
Highway data were found from the US Bureau of Transportation Statistics
(https://data-usdot.opendata.arcgis.com/search?tags=Roads,
https://koordinates.com/publisher/BTS/data/global/north-america/united-states/).

The most valuable dataset was the North American Roads set
(https://data-usdot.opendata.arcgis.com/datasets/usdot::north-american-roads/). This provided a
shapefile of all major roads represented as lines. The data were filterable by, among other
options: country, number of lanes, length, and speed limit. Number of lanes was an especially
useful filter, as this was used as a proxy for traffic flow over roads. Speed limit was discussed
and ultimately decided to be not useful, as there is minimal relation between speed limit and
megaregion connectedness or boundaries.

Another valuable dataset was the Means of Transportation to Work set
(https://data-usdot.opendata.arcgis.com/datasets/usdot::means-of-transportation-to-work/). This
shapefile provided polygonal shapes in the United States based on how people traversed to
work. The data is filterable by checking for percentages or total numbers of those who travel to
work via car, bus, walking, etc. Common modes of transportation to work, such as a connected
region where a large percentage of people use buses, could both bind a megaregion and show
connectedness.

Finally, the US Transit Stops dataset (https://koordinates.com/layer/22756-us-transit-stops/) was
useful in some maps. This data uses a point to represent each transit stop within the United
States, and is not meaningfully filterable. The main use of this data was to visualize clustering of
transit stops and recognization their interconnectedness between cities.

## Filters Used
Various combinations of filters and datasets were attempted. The most informative are
described below.

### North American Roads Dataset
QGIS Filter: "LANES" >= 6 AND "COUNTRY" = 2

Meaning: Major roads in the United States with at least 6 total lanes.

Map:

![page_2_img_1](img/page_2_img_1.png)

Results: The BosWash megaregion clearly stands out. The lines are connected throughout, and
fairly bounded within, with some extension to Portland, ME. However, the data does not clearly
show bounded edges, so additional work is required.

### Means of Transportation to Work Dataset
QGIS Filter: "HH_TC_P" > 1

Meaning: Areas where taxicabs make up at least 1% of total transportation to work

Map:

![page_2_img_3](img/page_2_img_3.png)

Results: There are islands of taxi-cab usage within urban areas with no clear continuity or
boundaries. This data must be used in combination with other filters to become meaningful.

QGIS Filter: "HH_TC_P" > 1 OR "HH_PT_P" > 5

Meaning: Areas where taxicabs make up at least 1% of total transportation to work, or
(inclusive) areas where public transportation makes up at least 5% of total transportation to
work

Map:

![page_3_img_1](img/page_3_img_1.png)

Results: This filter is much more connected, although Washington, DC and Boston appear to be
separate from the Philadelphia-New York metro area. Boundaries are also semi-clear here, with
some edges but a lot of outlying data.

QGIS Filter: "HH_BC_P" > 5 OR "HH_WL_P" > 10

Meaning: Areas where bicycling makes up at least 5% of total transportation to work, or
(inclusive) areas where walking makes up at least 10% of total transportation to work

Map:

![page_3_img_3](img/page_3_img_3.png)

Results: This filter did not provide any semblance of a megaregion, with regions scarce and
seemingly random. There is a slightly connected group in New York, but nothing notable.

US Transit Stops

QGIS Filter: None

Meaning: All transit stops within the US

Map:

![page_4_img_1](img/page_4_img_1.png)

Results: The datapoints are significantly bounded and continuous within the BosWash region,
with minimal outliers. However, with only single points to represent each stop, more data is
needed to show linkages. This is seen later in the Transit section.
Combined Layers

QGIS Filter: North American Roads Dataset Filter: "LANES" >= 6 AND "COUNTRY" = 2 (made
road lines slightly thicker for visibility)
&&& Means of Transportation to Work Dataset Filter: "HH_TC_P" > 1 OR "HH_PT_P" > 5

Meaning: Roads with at least 6 lanes in the US, and polygon areas where taxicabs make up at
least 1% of total transportation to work, or (inclusive) areas where public transportation makes
up at least 5% of total transportation to work

Map:

![page_4_img_3](img/page_4_img_3.png)

Results: Combining two previous filters provides a clearly connected BosWash region with more
edges than roads alone. However, there is still a lot of noise, and edges could be clearer.

QGIS Filter: North American Roads Dataset Filter: "LANES" >= 6 AND "COUNTRY" = 2 (made
road lines slightly thicker for visibility) &&& Means of Transportation to Work Dataset Filter:
"HH_TC_P" > 1 OR "HH_PT_P" > 5 &&& US Transit Stops No Filter

Meaning: Roads with at least 6 lanes in the US, polygon areas where taxicabs make up at least
1% of total transportation to work, or (inclusive) areas where public transportation makes up at
least 5% of total transportation to work, and US transit stops

Map:

![page_5_img_1](img/page_5_img_1.png)

Results: This combination of three filters shows a significantly connected and bounded
BosWash megaregion, with minimal noise, but some clutter from the mode of transportation to
work areas.

QGIS Filter: North American Roads Dataset Filter: "LANES" >= 6 AND "COUNTRY" = 2 (made
road lines slightly thicker for visibility) &&& US Transit Stops No Filter

Meaning: Roads with at least 6 lanes in the US and US transit stops

Map:

![page_5_img_3](img/page_5_img_3.png)

Results: Still shows a significantly connected and bounded BosWash megaregion with minimal
outliers, but reducing noise by eliminating mode of transportation to work data also slightly
reduced visible edges.

Other Filters
North American Roads Dataset filtered by speed limit was trialed in combination with various
other filters, but no positive impact was seen by the addition of this data.

## Summary
Trialing various road networks and transportation combinations produced some meaningful
maps where the Boston Washington Megaregion is clearly visible, connected, and bounded,
with varying degrees of edges. The most successful maps came from combining US roads with
6 lanes, US transit stops, and areas where a significant amount of people either walked or took
taxicabs to work.

Future work would involve taking these maps and producing a clearly defined, single polygon
region with exact edges, from which other datasets such as population can be layered and
calculated within the region.

# Transit
The transit category includes bus routes, rail routes, and subway routes, all of which may be
indicators of a nodally linked megaregion.

### Data
A complete transit route data set was found from
https://geodata.bts.gov/datasets/usdot::national-transit-map-routes/explore. This is filterable by:
- 0 = Tram, Streetcar, Light rail
- 1 = Subway, Metro
- 2 = Rail
- 3 = Bus
- 4 = Ferry
- 5 = Cable car
- 6 = Gondola, Suspended cable car

### Filters Used
QGIS: "route_type" = 3

Meaning: Bus routes

Map:

![page_7_img_1](img/page_7_img_1.png)

Results: Significant clustering and connection can be seen within individual cities, but there is
some disconnect between cities, and a lot of noise outside of the megaregion.

QGIS: “route_type” = 1

Meaning: Subway and Metro routes

Map:

![page_7_img_3](img/page_7_img_3.png)

Results: Very minimal data, no linkage

QGIS: “route_type” = 2

Meaning: Rail

Map:

![page_8_img_1](img/page_8_img_1.png)

Results: Rail connection is seen in the megaregion only, no outside noise, which is significant.
However, there are clear disconnects between Boston and New York, and Philadelphia and
Washington.

## Summary
The addition of transit routes adds needed linkages to our data, but there are still some flaws,
such as disconnects or noise. Looking at only rail routes provides a clear bound with no outside
noise that has not yet been visible, which is a significant advancement.

# Rail
The rail category looks specifically at rail road networks, both freight and passenger.

## Data
Shapefiles of Amtrak rails, American Rail Network rails, and the Freight Analysis Framework
Network were used.

## Filters Used
Amtrak Routes

No further filtering

Map:

![page_9_img_1](img/page_9_img_1.png)

Results: While the Amtrak routes do show a clear line from Boston to Washington, the lack of
other information makes it a bit difficult to make out much from this layer other than the fact that
the routes connect major population centers within the BosWash megaregion.

Freight Analysis Framework Network Nodes

Exits and entrances shown

Map:

![page_9_img_2](img/page_9_img_2.png)

Results: The freight analysis was not as helpful as originally imagined as the freight tended to
be distributed away from major cities and more around them. This could be because large
freight is better moved around in less busy roadways as the northeastern corridor may not have
the infrastructure to support both the large population and the large freight networks.

American Rail Network Lines

No further filtering

Map:
![page_9_img_3](img/page_9_img_3.png)

Results: The rail network lines were more helpful than the freight networks and showed a much
clearer picture of the important linkages between the cities through rail lines that may not
necessarily be freight lines. Visually there is a clear distinction of more densely packed rail lines
between Washington and Boston.

American Rail Network Nodes

No further filtering

Map:

![page_10_img_1](img/page_10_img_1.png)

Results: The rail network nodes are very similar to the rail network lines and shows the
increased concentration of transportation nodes in the BosWash area.

## Summary
Rail networks are shown to play an important role in megaregions, but specific filtering and
layering must be used.

# Freight
Freight was looked at closer as a sub-section of all rail.

## Data
The Freight Analysis Framework compiled by the Bureau of Transportation Statistics and
Federal Highway Administration was used. This measures intermodal freight movement
between regions and describes network links.
(https://data-usdot.opendata.arcgis.com/datasets/usdot::freight-analysis-framework-faf5-network-
links/about)

## Filters Used
Freight Analysis Framework Network Lines

QGIS: AB_Lanes >= 2 and BA_Lanes >= 2

Meaning: At least 2 lanes in each direction

Map:

![page_11_img_1](img/page_11_img_1.png)

Results: Lots of connections within megaregion, also lots of noise

QGIS: AB_Lanes >= 3 and BA_Lanes >= 3

Meaning: At least 3 lanes in each direction

Map:

![page_11_img_2](img/page_11_img_2.png)

Results: Less connections, less noise

## Summary
The freight sub-section of rail provided better insight into the movement of goods within and
outside of the megaregion, but does not define a megaregion alone.

# Census
Census data was also used as a possible factor of nodal linkages.

## Data
Data was collected from the U.S. Environmental Protection Agency (EPA) Smart Location Data
available as a geodatabase, then converted to shapefiles.

## Filters Used
Smart Location Data

Gross Population Density (people/acre) >= 2

Map:

![page_12_img_1](img/page_12_img_1.png)

Results: Population density shows clustering in the major cities, but does not clearly connect
and bound the megaregion.
Total Road Network Density >= 10

Map:

![page_12_img_2](img/page_12_img_2.png)

Results: Road density shows a clustered megaregion, but again less than ideal connections,
and lots of noise.

Jobs within 45 minutes auto travel time >= 20,000

Map:

![page_13_img_1](img/page_13_img_1.png)

Results: Jobs close in terms of auto travel time shows large clustering within the megaregion,
nearly fully connected (again with a separation in Boston), and clear bounds. This is a
significant filter.

Jobs within 45 minutes transit travel time >= 5,000

Map:

![page_13_img_2](img/page_13_img_2.png)

Results: Jobs close in terms of transit time reduces some of the previous noise, but also
reduces connectivity.

## Summary
The Census data provided significant indicators of the megaregion that were largely
independent of previous data points. A combination of this and other data may be best.

# Freight Analysis Continued 

(North American Rail Network Lines)

## Data
Pulled from the BTS website:
https://geodata.bts.gov/datasets/d83e85154a304da995837889cc4012e3_0/about

Filter: TRACKS > 1

![page_14_img_1](img/page_14_img_1.png)

- Does not show a good continuity within the interested regions. This is due to the fact that we are not specifying how long the tracks should be and only filtering it out by the amount of tracks and not the length along with it.
- However, we can try to restrict the parameters until we can find a single track route within the BosWash region. Then we can possibility try to find which railroad it is and then try to gauge more information by looking at the amount of people/goods traveling across that line.

Filter: TRACKS > 2

![page_15_img_1](img/page_15_img_1.png)

- This is the maximum number of tracks I can go to in order to find a single line representation however, there are several discontinuities and, therefore, it is not as helpful.
- Should show a single line from Boston to Washington like the Amtrak line however this layer does not have it. Indication towards a bad source of data.

Filter: TRACKS > 0

![page_15_img_3](img/page_15_img_3.png)

- This layer shows all the American Railroad tracks.
- As you can see, a better connectivity can be seen in the interested regions. However, it is just a combination of all the railroad tracks and it is not specific enough to qualify the BosWash region just based on the number tracks.
- Nevertheless, this gives a good indication at what parameters to use for future layering and filters

Filter: MILES > 0.5

![page_16_img_1](img/page_16_img_1.png)

- This is a layer with all the tracks that stretch for more than 0.5 miles. This is essentially the same map as the one with filter of TRACKS > 0, because the average length of tracks in the attribute table were ranging below 0.5 miles.
- However such a presence of tracks is exhibiting a physical infrastructure that connects various cities and metropolitan areas into a cohesive unit.

Filter: MILES < 2 and TRACKS > 0

![page_16_img_3](img/page_16_img_3.png)

- By filtering the layer by the length of the tracks while retaining the number of all the tracks, we can see that by constricting the length of the tracks there is a much more desirable layer exhibiting a consolidation of the tracks within the BosWash region.
- The further constriction of the length of the tracks definitely introduces that short rail lines may play an important role in the modes of transportation within these regions. Since they can provide efficient transport and even reduce the traffic congestion. Moreover the presence of shorter length of tracks indicate that there is a connectivity through the smaller regions (such as the suburban areas) to the metropolitan regions.
- And, we can definitely try to infer the economic aspect as well as a result of traffic flow from within the cities.

Filter: MILES > 0.5 and TRACKS > 0

![page_17_img_1](img/page_17_img_1.png)

- This is essentially the same layer as the ones where either MILES > 0.5 or TRACKS > 0.
- Exhibits a heavy flow of railroad lines throughout the BosWash region.

Filter: TIMEZONE = ‘E’ && “MILES” <=7 and “TRACKS” > 0

![page_17_img_3](img/page_17_img_3.png)
![page_17_img_5](img/page_17_img_5.png)

- This filter shows discontinuities around the BosWash region (with the interested regions being linked with each other).
- Shows a heavy population of railroad tracks within the BosWash regions.
- Densely populated linkages.

![page_18_img_1](img/page_18_img_1.png)

Constricting the boundaries:

Filter: FRADISTRCT = 1 (CT, MA, ME, NH, NJ, NY, RI, VT) OR FRADISTRCT = 2 (DC, DE,
MD, OH, PA, VA, WV) && MILES <=2 and TRACKS > 0

![page_18_img_2](img/page_18_img_2.png)

Filter: PASSNGR = 'B' OR PASSNGR = 'C' OR PASSNGR = 'R' OR PASSNGR = 'T' OR
PASSNGR = ‘A’ && FRADISTRCT = 1 (CT, MA, ME, NH, NJ, NY, RI, VT) OR FRADISTRCT = 2
(DC, DE, MD, OH, PA, VA, WV) && MILES <=2 and TRACKS > 0

![page_19_img_1](img/page_19_img_1.png)

- Pink linkages show rails that are used for commuting purposes via Amtrak and other rail
services.

Filter: (OBJECTID = 1 from "PASSNGR" LIKE 'A’)

![page_19_img_2](img/page_19_img_2.png)

- Amtrak route from Washington to Boston

![page_20_img_1](img/page_20_img_1.png)
![page_20_img_3](img/page_20_img_3.png)

- This is a superimposed map made by layering when TRACKS > 0 and MILES > 0.5.
- The pink nodes are the tracks that are greater than 0.5 miles.

# Helpful Resources
Code which can be used to manipulate the values in the attribute table using the python
console. This also generates the shape file of the layer which was the new layer obtained and
saves it in any destination on your laptop:

![page_21_img_1](img/page_21_img_1.png)
![page_21_img_2](img/page_21_img_2.png)

# Conclusions
A variety of filters and datasets were trialed, with some being more viable than others. Our best
findings can be characterized into three options:

Option A

Highway Oriented

Filters:
- Roads >= 6 lanes

![page_22_img_1](img/page_22_img_1.png)


- Bus transit routes

![page_22_img_3](img/page_22_img_3.png)

- Transit stops (possibly)

![page_22_img_2](img/page_22_img_2.png)

- Jobs within 45 minutes auto travel time >= 20,000

![page_23_img_1](img/page_23_img_1.png)

Option B

Rail Oriented

- North American Rail Network Lines (all the railroad networks in the US)

Filter: MILES < 2 and TRACKS > 0

![page_23_img_2](img/page_23_img_2.png)

Filter: FRADISTRCT = 1 (CT, MA, ME, NH, NJ, NY, RI, VT) OR FRADISTRCT = 2 (DC, DE,
MD, OH, PA, VA, WV) && MILES <=2 and TRACKS > 0

![page_24_img_1](img/page_24_img_1.png)

Filter: PASSNGR = 'B' OR PASSNGR = 'C' OR PASSNGR = 'R' OR PASSNGR = 'T' OR
PASSNGR = ‘A’ && FRADISTRCT = 1 (CT, MA, ME, NH, NJ, NY, RI, VT) OR FRADISTRCT = 2
(DC, DE, MD, OH, PA, VA, WV) && MILES <=2 and TRACKS > 0

![page_24_img_2](img/page_24_img_2.png)

Pink Vector: (FRADISTRCT = 1 or FRADISTRCT = 2) AND ("PASSNGR" LIKE 'C' or
"PASSNGR" LIKE 'B' or "PASSNGR" LIKE 'R')

![page_25_img_1](img/page_25_img_1.png)

Dark Blue/Black Vector: Pink Vector + "PASSNGR" LIKE 'A’ (OBJECTID = 1)

![page_25_img_2](img/page_25_img_2.png)

- BTS Data
Filter: Rail transit

![page_26_img_1](img/page_26_img_1.png)

Option C

Minimal Data Combination (a combination of road and rail in areas with hard to access data)

Filters:
- Roads >= 5 lanes
- Freight Lanes >= 2 in each direction
