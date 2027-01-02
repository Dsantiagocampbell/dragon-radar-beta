# Dragon Radar: how to use it

Dragon Radar is a fan-made client and helper for Dragonball Evolution (DBE), for Windows and Android. You play in it as in any MUD client. It also draws the map, remembers creatures, shops and quests, and can hunt, train, explore and travel for you while you watch.

**New here?** Read [Install](#1-install), [First five minutes](#2-first-five-minutes) and [Staying in control](#3-staying-in-control). Look up the rest when you need it.

**Something wrong, or an idea?** [Send your log with a comment](#10-tell-us-what-happened). That is what this beta is for.

| | |
|---|---|
| [1. Install](#1-install) | [7. Map: see it, tap it, go there](#7-map-see-it-tap-it-go-there) |
| [2. First five minutes](#2-first-five-minutes) | [8. Auto: macros, triggers, scripts](#8-auto-macros-triggers-scripts) |
| [3. Staying in control](#3-staying-in-control) | [9. More: login, alerts, other clients](#9-more-login-alerts-other-clients) |
| [4. Play](#4-play) | [10. Tell us what happened](#10-tell-us-what-happened) |
| [5. Hunt](#5-hunt) | [11. Useful commands](#11-useful-commands) |
| [6. Sensei: ask it anything](#6-sensei-ask-it-anything) | [12. Problems and answers](#12-problems-and-answers) |

The pictures were taken with a practice copy of the game, so your numbers will differ.

---

## 1. Install

### Windows

1. Download **[DragonRadar-Beta-Windows.zip](https://github.com/Dsantiagocampbell/dragon-radar-beta/releases/latest/download/DragonRadar-Beta-Windows.zip)**.
2. Right-click it and choose **Extract All**. Do not run it from inside the zip.
3. Open the new folder and double-click **Start Dragon Radar.bat**. The app opens in your browser.
4. If Windows shows a blue "Windows protected your PC" box, choose **More info**, then **Run anyway**. It appears because the app is new and has no paid certificate.

There is nothing else to install. Keep the browser tab open while Dragon Radar is hunting or training.

### Android

You need Android 8 or newer on a 64-bit phone (nearly all phones since 2017).

1. On the phone, open **[DragonRadar-Beta-Android.apk](https://github.com/Dsantiagocampbell/dragon-radar-beta/releases/latest/download/DragonRadar-Beta-Android.apk)** and let it download (74 MB).
2. Tap the finished download. Android asks whether your browser may install apps: allow it, then go back and tap **Install**.
3. If Play Protect says it does not know the app, choose **More details**, then **Install anyway**.
4. Open **Dragon Radar Beta**. Allow notifications and, if asked, let it ignore battery saving. Without those, Android may close it when the screen is off.

There is no iPhone version.

### Updating

Open **More**, then the **Sync** card, and press **Check for updates**. When a newer beta is out, press **Update now**. If it says the download does not match its checksum, a newer beta had just come out: press **Check for updates** again, then **Update now**. Your settings, maps and logs stay. No GitHub account or token is needed.

---

## 2. First five minutes

![The app before connecting](images/start.png)

1. Press **Connect** at the top.
2. Type your character's name, press Send, then your password, as in any client. **Hide input / no history** is ticked while you log in, so the password is hidden and not remembered.
3. Once you are in, **Login complete** ticks itself. If it does not, tick it yourself. Nothing is logged or automated before that.
4. Type `look`, then `score`. Dragon Radar now knows where you are and how strong you are.
5. If you wear a scouter, open **Map** and press **Refresh map**. The planet appears and you are the ringed square.

You do not start from nothing. The app comes with what has been learned so far: over 4,600 rooms, 8 planet maps, creatures and where they stand, shops and their stock, and 18 quests. Each update adds more, and never removes what you found yourself.

---

## 3. Staying in control

- **Stop** (top right, or the **Esc** key, or type `/stop`) ends everything Dragon Radar is doing.
- **Typing a command yourself** also takes over from most things that are running. Talking does not: `say`, `tell`, `snet`, `gtell` and the like go to the game while your hunt or walk carries on.
- Buttons marked **(LIVE)** send commands to the game. **Preview** shows the plan and sends nothing. Try Preview first.
- **BotCheck:** if staff send one, automation stops and you get an alert. Answer it yourself. The app never answers for you. People talking about a BotCheck on a channel, your own words and the help page about it stop nothing. After one, turn **Keep Zanzoken up**, `/buffs on` and `/onsight on` back on yourself.
- **Stay at your keyboard or phone.** Follow DBE's own botting rules (`help botting` in the game). The app will not use public channels, mine ore or bid in auctions for you.
- **Leaving the screen:** on a phone, what you started goes on when you look at another app; open Dragon Radar and press **Stop** to end it. On a PC, a hidden or minimized window stops it.
- It never picks a fight with another player, and its hunts never attack tier bosses, shopkeepers or quest givers. Only you can send it to one, by typing `/hunt` with that boss's name. It knows the game's own boss list (`help tier`): when such a boss is in your room you get a warning with its power level, and if it attacks you, the app flees at once instead of fighting back.

---

## 4. Play

![Playing on Windows](images/play.png)

| Part | What it does |
|---|---|
| Top bar | Your power level, and what Dragon Radar is doing right now |
| Black screen | The game. **Screen size** makes the text area bigger, **Fullscreen MUD** hides everything else |
| Command box | Type and press Enter. Up and down bring back earlier commands, **Tab** takes a suggestion |
| Arrow keys | Walk, when the command box is empty |
| **Move** pad and **Joysticks** | Walk by tapping or dragging, handy on a phone |
| Magnifying glass | Find any card or setting by name |

Typing shortcuts: `#3n2e` walks three north and two east, and `look;score` sends both.

### Chat: read and talk while a hunt runs

<img src="images/phone-chat.png" width="260" alt="The Chat under the game on a phone">

Press **Chat** on the Play tab. On a wide PC window the chat is always there, beside the game.

- It shows what people tell you, say in your room, and write on the channels, to your group and in your clan. The number on the button counts what you have not read.
- **Tap a line to answer it.** That fills in the channel or the player. Or choose where to talk above the box: Scouter net, Say, Tell one player, Group, Clan or Newbie.
- **Talking never stops what is running.** Hunts, walks and rests go on. The same words typed in the command box do not stop them either, and neither does opening a help page (`help clans`).
- A line marked **(sent)** went out, but the game has not shown it back. If it stays like that, look at the game screen for the reason; for `tell` you must wear a scouter.
- **Channels and tells on the game screen** can be shown, hidden while automation runs, or always hidden. Hidden lines are still in the Chat. Words said in your room always stay on the game screen too.
- The Chat keeps the last 200 lines of this game. Tells to you are also kept in `/inbox`.

### On a phone

The Play tab looks like the Fado MUD client: a title bar, the game from edge to edge, two joysticks near the top and the command bar at the bottom.

<img src="images/phone-play.png" width="260" alt="Playing on a phone"> <img src="images/phone-menu.png" width="260" alt="The menu of the Play tab">

- **Joysticks:** the left one goes up and down, the right one walks north, east, south and west (the game has no diagonal moves). The letters that light up are the exits of the room. Hold to keep walking: it takes the next step when the next room shows, and stops where there is no way on; let go and push again to try anyway. Tap for `look`. They step aside while the keyboard is open.
- **The three keys** beside the command box: send, earlier command, later command. With the keyboard closed they leave it closed, so you can walk with the joysticks and tap send to repeat your last command. Tap the box when you want to type; typing replaces the last command.
- **The three dots** at the top right open the menu: the other tabs, **Stop everything**, connect and disconnect, joysticks on or off, command suggestions, theme (dark, light, system or Galo), text size and clear screen. An orange dot means one of the tabs has something new.
- While something runs, the title bar says what it is, with a red **Stop** beside it.
- **Fado text colours** in the menu gives the game text Fado's softer colours. **Dragon Radar look** goes back to the earlier Play tab, and **Fado look** there returns.
- **Theme** in the menu switches the whole app between **Dark**, **Light**, **System** (as your phone is set) and **Galo**, the dark theme in black and white with a gold star. It is also under **More**, **Display**, on every device. The game screen itself stays black in every theme, because the game's colours are made for it.

<img src="images/phone-light.png" width="260" alt="The Play tab in light colours"> <img src="images/phone-light-hunt.png" width="260" alt="The Hunt tab in light colours">

On the other tabs, all six are along the bottom:

<img src="images/phone-hunt.png" width="260" alt="Choosing a hunt on a phone"> <img src="images/phone-map.png" width="260" alt="The map on a phone">

---

## 5. Hunt

### Your first hunt

New to the game, or not sure where to go? Start with the [Leveling guide](#leveling-guide-where-you-level-fastest).

1. Go to the area you want to hunt in and type `look`.
2. Open **Hunt**, then **Hunt: fight approved creatures**, and press **Where I am**.
3. Tick the creatures you want. Only ticked ones are fought. **Tick the best 5 in these zones** chooses for you, and **Tick the event creatures** ticks the season's. The search box finds a creature by name, also on other planets. Creatures of an event that is over, such as November's turkeys, are left out until the event is back; the search still finds them.
4. Untick **Keep going until I stop it** and set **Kills** to 5 until you trust it. Set **Rest below %** (50 to 95) and **Flee at %** (30 to 80). A number outside that is set to the nearest one allowed.
5. Press **Preview**, then **Hunt (LIVE)**.

**To keep hunts out of an area**, tap its name at the top of the list. Tap once to open an area, and once more to switch it off: the name is crossed out and says **off**. The creatures stay ticked for the other areas where they live. If you press Hunt while you stand in an area that is off, Dragon Radar goes to another one, or tells you when it knows none. Tap the name again, or type `/go <that area> and hunt`, to switch it on. **untick all** beside an area takes away the ticks of its creatures everywhere.

**You start in a town.** Shops and recall areas have nothing to hunt. `/hunt` there goes to a hunting ground on the same planet by itself: where your ticked creatures live, or else the best place Sensei knows for you. It says where it is going. If it knows none, it stops and tells you. In a Peaceful room nobody can fight, so a hunt walks on.

**It stands there and does not fight.** The creatures there may be ticked and still be left alone, because they are too strong for you now. The hunt then says which ones, why, and where you would do better.

To change what a running hunt fights, tick or untick creatures and press **Hunt with these ticks (LIVE)**, the same button. It restarts the hunt with your new list, also when you started it with `/hunt` in Fado or another client. Preview works only while nothing runs.

![Choosing creatures](images/hunt-pick.png)

**Not sure where to hunt?** The orange box is Sensei's suggestion for your level. **Use Sensei's pick** fills everything in, and **Why, and other places** opens the Leveling guide. Or tick **Let Sensei choose what to hunt**, and it tries creatures and keeps the ones worth your time. What you ticked yourself is always hunted too. When a hunt walks past a creature, it says why.

A creature marked **not seen since** a date has left, usually with an old event. It is not suggested or counted any more.

### Leveling guide: where you level fastest

The first card on the **Hunt** tab, and `/level` in the command box. It is made for the character you are playing, so type `score` once after you log in.

<img src="images/leveling-guide.png" width="560" alt="Leveling guide">

- **Up to five places**, those you can go to first. Each shows the experience a minute, how long a level takes, what to fight, how far it is, and what to be careful of.
- **Go and hunt there** travels to the place and hunts until you press **Stop**. In the place itself the button is **Hunt here**. A trip to another planet can cost a ship fare.
- **Tick these** only ticks the creatures, so you can start the hunt yourself.
- **Start here** appears below level 1,000: your race's newbie zone, with a button that walks there.
- **Event creatures** appears while the season runs: what one kill is worth to you, a button that looks for them, and one that turns on [Kill on sight](#kill-on-sight).
- **Coming up** shows your next goal, transformation and gear, with the time to each. Set a goal with `/goal level 10000`; type `learn` once so it knows your transformations.

Before your first kills it lists places to try. A creature nobody has fought or read with a scouter gets a warning instead of a button, because its strength is not known.

The numbers come from your own kills and the time they really took, at the experience multiplier of now. A `~` marks an estimate. After a few kills in a new place, press **Refresh**.

### How it fights

![Where, how to fight, loot](images/hunt-fight.png)

| Setting | Choices |
|---|---|
| **Where** | Right where you stand, from a Peaceful room, or Castle Vegeta (Super Saiyan only) |
| **How to fight** | Clear whole rooms (AOE mode), area attack on packs, one at a time, or melee |
| **Loot** | Every kill, only in hunts, only your own kills, or never |
| **Keep going until I stop it** | When worn out it recalls, drinks, sleeps and walks back (Androids camp and terminate instead). No time limit |

**Water and food at your recall.** Every rest also takes care of thirst and hunger. If your recall room has no fountain, the hunt walks to the nearest well, pond or fountain up to three steps away, drinks and comes back: on Cereal that is the well in Branflake Village's Town Square. It picks up food that lies free on the ground near your recall, such as the sandwiches on Vegeta and the steaks on Subzero, and it eats food you bought and carry. It never buys anything by itself, so on Cereal stock up at the butcher's now and then. Resting in your clan's hall, it drinks there first if the hall has water.

**Equipment that falls to the ground.** What a boss wore never goes into its corpse, so the game's own looting leaves it lying there. Dragon Radar picks it up when the game shows that the kill was yours, in hunts and in fights of your own, following the Loot setting above. It never takes anything from another player's kill. In a group it tells you what fell and leaves it there, because the group settles who gets it. When a flee took you out of the room first, it names the item and the room, so you can go back before it is gone.

Choices follow your race: a Saiyan sees Final Flash and Final Shine, other races see their own attacks.

![A hunt running](images/hunting.png)

### AOE mode: whole rooms at once

The fastest way to level where creatures stand in crowds. `/aoe on` switches it on, `/hunt aoe` starts such a hunt where you stand, `/aoe off` goes back to one at a time.

- It casts your race's area attack, or Chaos Bomb if you have learned it, and keeps whichever does more damage. While creatures of the room are known to be standing it casts again at once; then it looks, loots once and moves on.
- **Your group can stand beside you.** The game's help says these attacks do not work on other players, so group members no longer make the hunt fight one at a time. A Look shows players by their looks, not their names, so Dragon Radar types `group` once and goes by the members' races. Burst Shockwave and Diffusion Bullet are the exception: their help does not say so, and Dragon Radar does not use them next to a group member.
- **Everyone in the group can cast.** A member who follows the leader with **Assist my leader** on and `/aoe on` clears the leader's room with their own area attack too.
- It fights one at a time, and says why, when anybody who is not in your group is there, or a creature that is not ticked, a boss, or something too strong for a few casts. A very weak creature you did not tick (under 5% of your PL, read by a scouter) does not hold the attack back, and may be hit. Townspeople and creatures of good karma always do.
- A creature may take up to four casts, or up to six when at least that many creatures stand there. Everything an area attack hits fights back until it is dead, so for those longer clears the hunt first counts what the whole pack could do to you. If that is more than a quarter of your PL, it thins the room out one by one and then casts. `/aoe forget` clears what it has learned about creatures too tough for this.
- An area attack in your attack order (Scatter Finger Beam, for example) does not switch this mode on: without `/aoe on` it only takes its turn against one creature at a time, and the hunt tells you so once.
- It costs a lot of Ki. When that runs low the hunt rests as usual.

### More options

Your attack order, buffs to keep up, melee skills, fighting back when something attacks you, flying, Zanzoken, picking things up, and opening chests. Leave a box empty and Dragon Radar uses what your character has learned. The attacks offered are your own character's; one with no ki attack yet fights with kill and its melee skills.

**Pick up essences, dragonballs and tier gear** takes what lies in a room you walk into. Gear counts when it has a tier and the game is about to take it away, like `[Tier 1] [9 minutes until decay]`. It stays on the ground while another player is in the room, in a clan hall, when you dropped it yourself in the last half hour, and when it fell in a kill that was not yours. `/pickup off` switches all of this off.

**Choose my moves for me** lets Dragon Radar pick your attacks by your race, class, form, level, PL and Ki. It measures your own fights: how hard each attack hits, how often, for how much Ki, and how long you wait for the next one. An attack you have not used yet counts by its help page until it is measured. The choice is renewed as you grow or change form. It is on until you save a rotation of your own; your rotation is kept, and comes back when you turn this off. **Show my best moves** (or `/moves`) shows the numbers behind the choice.

**New attacks are tried out.** When you learn a new attack, your hunts use it 5 times and then tell you what it did: damage a use, how often it hit, its Ki, how long you wait after it, and whether hunts will use it from now on. It is tried only on creatures your character has beaten at least 25 times without trouble, one creature at a time, with at least 60% PL and 50% Ki, and never on a boss. If only the waiting time is still unknown and would decide, it gets up to 5 more tries. If you hunt with your own attack list, nothing is tried by itself; type `/tryout tri beam` and you get the comparison, while your list stays as it is. `/tryout` shows what is waiting, `/tryout off` turns it off. Area attacks, buffs and Self-Destruct are never tried this way.

**Hunting where nothing lives.** If you press Hunt in a place without creatures, such as a training hut, the hunt first takes what stands one step outside. If there is nothing, it goes to a hunting ground on that planet after a few empty rooms, or tells you that it knows none and stops.

**When the place you chose is empty.** A hunt you start with the button or `/hunt` takes creatures your scan shows just outside it. When nothing is left in reach, it goes to another hunting ground on that planet, and comes back later. If it knows no other, it goes round slowly until creatures come back. Add `stay` (`/hunt stay`) and it never leaves the place.

**Chests.** When you come into a room with a chest, Dragon Radar opens it and takes what is in it. A locked one is unlocked first if you carry its key. It leaves chests alone while you fight, when you sleep, and in clan halls. Untick **Open chests on sight** or type `/chests off` to stop it.

**Skills bought with Evolution Tokens** count as yours, even when they belong to another race. Type `request skill <name>` in the game; Dragon Radar never spends tokens for you. Ask Sensei `how do I use tokens` for the prices. Tranquil Song can go in your buffs: it is played while you walk about and before a rest, not in a hunt, because your first attack ends it. Carry an ocarina: Dragon Radar takes off what your off hand holds, plays, and puts your item back. A hunt or trip you start at that moment waits a few seconds for it, and if something cut the swap short, your item goes back on before the next hunt or trip. `/tranquil` plays it right away. If you type `focus 'tranquil'` yourself without the ocarina in your hand, the same swap is made for you. The talisman on `/go majinia` is swapped the same way.

**Against each creature, use the one of these that ends the fight soonest** is on to start with. It counts the time to rest for the Ki too, so the big attacks are kept for the creatures that need them. Turn it off to always fight in your own order.

**Bosses and other tough creatures.** `/moves bardock` says how much health it has, how long your best attack would take, how long you would stand its hits, and about how many fighters that needs. Hunts never fight tier bosses by themselves, because the game forbids botting them (`help botting`, rule 2: you must be active and moving to the boss yourself or with light triggers). When you fight one yourself, `/move` sends your best attack once, at the creature you are already fighting: one press, one attack. The **Best move** button under Quick commands on the Play tab does the same. Dragon Radar leaves such a fight to you, and flees only when your PL falls to your flee limit (40% to start with).

**One boss, by name.** `/hunt yamcha` or `/hunt king piccolo` is one fight with a tier boss, and only because you typed it. `/yamcha` and `/king piccolo` (or `/piccolo`) alone do the same. Your character rests, puts its buffs up, goes to the boss, says "ready" where that begins the fight (Yamcha and King Piccolo), fights with your best attacks and takes the loot: first what he drops on the ground, each thing by name, then what is in his corpse. Commands still waiting in the game's queue are cleared when he dies (the game's own `--`), so a late flee does not carry you away from it. Nothing is taken if you typed `/loot never`, and in a group you are told what fell instead, because the game wants dice for it (`help dice`). It flees at your own limit (40% PL, unless you changed it). It is over after that one fight, won or lost, and nothing starts it again. Stay at the screen: the game's rule asks for that, and moving you away is what it does to people who are not there. The answer to the command shows the boss's power level next to yours, so check it before you go. If you begin the fight yourself (`say ready`, or your own attack), it is yours: Dragon Radar stays out of it and flees only at your limit. Type `/hunt yamcha` during that fight to hand it over.

**Super Roshi (only for a character who does not know Kamehameha).** `/super roshi` (or `/roshi`) takes you to Master Roshi's bedroom on Earth, answers "yes" when he asks whether you are ready, and fights him as Super Roshi: a newbie boss of about 20.7 million PL. At level 52,000 the win gave about 520 million experience during the 6x event. **The door shuts behind you: nobody can flee or recall until one of you is dead**, so your flee limit is off for this fight. It cost a character of 4.4 million PL about 1.4 million. Below 3 million max PL the command only warns you; `/super roshi anyway` goes all the same. He turns away whoever has not mastered the basic ki attacks, and everyone who already knows Kamehameha, whatever their race: he has nothing left to teach them. If `learn` shows that your character has it, Dragon Radar says so instead of making the trip. Each Kamehameha of his that hits you has a very small chance to teach it (`help kamehameha`), so one win may not be enough. As long as you do not know it, you can fight him again. Yamcha and King Piccolo fight anyone.

**Newbie bosses.** Creatures marked `[Newbie Boss]` in the game, like the Desert Dragon or the Evolution Park Champion, are fought like any other creature once your character is level 30,000, area attacks included. Below that, and for one that has killed you or hit you too hard, hunts still keep away. `/newbies off` keeps hunts away from all of them.

A creature that killed you, or hurt you badly, is left out of hunts. Kill it three times yourself and hunts take it on again. The exception is a creature you have beaten dozens of times whose hits are tiny for you: then a crowd killed you, not that creature, and hunts keep it. Bosses are never hunted. Neither are people who give quests or sell things.

**Leave when two or more strong creatures, or any four, are on me at once** is on to start with. Four or more only count when together they take 2% or more of your PL in 6 seconds, so weak ones do not chase you off. AOE mode is for crowds and keeps only the rule for strong ones. The hunt flees, checks that nothing follows, and hunts on, also when the flee led into the area next to it; after three packs in a row without a kill it stops. In a fight you play yourself you only get a warning.

<img src="images/hunt-options.png" width="520" alt="More hunt options">

### Mastering Super Saiyan 3 (Saiyans)

The game lets a Saiyan master Super Saiyan 3 from level 50,000: in that form, each creature you kill while you are below 50% Powerlevel has a rare chance to do it (`help masteredssj3`). A normal hunt rests long before that, so there is a mode for it. Tick **Master Super Saiyan 3: hunt below 50% PL** in More options, or type `/mastery on`. Only Saiyans see the box.

While it is on, a hunt:

- waits for Super Saiyan 3. In any other form it hunts with your normal limits and says so.
- flees at 30% PL, and rests only a little, awake and on the spot, so you stay below 50%.
- clears whole rooms if [AOE mode](#aoe-mode-whole-rooms-at-once) is on. Once you are low, only creatures that one cast finishes; the kills count.
- goes to the place on your planet that should give the most kills below 50% PL in the next half hour, when the one you start in gives far fewer. It also moves on when ten minutes in a place have not brought your PL below 50%, or three minutes where it is known that hardly any kill counts.
- tells you after 100 kills in a row above 50% PL that none of them can count, when it cannot move by itself.
- otherwise fights one creature at a time once you are low, leaves when three are on you (above 50% PL only when four or more take 5% of your PL within seconds, since you want to come down), and leaves alone what could take half of your remaining PL within seconds.
- keeps Barrier down until you are at 42%, so your PL comes down sooner.
- goes back to the same place at about half PL when a round of ten minutes or more ended in that flee: the rest at recall stops there instead of filling you up. The walk back flees at 30% too.
- still takes a full rest when you are worn out, after a death, and after two low-PL flees within ten minutes. The first time a place brings you down to 30% in less than ten minutes, it rests to about 65% only, so you are soon below 50% again. A place that does that twice within half an hour is left alone for three hours.

It counts your kills below 50% PL and switches itself off once the form looks mastered. It is riskier than a normal hunt, so stay close.

**Where it goes.** Two things count: how fast a place brings you down from the PL you have now, and how many kills a minute it gives once you are below 50%. In an easy place you heal faster than the creatures hit, and never get there. So the best place changes as your PL falls: at full PL it is one that hits hard enough, and once you are low it is the one with the most kills.

The app starts with numbers measured on one Saiyan of about 5.6 million max PL, and uses them when your own max PL is between 3.9 and 8.4 million. On Vegeta the White Sandy Path, the Black Tar Pit and the Forbidden Desert come first at full PL, and the Desert of Salvation once you are low. The Forgotten Valley, the Fire Marsh and the Tree of Might never brought that Saiyan down. A place where you would have to run every four minutes or more often, such as the Castle of Bhabody or the Dead Zone, is named with a warning, and no hunt goes there by itself. Your own hunts are counted too, and so are the kills you make by hand in Super Saiyan 3; soon they weigh more than the numbers it came with. `/mastery` lists the best places for you, with the minutes until you are below 50% and the kills a minute after that, and says which of them you switched off in the Hunt tab; hunts never go to those.

A hunt never leaves the planet for this. It stays where you put it in the Dead Zone and the Void, when you add `stay` to `/hunt`, with `/hunt here`, with creatures you name, when you walked there by hand just before, and after `/go <place> and hunt`. To keep every hunt where you start it, untick **Go to the places where more kills count** or type `/mastery stay`; `/mastery move` switches it back on.

### Oozaru (Saiyans and Half-Breeds)

You cannot type yourself into Oozaru. It comes rarely, after you kill a creature, when all of this is true (`help oozaru`):

- you are level 10,000 or higher, with 75 Rage or more.
- you are in base form. In Super Saiyan, type `ssj revert` first.
- it is between 7 PM and 6 AM in the game. From 12 AM to 6 AM the chance is much higher. A game hour is one real minute, so there is a night every 24 minutes.

Type `/oozaru`, or ask Sensei "how do I turn Oozaru?", and it checks these against your last Score. `/oozaru` also asks the game for the hour (`time`), says how long the night still lasts, and shows your tries: every kill you made in base form with enough level and Rage, and how many of them at night. When you turn, the app tells you. If your Powerlevel jumps in the middle of a hunt, the low-PL flee stays on.

There is no way to force it: stay in base form, keep hunting through the nights, and do your resting by day. The Oozaru mode does that last part for you. Tick **Oozaru: rest before nightfall, kill by night** in More options, or type `/oozaru on`, then start a hunt as usual (`/hunt oozaru` does both). Only Saiyans and Half-Breeds see the box.

While it is on, a hunt:

- asks the game for the hour when it starts, unless it knows it already: any sunset, sunrise, nightfall or daybreak line tells it the exact hour.
- rests one and a half to four minutes before night when you are under 85% PL or 70% Ki, or at 50% fatigue or more, so you are back when it begins. It does the same before midnight when you are under 75% PL or 45% Ki, or at that fatigue.
- says when the night begins and ends, and how many kills you made in it.
- keeps your normal rest, flee and pack limits, by night too. Worn out in the middle of a night, it still goes to rest.
- waits while you are in Super Saiyan or have less than 75 Rage, hunts normally, and says why. It never changes your form for you.

When you turn, it tells you and switches itself off. In base form you have no aura to light the way, so outdoors at night the game leaves out the names of exits to dark rooms; the app fills them in from the map it knows and walks on. Mastering Super Saiyan 3 needs that form, so you can only work on one of the two at a time.

### Karma

Your Score shows your karma. Killing a good creature lowers it, an evil one raises it, and a neutral one does nothing. Some skills need good or evil karma, and some creatures turn aggressive depending on yours.

The app works out what each creature is from your own kills and Scores, and tells you the first time one moves your karma. Type `/karma` to see your points, the creatures known so far, and which of your skills care.

With the Detect Karma skill (`focus 'detect'`) the game puts a coloured star in front of each creature. The app learns what the colours mean when you look at a creature (its description ends in `[Evil]`, for example) or type `help detectkarma` once. From then on it notes every starred creature you see, without you having to kill one.

- `/karma high` leaves good creatures out of your hunts, so your karma does not drop.
- `/karma low` leaves the evil ones out.
- `/karma off` hunts everything again. This is how it starts.

A creature that attacks you is always fought back, whatever you chose.

To raise your karma quickly, drink Sacred Water (`consume sacred`, 1,000 points). Korin sells it at the top of Korin's Tower on Earth: `/seek korin` walks there.

### The other cards on this tab

- **Sensei plays:** it hunts, rests, trains and explores by itself. **Train strength** raises Upper and Lower Body. **Sparring check** tells you whether you are ready to spar.
- **Low-PL flee trigger:** sends FLEE once when your power level falls too low in a fight. The limit of a hunt stays on after you stop it, but in a fight you start yourself, your own limit (40% to start with) counts when it is lower. Fleeing can fail, so keep watching.
- **Quests:** every quest an NPC told you about: who, where, what they want. When one asks you something, a notice shows the question and the answer to type, usually `say yes`. If they ask for a thing instead, it says what to bring and how to give it. **Do this quest** walks there and does the parts it knows.
- **Training Academy:** for a brand-new character. Sensei walks the whole newbie tutorial.

<img src="images/autopilot.png" width="440" alt="Sensei plays"> <img src="images/quests.png" width="380" alt="Quests">

<img src="images/academy.png" width="440" alt="Training Academy">

---

## 6. Sensei: ask it anything

![Asking Sensei](images/sensei.png)

Open **Sensei**, type a question and press **Ask Sensei**. It answers from your own maps, shops and logs, the DBE wiki and the game's help. Try:

- `where can I buy a Shimmering Katana?`
- `where should I level?`
- `how do I get to Castle Vegeta?`
- `what does help kaioken say?`
- `what is the current event?`
- `what is the experience multiplier?`
- `what does unlocked potential do?`
- `what do I have for arms slot?` (or `what am I wearing`: from the equipment list you last read)
- `how do I master Super Saiyan 3?`
- `how do I beat Bardock?` or `where is King Piccolo?`
- `who teaches Kamehameha?`
- `how do I raise my gravity?`
- `what lives in the Forbidden Desert?`
- `do I have Ki Shot?` (from your own `learn` list, so type `learn` once)
- `how strong is a Mindless Soul?` or `is Santa Buu a boss?` (from your own fights and scouter readings, and the known boss lists)
- `how long until I level?`
- `where can I drink?`
- `what are the event creatures?`
- `what is /onsight?` (any Dragon Radar command)
- `which class should I pick?` (for your race, level and learned attacks; type `score` and `learn` first, and on an Android `upgrade` too. Also `what is the best class for a namek?` and `where is the class trainer?`)

These need no download. For open questions you can add a free AI model that runs on your own device: on the phone, **Sensei options** then **Free on-device Sensei** (use Wi-Fi). Three models to choose from: **Fast** (790 MB), **Larger** (1.6 GB), and on Android phones with 8 GB of memory or more **Best: Gemma 4** (2.5 GB). In our test with 28 questions about the game Gemma got 23 right and Fast 10. Gemma goes back out of the phone's memory after five quiet minutes, and hunts go on if Android closes it. **Delete Gemma from this phone** gives the space back. On a PC, install [Ollama](https://ollama.com) and pick a model under **Sensei options**. Model answers can be wrong, so check them.

**Library** has the wiki, plus two searchable lists:

<img src="images/shops.png" width="400" alt="Shops and prices"> <img src="images/people.png" width="400" alt="People and NPCs">

Type `look` and `list` in a shop to add its stock. **Inspect this shop's gear** reads the stats of everything you can wear. **Inspect every shop on this planet** walks to each known shop with gear nobody has read. **Inspect what I wear and carry** reads your own gear with your scouter and says what is better than what you wear. None of them ever buys, wears or drops anything.

---

## 7. Map: see it, tap it, go there

![The planet map](images/map.png)

- **Refresh map** reads the game's own planet map. You need to wear a scouter. The scouter needs about 5 minutes between readings; tap once and the app reads the map when it is ready.
- **Find me** shows where you are, and looks around first when the app does not know.
- **Tap a room**, or choose it under **Room by name**. The button names the room you picked; if your finger hit the one next to it, tap the right name under **Or did you mean**. Then tap **Walk to** or, for a room on another planet (choose the **Planet** first), **Go to**: it works out recall, launch, flight or transport from the ways it knows.
- **Nearest** finds the closest shop, Peaceful room and so on.
- **Lock room** keeps the app from walking through it. **Note** saves your own remark.
- Dots mark what is there: bosses, quest givers, shops and people.
- **Game map**, further down, has the planet maps you can buy in the game: the way to each place from that planet's recall. The maps of Earth, Vegeta, Subzero and Majinia, and a part of Namek's, are built in. For the other planets you see the drawn map until somebody reads the bought one. If you buy one, tap **Read my bought map**, then send your game log so everyone gets it.

You can also type it: `/go Capsule Corporation`, or `/near shop go`. A place nobody has walked to yet is reached by the known steps to the nearest room on the map, and from there by the names of the exits. When `clanrecall` is ready and saves you the ship's fare or a long walk, it goes through your clan's hall, also on the planet you are already on (type `clanrecall` once, so it knows your hall; once more after you change clans). The game allows it once an hour. The app keeps track of that, also when you typed it yourself, and tells you how many minutes are left when it has to take another way. A trip can cross planets and fly where it has to: `/go dead zone` takes the ship to Earth, climbs Korin's Tower, takes off, and goes on past Kami's Lookout. The creatures there are very strong, so check them with your scouter first.

**The way to Majinia.** No ship flies there; the way in is on Earth. `/go majinia` does these steps for you, and leaves out those you have done:

1. It walks to the corner of the Dank Alley, 3 rooms south of Capsule Lane, where the chocolate corpse of a cloaked girl lies. It searches her until you get Cloaked Girl's Diary.
2. It walks into the Burger King on Sunset Boulevard, to the Ball Pit and up to the Squishy Ground. Gluffin the Majin Assassin is there. It fights him only when your scouter does not say he is too strong and you have at least 70% health. If he is too strong, kill him with a group, take the Majinian Magic Talisman from the ground, and type `/go majinia` again.
3. Back at the corpse it empties your off hand, wears the talisman and waits. About 6 seconds later you stand at a large cake. It puts your own item back in your hand and walks to Majinia Square, which is Peaceful and has a fountain.

By hand: stand beside the corpse, type `remove talisman` if you already hold it, then `hold talisman`, and wait 6 seconds. Nothing else opens the way: only taking it in your hand right there starts the jump. Use the word `talisman`; `remove majin` can take off other gear with Majin in its name.

**Places on Majinia.** The map that the Majin Merchant sells there is built in, so these work from Earth too: `/go sticky candy palace`, `/go cotton candy land`, `/go majin arena`, `/go sour taffy woods`, `/go kid buu's body`, `/go majinia spacestation` and `/go majinia freelance guild`. We have not walked most of those ways yet, and do not know what lives there. The map gives only directions, no room names, so the app cannot check each room on the way. It tells you at the end when you stand somewhere else. Stay close.

**Stay out of the Licorice Quarter**, off Lollipop Lane in the south of Majinia. Its gang attacks on sight, many at once. A character with 5.5 million max PL died there in 14 seconds. You get a red warning when you stand next to it, and `/explore` does not go in, nor into the Buttercream District across the lane, which nobody has checked yet. A `/go` you type yourself is not stopped. The creatures seen in the rest of the city so far are weak.

Keep the talisman: next time only step 3 is left. The app has made the whole trip by itself once so far, on an Android; searching the corpse took a few tries before the diary came. Stay close the first time, and send your game log if it stops. `recall` brings you home from Majinia.

**Hunting in the Dead Zone.** Start a hunt there with `/hunt`, or in the Red Slit in the Sky, the room you enter it from. When you need rest, Dragon Radar walks back to the Room of Spirit and Time behind Kami's house, drinks from the pool, camps, rests and sleeps (an Android terminates and restarts instead), then walks back and hunts again. It goes on until you stop it. Nothing on the way gives food, so carry some if you want it to eat. When two or three creatures of a kind hit you at once, each one is judged by its own share of the damage, so one of them alone at the entrance does not keep the hunt out.

**Hunting in the Void.** The Void (Floating in the Void, Blackhole in the Void) works the same way: start with `/hunt` there, and Dragon Radar rests at the same pool. The way out passes nobody. The only known way back in is the Rip in Space, where the Demi-God Demon attacks. Dragon Radar enters only with at least 70% health, goes straight through, and flees if it is caught. It never fights there. Add `camp` to the hunt (`/hunt camp`) to rest on the spot instead.

**Hunting in the Hyperbolic Time Chamber.** On the first floor, a hunt rests in the same room, right behind the Chamber's south door. Dragon Radar finds its way there from every room of that floor in at most 14 steps, opens the door, rests at the pool, and goes back in. The floors above are not mapped yet; from there it rests the old way. Unlike in the Dead Zone, a hunt here may move on to another place when nothing is left, and it still recalls when it is in danger.

**When nothing is left to fight.** If creatures the hunt may fight stand right behind the edge of its area, it goes on there and says so, up to three more areas. A hunt told to stay where it is does not.

**When everything here is too strong.** If the hunt leaves out all the creatures of the area because they are too strong for you, it says so within half a minute, with the reason, and names a better place when it knows one. It does not move or stop by itself.

**When it is chased.** Two rounds in a row that end in a flee without a kill, with your PL under 60% and creatures still after you: the hunt recalls, rests, and then goes back. Under 35% PL it also recalls from the first quiet room a flee leads to. The game refuses a recall in the middle of a fight and in rooms marked No Recall.

**When it is pitch black.** Outdoors at night the game may show you no room at all. The hunt then waits for daylight, 6 to 8 minutes, and goes on by itself. To see at night you need two of these three (the game's `help 2light`): a light you hold, infravision, and the aura of a Super Saiyan. `equipment` shows your light behind **[Used as Light]**. Some lights burn out, and the more expensive ones last longer.

**One attack at a time.** A hunt sends its next attack when it has seen the last one go off. The game does your commands one after another, so a flee never has to wait behind a row of attacks. The same goes for you: a macro that sends many attacks at once holds up everything after it.

**If your power level runs low with creatures still after you.** The hunt recalls you to heal, even from another planet, and then travels back. In a hunt that keeps going until you stop it, a place that does this twice within 30 minutes is left for another one Dragon Radar knows; the third time, with nowhere else to go, the hunt ends after the rest.

**If your character dies.** A hunt that rests and walks back on its own rests at recall after a death and then returns to the same place. Three deaths within 30 minutes end it.

**When your signal drops.** On a phone in a car or the mountains, the game can go silent for minutes. A running hunt then sends nothing and waits, and goes on when the game answers again. If the connection is really gone, the app logs back in with your saved login and picks the hunt up.

**Explore and map** walks to rooms you have not seen, writes them down and stops at your limits. It never fights. **Routes** walks to a room or a list of stops and back. **Observed creatures and loot** and **Map coverage by planet** show what is known so far.

<img src="images/explore.png" width="440" alt="Explore"> <img src="images/routes.png" width="440" alt="Routes">

---

## 8. Auto: macros, triggers, scripts

Choose one under **What**. **Preview** is ticked at first: untick it when you want commands to be sent.

| Kind | Use it for | Example |
|---|---|---|
| **Macro** | A button that sends 1 to 4 commands | `sleep` / `@wait 5` / `wake` |
| **Trigger** | Something to do when a game line shows | When `The * is closed.` shows, send `open *` |
| **Routine** | A list that repeats | `@repeat 5`, `look`, `@wait 2`, `@end` |
| **Script** | Small Python programs | `send('kill rat')`, then `expect('is dead', 20)` |

<img src="images/macros.png" width="400" alt="Macros"> <img src="images/triggers.png" width="400" alt="Triggers">

**Make a trigger:** press **Pick a game line** and tap a line the game just showed. Put `*` where the words change. Write the commands, press **Save trigger**, try it with **Test trigger match**, then tick **Arm triggers for this session**.

### Kill on sight

At the top of **Triggers**, or `/onsight`.

<img src="images/kill-on-sight.png" width="560" alt="Kill on sight">

List creatures, and Dragon Radar attacks one with your attack rotation when it is in the room you walk into, or walks in. **Add the event creatures** fills in those of the event that is on; for Winter's Chill they are Sentient Snow Flurry, Festive Citizen, Happy Snowman, Santa's Helper Elf and Five Wise Men. Then tick **Kill on sight**. It never attacks players, bosses or creatures too strong for you, and nothing in Peaceful rooms, under half your power level, or after ten minutes without a command from you. Typing takes over; **Stop** turns it off until you tick it again.

To go looking for them instead of waiting to meet one, type `/hunt event`: it senses each kind, walks where sense points, and fights. When it meets another event creature on the way, it stops and fights that one first. It fights only those creatures; `/hunt event ticked` also fights the ones you ticked in Hunt when it meets them. Your character needs the Sense skill for this. It turns back when a boss is close by, and after a death it rests at recall and goes on; three deaths within 30 minutes end it. The answers look like this:

<img src="images/command-event.png" width="640" alt="The onsight and hunt event commands">

### Ready-made triggers, routines and scripts

**Ready-made ones:** open **Recommended triggers**, or **Community triggers**: 127 triggers **written and shared by ThanatosKeres** ([pastebin.com/u/ThanatosKeres](https://pastebin.com/u/ThanatosKeres)). Tick **Only ones Dragon Radar can run** to see the ones that work here.

<img src="images/community-triggers.png" width="400" alt="Community triggers by ThanatosKeres">

<img src="images/routines.png" width="400" alt="Routines"> <img src="images/scripts.png" width="400" alt="Scripts">

**The map while you follow somebody:** with Auto-map on, every room you are led through is added to your map with the way between them, also at a fast pace. A room that looks exactly like others may be left out until you walk it again.

**Playing in a group:** the others type `follow <leader>`, then the leader types `group <name>` for each of them, and `group self`. Everyone in the room then shares the experience of a kill, plus the group bonus. Do not skip `group self`: without it nobody in the group is paid for another's kills. To check, type `group`: one name in the list must say (Head of Group). Dragon Radar warns you when it is missing. Only the leader needs to run a hunt: the others are led from room to room, and their map keeps up. The hunt watches only the leader's health, so keep an eye on weaker members.

**Left behind by a fight:** the game does not let you follow while you fight. When the one you `follow` moves on meanwhile, Dragon Radar goes after them by their ki as soon as the fight is won, whether it fought back for you or you fought by hand. Your character needs the Sense skill. Typing anything or Stop ends it, and `/fightback off` leaves it out. If they are far away, `/seek <name>` walks to them, also when your PL is below 40%.

**Group leader** (under Triggers): type your leader's character name, and Dragon Radar follows four orders on the group channel, from that player only. `xpo vegeta` takes the ship to that planet (stand on a landing pad; it costs you the fare), `ess` picks up every essence in the room, `tranq` plays Tranquil Song, and `flee` flees. For `tranq` you need the song and an ocarina you carry: your off hand gets back what it held. In a fight the app waits up to a minute for its end, because your next attack would end the song. If your group calls you by a nickname (`pum ess`), type that too. Based on the group triggers by ThanatosKeres.

**Assist my leader** (in the same box, or `/assist on`): when your leader fights a creature in the room you are in, Dragon Radar types `assist <leader>` once, then uses your attack rotation until that creature is dead.

- It never joins a fight with a player, a boss, a creature too strong for you, or one it does not know yet.
- It stays out while you rest, for a few seconds after you type something, under half PL, and when you are tired and hurt: at 90% fatigue (CPU for an Android) or more it helps only while your PL is at 70% or more, and then with plain blows, without attacks that tire you further. Fatigue only comes down when you camp and sleep (an Android terminates), so rest now and then. The low-PL flee is armed. When it does not help, `/assist` tells you why.
- **Rest when my leader rests** is on with it. When your leader camps or sits down in your room, and your fatigue (CPU) is at 50% or more, your PL under 70% or your Ki under 50%, you camp and sleep too; an Android terminates and restarts. Next to creatures that attack on sight it does this for fatigue only from 65% on. While you sleep you do not follow. Once you have recovered you get up, look for your leader with `sense`, and follow again. This took an Android from 96% to 6% CPU in two minutes when done by hand.
- It needs the Sense skill. Without it you only sit and rest until your leader gets up, which does not lower fatigue.
- It only happens when your leader rests, so a leader who never rests leaves you tired. It stops, and tells you, if your leader took a ship or recalled, if a boss is on the way, or if something attacks you. `/assist rest off` turns it off.
- With `/aoe on` it clears the leader's room with your area attack instead, when every creature there is one it may fight. See [AOE mode](#aoe-mode-whole-rooms-at-once).
- If you run a hunt of your own in the same room, it helps your leader first and then hunts on.
- Type `follow <leader>` yourself; it does not do that for you. When your leader walks on while you are still fighting, it goes after them once your fight is over, if you have the Sense skill. It does not loot.
- In a complete group (the leader typed `group self` too) you get your share of a kill whether you hit or not, so helping makes kills faster, not worth more.
- Stop, a BotCheck and a chat alert turn it off until you turn it on again. A new leader has to be turned on too.
- Leave it off during a solo leveling event: the game's `help sololeveling` says help from other players can cost you your event flag.

<img src="images/group-leader.png" width="400" alt="The Group leader box with Assist my leader">

**Help my group's members when I lead the group** (in the same box): when the group is yours and a creature fights a member in the room you are in, you join that fight in the same way and under the same rules, and take the loot afterwards. It is on by default and works only for the group's leader. Stop holds it back for 30 seconds. After a BotCheck or a chat alert it stays off until you switch it on again. `/assist group off` turns it off, `/assist group on` turns it on.

**Self-care** eats, drinks and rests. **Training circuit** does pushups, situps and jogging, with breaks to recover. The game does not let you jog while you follow someone; then it does the exercises only.

<img src="images/self-care.png" width="400" alt="Self-care"> <img src="images/training.png" width="400" alt="Training circuit">

---

## 9. More: login, alerts, other clients

**Saved character login.** Saves your name and password in Windows Credential Manager, or in Android's Keystore on a phone. They never leave the device, and never go in a log. The app can then log you back in after a dropped connection. The button names the character it logs in, for example **Log in as Danny**. To switch characters, fill in the other name and password (or pick them from your phone's saved passwords) and press it: that login is saved and used. One login is kept at a time.

<img src="images/saved-login.png" width="480" alt="Saved login">

**Play in Fado, or another MUD client.** Turn the bridge on, then point your client at `127.0.0.1`, port `4000`. You play there as usual, and `/hunt`, `/go`, `/sensei` and `/help` work inside it.

<img src="images/other-client.png" width="480" alt="Bridge to another client">

**Scouter alerts.** A sound or notification for tells, your name, and level-ups.

<img src="images/alerts.png" width="480" alt="Alerts">

**Game log.** Everything the game showed you, plus your Sensei questions, the `/` commands you typed and the answers, kept on your device. **Download game log** gives you a copy you can read.

<img src="images/game-log.png" width="480" alt="Game log">

**Sync.** Optional, for people with two devices. It shares maps, notes and routines between them through a *private* GitHub repository of your own. With sync on, a copy of your game log also goes to that private repository of yours once a day (`/uploadlog off` stops it). The token you were given for sending logs does not turn this on; it only sends logs. Testers can leave this alone and only use **Check for updates** here.

To set up a second device, or a second Dragon Radar on the same phone: on the one that already syncs tap **Copy sync setup to another device**, then on the other tap **Set up from another device** and enter the code and the 6-digit PIN. The code works for 10 minutes. Use it only on your own devices.

<img src="images/sync.png" width="480" alt="Sync and updates">

<img src="images/credits.png" width="480" alt="Credits">

**Also here:** Fight recorder (saves three minutes of one fight), Session activity, Getting started, Credits, and Display (theme: dark, light, system or Galo, and compact view). The theme is kept on each device.

---

## 10. Tell us what happened

**Please send a log with every problem and every idea.** It shows us exactly what the game said and what the app did, which a description alone cannot.

<img src="images/send-log.png" width="480" alt="Send game log">

1. Open **More**, then **Send game log**. Do it soon after it happened: the file covers the last 2 days.
2. Write a comment:
   - **What happened**, and about what time
   - **What you expected**
   - Your character's race and level, and PC or phone
   - For an idea: what you were doing, and what would have made it better
3. If it is about a trigger or macro, or you want to share yours for testing, tick **Include my triggers, macros and aliases**. It is off until you tick it, and the app then remembers it. Logs the app sends by itself never include them. Passwords and the messages your macros send to people are taken out; names you wrote in a trigger stay in.
4. Press **Save log to a file**. It goes to your Downloads folder (on a phone: Download/DragonRadar).
5. Post that file in the beta channel on Discord.

**If you were given a tester token,** paste it once under **Tester log token** and press **Save tester log upload**. From then on just press **Send game log**. Never post the token anywhere.

**Example of a good comment:** *"8:15 pm, Saiyan, level 4000, PC. The hunt stopped after one kill in Forbidden Desert. I expected it to go on to 10."*

### Who can read it

Only the beta team. The log and your comment are locked (encrypted) on your device before they are saved or sent, and only the team's key opens them. The file looks like scrambled text to everyone else, including you. To read your own log, use **Game log**, **Download game log**.

| In the log | Left out |
|---|---|
| What the game showed, commands you typed, character names, what people say in the room | Your login and password, your device's name, and tells, whispers and chat channels (in a saved file, as long as that box stays ticked) |

Nothing is sent until you press the button. Please do not type a password into the comment.

### What your log gives everyone

Besides helping us fix problems, your log fills in the game data that comes with every new version of the app: rooms and exits, planet maps, creatures and what they drop, NPCs, quests, shops and prices, item stats, the game's help pages, and each race's skills with their prices.

Player names, chat, your settings, your kills and your equipment are left out of that shared data. The beta team adds a log by hand and looks at the result before anyone gets it.

**An easy way to help:** play somewhere new, or with a race the app knows little about. Type `learn` and `score` once, open the help pages you use (`help <word>`), look at the shops you pass (`list`), then send a log.

---

## 11. Useful commands

Type these in the command box, or in your own client through the bridge. They start with `/` and never reach the game. `/help` lists all of them; these are the ones most people use.

<img src="images/command-find.png" width="640" alt="Commands and their answers">

### Always

| Command | What it does |
|---|---|
| `/help` | The full list |
| `/stop` | Stop everything |
| `/status` | What Dragon Radar is doing |
| `/sensei <question>` | Ask Sensei without leaving the game screen |
| `/update` | Your version, and whether a newer one is out |
| `/uploadlog it got lost on Vegeta` | Send your game log now with a comment (it needs a tester token; see [section 10](#10-tell-us-what-happened)) |

### Leveling and hunting

| Command | What it does |
|---|---|
| `/level` | The [Leveling guide](#leveling-guide-where-you-level-fastest): where you level fastest now |
| `/hunt` | Hunt the creatures you ticked. `/hunt sand troll 10` hunts ten of one kind |
| `/hunt newbie` | Walk to your race's newbie zone and hunt there |
| `/hunt event` | Look for the season's event creatures with sense, and fight each one it meets on the way. `/hunt event ticked` also fights what you ticked in Hunt |
| `/hunt sense swamp beast on vegeta` | The same for any creature, on any planet you can reach |
| `/onsight event` | [Kill on sight](#kill-on-sight) for the event creatures. `/onsight sand troll, cobra` makes your own list; `/onsight on`, `/onsight off` |
| `/grind sand troll` | Hunt where you stand until `/stop`, resting at recall and walking back |
| `/hunt aoe` | Clear whole rooms with your race's area attack |
| `/next` | One attack on the next creature here that you ticked |
| `/fightback creatures` | Fight back only creatures. `on` includes a player who attacks you, `off` leaves it all to you |
| `/debrief` | This session: experience, kills, zenni |
| `/report` | Today and yesterday: experience, kills, deaths, stops |
| `/goal level 10000` | Set a goal. `/goals` shows them with the time to each |

### How hunts fight

| Command | What it does |
|---|---|
| `/style aoe` | Clear whole rooms. Also `packs`, `single` and `melee` |
| `/aoe off` | Fight one creature at a time. `/aoe on` clears [whole rooms](#aoe-mode-whole-rooms-at-once) again, also with your group beside you |
| `/attacks smart` | Against each creature, use the one of your attacks that ends the fight soonest. `/attacks order` always keeps your order |
| `/moves` | Your best moves now, with their measured damage, waiting time and Ki. `/moves on` lets the app choose them; `/moves off` goes back to your own list |
| `/tryout` | New attacks waiting to be tried in hunts. `/tryout tri beam` tries that one; `/tryout off` and `/tryout on` |
| `/moves bardock` | What a fight with that creature takes, alone or in a group |
| `/move` | Your best attack once, at the creature you are fighting (also the **Best move** button on the Play tab) |
| `/packs off` | Stay in a fight with several strong creatures (`on` brings the safety back) |
| `/mastery on` | Saiyans from level 50,000: [hunt below 50% PL to master Super Saiyan 3](#mastering-super-saiyan-3-saiyans). `/mastery` shows your kills so far and the best places, `/mastery stay` keeps hunts where you start them, `/mastery move` lets them go to those places again, `/mastery off` ends it |
| `/oozaru` or `/ape` | Saiyans and Half-Breeds: [what you still need for Oozaru](#oozaru-saiyans-and-half-breeds), whether it is night in the game, and your tries so far |
| `/oozaru on` | The Oozaru mode: hunts rest shortly before night and midnight when you are worn. `/oozaru off` ends it, `/hunt oozaru` switches it on and starts hunting |
| `/buffs infravision` | Keep this buff up (name several with spaces). Detect Karma and Tranquil Song are kept up only if you name them here (`detect karma`, `tranquil`). Naming buffs replaces the list. Perception lasts two minutes at most and costs 4% fatigue (CPU) each time, so from 50% on it waits for your next rest |
| `/tranquil` | Play Tranquil Song now: your off-hand item comes off, the ocarina is held for the song, and your item goes back |
| `/buffs off` | Stop using buffs (`on` brings them back) |
| `/loot own` | Loot only your own kills. Also `on`, `hunts` and `never`. A boss you beat is looted with all of them but `never` |
| `/autolearn detect karma` | Save learning points for one skill, and learn it at the first recall rest that can pay for it. `/autolearn any` ends the saving, `/autolearn off` leaves all learning to you |
| `/skills auto` | Choose the melee skills by itself. `/skills roundhouse sweep` sets your own |
| `/karma` | Your karma, and which creatures lower or raise it. `/karma high` leaves the good ones out of hunts, `/karma low` the evil ones, `/karma off` neither |

### Travel and the map

| Command | What it does |
|---|---|
| `/go <place>` | Travel there. A place of exactly that name goes before one that only contains it. A misspelled place gets a suggestion, and when two or more words fit only one place, it goes there and says so: `/go white sandy beach` walks to the White Sandy Path. When one way is lost, it tries the next one it knows |
| `/go king piccolo` | To where a boss of the game's list (`help tier`) stands, with his PL against yours. It does not start the fight |
| `/super roshi` | Fight Master Roshi in his bedroom, if your character does not know Kamehameha. No flee and no recall once it begins |
| `/go <place> and seek <name>` | Travel there, then walk after that creature or person |
| `/king piccolo`, `/yamcha` | Go there, one fight with him, and the loot. `/hunt king piccolo` and `/piccolo` do the same. Stay at the screen |
| `/newbies off` | Hunts leave newbie bosses alone; `/newbies on` fights them from level 30,000 |
| `/go majinia` | The way to Majinia, which no ship flies to: gets the talisman on Earth when you have none, then uses it |
| `/go <place> on <planet> and hunt there` | Travel there from any planet, then hunt what you ticked until `/stop`. To name the creatures: `/go fire marsh on vegeta and hunt swamp beast`. `/go to earth and hunt in hyperbolic time chamber` works too |
| `/near shop go` | Walk to the nearest shop. Also `transport`, `blacksmith` and more; without `go` it only tells you |
| `/spots` | The nearest rooms to rest in |
| `/seek <name>` | Walk where sense points until the creature or person is in the room. A creature that attacks on the way is fought, or fled from when it is too strong, and the walk goes on. `/seek and hunt <names>` does the same as `/hunt sense`. `/sense` and `/seeker` do the same as `/seek`. When the game says there is no direct path, try `/go <place>`: `/go roshi` knows the way to Master Roshi's island. `sense` follows the first name that starts with your word, players too: when the creature is not in the room at the end, Dragon Radar says so |
| `/explore 40` | Explore 40 new rooms of this planet |
| `/map extend` | The game's own scouter map, which also fills the map in Dragon Radar |
| `/skymap` | Launch and survey the sky, to learn where you can land |
| `/path start` | Record a walk. `/path save farm`, then `/path run farm` or `/path back farm` |
| `/pace 1` | Seconds between steps, 0.3 to 5. 0.3 is the fastest and what it starts with; use a higher number when the game lags |

### Finding things

| Command | What it does |
|---|---|
| `/where <thing>` | Where it was seen |
| `/lookup <name>` | A boss or item: where, level, stats, drops |
| `/npcs <name>` | Where a trainer, shopkeeper or quest giver stands |
| `/chests off` | Leave chests closed. `/chests on` opens them on sight again |
| `/quests` | Your quests. `/quest <giver>` does the parts it knows |
| `/inspect` | Read the stats of the gear in the shop you stand in. `/inspect planet` visits every shop there with unread gear, `/inspect bag` reads what you wear and carry, `/inspect list` shows it. After `/inspect bag`, `/sensei what armor should i wear` names better pieces and where they are sold |
| `/log <words>` | Search your game log |

### Your character and the game

| Command | What it does |
|---|---|
| `/race` | What applies to your race and what does not |
| `/event` | The event that is on: what earns its points, its quest, and which targets are bosses |
| `/exp` | The experience multiplier now, and how hunting places are compared with it |
| `/potential` | What your unlocked potential does |
| `/gear` | Gear that needs a higher level, and where you keep it |
| `/spar` | Whether you are ready to spar. `/spar done` shows what it gave you. The spar commands are one word and you type them yourself, without the slash: `spar ready`, `sparkick <name>`, `sparpunch <name>`, `spar stop` |
| `/train gravity` | Pushups and situps in the nearest room with 100 times gravity or more: about ten times the experience they give in normal gravity. Stops at 60% fatigue (CPU) or 3 lost Dexterity; `/train gravity dex 0` ignores Dexterity. Dexterity comes back from sparring |
| `/strength` | Train Upper and Lower Body, with breaks to eat, drink and rest |
| `/academy` | Walk a new character through the Training Academy |

### Groups, messages and your screen

| Command | What it does |
|---|---|
| `/leader Goku` | Follow only this player's group orders: `xpo <planet>`, `ess`, `tranq`, `flee`. `/leader Goku pum` adds your nickname, `/leader off` stops it |
| `/assist Goku` | Make Goku your leader and join their fights. `/assist on` joins your present leader's fights with creatures in your room; `/assist off` stops it. With only `/assist` you see whom you help, or why not right now |
| `/assist group off` | You lead the group: do not help its members in their fights. `/assist group on` helps them again (on by default) |
| `/inbox` | Messages players sent you. `/reply 1 thanks` answers the first, without stopping what runs |
| `/alias ff = final %1` | Then `ff rat` sends `final rat` |
| `/highlight essence = yellow` | Color matching lines. `/gag <words>` hides them |
| `/triggers on` | Arm your triggers. `off` disarms them |

---

## 12. Problems and answers

**The app did not open (Windows).** Make sure you extracted the zip first. If it still fails, post `server.log` from `%LOCALAPPDATA%\DragonRadar` in the beta channel (paste that path into File Explorer).

**The attack list shows moves I never use.** The game's own `learn` list marks them as Learned. Those open to every race that you never used are folded behind one button at the end of the list, under **More options** on the Hunt tab. Tap it to see them all. If the list shows too little, type `learn` once: Dragon Radar remembers it for each character, and the list updates.

**Buttons do nothing.** Check that **Login complete** is ticked, then type `look` and `score`. For macros, triggers and routines, check whether **Preview** is still ticked.

**The map is empty or shows the wrong place.** Wear a scouter, type `look`, then press **Refresh map**.

**The creature list is for the wrong area.** Type `look`, then press **Where I am**.

**The phone stops when the screen is off.** In Android settings, open Apps, Dragon Radar Beta, Battery, and choose **Unrestricted**.

**Android closed the app during a hunt.** With a saved login the hunt comes back: Android normally starts the app again by itself, and it logs in and goes on. If it does not, a notification says so, or open the app within ten minutes. After longer than that, after you closed the app yourself, or on a PC, it asks first: **Bring the hunt back** or **No**. `/resume` does the same. `/reconnect off` turns this off along with reconnecting.

**The keyboard opens when I tap Enter or a joystick (phone).** Update to Beta 74 or later. Close the keyboard with Back first; from then on only a tap on the command box opens it.

**What I type shows as dots.** That is **Hide input / no history**, which is on only until you are in the game. If you are in the game and still see dots, or a **Connect** button although the game is running, update to Beta 64 or later.

**You typed a sentence and nothing was sent.** While a hunt runs, a line of seven words or more without a channel in front is taken for chat. The hunt goes on, and Dragon Radar tells you to put `snet`, `clan` or `gtell` in front or to write it under **Chat**. If it really is a game command, send the same line once more.

**The connection dropped during a hunt.** With your login saved (**More**, **Saved character login**), Dragon Radar logs back in by itself, wakes your character if it was asleep, and goes on with a hunt, an event hunt, or a `/go <place> and hunt there`. If the connection drops again while it is logging in, it tries again and still picks the same hunt up; **Disconnect** or `quit` ends that. A connection that has gone dead without a word is noticed after about four minutes. Quests and plans do not go on by themselves; it tells you so.

**It says the app was closed in the middle of a hunt.** The phone or PC ended Dragon Radar while it was playing, so nobody watched your character until you came back. Start the hunt again yourself. On a phone, set the battery to **Unrestricted** (see above).

**It says my character was logged in somewhere else.** Another app or device logged in with the same character, and the game keeps only the newest login. Dragon Radar stays out until you press **Connect**.

**The phone says "App not installed".** Free some space and try again. If it still happens, tell us your phone model.

**How do I remove it?** On a PC, delete the folder you extracted, and `%LOCALAPPDATA%\DragonRadar` if you also want your data gone. Forget your saved login first (**More**, **Saved character login**). On a phone, uninstall it as usual.

---

## Credits

- **Community triggers:** written and shared by **ThanatosKeres** ([pastebin.com/u/ThanatosKeres](https://pastebin.com/u/ThanatosKeres)). Thank you!
- **Tier bosses, loot and shop stock:** the players who keep the "DBE Tier Bosses & Loot" sheet on the DBE Discord.
- **Game help:** the writers of the [DBE wiki](http://dbe.wikidot.com) and the game's own help files.
- **Ideas for maps, triggers and scripts:** the [MUSHclient](https://github.com/nickgammon/mushclient) and [Mudlet](https://github.com/Mudlet/Mudlet) projects.
- **Dragonball Evolution:** its staff and builders.

Dragon Radar is made by a player. It is not made or endorsed by the DBE staff.
