## CommandUsageEvent
Allows to retrieve the events when a command from RoyaleMultiWorlds is executed. This event may look different as it acts as a bridge for the internal event.

```
	@EventHandler
	public void onCommandUsage(CommandUsageEvent e) {
		if (e.getCommand().getId().equals("info") && e.getCommand().getParent().getId().equals("worlds")) {
			e.setCancelled(true);
			// Why not, don't allow users to use the info command in any circumstance.
		}
	}
```

## WorldImportEvent
Allows to retrieve the events when a world is being imported through the web interface. This includes the world related to the uploaded world, which is generated as a data, but not created as a Bukkit world, and the folder related to the world being imported which is located in the server.

```
	@EventHandler
	public void onCommandUsage(WorldImportEvent<IWorld> e) {
		if (e.getWorld().getOwnerName().equals("foobar")) {
			e.setCancelled(true);
			// Do not allow 'foobar' to be able to import a world.
		}
	}
```