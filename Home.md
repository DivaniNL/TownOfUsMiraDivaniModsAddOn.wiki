# Divani Mods - Roles & modifiers


## Contents

| **Impostor Roles**      | **Crewmate Roles**          | **Neutral Roles**               | **Modifiers**              |
| ----------------------- | --------------------------- | ------------------------------- | -------------------------- |
| [Deadlock](#deadlock)   | [Domesmith](#domesmith)     | [Demolitionist](#demolitionist) | [Bear Trap](#bear-trap)    |
| [Recruiter](#recruiter) | [Portalmaker](#portalmaker) | [Frag](#frag)                   | [Blindspot](#blindspot)    |
| [Silencer](#silencer)   | [Sentinel](#sentinel)       | [Innocent](#innocent)           | [Bloody](#bloody)          |
| [Summoner](#summoner)   | [Thief](#thief)             | [Opportunist](#opportunist)     | [Fragile](#fragile)        |
| [Revenant](#revenant)   |                             | [Plague Doctor](#plague-doctor) | [Memento](#memento)        |
|                         |                             |                                 | [Misvote](#misvote)        |
|                         |                             |                                 | [Ruthless](#ruthless)      |
|                         |                             |                                 | [Shuffle](#shuffle)        |
|                         |                             |                                 | [Sniper](#sniper)          |
|                         |                             |                                 | [Sprout](#sprout)          |

---

# Roles

## Crewmate Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Domesmith.png" />Domesmith

#### **Crewmate Protective**

The Domesmith is a Crewmate that drops protective **domes** on the ground. Use
**Place Dome** to channel and place a dome where you stood when you clicked.
Players inside a dome are protected from kills (Impostors cannot kill inside
unless the option allows Crewmate kills). The Domesmith starts with a number
of charges and can earn extra dome uses by completing tasks. Domes have a
configurable size, lifetime, and visibility (only Domesmith, non-Impostors,
all Crewmates, or everyone).

#### Game Options

| Name                                         | Description                                                                                | Type                                              | Default     |
| -------------------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------- | ----------- |
| Domesmith                                    | The percentage probability of the Domesmith appearing                                      | Percentage                                        | 0%          |
| Dome Charges                                 | How many domes the Domesmith starts with                                                   | Number                                            | 2           |
| Tasks Required For Additional Dome Use       | Tasks needed to earn an extra dome use (0 = Off)                                           | Number                                            | 3           |
| Dome Size                                    | Visual / collision scale of each dome                                                      | Multiplier                                        | 0.25x       |
| Place Dome Cooldown                          | The cooldown on the place-dome button                                                      | Time                                              | 25s         |
| Place Dome Duration                          | The channel time needed to place a dome                                                    | Time                                              | 3s          |
| Dome Active Seconds                          | How long each dome stays active after placement                                            | Time                                              | 10s         |
| Allow Crewmate Kills In Dome                 | Whether Crewmate-aligned killers (Sheriff etc.) can still kill inside a dome               | Toggle                                            | False       |
| Dome Visible To                              | Who can see the dome on screen                                                             | Mode (Domesmith / NonImpostor / Crewmates / Everyone) | Domesmith |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/PortalMaker.png" />Portalmaker

#### **Crewmate Support**

The Portalmaker is a Crewmate that can place two portals on the map. Press
**Place Portal** to start a channel (duration configurable in options); the portal is placed
where you stood when you clicked (like Sentry cameras). Once both portals are
placed, **any player** (including the Portalmaker) can use them to teleport
between the two locations. If **Enable Portals After First Meeting** is on,
both portals can still be placed, but **Use Portal** stays disabled until the
next meeting ends.

#### Game Options

| Name                  | Description                                             | Type | Default |
| --------------------- | ------------------------------------------------------- | ---- | ------- |
| Portalmaker           | The percentage probability of the Portalmaker appearing | Percentage | 0% |
| Place Portal Cooldown | The cooldown on the place-portal button                 | Time | 25s     |
| Place Portal Duration | The channel time needed to place a portal               | Time | 3s      |
| Use Portal Cooldown   | The cooldown on the use-portal button                   | Time | 10s     |
| Enable Portals After First Meeting | When on, portals only become usable after the next meeting ends once both are placed | Toggle | False |
| Portalmaker Can Teleport To Own Portals | When on, the Portalmaker can teleport to either of their own portals from anywhere on the map (without standing on the other portal) | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Sentinel.png" />Sentinel

#### **Crewmate Investigative**

The Sentinel is a Crewmate that places **beacons** in rooms. Press **Place
Beacon** to start a **3-second** channel; the beacon is placed where you
stood when you clicked. When another player enters a room with a beacon, the
Sentinel sees a short **flash** notification. During meetings, optional **chat
reports** can list who passed through each beacon room (when enabled in options).

#### Game Options

| Name                         | Description                                                | Type       | Default |
| ---------------------------- | ---------------------------------------------------------- | ---------- | ------- |
| Sentinel                     | The percentage probability of the Sentinel appearing       | Percentage | 0%      |
| Max Beacons                  | How many beacons the Sentinel can place per game         | Number     | 3       |
| Place Beacon Cooldown        | The cooldown on the place-beacon button                    | Time       | 15s     |
| Place Beacon Duration        | The channel time needed to place a beacon                  | Time       | 3s      |
| Show Room Activity In Chat   | Whether meeting chat lists beacon room activity           | Toggle     | True    |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Thief.png" />Thief

#### **Crewmate Power**

The Thief is a Crewmate that can steal modifiers from other players, including
**Alliance** modifiers such as **Lover**. Use your **Pickpocket** ability on a
nearby player to either take one of their modifiers, or, if they have none,
give them a random modifier. Stolen modifiers are applied to the Thief
and appear in the end-game summary. Stealing **Lover** re-links the
Thief with the victim's partner; the victim is no longer in the pair.

#### Game Options

| Name                  | Description                                                   | Type       | Default |
| --------------------- | ------------------------------------------------------------- | ---------- | ------- |
| Thief                              | The percentage probability of the Thief appearing             | Percentage | 0%      |
| Max Stolen Modifiers               | How many modifiers the Thief can hold at once                 | Number     | 2       |
| Pickpocket Cooldown                | The cooldown on the Pickpocket ability                        | Time       | 25s     |
| Pickpocket Duration                | The channel time needed to complete a Pickpocket              | Time       | 3s      |
| Pickpocket Range                   | The range of the Pickpocket ability                           | Multiplier | 1x      |
| Stealing Lover Breaks Their Heart  | When stealing **Lover**, the player who lost it dies heartbroken after the pair is swapped | Toggle | True |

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

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Recruiter.png" />Recruiter

#### **Impostor Support**

The Recruiter is an Impostor who may **convert one non-Impostor** during the **first meeting only**.
On each nameplate, tap the crewmate / impostor toggle to mark your recruit; your choice appears as the red Impostor icon, and only one player can be selected at a time.
When that meeting ends, they become a **vanilla Impostor** (and optionally gain Impostor Assassin behaviour if you enable it in options).
You cannot recruit yourself, other Impostors, dead or disconnected players, or anyone **Jailed**.

#### Game Options

| Name                             | Description                                                                 | Type   | Default |
| -------------------------------- | --------------------------------------------------------------------------- | ------ | ------- |
| Recruiter                        | The percentage probability of the Recruiter appearing                       | Percentage | 0%  |
| Recruited Impostor Becomes Assassin | If on, the recruit also receives Impostor Assassin (Amnesiac-style); if off, they stay a plain vanilla Impostor | Toggle | False |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Silencer.png" />Silencer

#### **Impostor Killing**

The Silencer is an Impostor whose kills shorten meeting voting time for the
rest of the game. Each kill cuts more seconds from every future meeting, down
to the configured minimum voting time. If enabled, Silencer's timer cuts stop
after the Silencer dies, so the next meeting uses the normal game voting time.

#### Game Options

| Name                 | Description                                             | Type       | Default |
| -------------------- | ------------------------------------------------------- | ---------- | ------- |
| Silencer             | The percentage probability of the Silencer appearing    | Percentage | 0%      |
| Seconds Cut Per Kill | How many seconds each kill removes from voting time     | Time       | 15s     |
| Minimum Voting Time  | The lowest voting time Silencer kills can reduce to     | Time       | 10s     |
| Normal Voting Time When Dead | Whether meetings return to normal voting time after Silencer dies | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Summoner.png" />Summoner

#### **Impostor Power**

The Summoner is an Impostor who can **recruit a dead Crewmate or Neutral** to
return as the Impostor afterlife **Revenant**. Earn a summon by getting kills
(threshold configurable). During the next meeting, tap the toggle on a dead
player's nameplate to mark them; when voting ends they rise as the Revenant,
spawn at a random vent, and serve the Impostors until caught. Only one
Revenant can be active at a time — recruit again after it dies.

#### Game Options

| Name                          | Description                                                       | Type       | Default |
| ----------------------------- | ----------------------------------------------------------------- | ---------- | ------- |
| Summoner                      | The percentage probability of the Summoner appearing              | Percentage | 0%      |
| Kills Required For Summon     | Kills the Summoner must score before each summon becomes available | Number    | 3       |
| Revenant Kill Cooldown        | The Revenant's kill cooldown                                      | Time       | 25s     |
| Revenant Vent Cooldown        | The Revenant's vent-entry cooldown                                | Time       | 20s     |
| Revenant Max Vent Time        | How long the Revenant can stay in a vent before being ejected     | Time       | 10s     |
| Revenant Sees Living Roles    | Whether the Revenant sees living players' roles                   | Toggle     | False   |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Revenant.png" />Revenant

#### **Impostor Afterlife**

The Revenant is a **summoned ghost role** spawned by the Summoner during a
meeting. It kills, vents, and has Impostor vision. The Revenant has no
direct settings — its cooldowns and abilities are configured under the
Summoner. **Any living non-Impostor can click the Revenant to put it to
rest**, ending the summon and letting the Summoner recruit again.

The Revenant does not appear in the role-assignment lineup; it can only enter
play via the Summoner.

---

## Neutral Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Demolitionist.png" />Demolitionist

#### **Neutral Evil**

The Demolitionist is a Neutral role that wins by planting sabotages. Plant a
bomb at **admin**, **security**, **vitals**, or **door log**; after a short
delay it sabotages that console. If the crew **defuses** it in time the plant
fails, otherwise it counts toward your win goal. Win by completing the
required number of sabotages.

The plant/defuse interaction comes in two styles (**Numpad** or **Timed**), and
the sabotage countdown length is configurable per map.

#### Game Options

| Name                              | Description                                                        | Type       | Default |
| --------------------------------- | ------------------------------------------------------------------ | ---------- | ------- |
| Demolitionist                     | The percentage probability of the Demolitionist appearing          | Percentage | 0%      |
| Successful Sabotages To Win       | How many sabotages must succeed for the Demolitionist to win       | Number     | 2       |
| Plant Cooldown                    | The cooldown on the Plant ability                                  | Time       | 30s     |
| Plant To Sabotage Delay           | Delay between planting and the sabotage triggering                 | Time       | 3s      |
| Sabotage Duration (per map)       | How long the crew has to defuse                                    | Time        | per map |
| Sabotage Style                    | Plant/defuse interaction style                                     | Numpad / Timed | Numpad |
| Plant Time                        | Channel time to plant (Timed style only)                           | Time       | 5s      |
| Defuse Time                       | Channel time to defuse (Timed style only)                          | Time       | 5s      |
| Demolitionist Can Vent            | Whether the Demolitionist can use vents                            | Toggle     | False   |
| Disable Exploded Utility For Game | A sabotaged console stays disabled for the rest of the game        | Toggle     | True    |
| Explosion Kills Active Defusers   | Players defusing when the bomb explodes are killed                 | Toggle     | False   |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Frag.png" />Frag

#### **Neutral Killing**

The Frag is a Neutral Killing role that can start a hot-potato time bomb.
Use **Give Bomb** on another player to give them the bomb. After a short delay,
the holder can pass it to another player, but not back to the previous holder
until it moves again. Frag wins by outlasting the other killers.

#### Game Options

| Name               | Description                                      | Type       | Default |
| ------------------ | ------------------------------------------------ | ---------- | ------- |
| Frag               | The percentage probability of the Frag appearing | Percentage | 0%      |
| Bomb Timer         | How long the bomb timer lasts once it starts     | Time       | 20s     |
| Give Bomb Cooldown | The cooldown on the Give Bomb ability            | Time       | 25s     |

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
on that target during the meeting counts toward their win goal. Use the Wildcard button to count Skip votes once

#### Game Options

| Name                          | Description                                                   | Type       | Default |
| ----------------------------- | ------------------------------------------------------------- | ---------- | ------- |
| Opportunist                   | The percentage probability of the Opportunist appearing       | Percentage | 0%      |
| Required Number of Votes      | How many collected votes the Opportunist needs to win         | Number     | 15      |
| Opportunist can use Wildcard  | Adds a one-time Wildcard meeting button that auto-targets the eventual majority vote | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/PlagueDoctor.png" />Plague Doctor

#### **Neutral Evil**

The Plague Doctor is a Neutral role that wins by infecting every living
player. Use the **Infect** ability to directly infect a nearby player, or
rely on **passive spread**: infected players continuously infect anyone who
stands near them for long enough. The Plague Doctor wins when every other
living player is infected. Infection progress appears in the task panel, and
players can be warned when only a few uninfected players remain. If the Plague
Doctor runs out of direct infections and all infected players are dead, an
option can turn them into an Amnesiac at the next meeting.

#### Game Options

| Name                    | Description                                                              | Type       | Default |
| ----------------------- | ------------------------------------------------------------------------ | ---------- | ------- |
| Plague Doctor           | The percentage probability of the Plague Doctor appearing                | Percentage | 0%      |
| Infect Cooldown         | The cooldown on the Infect ability                                       | Time       | 25s     |
| Max Direct Infections   | How many players the Plague Doctor can infect directly with the ability  | Number     | 2       |
| Infection Distance      | Range for passive infection spread                                       | Multiplier | 0.6x    |
| Infection Duration      | Seconds of proximity needed to passively infect someone                  | Time       | 5s      |
| Post-Meeting Immunity   | Grace period after meetings where passive spread is paused               | Time       | 10s     |
| Can Use Vents           | Whether the Plague Doctor can use vents                                  | Toggle     | False   |
| Turn into Amnesiac when cannot win | Whether PD becomes Amnesiac at meeting start with no infections and no living infected players | Toggle | True |
| Can Win While Dead      | Whether the Plague Doctor still wins if they die before all are infected | Toggle     | False   |
| Infect Killer On Death  | Whether killing the Plague Doctor also infects the killer (shown when Can Win While Dead is on) | Toggle | False |
| Notify Players When Infection Is Close | Whether all players get a warning near full infection       | Toggle     | True    |
| Notify When Uninfected Players Left | Uninfected-player threshold for the warning                 | Number     | 3       |

---

# Modifiers

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Beartrap.png" />Bear Trap

### **Crewmate Postmortem**

A Crewmate with Bear Trap freezes their killer when they die. While trapped,
the killer cannot move or report the body, giving the crew a chance to catch
them near the kill.

### Game Options

| Name                      | Description                                                | Type       | Default |
| ------------------------- | ---------------------------------------------------------- | ---------- | ------- |
| Bear Trap Amount          | How many Bear Trap modifiers are assigned each game        | Number     | 0       |
| Bear Trap Chance          | Per-assignment chance (rolled per slot up to Amount) | Percentage | 50%     |
| Bear Trap Freeze Duration | How long the killer is frozen after triggering Bear Trap   | Time       | 4s      |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Blindspot.png" />Blindspot

### **Crewmate**

A Crewmate with the Blindspot modifier does not cause the red camera indicator
to light up when they view cameras. Useful for sneakier information gathering.

### Game Options

| Name             | Description                                                       | Type       | Default |
| ---------------- | ----------------------------------------------------------------- | ---------- | ------- |
| Blindspot Amount | How many Blindspot modifiers are assigned each game               | Number     | 1       |
| Blindspot Chance | Per-assignment chance (rolled per slot up to Amount)        | Percentage | 50%     |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Bloody.png" />Bloody

### **Crewmate**

A Crewmate with **Bloody** leaves a **trail of red footprints** on the map for whoever kills them.
The trail follows the killer for a configurable duration; spacing can be by **distance walked** or **time**, and each footprint fades on its own schedule. Options also control size, whether prints appear in vent areas, and fade timing.

### Game Options (Crewmate Modifiers group)

| Name           | Description                                                       | Type       | Default |
| -------------- | ----------------------------------------------------------------- | ---------- | ------- |
| Bloody Amount  | How many Bloody modifiers are assigned each game                  | Number     | 0       |
| Bloody Chance  | Per-assignment chance (rolled per slot up to Amount)     | Percentage | 50%     |

### Game Options (Bloody group, classic role assignment)

| Name                            | Description                                                | Type       | Default |
| ------------------------------- | ---------------------------------------------------------- | ---------- | ------- |
| Bloody Footprint Placement      | Whether new prints spawn by distance moved or on a timer   | Enum       | Distance |
| Bloody Footprint Interval (Distance) | How far the killer must move before the next print (when Distance mode) | Number | 0.5 |
| Bloody Footprint Interval (Time)    | Seconds between prints (when Time mode)                  | Time       | 4s      |
| Bloody Footprint Size           | Visual scale of each footprint                             | Multiplier | 4x      |
| Single Footprint Fade           | How long each footprint stays visible before fading        | Time       | 4s      |
| Footprint Duration              | How long the killer keeps leaving new prints after the kill | Time      | 4s      |
| Bloody Footprints While In Vent Area | Whether prints can spawn while the killer is in a vent area | Toggle | False |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Fragile.png" />Fragile

### **Universal**

A Fragile player has a chance to break (die instantly) if any other player
interacts with them. The *Chance to Break* option controls how often an
interaction actually kills them. When they break, the player who triggered
the death hears a glass-breaking sound effect.

### Game Options

| Name              | Description                                                             | Type       | Default |
| ----------------- | ----------------------------------------------------------------------- | ---------- | ------- |
| Fragile Amount    | How many Fragile modifiers are assigned each game                       | Number     | 0       |
| Fragile Chance    | Per-assignment chance (rolled per slot up to Amount)              | Percentage | 50%     |
| Chance to Break   | Chance that an interaction actually breaks the Fragile player           | Percentage | 100%    |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Memento.png" />Memento

### **Universal Postmortem**

A player with **Memento** reveals information about their identity to **living
players** in meetings after they die. What is shown depends on **Reveal Mode**:
the full **Role**, their **Alignment**, or their **Faction** (Crewmate /
Impostor / Neutral). Optional **Show Held Modifiers** lists every modifier the
Memento holder had under their nameplate in meetings — useful for catching bait,
but also risky if you were the bait.

### Game Options (Universal Modifiers group)

| Name           | Description                                                       | Type       | Default |
| -------------- | ----------------------------------------------------------------- | ---------- | ------- |
| Memento Amount | How many Memento modifiers are assigned each game                 | Number     | 0       |
| Memento Chance | Per-assignment chance (rolled per slot up to Amount)              | Percentage | 50%     |

### Game Options (Memento group)

| Name                 | Description                                                                 | Type       | Default |
| -------------------- | --------------------------------------------------------------------------- | ---------- | ------- |
| Reveal Mode          | What living players see in meetings: full role, alignment, or faction       | Enum       | Role    |
| Show Held Modifiers  | Whether the holder's modifier list is shown under their name in meetings    | Toggle     | True    |
| Reveal If Ejected    | Whether being ejected still triggers the Memento reveal                     | Toggle     | True    |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Misvote.png" />Misvote

### **Universal**

Someone with the Misvote modifier will always vote random, even when they skipped voting, removing the vote from the original vote target.

### Game Options (Universal Modifiers group)

| Name             | Description                                                       | Type       | Default |
| ---------------- | ----------------------------------------------------------------- | ---------- | ------- |
| Misvote Amount | How many Misvote modifiers are assigned each game                   | Number     | 1       |
| Misvote Chance | Per-assignment chance (rolled per slot up to Amount)          | Percentage | 50%     |

### Game Options (Misvote group)

| Name                                | Description                                                                                       | Type   | Default |
| ----------------------------------- | ------------------------------------------------------------------------------------------------- | ------ | ------- |
| Misvoted Prosecutor Prosecutes Random | When on, a Prosecutor with Misvote prosecutes a random player instead of their chosen target    | Toggle | True    |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Ruthless.png" />Ruthless

### **Impostor**

A Ruthless Impostor's kills bypass Medic shields, Guardian Angel protection,
Survivor vests, and (when enabled) the **first-death shield**.

### Game Options

| Name                      | Description                                                       | Type       | Default |
| ------------------------- | ----------------------------------------------------------------- | ---------- | ------- |
| Ruthless Amount           | How many Ruthless modifiers are assigned each game                | Number     | 0       |
| Ruthless Chance           | Per-assignment chance (rolled per slot up to Amount)        | Percentage | 50%     |
| Bypass First Death Shield | Whether Ruthless kills ignore the first-death shield              | Toggle     | True    |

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
| Shuffle Chance      | Per-assignment chance (rolled per slot up to Amount)  | Percentage | 50%     |
| Shuffle Uses        | How many times a Shuffle holder can press the button        | Number     | 1       |
| Shuffle Cooldown    | Cooldown between Shuffle button uses                        | Time       | 30s     |
| Shuffle Dead Bodies | Whether dead bodies also get shuffled                       | Toggle     | True    |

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
| Sniper Chance            | Per-assignment chance (rolled per slot up to Amount) | Percentage | 50%     |
| Kill Distance Multiplier | Multiplier applied to the Sniper holder's kill distance | Multiplier | 1.5x    |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Sprout.png" />Sprout

### **Crewmate**

A Crewmate with **Sprout** can press **Collect** near a dead body to gain
**one random modifier** that the dead player had — as long as it's a Crew-
friendly modifier (no Impostor/Neutral/Hider/Seeker mods, no shields, no
Lover, no visual mods). One-time use; Sprout is removed after the collect.
If the body has no valid modifier to take, Sprout instead grants a **random
crew-friendly modifier** from the pool. Either way the source modifier on
the dead player is destroyed so nothing is duplicated (clean for Crewpostor
shenanigans).

### Game Options

| Name           | Description                                                  | Type       | Default |
| -------------- | ------------------------------------------------------------ | ---------- | ------- |
| Sprout Amount  | How many Sprout modifiers are assigned each game             | Number     | 0       |
| Sprout Chance  | Per-assignment chance (rolled per slot up to Amount)         | Percentage | 50%     |
