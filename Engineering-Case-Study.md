# How a moving bot can still be stuck

[Project](https://github.com/Madd3st/crymp-client) · [C++ implementation](https://github.com/Madd3st/crymp-client/tree/013918872bfe250c9b1f3616e5ddd5286753a6d1/Code/CryGame/Bots) · [Server results](Status-and-Roadmap)

![Recorded XY route of bot 14 on Shore](https://raw.githubusercontent.com/Madd3st/crymp-client/master/.github/warsbots.svg)

**The problem.** A bot in a 15-player simulation kept swimming back to the same patch of shallow water. A local escape step could succeed and the next path could be valid, yet the bot made almost no progress towards the factory.

### Reconstructing the failure

The plot uses 409 server samples from the Shore run built at [d6c3fcb4](https://github.com/Madd3st/crymp-client/commit/d6c3fcb4), from 491.26 to 593.26 seconds. White marks the start and amber marks the end. The sum of horizontal distances between samples was 308.50 m. The displacement was just 2.15 m.

The [Python analyser](https://github.com/Madd3st/crymp-client/blob/013918872bfe250c9b1f3616e5ddd5286753a6d1/Tools/OfflineCheck/shore_episodes.py) checks consecutive samples from the same life for confinement inside a 10 m circle. It joins those intervals to the bot's orders, route queries and recovery attempts. In this example, seven exit attempts included three returns close to a previous start after reaching the local waypoint.

### Changing route selection

[ShoreExit](https://github.com/Madd3st/crymp-client/blob/013918872bfe250c9b1f3616e5ddd5286753a6d1/Code/CryGame/Bots/BotShoreExit.h) remembers the origin after a verified approach to the waypoint. If another exit starts within 3 m in the next 30 seconds for the same objective, [the path query](https://github.com/Madd3st/crymp-client/blob/013918872bfe250c9b1f3616e5ddd5286753a6d1/Code/CryGame/Bots/BotBrainNavigation.cpp) applies a temporary cost to that patch for this bot. A path through it remains available when necessary.

The [mesh regression tests](https://github.com/Madd3st/crymp-client/blob/013918872bfe250c9b1f3616e5ddd5286753a6d1/Tests/BotSubSwimTests.cpp) cover two shoreline locations, changing the order, cancellation and timeout. The first turn led away from the previous start in both tests. The three subsequent server windows did not exercise the retry, so physical escape remains unverified.

### A second failure at the team level

In the same archived run, the commander assigned a swimmer 296.1 m away to defend the prototype factory. The teammate 6.5 m from the destination was sent elsewhere. The previous order was a poor indicator of who had actually arrived.

The [planner](https://github.com/Madd3st/crymp-client/blob/013918872bfe250c9b1f3616e5ddd5286753a6d1/Code/CryGame/Bots/BotTeamOrders.h) now breaks ties between attacking teammates using the game's capture area. Existing live guards retain priority. In two later server windows, six out of six handovers selected a bot inside the area. This demonstrates the selection rule. Evaluating whether it helps the team win requires full matches.

[Read the regression test](https://github.com/Madd3st/crymp-client/blob/013918872bfe250c9b1f3616e5ddd5286753a6d1/Tests/test_bot_ps_respawn_caller.py) · [Inspect the CI run](https://github.com/Madd3st/crymp-client/actions/runs/50420116764)
