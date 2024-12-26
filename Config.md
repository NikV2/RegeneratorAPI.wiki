```yaml
# +----------------------------------------------------------------------------------------------+
# |                                                                                              |
# |                                           Regenerator                                        |
# |                                                                                              |
# |                               Discord: https://discord.gg/m7j2Y9H                            |
# |                                                                                              |
# |                                           Author: Nik                                        |
# |                                                                                              |
# +----------------------------------------------------------------------------------------------+
# Plugin Settings
settings:

  # How often should we save the cache and clear invalid player cache? (In minutes)
  cache_interval: 20

# World Settings
# The world below is an example, if you have a world that you want to regenerate certain blocks on
# Feel free to add it below by using the example's format!
worlds:
  example_world:
    replant_sapling: true
    list:
      - COAL_ORE
      - DEEPSLATE_COAL_ORE
      - IRON_ORE
      - DEEPSLATE_IRON_ORE
      - COPPER_ORE
      - DEEPSLATE_COPPER_ORE
      - GOLD_ORE
      - DEEPSLATE_GOLD_ORE
      - REDSTONE_ORE
      - DEEPSLATE_REDSTONE_ORE
      - EMERALD_ORE
      - DEEPSLATE_EMERALD_ORE
      - LAPIS_ORE
      - DEEPSLATE_LAPIS_ORE
      - DIAMOND_ORE
      - DEEPSLATE_DIAMOND_ORE
      - NETHER_GOLD_ORE
      - NETHER_QUARTZ_ORE
      - HEAVY_CORE

# Region Settings
# In this section any regions that you set in-game will show up here
regions: ''

# Regeneration Settings
regeneration_settings:

  # How often should we process the queued chunks? (In minutes)
  # NOTE: The minimum allowed value is 15 minutes, You can not set this to a lower value to avoid issues.
  interval: 15

  # How many chunks should be regenerated at the same time?
  # Feel free to lower this to improve perfomance, and make it higher if u want faster regeneration
  chunk_amount: 3

  # The maximum chunks allowed to enter the queue
  # It's generally recommended to keep a fairly low limit to avoid massive data processing
  max_chunks: 100

  # The effect to show at the regenerated block's location
  # For a full list of effects, make sure to check https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Effect.html
  # If you wish to disable this, simply leave it empty
  block_regenerate_effect: ENDER_SIGNAL

  # The time between sapling replants (In minutes)
  # It's generally recommended to keep a fairly high value to avoid sapling duplication
  # When a sapling is replanted it gets added to the cache, while it exists there even if the player breaks it it will not be replanted
  # Unless this configured amount of minutes have passed
  sapling_replant_time: 5

  # Should the block handler ignore exploded blocks?
  ignore_exploded_blocks: false

  # Should the block handler ignore placed and broken blocks by players on creative mode?
  # Enabling this will allow you or your staff to be able to place or break regeneration blocks
  # Without preventing the action or adding them to the regeneration queue
  ignore_creative_block_handling: true

  # Should block placements that match the regeneration ones be cancelled?
  # It's recommended to keep this enabled to avoid duping
  cancel_regeneration_block_placements: true

  # Should unloaded queued chunks be loaded so the regeneration process can continue?
  # NOTE: If this option is disabled, Unloaded chunks will be skipped and removed from the queue, However enabling this may impact perfomance
  load_unloaded_chunks: false

  # Should suffocation damage be cancelled inside queued chunks?
  # This can help prevent players suffocating in cases where regeneration occurs and the player is inside the chunk
  cancel_suffocation_inside_queued_chunks: true

# Compatibility Settings
# Current hooks: GriefPrevention, TownyAdvanced, PlaceHolderAPI
compatibility_settings:

  # Sets the format of the remaining time, This is for PlaceHolderAPI
  reset_format: '%minutes% minutes %seconds% seconds'

  # Should we not regenerate broken blocks inside claimed areas?
  ignore_claimed_areas: false

```