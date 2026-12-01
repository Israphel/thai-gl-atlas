# Thai GL Atlas

An interactive map of Thai GL (girls' love) series: who starred in what, which pairs keep working together, and when and where each series aired.

Live site: https://israphel.github.io/thai-gl-atlas/

## Views

- **Ship map**: actresses as nodes, with a line for every pair that led a series together. Thicker lines mean more series together.
- **Series web**: series linked to their leads, with an optional layer for networks and streaming platforms.
- **Timeline**: series grouped by year, with score, cast and network.
- **Ship ranking**: every pair ranked by number of series together.

Filters for year range, network and free-text search apply to every view. Clicking a node, ship or series opens its details, with a link to MyDramaList.

## Data

- Source: the MyDramaList list "Thai GL Shows" (51 titles), read on 01/12/2026, plus *Roller Coaster* (2025), added by hand.
- Only leads tagged "Main Role" are included. Year is the first airing year.
- MyDramaList does not list production companies, so each series is linked to its broadcaster or streaming platform instead.
- A ship is a lead pair from a two-lead series. Girl Rules has three hand-set pairs. Runaway, Third Person and Shades have no ships.
- Ship names use the fandom name where one is known (FreenBecky, EngLot, LingOrm, MilkLove, NamtanFilm) and otherwise join the two first names.
- Older titles outside that list, such as *Yes or No* (2010), are not included yet.

## Run it locally

It is one static file with no build step.

```sh
open index.html
```

d3 and the fonts load from CDNs, so you need a network connection.

## Credits

Cast, years, networks and scores come from [MyDramaList](https://mydramalist.com). This is a fan project and is not affiliated with MyDramaList or any of the productions listed.
