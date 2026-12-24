# Changelog
All notable changes will be documented in this file.

## v0.6 - In Development

### Highlights
 - Tech Rework
 - Expeditions
 - Isengard Flavor

### Tech Rework
 - Rebalanced tech effects
 - "Flavor" tech section removed
   - Previous "flavor" tech added as inventions for standard tech
 - Farming and Mining tech lines removed/combined into one
 - New tech lines added
   - Extraction (combination of Farming and Mining)
   - Trade
   - Administration
   - Entertainment
   - Herblore
   - Scholarship
 - Replaced tech schools to allow displaying organizations (Alliance of Dwarves and Men, White Council and other future mechanics)
 - Updated AI research choice weights
   - The AI *should* research stronger techs first (pop growth, research points, military tactics, etc)
   - The AI is more inclined to research techs that it needs for flavor
 - Unit rework
   - Existing units can now be recruited by any pop (not just accepted and primary pops)
   - Elite variants of unit types added (accepted and primary pops only)
   - OP monster/undead units added (accepted and primary pops only)
     - Only recruitable via scripted events or for select tags
 - Province Building Addition
   - Barracks: Supply Limit
   - Scriptorium: Research Points
   - Market Square: RGO Output
   - Public House: Pop Militancy Reduction
 - General/Admiral Recruitment
   - Recruitment events now come every 5 years, yielding 10 leaders of the associated type
   - Recruitable leaders improve with the Military Schools invention

### Expeditions
 - Unlocked with inventions in the Wilderness line
 - Palantirí discovery folded in
   - Reworked effects of Palantirí

### Isengard Flavor
 - Alliance of the Two Towers
   - Forces an alliance between Isengard and Mordor
     - Will be required to give tribute to Mordor
	 - May result in vassalization
	 - Ensures the protection of Mordor
	 - May be rejected or betrayed at the ire of Mordor
 - The choice of Orc Isengard or Man Isengard
   - Your choice will decide what exact flavor is available
 - "Alignment" of Dunland, Enedwaith, and other like-realms
 - Rework of the creation of the Uruk-hai
   - Creates Half Orcs and Goblin-men in addition to the Uruk-hai
   - Need to work through the consequences of bringing in Orcs from advisors
 - Formation of Urukdurbzagh, with a unique name and flag
 - Ruffians
 - Dealing with Rohan
   - Can choose to create a permanent alliance or pursue war

### Mechanics and Content
 - Various bugfixes and small additions
 - Many more navigable rivers added
   - Most land provinces that newly border the "sea" will be unable to build naval bases
   - River crossings denoted by "islands"
 - Added province selectors
   - Can be used to turn states into colonies
 - Added 2 constructable Misty Mountain tunnels between previously unconnected provinces:
   - Kosh-vor and Braighe Cuic
   - Moria and Mines of Methdras

### Graphics
 - Updated diplomacy screen to better work with 4 GPs (instead of 8)
   - Made "Show Great Power" entries longer to fill the space of missing GPs 5 - 8
   - Adjusted lower table to remove sorting and influence of GPs 5 - 8
   - Extended text box for realm status and organizations and made sizing adjustments to the right column accordingly

## [v0.5.1](https://github.com/The-Third-Age/TTA/releases/tag/v0.5.1) - 2025-05-11

### Highlights
 - Political Rework
 - Unit Models from CK2 by Trigori
 - Newspaper remodel
 - Ahistorical Barding Realm flavor

### Political Rework
 - Leaders become political parties
 - Ideologies stay as interest groups, but interest groups are much more specific than "High Nobility", "Low Nobility", etc...
   - Upper House renamed Council of the Realm
   - Interest Groups support reforms only when they are in power
 - Alignments Renamed and made a party reform
   - Good Alignment --> Anti-Sauron
   - Neutral Alignment --> Opportunistic
   - Evil Alignment --> Sauronite
 - Change Alignment cb removed
 - Reforms rebalanced
   - Reforms are always better the farther you go down
     - This is done because pops cannot support reforms in the reverse (i.e., if you have wealth voting, pops will never want landed voting, even if it makes sense for them to want it)
 - Government Type consolidation
   - Governments used only by 1 or 2 tags have been removed and replaced by the standard generic type
 - Old leader system (that replaced national value) replaced with heirloom system
 - Dynamic Traits removed
 - Added Pretender Rebels, removed many others
 - Trade and Tax Policy re-added (from vanilla)

