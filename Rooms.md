A lot of data only applies to a particular room. In [[Avalot]], this data is split across several files. There was a plan to unify it, but it didn't happen in the end.

A room's data has three parts:
* PLACE*.AVD holds the background image. This was called SCREEN*.AVD in [[Avaricius]], and used a different and less efficient format, but it served the same purpose.
* CHUNK*.AVD holds animations. See [[Chunks]].
* ALSO*.AVD holds all other room data. See [[Also]].

In each case, the number in the filename is the ID number of the room. Each room has a symbolic constant representing this number. Because [[ROOMNUMS.INC is missing|Missing INCs]], not all the symbolic constants are known.

| Room number | Constant | Name | Notes |
| --- | ----------- | ---- | ---- |
| 1 | `r__Yours` | Arkata's and your room | Start room |
| 2 | `r__OutsideYours` | Outside your room. | |
| 3 | ? | A corridor in your castle. | |
| 5 | `r__EntranceHall` | Your hall. | |
| 7 | `r__MusicRoom` | The music room. | |
| 9 | `r__ArgentPub` | Outside the pub in Argent. | |
| 10 | ? | A country lane. | |
| 11 | `r__WiseWomans` | Outside the Wise Woman's cave. | |
| 12 | `r__Spludwicks` | Spludwick's room. | |
| 13 | `r__InsideAbbey` | Inside the Abbey. | |
| 14 | ? | Outside the Abbey. | |
| 15 | `r__AvvysGarden` | In front of your castle. | |
| 16 | `r__AylesOffice` | Ayles' office. | |
| 19 | `r__ArgentPub` | Inside the pub in Argent. | |
| 20 | `r__BrummieRoad` | A road in Birmingham. | |
| 21 | ? | Outside Wolf's Crag. | |
| 22 | ? | Entrance hall in du Lustie's | |
| 23 | `r__Lusties` | Baron du Lustie's room. | |
| 25 | `r__WestHall` | The Great Hall. (West end.) | |
| 26 | ? | East end of the Baron's hall. | |
| 27 | `r__Oubliette` | The oubliette. | |
| 28 | `r__Geidas` | Geida's room. | |
| 29 | `r__Catacombs` | In Baron du Lustie's maze. | |
| 40 | `r__Bridge` | On a bridge in Nottingham. | |
| 42 | `r__Robins` | Robin Hood's hideout. | |
| 46 | `r__OutsideNottsPub` | Outside the Dog and Duck | |
| 47 | `r__NottsPub` | The "Dog and Duck", Notts. | |
| 50 | `r__OutsideDucks` | Norwich market. | |
| 51 | `r__Ducks` | Dr. Duck's house. | |
| 70 | `r__OutsideCardiffCastle` | Outside Cardiff Castle. | |
| 71 | `r__InsideCardiffCastle` | Inside Cardiff Castle. | |
| 98 | ? |Net Profits...! | Boss key |
| 99 | `r__Map` | On the map. | |