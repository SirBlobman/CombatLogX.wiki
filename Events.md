# CombatLogX Events (Beta)
You can find all of these events in the following package: `com.SirBlobman.combatlogx.event`

## PlayerCombatTimerChangeEvent 
- This event is fired for every second of a player's combat timer

Example Usage:
```java
// Send a message for every second of the timer
@EventHandler
public void onCombatTimerChange(PlayerCombatTimerChangeEvent e) {
    Player player = e.getPlayer();
    int timeLeft = e.getSecondsLeft();
    player.sendMessage("You have " + timeLeft + " seconds left in combat.");
}
```

## PlayerPreTagEvent
- This event is fired just before a player is tagged
- If this event is cancelled, the player will not get tagged

Example Usage:
```java
// Prevent All Tags from Players
@EventHandler
public void beforeTag(PlayerPreTagEvent e) {
    Player player = e.getPlayer();
    TagType tagType = e.getTaggedBy();
    if(tagType == TagType.PLAYER) {
        e.setCancelled(true);
    }
}
```
TagReason: `ATTACKED, ATTACKER, UNKNOWN`
TagType: `PLAYER, MOB, UNKNOWN`

## PlayerTagEvent
- This event is fired after a player gets tagged into combat
- This event cannot be cancelled, use `PlayerPreTagEvent` instead

Example Usage:
```java
// Tell a player they were tagged
@EventHandler
public void onTag(PlayerTagEvent e) {
    Player player = e.getPlayer();
    player.sendMessage("You are now in combat");
}
```

## PlayerPunishEvent
- This event is fired before a player gets punished by CombatLogX
- If you cancel this event, the player will not get punished

Example Usage:
```java
// Don't Punish SirBlobman
@EventHandler
public void beforePunish(PlayerPunishEvent e) {
    Player player = e.getPlayer();
    String playerName = player.getName();
    if(playerName.equals("SirBlobman")) e.setCancelled(true);
}
```

PunishReason: `DISCONNECTED, KICKED, UNKNOWN`

## PlayerUntagEvent
- This event fires whenever a player is removed from combat
- This includes expiration and disconnecting

Example Usage:
```java
// Send a nice message to players who waited patiently
@EventHandler
public void onUntag(PlayerUntagEvent e) {
    Player player = e.getPlayer();
    UntagReason untagReason = e.getUntagReason();
    if(untagReason == UntagReason.EXPIRE) {
        player.sendMessage("Good job, you waited until the timer ended.");
    }
}
```

UntagReason: `EXPIRE, EXPIRE_ENEMY_DEATH, QUIT, KICK`

