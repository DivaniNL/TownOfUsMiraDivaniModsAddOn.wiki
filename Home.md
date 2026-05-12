# Divani Mods — Roles & modifiers

## Contents

| **Impostor Roles**    | **Crewmate Roles**          | **Neutral Roles**               | **Modifiers**              |
| --------------------- | --------------------------- | ------------------------------- | -------------------------- |
| [Deadlock](#deadlock) | [Thief](#thief)             | [Plague Doctor](#plague-doctor) | [Blindspot](#blindspot)    |
| [Frag](#frag)         | [Portalmaker](#portalmaker) | [Innocent](#innocent)           | [Fragile](#fragile)        |
| [Silencer](#silencer) | [Sentinel](#sentinel)       | [Opportunist](#opportunist)     | [Ruthless](#ruthless)      |
|                       |                             |                                 | [Shuffle](#shuffle)        |
|                       |                             |                                 | [Misvote](#misvote)        |
|                       |                             |                                 | [Bear Trap](#bear-trap)    |
|                       |                             |                                 | [Sniper](#sniper)          |

---

# Roles

## Crewmate Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/ThiefIcon.png" />Thief

#### **Crewmate Power**

The Thief is a Crewmate that can steal modifiers from other players.
Use your **Pickpocket** ability on a nearby player to either take one of their
modifiers, or &mdash; if they have none &mdash; give them a random modifier.
Stolen modifiers are applied to the Thief and appear in the end&ndash;game
summary.

#### Game Options

| Name                  | Description                                                   | Type       | Default |
| --------------------- | ------------------------------------------------------------- | ---------- | ------- |
| Thief                 | The percentage probability of the Thief appearing             | Percentage | 0%      |
| Max Stolen Modifiers  | How many modifiers the Thief can hold at once                 | Number     | 2       |
| Pickpocket Cooldown   | The cooldown on the Pickpocket ability                        | Time       | 25s     |
| Pickpocket Range      | The range of the Pickpocket ability                           | Multiplier | 1x      |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/PortalmakerIcon.png" />Portalmaker

#### **Crewmate Support**

The Portalmaker is a Crewmate that can place two portals on the map.
Once both portals are placed, **any player** (including the Portalmaker)
can use them to teleport between<!-- Source for GitHub wiki "Home". Image URLs: main/Resources/Icons/*.png (sync after editing). -->

# Divani Mods — Roles & modifiers

## Contents

| **Impostor Roles**    | **Crewmate Roles**          | **Neutral Roles**               | **Modifiers**              |
| --------------------- | --------------------------- | ------------------------------- | -------------------------- |
| [Deadlock](#deadlock) | [Thief](#thief)             | [Plague Doctor](#plague-doctor) | [Blindspot](#blindspot)    |
| [Frag](#frag)         | [Portalmaker](#portalmaker) | [Innocent](#innocent)           | [Fragile](#fragile)        |
| [Silencer](#silencer) | [Sentinel](#sentinel)       | [Opportunist](#opportunist)     | [Ruthless](#ruthless)      |
|                       |                             |                                 | [Shuffle](#shuffle)        |
|                       |                             |                                 | [Misvote](#misvote)        |
|                       |                             |                                 | [Bear Trap](#bear-trap)    |
|                       |                             |                                 | [Sniper](#sniper)          |

---

# Roles

## Crewmate Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Thief.png" />Thief

#### **Crewmate Power**

The Thief is a Crewmate that can steal modifiers from other players.
Use your **Pickpocket** ability on a nearby player to either take one of their
modifiers, or &mdash; if they have none &mdash; give them a random modifier.
Stolen modifiers are applied to the Thief and appear in the end&ndash;game
summary.

#### Game Options

| Name                  | Description                                                   | Type       | Default |
| --------------------- | ------------------------------------------------------------- | ---------- | ------- |
| Thief                 | The percentage probability of the Thief appearing             | Percentage | 0%      |
| Max Stolen Modifiers  | How many modifiers the Thief can hold at once                 | Number     | 2       |
| Pickpocket Cooldown   | The cooldown on the Pickpocket ability                        | Time       | 25s     |
| Pickpocket Range      | The range of the Pickpocket ability                           | Multiplier | 1x      |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/PortalMaker.png" />Portalmaker

#### **Crewmate Support**

The Portalmaker is a Crewmate that can place two portals on the map.
Once both portals are placed, **any player** (including the Portalmaker)
can use them to teleport between the two locations.

#### Game Options

| Name                  | Description                                             | Type | Default |
| --------------------- | ------------------------------------------------------- | ---- | ------- |
| Portalmaker           | The percentage probability of the Portalmaker appearing | Percentage | 0% |
| Place Portal Cooldown | The cooldown on the place-portal button                 | Time | 20s     |
| Use Portal Cooldown   | The cooldown on the use-portal button                   | Time | 10s     |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Sentinel.png" />Sentinel

#### **Crewmate Support**

The Sentinel is a Crewmate that places **beacons** in rooms. When another player
enters a room with a beacon, the Sentinel sees a short **flash** notification.
During meetings, optional **chat reports** can list who passed through each
beacon room (when enabled in options).

#### Game Options

| Name                         | Description                                                | Type       | Default |
| ---------------------------- | ---------------------------------------------------------- | ---------- | ------- |
| Sentinel                     | The percentage probability of the Sentinel appearing       | Percentage | 0%      |
| Max Beacons                  | How many beacons the Sentinel can place per game         | Number     | 3       |
| Place Beacon Cooldown        | The cooldown on the place-beacon button                    | Time       | 15s     |
| Show Room Activity In Chat   | Whether meeting chat lists beacon room activity           | Toggle     | False   |

---

## Impostor Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Deadlock.png" />Deadlock

#### **Impostor Support**

The Deadlock is an Impostor that can temporarily disable all crewmate tasks.
During a **Lockdown**, crewmates cannot access or complete any tasks.
The Deadlock can also use a vanilla kill button, and gains more charges by
killing.

#### Game Options

| Name              | Description                                         | Type   | Default |
| ----------------- | --------------------------------------------------- | ------ | ------- |
| Deadlock          | The percentage probability of the Deadlock appearing | Percentage | 0% |
| Lockdown Duration | How long a single lockdown lasts                    | Time   | 10s     |
| Lockdown Cooldown | The cooldown between lockdowns                      | Time   | 45s     |
| Initial Charges   | How many lockdown charges the Deadlock starts with  | Number | 1       |
| Charges Per Kill  | Bonus lockdown charges granted per successful kill  | Number | 1       |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Frag.png" />Frag

#### **Impostor Killing**

The Frag is an Impostor that can start a hot-potato time bomb.
Use **Give Bomb** on another player to give them the bomb. After a short delay,
the holder can pass it to another player, but not back to the previous holder
until it moves again.

#### Game Options

| Name               | Description                                      | Type       | Default |
| ------------------ | ------------------------------------------------ | ---------- | ------- |
| Frag               | The percentage probability of the Frag appearing | Percentage | 0%      |
| Bomb Timer         | How long the bomb timer lasts once it starts     | Time       | 20s     |
| Give Bomb Cooldown | The cooldown on the Give Bomb ability            | Time       | 25s     |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Silencer.png" />Silencer

#### **Impostor Killing**

The Silencer is an Impostor whose kills shorten meeting voting time for the
rest of the game. Each kill cuts more seconds from every future meeting, down
to the configured minimum voting time.

#### Game Options

| Name                 | Description                                             | Type       | Default |
| -------------------- | ------------------------------------------------------- | ---------- | ------- |
| Silencer             | The percentage probability of the Silencer appearing    | Percentage | 0%      |
| Seconds Cut Per Kill | How many seconds each kill removes from voting time     | Time       | 15s     |
| Minimum Voting Time  | The lowest voting time Silencer kills can reduce to     | Time       | 10s     |

---

## Neutral Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/PlagueDoctor.png" />Plague Doctor

#### **Neutral Killing**

The Plague Doctor is a Neutral role that wins by infecting every living
player. Use the **Infect** ability to directly infect a nearby player, or
rely on **passive spread**: infected players continuously infect anyone who
stands near them for long enough. The Plague Doctor wins when every other
living player is infected.

#### Game Options

| Name                    | Description                                                              | Type       | Default |
| ----------------------- | ------------------------------------------------------------------------ | ---------- | ------- |
| Plague Doctor           | The percentage probability of the Plague Doctor appearing                | Percentage | 0%      |
| Infect Cooldown         | The cooldown on the Infect ability                                       | Time       | 25s     |
| Max Direct Infections   | How many players the Plague Doctor can infect directly with the ability  | Number     | 2       |
| Infection Distance      | Range for passive infection spread                                       | Multiplier | 1.5x    |
| Infection Duration      | Seconds of proximity needed to passively infect someone                  | Time       | 5s      |
| Post-Meeting Immunity   | Grace period after meetings where passive spread is paused               | Time       | 10s     |
| Infect Killer On Death  | Whether killing the Plague Doctor also infects the killer                | Toggle     | True    |
| Can Win While Dead      | Whether the Plague Doctor still wins if they die before all are infected | Toggle     | True    |
| Can Use Vents           | Whether the Plague Doctor can use vents                                  | Toggle     | False   |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Innocent.png" />Innocent

#### **Neutral Evil**

The Innocent is a Neutral role that wins by taunting another player into
killing them. If the taunted killer is voted out in the next meeting, the
Innocent wins.

#### Game Options

| Name                     | Description                                           | Type       | Default |
| ------------------------ | ----------------------------------------------------- | ---------- | ------- |
| Innocent                 | The percentage probability of the Innocent appearing  | Percentage | 0%      |
| Taunt Cooldown           | The cooldown on the Taunt ability                     | Time       | 25s     |
| Can Taunt in First Round | Whether the Innocent can use Taunt before any meeting | Toggle     | False   |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Opportunist.png" />Opportunist

#### **Neutral Outlier**

The Opportunist is a Neutral role that wins by collecting votes on the same
targets they vote for. After the Opportunist votes a player, every other vote
on that target during the meeting counts toward their win goal.

#### Game Options

| Name                     | Description                                               | Type       | Default |
| ------------------------ | --------------------------------------------------------- | ---------- | ------- |
| Opportunist              | The percentage probability of the Opportunist appearing   | Percentage | 0%      |
| Required Number of Votes | How many collected votes the Opportunist needs to win     | Number     | 10      |

---

# Modifiers

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Blindspot.png" />Blindspot

### **Crewmate**

A Crewmate with the Blindspot modifier does not cause the red camera indicator
to light up when they view cameras. Useful for sneakier information gathering.

### Game Options

| Name             | Description                                                       | Type       | Default |
| ---------------- | ----------------------------------------------------------------- | ---------- | ------- |
| Blindspot Amount | How many Blindspot modifiers are assigned each game               | Number     | 1       |
| Blindspot Chance | Per&ndash;assignment chance (rolled per slot up to Amount)        | Percentage | 50%     |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Fragile.png" />Fragile

### **Universal**

A Fragile player has a chance to break (die instantly) if any other player
interacts with them. The *Chance to Break* option controls how often an
interaction actually kills them. When they break, the player who triggered
the death hears a glass&ndash;breaking sound effect.

### Game Options

| Name              | Description                                                             | Type       | Default |
| ----------------- | ----------------------------------------------------------------------- | ---------- | ------- |
| Fragile Amount    | How many Fragile modifiers are assigned each game                       | Number     | 0       |
| Fragile Chance    | Per&ndash;assignment chance (rolled per slot up to Amount)              | Percentage | 50%     |
| Chance to Break   | Chance that an interaction actually breaks the Fragile player           | Percentage | 100%    |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Ruthless.png" />Ruthless

### **Impostor**

A Ruthless Impostor's kills bypass Medic shields, Guardian Angel protection,
and Survivor vests.

### Game Options

| Name             | Description                                                       | Type       | Default |
| ---------------- | ----------------------------------------------------------------- | ---------- | ------- |
| Ruthless Amount  | How many Ruthless modifiers are assigned each game                | Number     | 0       |
| Ruthless Chance  | Per&ndash;assignment chance (rolled per slot up to Amount)        | Percentage | 50%     |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Shuffle.png" />Shuffle

### **Universal**

A Shuffle player can press a button to **teleport every living player to a
random other player's position**. Great for chaos and escape plays. Ghosts
are excluded from the shuffle; dead bodies can optionally be shuffled too.

### Game Options

| Name                | Description                                                 | Type       | Default |
| ------------------- | ----------------------------------------------------------- | ---------- | ------- |
| Shuffle Amount      | How many Shuffle modifiers are assigned each game           | Number     | 1       |
| Shuffle Chance      | Per&ndash;assignment chance (rolled per slot up to Amount)  | Percentage | 50%     |
| Shuffle Uses        | How many times a Shuffle holder can press the button        | Number     | 1       |
| Shuffle Cooldown    | Cooldown between Shuffle button uses                        | Time       | 30s     |
| Shuffle Dead Bodies | Whether dead bodies also get shuffled                       | Toggle     | False   |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Misvote.png" />Misvote

### **Universal**

Someone with the Misvote modifier will always vote random, even when they skipped voting, removing the vote from the original vote target.

### Game Options

| Name             | Description                                                       | Type       | Default |
| ---------------- | ----------------------------------------------------------------- | ---------- | ------- |
| Misvote Amount | How many Misvote modifiers are assigned each game                   | Number     | 1       |
| Misvote Chance | Per&ndash;assignment chance (rolled per slot up to Amount)          | Percentage | 50%     |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Beartrap.png" />Bear Trap

### **Crewmate Postmortem**

A Crewmate with Bear Trap freezes their killer when they die. While trapped,
the killer cannot move or report the body, giving the crew a chance to catch
them near the kill.

### Game Options

| Name                      | Description                                                | Type       | Default |
| ------------------------- | ---------------------------------------------------------- | ---------- | ------- |
| Bear Trap Amount          | How many Bear Trap modifiers are assigned each game        | Number     | 0       |
| Bear Trap Chance          | Per&ndash;assignment chance (rolled per slot up to Amount) | Percentage | 50%     |
| Bear Trap Freeze Duration | How long the killer is frozen after triggering Bear Trap   | Time       | 4s      |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Sniper.png" />Sniper

### **Neutral Killing**

A Neutral Killing player with Sniper kills from farther away without
teleporting to the target. Their kill range is multiplied up to long kill
distance.

### Game Options

| Name                     | Description                                             | Type       | Default |
| ------------------------ | ------------------------------------------------------- | ---------- | ------- |
| Sniper Amount            | How many Sniper modifiers are assigned each game        | Number     | 0       |
| Sniper Chance            | Per&ndash;assignment chance (rolled per slot up to Amount) | Percentage | 50%     |
| Kill Distance Multiplier | Multiplier applied to the Sniper holder's kill distance | Multiplier | 1.5x    |
 the two locations.

#### Game Options

| Name                  | Description                                             | Type | Default |
| --------------------- | ------------------------------------------------------- | ---- | ------- |
| Portalmaker           | The percentage probability of the Portalmaker appearing | Percentage | 0% |
| Place Portal Cooldown | The cooldown on the place-portal button                 | Time | 20s     |
| Use Portal Cooldown   | The cooldown on the use-portal button                   | Time | 10s     |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/SentinelIcon.png" />Sentinel

#### **Crewmate Support**

The Sentinel is a Crewmate that places **beacons** in rooms. When another player
enters a room with a beacon, the Sentinel sees a short **flash** notification.
During meetings, optional **chat reports** can list who passed through each
beacon room (when enabled in options).

#### Game Options

| Name                         | Description                                                | Type       | Default |
| ---------------------------- | ---------------------------------------------------------- | ---------- | ------- |
| Sentinel                     | The percentage probability of the Sentinel appearing       | Percentage | 0%      |
| Max Beacons                  | How many beacons the Sentinel can place per game         | Number     | 3       |
| Place Beacon Cooldown        | The cooldown on the place-beacon button                    | Time       | 15s     |
| Show Room Activity In Chat   | Whether meeting chat lists beacon room activity           | Toggle     | False   |

---

## Impostor Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/DeadlockIcon.png" />Deadlock

#### **Impostor Support**

The Deadlock is an Impostor that can temporarily disable all crewmate tasks.
During a **Lockdown**, crewmates cannot access or complete any tasks.
The Deadlock can also use a vanilla kill button, and gains more charges by
killing.

#### Game Options

| Name              | Description                                         | Type   | Default |
| ----------------- | --------------------------------------------------- | ------ | ------- |
| Deadlock          | The percentage probability of the Deadlock appearing | Percentage | 0% |
| Lockdown Duration | How long a single lockdown lasts                    | Time   | 10s     |
| Lockdown Cooldown | The cooldown between lockdowns                      | Time   | 45s     |
| Initial Charges   | How many lockdown charges the Deadlock starts with  | Number | 1       |
| Charges Per Kill  | Bonus lockdown charges granted per successful kill  | Number | 1       |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/FragIcon.png" />Frag

#### **Impostor Killing**

The Frag is an Impostor that can start a hot-potato time bomb.
Use **Give Bomb** on another player to give them the bomb. After a short delay,
the holder can pass it to another player, but not back to the previous holder
until it moves again.

#### Game Options

| Name               | Description                                      | Type       | Default |
| ------------------ | ------------------------------------------------ | ---------- | ------- |
| Frag               | The percentage probability of the Frag appearing | Percentage | 0%      |
| Bomb Timer         | How long the bomb timer lasts once it starts     | Time       | 20s     |
| Give Bomb Cooldown | The cooldown on the Give Bomb ability            | Time       | 25s     |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/SilencerIcon.png" />Silencer

#### **Impostor Killing**

The Silencer is an Impostor whose kills shorten meeting voting time for the
rest of the game. Each kill cuts more seconds from every future meeting, down
to the configured minimum voting time.

#### Game Options

| Name                 | Description                                             | Type       | Default |
| -------------------- | ------------------------------------------------------- | ---------- | ------- |
| Silencer             | The percentage probability of the Silencer appearing    | Percentage | 0%      |
| Seconds Cut Per Kill | How many seconds each kill removes from voting time     | Time       | 15s     |
| Minimum Voting Time  | The lowest voting time Silencer kills can reduce to     | Time       | 10s     |

---

## Neutral Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/PlagueDoctorIcon.png" />Plague Doctor

#### **Neutral Killing**

The Plague Doctor is a Neutral role that wins by infecting every living
player. Use the **Infect** ability to directly infect a nearby player, or
rely on **passive spread**: infected players continuously infect anyone who
stands near them for long enough. The Plague Doctor wins when every other
living player is infected.

#### Game Options

| Name                    | Description                                                              | Type       | Default |
| ----------------------- | ------------------------------------------------------------------------ | ---------- | ------- |
| Plague Doctor           | The percentage probability of the Plague Doctor appearing                | Percentage | 0%      |
| Infect Cooldown         | The cooldown on the Infect ability                                       | Time       | 25s     |
| Max Direct Infections   | How many players the Plague Doctor can infect directly with the ability  | Number     | 2       |
| Infection Distance      | Range for passive infection spread                                       | Multiplier | 1.5x    |
| Infection Duration      | Seconds of proximity needed to passively infect someone                  | Time       | 5s      |
| Post-Meeting Immunity   | Grace period after meetings where passive spread is paused               | Time       | 10s     |
| Infect Killer On Death  | Whether killing the Plague Doctor also infects the killer                | Toggle     | True    |
| Can Win While Dead      | Whether the Plague Doctor still wins if they die before all are infected | Toggle     | True    |
| Can Use Vents           | Whether the Plague Doctor can use vents                                  | Toggle     | False   |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/InnocentIcon.png" />Innocent

#### **Neutral Evil**

The Innocent is a Neutral role that wins by taunting another player into
killing them. If the taunted killer is voted out in the next meeting, the
Innocent wins.

#### Game Options

| Name                     | Description                                           | Type       | Default |
| ------------------------ | ----------------------------------------------------- | ---------- | ------- |
| Innocent                 | The percentage probability of the Innocent appearing  | Percentage | 0%      |
| Taunt Cooldown           | The cooldown on the Taunt ability                     | Time       | 25s     |
| Can Taunt in First Round | Whether the Innocent can use Taunt before any meeting | Toggle     | False   |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/OpportunistIcon.png" />Opportunist

#### **Neutral Outlier**

The Opportunist is a Neutral role that wins by collecting votes on the same
targets they vote for. After the Opportunist votes a player, every other vote
on that target during the meeting counts toward their win goal.

#### Game Options

| Name                     | Description                                               | Type       | Default |
| ------------------------ | --------------------------------------------------------- | ---------- | ------- |
| Opportunist              | The percentage probability of the Opportunist appearing   | Percentage | 0%      |
| Required Number of Votes | How many collected votes the Opportunist needs to win     | Number     | 10      |

---

# Modifiers

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/BlindspotIcon.png" />Blindspot

### **Crewmate**

A Crewmate with the Blindspot modifier does not cause the red camera indicator
to light up when they view cameras. Useful for sneakier information gathering.

### Game Options

| Name             | Description                                                       | Type       | Default |
| ---------------- | ----------------------------------------------------------------- | ---------- | ------- |
| Blindspot Amount | How many Blindspot modifiers are assigned each game               | Number     | 1       |
| Blindspot Chance | Per&ndash;assignment chance (rolled per slot up to Amount)        | Percentage | 50%     |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/FragileIcon.png" />Fragile

### **Universal**

A Fragile player has a chance to break (die instantly) if any other player
interacts with them. The *Chance to Break* option controls how often an
interaction actually kills them. When they break, the player who triggered
the death hears a glass&ndash;breaking sound effect.

### Game Options

| Name              | Description                                                             | Type       | Default |
| ----------------- | ----------------------------------------------------------------------- | ---------- | ------- |
| Fragile Amount    | How many Fragile modifiers are assigned each game                       | Number     | 0       |
| Fragile Chance    | Per&ndash;assignment chance (rolled per slot up to Amount)              | Percentage | 50%     |
| Chance to Break   | Chance that an interaction actually breaks the Fragile player           | Percentage | 100%    |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/RuthlessIcon.png" />Ruthless

### **Impostor**

A Ruthless Impostor's kills bypass Medic shields, Guardian Angel protection,
and Survivor vests.

### Game Options

| Name             | Description                                                       | Type       | Default |
| ---------------- | ----------------------------------------------------------------- | ---------- | ------- |
| Ruthless Amount  | How many Ruthless modifiers are assigned each game                | Number     | 0       |
| Ruthless Chance  | Per&ndash;assignment chance (rolled per slot up to Amount)        | Percentage | 50%     |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/ShuffleIcon.png" />Shuffle

### **Universal**

A Shuffle player can press a button to **teleport every living player to a
random other player's position**. Great for chaos and escape plays. Ghosts
are excluded from the shuffle; dead bodies can optionally be shuffled too.

### Game Options

| Name                | Description                                                 | Type       | Default |
| ------------------- | ----------------------------------------------------------- | ---------- | ------- |
| Shuffle Amount      | How many Shuffle modifiers are assigned each game           | Number     | 1       |
| Shuffle Chance      | Per&ndash;assignment chance (rolled per slot up to Amount)  | Percentage | 50%     |
| Shuffle Uses        | How many times a Shuffle holder can press the button        | Number     | 1       |
| Shuffle Cooldown    | Cooldown between Shuffle button uses                        | Time       | 30s     |
| Shuffle Dead Bodies | Whether dead bodies also get shuffled                       | Toggle     | False   |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/MisvoteIcon.png" />Misvote

### **Universal**

Someone with the Misvote modifier will always vote random, even when they skipped voting, removing the vote from the original vote target.

### Game Options

| Name             | Description                                                       | Type       | Default |
| ---------------- | ----------------------------------------------------------------- | ---------- | ------- |
| Misvote Amount | How many Misvote modifiers are assigned each game                   | Number     | 1       |
| Misvote Chance | Per&ndash;assignment chance (rolled per slot up to Amount)          | Percentage | 50%     |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/BearTrapIcon.png" />Bear Trap

### **Crewmate Postmortem**

A Crewmate with Bear Trap freezes their killer when they die. While trapped,
the killer cannot move or report the body, giving the crew a chance to catch
them near the kill.

### Game Options

| Name                      | Description                                                | Type       | Default |
| ------------------------- | ---------------------------------------------------------- | ---------- | ------- |
| Bear Trap Amount          | How many Bear Trap modifiers are assigned each game        | Number     | 0       |
| Bear Trap Chance          | Per&ndash;assignment chance (rolled per slot up to Amount) | Percentage | 50%     |
| Bear Trap Freeze Duration | How long the killer is frozen after triggering Bear Trap   | Time       | 4s      |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/SniperIcon.png" />Sniper

### **Neutral Killing**

A Neutral Killing player with Sniper kills from farther away without
teleporting to the target. Their kill range is multiplied up to long kill
distance.

### Game Options

| Name                     | Description                                             | Type       | Default |
| ------------------------ | ------------------------------------------------------- | ---------- | ------- |
| Sniper Amount            | How many Sniper modifiers are assigned each game        | Number     | 0       |
| Sniper Chance            | Per&ndash;assignment chance (rolled per slot up to Amount) | Percentage | 50%     |
| Kill Distance Multiplier | Multiplier applied to the Sniper holder's kill distance | Multiplier | 1.5x    |
