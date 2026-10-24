# Expert Mode

Expert Mode is an advanced scripting language for bots. It extends the basic bot syntax with variables, control flow, expressions, and more.

## Variables

Declare variables with `con`:
```
con my_var = 100
con name = "hello"
con pos = xyz(0, 0, 0)
```

## Constants and Counters

```
con counter = 0
addone counter       # increment by 1
minusone counter     # decrement by 1
reset counter        # reset to 0
```

## Timers

```
settimer my_timer
# ... commands ...
endtimer my_timer
```

## Control Flow

### If / Elif / Else
```
if <expression> {
    # commands
} elif <expression> {
    # commands
} else {
    # commands
}
```

### Loops
```
loop {
    # repeats forever
}

while <expression> {
    # repeats while true
}

until <expression> {
    # repeats until true
}

loop 5 times {
    # repeats 5 times
}
```

### Blocks and Calls
```
block my_function {
    # commands
}

call my_function
```

### Control
- `break` — Exit the current loop
- `return` — Return from a block

## Expressions

### Window Expressions
| Expression | Description |
|------------|-------------|
| `window_visible <path>` | True if UI window is visible |
| `window_disabled <path>` | True if UI window is disabled |
| `window_text <path>` | Gets window text content |

### Zone & Position
| Expression | Description |
|------------|-------------|
| `in_zone <zone>` | True if in the specified zone |
| `same_zone` | True if all selected clients are in the same zone |
| `same_xyz` | True if all selected clients are at the same position |
| `same_yaw` | True if all selected clients face the same direction |
| `in_range <distance>` | True if within distance of target |

### Combat
| Expression | Description |
|------------|-------------|
| `in_combat` | True if in combat |
| `has_dialogue` | True if a dialogue window is open |
| `duel_round` | Returns the current duel round number |

### Stats
| Expression | Description |
|------------|-------------|
| `health` / `max_health` | Current/max health |
| `mana` / `max_mana` | Current/max mana |
| `energy` / `max_energy` | Current/max energy |
| `gold` / `max_gold` | Current/max gold |
| `bagcount` / `max_bagcount` | Current/max bag slots used |
| `potioncount` / `max_potioncount` | Current/max potions |
| `playercount` | Number of players in the area |
| `account_level` | Account level |

Stat comparisons:
```
if health < 50% {
    usepotion
}

if bagcount > 90% {
    # bag is almost full
}
```

### Quest Tracking
| Expression | Description |
|------------|-------------|
| `tracking_quest` | The currently tracked quest name |
| `tracking_goal` | The current quest goal text |
| `same_quest` | True if all clients have the same quest |
| `quest_changed` | True if quest changed since last check |
| `goal_changed` | True if goal changed since last check |
| `zone_changed` | True if zone changed since last check |

### Other
| Expression | Description |
|------------|-------------|
| `loading` | True if client is loading |
| `has_quest` | True if client has an active quest |
| `item_dropped` | True if an item was dropped |

## Commands

Expert mode supports all basic [bot commands](Bots) plus:

| Command | Description |
|---------|-------------|
| `toggle_combat [on\|off]` | Turns auto combat on or off. With no argument it flips the current state |
| `toggle_dialogue [on\|off]` | Turns auto dialogue on or off. With no argument it flips the current state |
| `load_playstyle <file>` | Loads a playstyle from file |
| `autopet` | Triggers auto pet |
| `setdeck <name>` | Sets the active deck |
| `getdeck` | Gets the current deck name |
| `settimer <name>` | Starts a named timer |
| `endtimer <name>` | Stops a named timer |
| `set_yaw <degrees>` | Sets player facing direction |
| `nav <x> <y> <z>` | Navigates to coordinates via navmap |
| `select_friend <name>` | Selects a friend from the friend list |
| `set_goal <text>` | Sets a tracked goal for change detection |
| `set_quest <text>` | Sets a tracked quest for change detection |
| `set_zone <text>` | Sets a tracked zone for change detection |
| `restart_bot` | Restarts the bot from the beginning |
| `move_cursor <x> <y>` | Moves mouse cursor to position |
| `move_cursor_window <path>` | Moves mouse cursor to window element |

`toggle_combat` and `toggle_dialogue` use the same state as the Combat and Dialogue hotkeys, so you can still turn them off from the hotkey while a script is running. `toggle_combat on` does nothing if combat is already enabled, so it is safe to put at the top of a script. These toggles apply to all clients, regardless of any player selector.

```
toggle_dialogue on
toggle_combat on
# ... farming logic ...
toggle_combat off
```

## Player Selectors

```
p1 teleport quest          # single client
p1:p3 sleep 2              # range of clients
mass teleport quest         # all clients
mass except p1 sleep 2      # all except p1
p? waitforfree              # wildcard (any matching)
any_player in_combat        # true if any player matches
same_any in_zone "Commons"  # true if all same and any matches
```

## Parallel Execution

Use `&&` to run commands on multiple clients simultaneously:
```
p1 teleport quest && p2 teleport quest
```

## String Formatting

Use `{expression}` in strings:
```
log "Health is {health}"
log "Zone: {tracking_quest}"
```

## Comments

```
# This is a comment
teleport quest  # inline comment
```