### Checking if a Player is in combat: 
`CombatUtil.isInCombat(player);`

### Checking if a Player has an enemy:
`CombatUtil.hasEnemy(player);`

### Getting the entity that tagged the player:
This can return `null` so make sure to check if they have an enemy first.

`LivingEntity le = CombatUtil.getEnemy(player);`