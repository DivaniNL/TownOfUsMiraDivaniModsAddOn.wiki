# Divani Mods - Roles & modifiers


## Contents

| **Crewmate Roles** | **Impostor Roles** | **Neutral Roles** | **Modifiers** |
| ------------------ | ------------------ | ----------------- | ------------ |
| [Clockstopper](#clockstopper) | [Bookie](#bookie) | [Cupid](#cupid) | [Armored](#armored) |
| [Chameleon](#chameleon) | [Cunctator](#cunctator) | [Duelist](#duelist) | [Bear Trap](#bear-trap) |
| [Decryptor](#decryptor) | [Deadlock](#deadlock) | [Frag](#frag) | [Betrayer](#betrayer) |
| [Domesmith](#domesmith) | [Deathnote](#deathnote) | [Innocent](#innocent) | [Blindspot](#blindspot) |
| [Inspector](#inspector) | [Disruptor](#disruptor) | [Monster](#monster) | [Bloody](#bloody) |
| [Mage](#mage) | [Mosquito](#mosquito) | [Opportunist](#opportunist) | [Fragile](#fragile) |
| [Mentor](#mentor) | [Recruiter](#recruiter) | [Plague Doctor](#plague-doctor) | [Incompetent](#incompetent) |
| [Mole](#mole) | [Revenant](#revenant) | [Thief](#thief) | [Memento](#memento) |
| [Portalmaker](#portalmaker) | [Ritualist](#ritualist) | [Watcher](#watcher) | [Misvote](#misvote) |
| [Retributionist](#retributionist) | [Summoner](#summoner) |  | [Nullified](#nullified) |
| [Sentinel](#sentinel) |  |  | [Ruthless](#ruthless) |
| [Telecom](#telecom) |  |  | [Shuffle](#shuffle) |
| [Workhorse](#workhorse) |  |  | [Skilled](#skilled) |
|  |  |  | [Sniper](#sniper) |
|  |  |  | [Sprout](#sprout) |
|  |  |  | [Strong](#strong) |
|  |  |  | [Tactical Insertion](#tactical-insertion) |
|  |  |  | [UAV](#uav) |

---

# Roles

## Crewmate Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Clockstopper.png" />Clockstopper

#### **Crewmate Support**

Finish a set amount of tasks to reset kill- and ability-button cooldowns of
Impostors and a configured set of Neutral roles.

#### Game Options

| Name                              | Description                                                       | Type   | Default |
| --------------------------------- | ----------------------------------------------------------------- | ------ | ------- |
| Tasks Per Cooldown Reset          | Tasks the Clockstopper must finish to trigger a cooldown reset    | Number | 2       |
| Resets Neutral Benign Cooldowns   | Whether the reset also affects Neutral Benign roles              | Toggle | False   |
| Resets Neutral Evil Cooldowns     | Whether the reset also affects Neutral Evil roles               | Toggle | True    |
| Resets Neutral Killing Cooldowns  | Whether the reset also affects Neutral Killing roles            | Toggle | True    |
| Resets Neutral Outlier Cooldowns  | Whether the reset also affects Neutral Outlier roles           | Toggle | True    |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Chameleon.png" />Chameleon

#### **Crewmate Investigative**

Blend in with the shadows. Use **Camouflage** to become invisible, gain a speed
boost, and optionally use vents. Each camouflage has a configured duration,
cooldown, and maximum use count.

#### Game Options

| Name | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| Max Camouflage Uses | How many camouflages the Chameleon can use | Number | 10 |
| Camouflage Cooldown | Cooldown after activating Camouflage | Time | 20s |
| Camouflage Duration | How long Camouflage lasts | Time | 15s |
| Camouflage Speed Boost | Movement multiplier while camouflaged | Multiplier | 1.25x |
| Can Vent While Camouflaged | Whether the Chameleon can use vents while camouflaged | Toggle | True |
| Get More Camouflages From Tasks | Whether completing tasks grants additional camouflage uses | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Decryptor.png" />Decryptor

#### **Crewmate Investigative**

Complete tasks to reveal letters from every player's original role name. Use
the revealed characters to decrypt the role codes. If enough letters are
revealed, the Decryptor can also alert configured evil teams. The Decryptor
tracks roles from the start of the game, not later role changes.

#### Game Options

| Name | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| Number Of Tasks For Letter Reveal | Tasks required to reveal another letter | Number | 1 |
| Alert Impostors Of Decryptor | Whether Impostors learn the Decryptor is present after enough letters are revealed | Toggle | True |
| Alert Neutrals Of Decryptor | Whether Neutrals learn the Decryptor is present after enough letters are revealed | Toggle | True |
| Number Of Letters Revealed For Evil Alert | Letters revealed before an evil alert triggers | Number | 3 |
| Extra Short Tasks | Extra short tasks added for the Decryptor | Number | 3 |
| Extra Long Tasks | Extra long tasks added for the Decryptor | Number | 2 |

---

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
| Dome Charges                                 | How many domes the Domesmith starts with                                                   | Number                                            | 2           |
| Tasks Required For Additional Dome Use       | Tasks needed to earn an extra dome use (0 = Off)                                           | Number                                            | 3           |
| Dome Size                                    | Visual / collision scale of each dome                                                      | Multiplier                                        | 0.25x       |
| Place Dome Cooldown                          | The cooldown on the place-dome button                                                      | Time                                              | 25s         |
| Place Dome Duration                          | The channel time needed to place a dome                                                    | Time                                              | 3s          |
| Dome Active Seconds                          | How long each dome stays active after placement                                            | Time                                              | 10s         |
| Allow Crewmate Kills In Dome                 | Whether Crewmate-aligned killers (Sheriff etc.) can still kill inside a dome               | Toggle                                            | False       |
| Dome Visible To                              | Who can see the dome on screen                                                             | Mode (Domesmith / NonImpostor / Crewmates / Everyone) | Domesmith |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Inspector.png" />Inspector

#### **Crewmate Investigative**

Inspect players during meetings to check whether they have a specific role.
Successful inspections can be published for everyone to see. With an alliance
modifier, the Inspector can also forge a role to publish a false identity.

#### Game Options

| Name | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| Inspect Uses Per Meeting | How many role checks the Inspector can make each meeting | Number | 3 |
| Can Inspect Same Person Again In Same Round | Whether the same player may be inspected more than once in a meeting | Toggle | False |
| Can Inspect Same Role Again In Same Round | Whether the same role may be checked more than once in a meeting | Toggle | False |
| Max Publish Uses | How many successful inspections the Inspector can publish | Number | 2 |
| Inspectable Roles | Which roles the Inspector can select: Crewmate, non-Crew, or all roles | Mode | All Roles |
| Delay Publishes To Next Meeting Start | Whether publishes appear at the next meeting instead of immediately | Toggle | False |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Mage.png" />Mage

#### **Crewmate Power**

The Mage is a Crewmate Power role with three spell abilities tied to a single
shared cooldown. Cycle between **Shock Shield** (give a player a shield that
kills any killer who attacks them), **Energize** (add an ability use to
crewmates and remove one from everyone else), and **Illusion** (hide a player
from killers for a short time). Use the spells to aid the crew or weaken the
Impostors.

#### Game Options

| Name                              | Description                                                            | Type                                  | Default       |
| --------------------------------- | --------------------------------------------------------------------- | ------------------------------------- | ------------- |
| Spell Cooldown                    | Cooldown shared by all three spells                                    | Time                                  | 25s           |
| Max Shock Shield Uses             | How many Shock Shields the Mage can cast (0 = ∞)                       | Number                                | 3             |
| Max Energize Uses                 | How many Energize casts the Mage can use (0 = ∞)                       | Number                                | 3             |
| Max Illusion Uses                 | How many Illusions the Mage can cast (0 = ∞)                           | Number                                | 3             |
| Shock Shield Duration             | How long a Shock Shield stays active                                   | Time                                  | 12.5s         |
| Who Sees The Shock Shield         | Who can see the Shock Shield on the target                             | Mode (Mage / Mage And Target / Teammates) | Mage And Target |
| Notify Mage When Target Attacked  | Whether the Mage is alerted when a shielded player is attacked         | Toggle                                | True          |
| Shock Shield Reacts To Interactions | Whether interactions (Veteran-style) also get killed by the Shock Shield | Toggle                              | True          |
| Energize Applies                  | When an Energize cast takes effect                                     | Mode (After Delay / After Meeting)    | After Meeting |
| Energize Delay                    | Delay before Energize applies (After Delay mode only)                 | Time                                  | 3s            |
| Neutral Benign role uses are      | How Energize changes a Neutral Benign target's ability uses           | Mode (Removed / Added / Ignored)      | Removed       |
| Illusion Duration                 | How long an Illusion hides the target                                  | Time                                  | 12.5s         |
| Illusion Target Knows             | Whether the hidden player knows they are illusioned                    | Toggle                                | False         |
| Crew Killing Sees Illusioned      | Whether Crew Killing roles can still see an illusioned player          | Toggle                                | True          |
| Neutral Evil Sees Illusioned      | Whether Neutral Evil roles can still see an illusioned player          | Toggle                                | True          |
| Neutral Benign Sees Illusioned    | Whether Neutral Benign roles can still see an illusioned player        | Toggle                                | True          |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Mentor.png" />Mentor

#### **Crewmate Power**

Teach a Crewmate another role for one round. In a meeting, choose a target and
a role to teach. Failed lessons are ignored or reported depending on the
options, and an evil target can be notified of the attempt. Taught roles expire
after the next round.

#### Game Options

| Name | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| Can Teach To Be Crewmate Killing | Whether lessons may grant a Crewmate Killing role | Toggle | False |
| Can Teach To Be Crewmate Power | Whether lessons may grant a Crewmate Power role | Toggle | False |
| Can Teach To Be Crewmate Investigative | Whether lessons may grant a Crewmate Investigative role | Toggle | False |
| Target Is Notified On Failed Attempt | Whether a target is told the lesson failed | Toggle | False |
| Notify Target Of Attempted Role | Whether the target learns the role they were supposed to receive | Toggle | True |
| Can Teach In First Meeting | Whether the Mentor can teach during the first meeting | Toggle | True |
| Tasks Needed To Teach Again | Tasks required before the Mentor can teach again | Number | 0 |
| Can Teach The Same Player More Than Once | Whether the same student may receive multiple lessons | Toggle | True |
| Rounds Needed To Teach Again | Rounds of Insomnia required before teaching again | Number | 1 |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Mole.png" />Mole

#### **Crewmate Support**

Dig vents around the map to connect a tunnel network.

#### Game Options

| Name                              | Description                                                                 | Type                                              | Default    |
| --------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------- | ---------- |
| Dig Cooldown                      | The cooldown on the Dig ability                                             | Time                                              | 25s        |
| Max Number Of Mole Vents Per Game | How many vents the Mole can dig in a single game                            | Number                                            | 4          |
| Earn More Vents After Tasks       | Whether finishing tasks grants extra vents to dig                           | Toggle                                            | False      |
| Tasks Required For Additional Vent | Tasks needed to earn an extra vent (shown when Earn More Vents is on)      | Number                                            | 3          |
| Time In Mole Vents Before Kick Out | How long a player may stay in the Mole vent network before being kicked out (only for roles that cannot normally vent, and the Mole itself) | Time | 10s |
| Mole Vent Cooldown                | The cooldown on the Mole vent button                                       | Time                                              | 10s        |
| Rounds Mole Vents Last            | How many rounds a dug vent stays before disappearing (0 = whole game)       | Number                                            | 2          |
| Who Can Use Mole Vents            | Which players may travel through the Mole's vents                           | Mode (Crewmates / Anyone / Mole)                  | Anyone     |
| Vent Visibility                   | When the dug vent becomes visible to others                                | Mode (Immediate / After Use / After Next Meeting) | Immediate  |
| Dig Delay                         | Channel time to dig a vent (shown when Vent Visibility is Immediate)        | Time                                              | 3s         |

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
| Place Portal Cooldown | The cooldown on the place-portal button                 | Time | 25s     |
| Place Portal Duration | The channel time needed to place a portal               | Time | 3s      |
| Enable Portals After First Meeting | When on, portals only become usable after the next meeting ends once both are placed | Toggle | False |
| Portalmaker Can Teleport To Own Portals | When on, the Portalmaker can teleport to either of their own portals from anywhere on the map (without standing on the other portal) | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Retributionist.png" />Retributionist

#### **Crewmate Killing**

When you get killed, you spawn on a random vent as the **Vengeful Soul** and get
a limited time to find and kill your killer. If you succeed, you get to live
again. If you fail, you become a normal ghost. Your killer cannot vent or report,
and Concealing Impostors and the Glitch cannot use their buttons.

#### Game Options

| Name                          | Description                                                            | Type                          | Default |
| ----------------------------- | ---------------------------------------------------------------------- | ----------------------------- | ------- |
| Revenge Timer (per map)       | Time the Vengeful Soul has to find and kill its killer (set per map: Skeld 30s, MIRA HQ 45s, Polus/Fungle 60s, Airship 90s) | Time | 30s     |
| Vengeful Soul Speed           | Speed multiplier applied to the Vengeful Soul                          | Multiplier                    | 1.00x   |
| Vengeful Soul Visible To      | Who can see the Vengeful Soul                                          | Mode (All / Evil / Killer)    | All     |
| Only Turn Into Vengeful Soul Once | Whether the Retributionist gets the revenge chance only on the first death | Toggle               | True    |
| Continues Game In Final 3      | Whether a living Retributionist keeps the game running in the final 3   | Toggle                        | False   |
| Revenge Breaks Through Shields | Whether the revenge kill bypasses shields                            | Toggle                        | False   |
| Revenge Triggers On Crewmate Kill | Whether revenge still triggers when a Crewmate-aligned killer (Sheriff, Veteran, etc.) is the one who kills the Retributionist | Toggle | False   |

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
| Max Beacons                  | How many beacons the Sentinel can place per game         | Number     | 3       |
| Place Beacon Cooldown        | The cooldown on the place-beacon button                    | Time       | 15s     |
| Place Beacon Duration        | The channel time needed to place a beacon                  | Time       | 3s      |
| Show Room Activity In Chat   | Whether meeting chat lists beacon room activity           | Toggle     | True    |
| Show Bodies Found In Beacon Rooms | Whether meeting chat also reports bodies found in beacon rooms | Toggle | False   |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Telecom.png" />Telecom

#### **Crewmate Support**

Transmit to a player to open a private chat!

#### Game Options

| Name                 | Description                                                        | Type                          | Default   |
| -------------------- | ----------------------------------------------------------------- | ----------------------------- | --------- |
| Telecom Is Anonymous | Whether the target does not see who transmitted to them           | Toggle                        | True     |
| Target Selection     | When the Telecom picks who to transmit to                         | Mode (Mid-Round / Meeting)    | Mid-Round |
| Transmission Delay   | Channel time to open the transmission (Mid-Round mode only)       | Time                          | 3s        |
| Transmission Cooldown | The cooldown on the Transmission ability (Mid-Round mode only)   | Time                          | 25s       |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Workhorse.png" />Workhorse

#### **Crewmate Power**

A Crewmate that gets a set number of extra tasks after they completed their original list. Completing this total list can give the crew an instant Crewmate win, but killers are alerted once you get closer to being done.

#### Game Options

| Name                                     | Description                                                                        | Type   | Default |
| ---------------------------------------- | ---------------------------------------------------------------------------------- | ------ | ------- |
| Extra Long tasks                         | Long tasks added to the extra list                                                 | Number | 2       |
| Extra Short tasks                        | Short tasks added to the extra list                                                | Number | 3       |
| Extra Common tasks                       | Common tasks added to the extra list                                               | Number | 1       |
| Notify Evils Of Finished Initial Task List | Whether evils are told when the Workhorse completes the original task list        | Toggle | True    |
| Extra Tasks Left When Revealed           | Extra tasks remaining at which the Workhorse is revealed to the evils with an arrow | Number | 2       |
| Workhorse Continues Game                 | Whether a living Workhorse keeps the game running (Power Crew)                     | Toggle | False   |

---

## Impostor Roles

### Bookie

#### **Impostor Support**

Gamble for a random positive or negative effect until the next meeting. The
**Roll** wheel lasts until a meeting and can grant extra vision, cooldown
changes, hallucinations, shuffled names, random abilities, and other temporary
effects. All effects are client-sided.

#### Game Options

| Name | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| Roll Cooldown | Cooldown between Bookie rolls | Time | 30s |
| Starting Uses | Rolls the Bookie starts with | Number | 1 |
| Kills Per Extra Use | Kills required to earn another roll | Number | 3 |
| Maximum Spins Per Round | Maximum wheel spins in one round | Number | 2 |
| How many Positive Effects you spin with | Number of positive outcomes in the wheel | Number | 5 |
| How many Negative Effects you spin with | Number of negative outcomes in the wheel | Number | 7 |
| How many rounds Positive Effects last | Duration of positive outcomes | Number | 1 |
| How many rounds Negative Effects last | Duration of negative outcomes | Number | 1 |
| Enable Light Headedness Effect | Whether the screen-shake effect can be rolled | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Cunctator.png" />Cunctator

#### **Impostor Concealing**

The Cunctator is an Impostor whose kills leave **delayed bodies**. When the
Cunctator kills, the victim's body does not appear immediately — it only spawns
after a configurable delay, giving the Cunctator time to walk away before the
body can be found or reported.

#### Game Options

| Name              | Description                                            | Type       | Default |
| ----------------- | ----------------------------------------------------- | ---------- | ------- |
| Body Spawn Delay  | How long after the kill the body becomes visible      | Time       | 10s     |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Deathnote.png" />Deathnote

#### **Impostor Killing**

Use **Note** on a player to add their name to the Deathnote. When the
Deathnote's holder dies, all still-noted players die too. Notes can be limited
by charges and duration, and can optionally be revealed after death.

#### Game Options

| Name | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| Note Cooldown | Cooldown between Note uses | Time | 15s |
| Note Duration | How long notes remain active (0 = permanent) | Time | 0s |
| Max Notes | Maximum players that can be noted | Number | 3 |
| Reveal Notes On Death | Whether living players see who was noted when the holder dies | Toggle | True |
| Suicide Trigger Notes | Whether suicide also triggers the Deathnote | Toggle | False |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Deadlock.png" />Deadlock

#### **Impostor Support**

The Deadlock is an Impostor that can temporarily disable all crewmate tasks.
During a **Lockdown**, crewmates cannot access or complete any tasks.
The Deadlock can also use a vanilla kill button, and gains more charges by
killing.

#### Game Options

| Name              | Description                                         | Type   | Default |
| ----------------- | --------------------------------------------------- | ------ | ------- |
| Lockdown Duration | How long a single lockdown lasts                    | Time   | 10s     |
| Lockdown Cooldown | The cooldown between lockdowns                      | Time   | 45s     |
| Initial Charges   | How many lockdown charges the Deadlock starts with  | Number | 1       |
| Charges Per Kill  | Bonus lockdown charges granted per successful kill  | Number | 1       |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Disruptor.png" />Disruptor

#### **Impostor Power**

A Disruptor calls random sabotages after kills. Sabotages can stack, and the
Disruptor's kill cooldown is faster while a sabotage is active. Configure
normal sabotage use and whether cooldowns are boosted during a disruption.

#### Game Options

| Name | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| Can Vent | Whether the Disruptor can use vents | Toggle | True |
| Can Sabotage Normally | Always, never, or only while the Disruptor is the last Impostor | Mode | When Solo |
| KCD Speed Multiplier During Sabotage | Kill cooldown multiplier while sabotage is active | Multiplier | 2.00x |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Mosquito.png" />Mosquito

#### **Impostor Power**

The Mosquito is an Impostor who kills at range by **launching a mosquito** that
flies to a target and stings it to death. Targeting works in one of two modes:
**Furthest** automatically sends the mosquito at the farthest valid player, or
**Selection Tablet** lets the Mosquito pick the target. The ability is
charge-based and can earn more charges per kill. **Aimbot Mode** makes the
mosquito home directly onto the chosen target.

#### Game Options

| Name             | Description                                                      | Type       | Default  |
| ---------------- | ---------------------------------------------------------------- | ---------- | -------- |
| Target Selection | How the mosquito picks who to sting                              | Furthest / Selection Tablet | Furthest |
| Sting Cooldown   | The cooldown on the sting ability                                | Time       | 25s      |
| Initial Charges  | How many stings the Mosquito starts with                         | Number     | 1        |
| Charges Per Kill | Bonus sting charges granted per successful kill                  | Number     | 1        |
| Aimbot Mode      | When on, the mosquito homes directly onto the chosen target      | Toggle     | False    |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Recruiter.png" />Recruiter

#### **Impostor Power**

The Recruiter is an Impostor who can recruit a non-Impostor during a meeting.
The target becomes a **Recruit** and joins the Impostors. The Recruit can use
**Change Role** to choose one of three random Impostor roles. The Recruiter can
optionally change their own role after a successful recruitment.

#### Game Options

| Name                             | Description                                                                 | Type   | Default |
| -------------------------------- | --------------------------------------------------------------------------- | ------ | ------- |
| Recruited Impostor Becomes Assassin | Whether the recruited player also receives Impostor Assassin behaviour | Toggle | True |
| Recruiter Can Choose A New Role After Recruiting | Whether the Recruiter can change role after recruiting | Toggle | True |
| Role Change Can't Pick Existing Impostor Roles | Whether role choices are limited to roles not already in play | Toggle | True |
| Changed Role Must Be Guessed As | Whether the chosen role is guessed as the original role, new role, or either | Mode | Original Role |

#### **Recruit**

The Recruit is the player converted by a Recruiter. It has no random
assignment entry and only appears through recruitment. Use **Change Role** to
choose one of three available Impostor roles.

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

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Ritualist.png" />Ritualist

#### **Impostor Killing**

Perform a ritual and guess a player's role. A correct guess marks the player
for elimination; an incorrect guess raises the next ritual cooldown. Correctly
guessed players can be eliminated during a round or at the next meeting,
depending on the selected mode.

#### Game Options

| Name | Description | Type | Default |
| ---- | ----------- | ---- | ------- |
| Maximum Eliminations | Maximum correctly guessed players that can be marked | Number | 3 |
| Ritual Cooldown | Cooldown between rituals | Time | 25s |
| Cooldown Increase Per Incorrect Ritual | Extra cooldown added after a failed guess | Time | 15s |
| When To Eliminate Correctly Guessed Players | Eliminate immediately or during meetings | Mode | Immediately |
| Can Guess Crewmate Investigative Roles | Whether Crewmate Investigative roles can be guessed | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Summoner.png" />Summoner

#### **Impostor Power**

The Summoner is an Impostor who can **recruit a dead Crewmate or Neutral** to
return as the Impostor afterlife **Revenant**. Earn a summon by getting kills
(threshold configurable). During the next meeting, tap the toggle on a dead
player's nameplate to mark them; when voting ends they rise as the Revenant,
spawn at a random vent, and serve the Impostors until caught. Only one
Revenant can be active at a time — recruit again after it dies.

A summoned Revenant does not count toward the **final-4** Impostor win check:
the Revenant cannot win the game on its own, so the Impostors still need to
reach the normal kill threshold with their living members.

#### Game Options

| Name                          | Description                                                       | Type       | Default |
| ----------------------------- | ----------------------------------------------------------------- | ---------- | ------- |
| Kills Required For Summon     | Kills the Summoner must score before each summon becomes available | Number    | 3       |
| Revenant Kill Cooldown        | The Revenant's kill cooldown                                      | Time       | 25s     |
| Revenant Vent Cooldown        | The Revenant's vent-entry cooldown                                | Time       | 20s     |
| Revenant Max Vent Time        | How long the Revenant can stay in a vent before being ejected     | Time       | 10s     |
| Revenant Sees Living Roles    | Whether the Revenant sees living players' roles                   | Toggle     | False   |

---

## Neutral Roles

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Cupid.png" />Cupid

#### **Neutral Benign**

Use Matchmake to make two people fall in love next round! You can Bestow your lovers to protect them once they are in love.
You will win if your lovers survive in the end.
Cupid will change into a configured role or die after a lover's death.

#### Game Options

| Name                              | Description                                                                                  | Type                                                                       | Default          |
| --------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ---------------- |
| Matchmake Cooldown                | The cooldown on the Matchmake ability                                                        | Time                                                                       | 10s              |
| Bestow Cooldown                   | The cooldown on the Bestow (protect) ability                                                 | Time                                                                       | 25s              |
| Bestow Duration                   | How long a Bestow shield stays active                                                        | Time                                                                       | 10s              |
| Show Protection                   | Who can see the Bestow shield                                                                | Mode (Cupid / Cupid And Lovers / Everyone)                                 | Cupid And Lovers |
| When A Lover Dies, Cupid          | What Cupid becomes when one of its lovers dies                                               | Mode (Becomes Crewmate / Amnesiac / Survivor / Mercenary / Jester / Dies)  | Becomes Amnesiac |
| Lovers Know Cupid Exists          | Whether the lovers are told Cupid paired them                                                | Toggle                                                                     | True             |
| Cupid Knows Lovers' Roles         | Whether Cupid sees the lovers' roles                                                         | Toggle                                                                     | True             |
| Protect Lovers Separately         | Whether each lover can be Bestowed individually instead of both at once                      | Toggle                                                                     | False            |
| Cupid is revived on Lovers Revive | When **When A Lover Dies** is set to **Dies** and both lovers are revived together (requires "Both Lovers Die And Revive Together"), Cupid is revived too | Toggle | False |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Duellist.png" />Duelist

#### **Neutral Outlier**

Challenge a shipmate to a duel! You are anonymous to the challenger and are separated from the other shipmates.
Both you and the challenger get teleported to the closest two rooms and then you have to fight it out. If you win a set amount of duels you win alone or leave in victory. But watch out. You also have a limited amount of lives. If you lose your last life, you die (and pray for an Altruist).

#### Game Options

| Name                     | Description                                            | Type       | Default |
| ------------------------ | ----------------------------------------------------- | ---------- | ------- |
| Duel Cooldown            | The cooldown on the Duel ability                       | Time       | 40s     |
| Duel Speed Boost         | Speed multiplier applied to both players during a duel | Multiplier | 1.10x   |
| Duels Needed To Win      | How many duels the Duelist must win to claim victory   | Number     | 4       |
| Duels Lost Before Dying  | How many duel losses kill the Duelist                  | Number     | 2       |
| When Victorious          | Whether the Duelist wins alone or leaves in victory    | Win Alone / Leave In Victory | Win Alone |
| Duelers Spawn            | Where both players spawn when a duel starts: Close (default), Far (two fixed far-apart points per map) or Random | Close / Far / Random | Close |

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
| Bomb Timer         | How long the bomb timer lasts once it starts     | Time       | 20s     |
| Give Bomb Cooldown | The cooldown on the Give Bomb ability            | Time       | 25s     |
| Frag Can Vent      | Whether the Frag can use vents                   | Toggle     | False   |
| Cleric Cleanse Defuses Frag | Whether a Cleric cleanse removes the bomb from the holder | Toggle | True |
| Frag Negates Veteran Alerts | Whether a Veteran on alert still dies to the bomb | Toggle | True |
| On Timelord Rewind | What happens to the bomb timer when a Timelord rewinds | Pause Timer / Rewind Timer | Pause Timer |


---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Innocent.png" />Innocent

#### **Neutral Evil**

The Innocent is a Neutral role that wins by taunting another player into
killing them. If the taunted killer is voted out in the next meeting, the
Innocent wins.

#### Game Options

| Name                     | Description                                           | Type       | Default |
| ------------------------ | ----------------------------------------------------- | ---------- | ------- |
| Taunt Cooldown           | The cooldown on the Taunt ability                     | Time       | 25s     |
| Can Taunt in First Round | Whether the Innocent can use Taunt before any meeting | Toggle     | False   |
| Taunted Player Can Report Body | Whether the taunted killer can still report the Innocent's body | Toggle | False |
| Taunts Break Shields     | Whether a taunted killer's attack goes through the Innocent's shield (Ruthless-like) | Toggle | True |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Monster.png" />Monster

#### **Neutral Killing**

Eat nearby players to trap them. If you make it to the next meeting, everyone
you've eaten is killed for real. If you die first, they're released instead.

#### Game Options

| Name                                 | Description                                                                 | Type   | Default |
| ------------------------------------ | --------------------------------------------------------------------------- | ------ | ------- |
| Devour Cooldown                      | The cooldown on the Devour ability                                          | Time   | 20s     |
| Devour Cooldown Increase Per Victim  | Extra cooldown added for each player currently in the stomach               | Time   | 5s      |
| Max Num of Players in Stomach        | How many players the Monster can hold at once (∞ = unlimited)               | Number | ∞       |
| Devour Animation Visible To Everyone | Whether everyone sees the devour animation instead of only Monster & victim | Toggle | False   |
| Monster Can Vent                     | Whether the Monster can use vents                                           | Toggle | False   |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Opportunist.png" />Opportunist

#### **Neutral Evil**

The Opportunist is a Neutral role that wins by collecting votes on the same
targets they vote for. After the Opportunist votes a player, every other vote
on that target during the meeting counts toward their win goal. Use the Wildcard button to count Skip votes once.

#### Game Options

| Name                          | Description                                                   | Type       | Default |
| ----------------------------- | ------------------------------------------------------------- | ---------- | ------- |
| Required Number of Votes      | How many collected votes the Opportunist needs to win         | Number     | 15      |
| Max Votes Collected Per Meeting | Cap on how many votes the Opportunist can collect in a single meeting | Number | 5      |
| Opportunist can use Wildcard  | Adds a one-time Wildcard meeting button that auto-targets the eventual majority vote | Toggle | False |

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

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Thief.png" />Thief

#### **Neutral Killing**

The Thief is a Neutral Killing role that steals modifiers from other players and
kills to be the last one standing. Use your **Pickpocket** ability on a nearby
player to either take one of their modifiers, or, if they have none, gain a random
one. Crewmate, Universal, Neutral and Impostor modifiers can all be stolen; the
**Saboteur** modifier cannot. Stealing an Impostor **Assassin** or **Double Shot**
turns it into its Neutral Killing version, and taking a Double Shot without an
Assassin grants the Assassin as well. Stolen modifiers are applied to the Thief and
appear in the end-game summary. Stealing **Lover** re-links the Thief with the
victim's partner; the victim is no longer in the pair. The Thief only ever
interacts with Town of Us and Divani Mods modifiers.

#### Game Options

| Name                  | Description                                                   | Type       | Default |
| --------------------- | ------------------------------------------------------------- | ---------- | ------- |
| Max Stolen Modifiers               | How many modifiers the Thief can hold at once                 | Number     | 5       |
| Kill Cooldown                      | The cooldown on the Kill ability                              | Time       | 25s     |
| Pickpocket Cooldown                | The cooldown on the Pickpocket ability                        | Time       | 25s     |
| Pickpocket Duration                | The channel time needed to complete a Pickpocket              | Time       | 3s      |
| Stealing Lover Breaks Their Heart  | When stealing **Lover**, the player who lost it dies heartbroken after the pair is swapped | Toggle | True |
| Thief Can Vent                     | Whether the Thief can use vents                               | Toggle     | True    |

---

### <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Watcher.png" />Watcher

#### **Neutral Killing**

Call out Red Light, Green Light. Anyone who moves during Red Light after the Grace Period dies.

#### Game Options

| Name                                              | Description                                                                          | Type   | Default |
| ------------------------------------------------- | ------------------------------------------------------------------------------------ | ------ | ------- |
| Green Light Min Duration                          | Shortest a Green Light phase can last                                                | Time   | 2s      |
| Green Light Max Duration                          | Longest a Green Light phase can last                                                 | Time   | 10s     |
| Red Light Duration                                | How long each Red Light phase lasts                                                  | Time   | 4s      |
| Red Light Grace Period                            | Grace time at Red Light start before movement kills                                  | Time   | 0.4s    |
| Red Light, Green Light Loops                      | How many red/green cycles per activation                                             | Number | 2       |
| Kill Cooldown                                     | The Watcher's kill cooldown                                                          | Time   | 25s     |
| Watch Cooldown                                    | The cooldown on the Watch (Red Light, Green Light) ability                           | Time   | 25s     |
| Initial Watch Charges                             | How many Watch charges the Watcher starts with                                      | Number | 0       |
| Kills Required for Extra Watch Charge             | Kills needed to earn each additional Watch charge                                    | Number | 3       |
| Punish Movers Instantly                           | Whether moving during Red Light kills instantly instead of on a delay               | Toggle | True    |
| Link Watch & Kill Cooldowns                       | Whether the Watch and kill buttons share a cooldown                                 | Toggle | True    |
| Kills during Red Light, Green Light count towards next charge | Whether kills during Red Light, Green Light earn charge progress (shown when cooldowns unlinked) | Toggle | False |
| Enable Gunshot Sound effect on Deaths             | Whether a gunshot sound plays on Red Light kills                                     | Toggle | True    |
| Block Sabotage during Red Light, Green Light      | Whether sabotage is disabled during Red Light, Green Light                           | Toggle | True    |
| Disable Emergency Button during Red Light, Green Light | Whether the emergency button is disabled during Red Light, Green Light           | Toggle | True    |
| Ghostwalkers Must Freeze                          | Whether ghost-walking players must also freeze during Red Light                     | Toggle | True    |
| Watcher Can Vent                                  | Whether the Watcher can use vents                                                   | Toggle | True    |

---

# Modifiers

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Armored.png" />Armored

### **Universal**

You are protected from a set amount of attacks. Your tally of protections will update after a meeting, if you haven't already died at that point.

### Game Options

| Name               | Description                                  | Type   | Default |
| ------------------ | -------------------------------------------- | ------ | ------- |
| Attacks to Survive | How many attacks the Armored player survives | Number | 1       |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Beartrap.png" />Bear Trap

### **Crewmate Postmortem**

A Crewmate with Bear Trap freezes their killer when they die. While trapped,
the killer cannot move or report the body, giving the crew a chance to catch
them near the kill.

### Game Options

| Name                      | Description                                                | Type       | Default |
| ------------------------- | ---------------------------------------------------------- | ---------- | ------- |
| Bear Trap Freeze Duration | How long the killer is frozen after triggering Bear Trap   | Time       | 4s      |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Betrayer.png" />Betrayer

### **Alliance (Impostor only)**

An Impostor alliance modifier that turns on their own team. They win like a Neutral Killer: be the last killer standing. Impostors will gain information about the Betrayer's identity when only a set number of people are alive, or if one Impostor is killed when you have more than 2 Impostor-aligned people. Betrayers never win together with the Impostors.

### Game Options

| Name                 | Description                                              | Type   | Default |
| -------------------- | -------------------------------------------------------- | ------ | ------- |
| Can Sabotage         | Whether the Betrayer can still call sabotages            | Toggle | True    |
| Has Impostor Vision  | Whether the Betrayer keeps Impostor vision               | Toggle | True    |
| Kill Cooldown        | The Betrayer's kill cooldown                             | Time   | 17s     |
| Reveal At Players Left (2 Imp-Aligned)  | Alive players left at which the Impostors learn who the Betrayer is, while 2 Impostor-aligned players are alive | Number | 5 |
| Reveal At Players Left (3+ Imp-Aligned) | Alive players left at which the Impostors learn who the Betrayer is, while 3 or more Impostor-aligned players are alive | Number | 8 |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Blindspot.png" />Blindspot

### **Crewmate**

A Crewmate with the Blindspot modifier does not cause the red camera indicator
to light up when they view cameras. Useful for sneakier information gathering.

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Bloody.png" />Bloody

### **Crewmate**

A Crewmate with **Bloody** leaves a **trail of red footprints** on the map for whoever kills them.
The trail follows the killer for a configurable duration; spacing can be by **distance walked** or **time**, and each footprint fades on its own schedule. Options also control size, whether prints appear in vent areas, and fade timing.

### Game Options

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
| Chance to Break   | Chance that an interaction actually breaks the Fragile player           | Percentage | 100%    |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Incompetent.png" />Incompetent

### **Crewmate**

A Crewmate with **Incompetent** cannot fix sabotages. Sabotage consoles won't
light up or respond for them, so they have to rely on other crewmates to undo
reactor, oxygen, lights, and comms.

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Memento.png" />Memento

### **Universal Postmortem**

A player with **Memento** reveals information about their identity to **living
players** in meetings after they die. What is shown depends on **Reveal Mode**:
the full **Role**, their **Alignment**, or their **Faction** (Crewmate /
Impostor / Neutral). Optional **Show Held Modifiers** lists every modifier the
Memento holder had under their nameplate in meetings — useful for catching bait,
but also risky if you were the bait.

### Game Options

| Name                 | Description                                                                 | Type       | Default |
| -------------------- | --------------------------------------------------------------------------- | ---------- | ------- |
| Reveal Mode          | What living players see in meetings: full role, alignment, or faction       | Enum       | Role    |
| Show Held Modifiers  | Whether the holder's modifier list is shown under their name in meetings    | Toggle     | True    |
| Reveal If Ejected    | Whether being ejected still triggers the Memento reveal                     | Toggle     | True    |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Misvote.png" />Misvote

### **Universal**

Someone with the Misvote modifier will always vote randomly, even when they skipped voting, removing the vote from the original vote target.

### Game Options

| Name                                | Description                                                                                       | Type   | Default |
| ----------------------------------- | ------------------------------------------------------------------------------------------------- | ------ | ------- |
| Misvoted Prosecutor Prosecutes Random | When on, a Prosecutor with Misvote prosecutes a random player instead of their chosen target    | Toggle | True    |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Nullified.png" />Nullified

### **Impostor**

An Impostor with **Nullified** is immune to kill debuffs (Bait, Frosty,
Diseased, Bloody, Aftermath, Noisemaker, Bear Trap). When **Silences Celebrity**
is enabled, killing a Celebrity also does not announce their death.

### Game Options

| Name               | Description                                                  | Type   | Default |
| ------------------ | ------------------------------------------------------------ | ------ | ------- |
| Silences Celebrity | Whether killing a Celebrity does not announce their death    | Toggle | False   |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Ruthless.png" />Ruthless

### **Impostor**

A Ruthless Impostor's kills bypass Medic shields, Guardian Angel protection and
Survivor vests. The **first-death shield** is never bypassed. When attacking an alerted or Shock Shielded shipmate both die

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Shuffle.png" />Shuffle

### **Universal**

A Shuffle player can press a button to **teleport every living player to a
random other player's position**. Great for chaos and escape plays. Ghosts
are excluded from the shuffle; dead bodies can optionally be shuffled too.

### Game Options

| Name                | Description                                                 | Type       | Default |
| ------------------- | ----------------------------------------------------------- | ---------- | ------- |
| Shuffle Uses        | How many times a Shuffle holder can press the button        | Number     | 1       |
| Shuffle Cooldown    | Cooldown between Shuffle button uses                        | Time       | 30s     |
| Shuffle Dead Bodies | Whether dead bodies also get shuffled                       | Toggle     | True    |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Skilled.png" />Skilled

### **Crewmate**

A Crewmate with **Skilled** can fix **two-part sabotages on their own** — both
sides of reactor and oxygen can be cleared single-handed without needing a
second player.

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Sniper.png" />Sniper

### **Neutral Killing**

A Neutral Killing player with Sniper kills from farther away without
teleporting to the target. Their kill range is multiplied up to long kill
distance. (Does not apply to Serial Killer.)

### Game Options

| Name                     | Description                                             | Type       | Default |
| ------------------------ | ------------------------------------------------------- | ---------- | ------- |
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
shenanigans). Sprout only handles Town of Us and Divani Mods modifiers.

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/Strong.png" />Strong

### **Crewmate**

A Crewmate with **Strong** **cannot be guessed** in meetings — Guesser-style
roles that try to guess their role will fail, making Strong a safe identity
to bait with.

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/TacticalInsertion.png" />Tactical Insertion

### **Universal Utility**

Mark your current position with the **Tactical Insertion** button. After the next
meeting you respawn at the marked spot instead of the normal meeting spawn area.
The mark is cleared once you respawn (or at the end of the round). On maps where you choose your spawn (Airship, looking at you), Tactical Insertion is always a spawn option if one is placed.

### Game Options

| Name                        | Description                                   | Type   | Default |
| --------------------------- | --------------------------------------------- | ------ | ------- |
| Tactical Insertion Uses     | How many times the holder can mark a spot     | Number | 1       |
| Tactical Insertion Cooldown | The cooldown on the Tactical Insertion button | Time   | 25s     |

---

## <img width="2.5%" src="https://raw.githubusercontent.com/DivaniNL/TownOfUsMiraDivaniModsAddOn/main/Resources/Icons/UAV.png" />UAV

### **Universal Utility**

Call in a UAV: while active, open the map to see everyone walking around. If
configured, teammates can see this effect too. Enemy teams are alerted about an
active enemy UAV.

### Game Options

| Name                    | Description                                                       | Type                          | Default  |
| ----------------------- | ----------------------------------------------------------------- | ----------------------------- | -------- |
| UAV Uses                | How many times the holder can call in a UAV                       | Number                        | 1        |
| UAV Duration            | How long a UAV stays active once called                           | Time                          | 30s      |
| UAV Cooldown            | The cooldown on the UAV ability                                   | Time                          | 30s      |
| UAV Shows Player Colors | Whether the map shows player colors instead of blank dots         | Toggle                        | False    |
| Notify Players of UAV   | Whether enemy teams are alerted about an active enemy UAV         | Toggle                        | True     |
| Friendlies Share UAV Map | Whether teammates can see the UAV map effect too                 | Toggle                        | False    |
| Reveal Mode             | How positions are shown: constant or a sweeping radar             | Mode (Constant / Sweeping)    | Constant |
| Radar Sweep Interval    | Seconds between radar sweeps (Sweeping mode only)                 | Time                          | 1s       |