### Mechanics/Content
 - More terrain descriptions and tweaks added
 - Some minor extra flavour
 - Myriad of bug fixes
 - New flags by SneakyDeer and Argelia4president
 - Unaccepted bureaucrats automatically demote into labourers

## [v0.5 Bearers of the Black Arrow](https://github.com/The-Third-Age/TTA-Victoria-2/releases/tag/v0.5) - 2024-12-23

### Highlights
 - Historical Barding Realm flavor
 - Map rework completed -- over 300 new provinces and many unique terrains (split between v0.4 and v0.5)
 - Plurality reworked into Popular Anxiety
 - Dynamic Localisation for select events
 - Province Wealth mechanic
 - Seasons and Weather mechanics
 - The ability to claim regions (through flavor), yielding reduced warscore cost, but no other benefits related to cores

### New Tags
 - In Eriador: House of the Wind, Windan Elves, Dourhands of Ered Luin, Emyn Beriad, Eagles of the Eerie, Girithlin, Henlan, Fonntir, Saerlann, Caladir, Enedbund, Dol Tinereb, Mirobel, Mount Gram, Skuthruga Clan, Kosh Clan, Snow Orcs of Angmar
 - In Rhovanion: Alanborg, Vidusborg, Sauthborg, Othlebed
 - In Rhûn: Gathod, Pris, Elgaer, Agasha, Utal, Gord, Narkad, Barak
 - In Upper Anduin Vale: Herimundi of the Vale
 - In Enedwaith: Angrast, Magur

### New Cultures
 - In Eriador: Dourhands, Blue Mountain Goblins, Siredain, Hollin-folk, Saerlanner, Shornbeard, Gram-goblin (replacing Angmar Orc), Fallohide, Harfoot, Stoor (all 3 hobbit cultures replacing the existing ones)
 - In Rohan: Marshmen (also in Gondor), Isenmen
 - In Rhovanion: Aivathiuda (replacing Ehwathrim), Anthar, Gadraught
 - In Upper Anduin Vale: Beiabarnae (Men of the Misty Mountains), Melburgi, Herimundi, Black Huorn

### Mechanics/Content
 - Diplomacy and Foreign Investment continent buttons actually work now
 - Many mountain passes added in the Angmar Mountains, Andrast Mountains, Grey Mountains, Ered Luin and Pinnon Rhûn
 - Tunnels added from Moria to Goblin Town
 - Railroading is starting to be fleshed out
 - Scripted Harondor colonization for Umbar, Haruzan, Chelkar and Mordor
 - Barding Realm flavor
 - Amov Clan and Rivermen minor flavor
 - Dynamic Localisation
 - Popular Anxiety (replacing Plurality)
 - Province Wealth (replacing Crime)
 - Seasons and Weather
 - Triggered modifiers removed, all replaced with standard country modifiers
 - Beginning of Economy Rework

### Graphics
 - Reworked Lindon, Ered Luin, Eriador, Angmar, Enedwaith, Upper Anduin Vale, Grey Mountains, Rhûn, Rohan and Rhovanion provinces
 - New terrain icons for Lindon, Ered Luin, Eriador, Angmar, Enedwaith, Upper Anduin Vale, Grey Mountains, Rhûn, Rohan, Rhovanion and Forodwaith
   - All province now have unique (or at least regional) terrain images -- no province has the default province images from vanilla
 - Most mountain ranges have been updated to be wasteland provinces
 - Updated major event look
 - "Major Decision" -- decision images can stretch across the entire decision block now
 - Updated country and province font to be the same (and be able to display special characters)
 - Updated country and major events to allow for more personalized images and backgrounds
   - This unfortunately does remove the ability to move these events. The team is working on getting movement back, but it doesn't seem possible at the moment

## [v0.4](https://github.com/The-Third-Age/TTA-Victoria-2/releases/tag/v0.4) - 20 Aug 2023

### New Tags
 - In Gondor: White Mountains Goblins, Dwarves of the White Mountains, Oathbreakers, Edhellond
 - In Eriador: Buckland, Spiders of Tol Fuin, Maur Tulhau
 - In Dale: Marsh-wights, Riverrun, Kaupaborg, Myrrborg, Naetheiaborg, Amov, Ravens of Erebor
 - Alatar's Realm

