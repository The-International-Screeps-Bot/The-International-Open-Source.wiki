**The International Screeps Bot** is segregated into two main managers, the internationalManager, in internationalManager.ts, and the roomManager, in roomManager.ts.

the roomManager in `roomManager.ts` handles all intra-room elements of the bot, such as creep actions, terminal selling and trading, power creeps, links, towers, traffic, room visuals, etc.

The internationalManager in `internationalManager.ts` handles all inter-room elements of the bot, such as setting configuration, start and end tick management, creep organization, construction site recording, map visuals, commands, and more.