If you would like to fetch global statistics about gamemodes (e.g, Bedwars' unique players) you would need to use the `Game` object.

To get one, you can use two methods:
1. (Recommended) Instantiate it directly: `new Game("BED");`
2. Instantiate through player stats: `new BED("RoccoDev").getParentGameStats();`

Once you get it, you can fetch the unique players with `.getUniquePlayers()` (Java) or `.uniquePlayers` (Kotlin).