### Mechanics/Content
 - More Mordor, Gondor content - occupied Ithilien, Boromir & Faramir, building of Rammas Echor, river defences, Bar Iaru Dínen, Oathbreakers, Eärcaraxë, Minasdirath, College of the Spoken Word
 - Lots of Dale & Northmen content - reunification of the kingdom, reconstruction of Dale/Esgaroth, dragon gold, Thrush-Day, Attathrain, Mere's End boat-lift
 - Start of Isengard, Lothlorien, Stoor Hobbit, Rohan, Erebor content
 - Can now search for and find Lesser Rings, Palantiri, Entwives, Blue Wizards, and Silmarils for various bonuses. Palantir usage can give you powerful bonuses or madness
 - Arthedain formable
 - Eagles and Fellbeasts - Gas Attack reworked as Aerial Support
 - Bunch of new inventions
 - Wild Goblins framework for minorities to cause issues in realms
 - Shire Reckoning and Fourth Age (when applicable) date converters
 - Observer mode

### Graphics
 - Redone Mordor provinces and special terrains
 - Redone Harad provinces and special terrains
 - Redone Khand provinces and special terrains
 - Redone Eriador, Angmar, Dunland, Dale provinces
 - Redone sea provinces and colourmap
 - Technology pictures
 - Better RGO icons for melee gear, ranged gear, cut stone, administrative services
 - Event interface rework

## [v0.3](https://github.com/The-Third-Age/TTA-Victoria-2/releases/tag/v0.3) - 20 Aug 2022
### New Tags
 - In Eriador: Bombadil, Trollshaws, Barrowwights, Lossoth, Eglain, Ost in Edhil, Trollfells, Suduri, Metraith, Forondir, Nadior, Benglaras, Caranthal, Nidada, Eryn Vorn, Arthedain, Khazadbizar, Thorins Halls, Khagolabbad Faraku, Nogrod, Belegost, Old Sylvana, Harvaneth, Reunited Kingdom
 - In Enedwaith: Caru Luth, Draig Luth, Hebog Luth, Turch Luth, Uch Luth, Haerawreigion, Andrast, Algraig, Gwathirim
 - In Anduin Valley and the North: Annak Khurfu, Melburg, Framsburg, Radagast, the Eagles, Spiders of Mirkwood, Iron Hills, Lake-town, Barukkizdin, Snow Orcs, Lar Huz, Urukdurbzagh
 - In the east and south: Nurunkkhizdin, Shelob, Romenost

### Mechanics/Content
 - Lot's of Gondor content: Kin-strife, Andrast, Osgiliath, etc
 - Start of Isengard content
 - Start of Dunedain of the North / Arnor content
 - Arnor, Cardolan, and Reunited Kingdom formable
 - New population map with more detail pretty much everywhere
 - Added Trolls, Spiders, Eagles, Wights, Anduinmen

### Graphics
 - Redone Umbar provinces
 - Umbar special terrains
 - Reworked Misty Mountains
 - More technology pictures

## [v0.2](https://github.com/The-Third-Age/TTA-Victoria-2/releases/tag/v0.2) - 06 Sep 2021
### New Mechanics
 - Dynamic Leader traits
 - The Fellowship of the Ring
 - The One Ring
 - The War(s) of the Ring

### Content
 - Slave to you heart's desire! For a realm with some sort of slavery, different options can be set for what pops get enslaved when conquering land.
 - Add filler news: mainly memes

### Tweaks
 - Timber production has been increased
 - Rock/cut_stone production/good price has been changed for better balance
 - Some new artisan productions have been added for more interconnectivity of goods
 - External migration has been disabled unless enabled by a settings decision
 - Internal and colonial migration have been slightly increased
 - Shortened construction times for roads, castles and ports
 - Increased "High Quality Goods" MTTH (was spammy)
 - Slightly changed how many research points on are what pops

### Graphics
 - Army tech pictures added
 - Unit icons redone

## [v0.1](https://github.com/The-Third-Age/TTA-Victoria-2/releases/tag/v0.1) - 20 Aug 2021
 - Initial release
