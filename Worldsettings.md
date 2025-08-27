# World Settings

ThemeparkCore gives a world specific settings on start-up.
These settings can't be changed ingame, but you can change it
if you contact a SageMC-staffmember in Themeparks Discord.

This is the list of settings loaded on start-up:

      ## When your themepark server starts:
       - PVP is turned off
       - world.setDifficulty(Difficulty.PEACEFUL);
       - world.setGameRule(GameRule.ANNOUNCE_ADVANCEMENTS, false);
       - world.setGameRule(GameRule.COMMAND_BLOCK_OUTPUT, false);
       - world.setGameRule(GameRule.DO_DAYLIGHT_CYCLE, false);
       - world.setGameRule(GameRule.DISABLE_RAIDS, false);
       - world.setGameRule(GameRule.DO_FIRE_TICK, false);
       - world.setGameRule(GameRule.DO_MOB_SPAWNING, false);
       - world.setGameRule(GameRule.DO_ENTITY_DROPS, false);
       - world.setGameRule(GameRule.DO_WEATHER_CYCLE, false);
       - world.setGameRule(GameRule.KEEP_INVENTORY, true);
       - world.setTime(6000);

      ## When the player joins:
       - player.setInvulnerable(true);
       - player.setHealth(20);
       - player.setFoodLevel(20);

      ## When your themepark server stops
       - Destroyall trains
       - Killall minecarts

      ## entity-tracking-range:
         players: 48
         animals: 48
         monsters: 48
         misc: 128
         display: 128
         other: 128

The world has been protected against breaking blocks.
To allow a player to build in your themepark, the permission is:

- tpc.builder