# Change Log

The rationale behind the changes in each release is given in this file,
along with comments from players to back it up.

## 6.0.0
#### Vision overhaul
There has been a lot of discussion about this, past and present. In short,
maps have steadily gotten bigger while unit vision cones have not, leading
to vision starvation. These changes aim to address this issue.

##### Dog vision 7c0 (up from 5c0)
Soviets lack a scouting unit on par with the ranger. This may help
somewhat.

##### Rifleman vision 5c0 (up from 4c0)
Rifle scouts will be more effective on larger maps. Other infantry do not
get the vision boost.

##### Tanya vision 5c0 (up from 4c0)
If rifles have more vision, Tanya definitely needs it to not get
absolutely destroyed.

##### Flak Truck vision 7c0 (up from 6c0)
Soviet scouting vehicle buff.

##### Ranger vision 8c0 (up from 7c0)
To match the Flak Truck.

##### Light tank vision 6c0 (up from 5c0)
As above.

##### Medium tank vision 6c512 (up from 6c0)
A slight increase just to stay above light tanks.

##### Heavy tank vision 6c512 (up from 6c0)
As above.

##### Mammoth tank vision 6c512 (up from 6c0)
As above.

##### Chrono Tank vision 7c0 (up from 6c0)
In order to be an effective harrssment unit, chrono tanks need enough
vision both to see approaching threats and to target at their targets
effectively.

##### Tesla Tank vision 7c0 (up from 6c0)
As above.

#### Production overhaul
The main goal is to make a barracks-skip build advantageous and less risky
in 1v1, as well as to generally buff 1-refinery builds.

##### Barracks cost 700 (up from 500), health 84000 (up from 60000)
Since they cost more and take longer to build, skipping the barracks saves
much more time and money than it used to. Infantry scaling is also slightly
curtailed to allow other strategies, other than infantry spam, to be
viable.

##### War Factory cost 1700 (down from 2000), health 127500 (down from 150000), comes with Supply Truck
If the supply truck is immediately used, then a rax-ref-wf build barely
does not stall (including a safety defense as well as early light vehicle).
A double-ref player can also build six more rifles or three more rockets
in case of a raxskip light vehicle spam build. The supply truck and also
be used sparingly to tank; losing it would however donate $500 to the
opponent, so not too much use is expected.

#### General changes
##### Lower-level veterancy slightly easier to obtain
This is to make single unit micro and preservation more rewarding.
Particularly, vet 1 and vet 2 are achieved on 150 and 300 experience
respectively. Infantry veterancy was nerfed a little, which prevents
excessive snowballing on infantry. Overall veterancy bonuses have
been streamlined.

#### T1 changes
##### Supply Truck health 18000 (up from 11000), speed 103 (down from 113)
Since it comes for free, double ref players (who are in no short supply of
cash) can use it as an actually fairly-decent tanking unit; it now has a
bit more health than a flak truck while being slightly slower, and if the
battle is won the cost can be reclaimed by picking the money crate up.

##### German Mechanic restores husk to 50% (up from 15%)
The captured tanks are now immediately useful in battle, instead of
needing to be sent back to repair which costs even more time and clicks.

#### T2 changes
##### Artillery range 11c0 (down from 12c0), minimum range 3c0 (down from 4c0)
A puny howitzer somehow had more range than a missile launcher. Fixed.

##### V2 Rocket Launcher cost 1000 (up from 900), range 12c0 (up from 10c0), reload delay 275 (up from 210), missile speed 240 (up from 170), falloff 1000, 565, 319, 180, 102, 57, 33, 0 (from 1000, 368, 135, 50, 18, 7, 0), heavy damage 52 (up from 40)
Previous attempted reworks had tried to make this unit "easier" to use by
decreasing the reload delay. Here we take the opposite approach, leaning
into the extreme burst traded off with a miss being punishing. Anti-heavy
damage has been tweaked to two-shot medium tanks and defenses; however,
repairing a defense will make it take three shots if only a single V2 is
used.

##### French Turret falloff 100, 55, 30, 17, 9, 5, 0 (from 100, 51, 37, 14, 5, 0)
Fixed the falloff values to follow an exponential decay.

#### T3 changes
##### Chrono Tank health 45000 (up from 40000), teleport distance 16c0 (up from 14c0), missile speed 398 (up from 388), missile turn rate 72 (up from 62), missile range limit 11c0 (up from 7c204), reload delay 60 (up from 50), none damage 14 (up from 10), light damage 67 (up from 45), heavy damage 120 (up from 100)
They were generally still underperforming at everything. Projectile speed
increases are to ensure they can reliably target planes, and anti-heavy
buff lets them kill harvesters in 6 instead of 7 shots, and its anti-air
capabilities now match the Longbow.

##### Phase transport missile speed 398 (up from 388), missile turn rate 72 (up from 62), missile range limit 11c0 (up from 7c204)
To fix unreliable anti-air.

##### MiG ammo pool 4 (down from 8), damage 14000 (up from 7000), range 8c0 (down from 9c0)
Try to lower the micro floor of this unit so it is more useable in busy
games and not a huge attention sink.

##### Tesla Tank reload delay 100 (down from 120)
It was always inordinately long, and their DPS was lagging behind
especially compared to the new chrono tanks.

## 5.10.0
##### Fake production structures can only be infiltrated by British spies
Fix a bug where non-British spies could distinguish between fakes and real buildings by cursor. This only affects Fake Tent and Fake War Factory, since there is no fake helipad and Naval Yard and Sub Pen can be infiltrated by all spies (for sonar pulse).

## 5.9.0
##### Gap Generators no longer slow units when unpowered
Fix a bug where gap generators slowed units regardless of power.
##### Veterancy speed bonus was documented incorrectly
Infantry don't get speed bonus, everything else gets vanilla (105, 110, 140 at the three veterancies).

## 5.8.0
##### Flamers no longer require a conyard to be deployed
Fix a bug where flamers relied on a Ukrainian conyard being deployed.

## 5.7.0
##### Supply truck reverted to vanilla
The change did not net any positive results during testing.
##### Assault move restored for Chrono Tank and Phase Transport
This was unintentionally removed as a bug previously; it has now been restored.
##### Viewport limit 39c0 (up from 38c0) - 5.7.0R
There have been some rather large maps in the RAGL map contest, and on average
it seems that the RAEL map pool had smaller maps on average.
* Unano - 2026-10-20: got to say, this camera zoom is really nice
* spetsnaz84 - 2026-10-31: I cannot say I like the restriction on the zooming out. really messes up the game for me. now the graphics look awful with those big pixels
* bete: For me, although zoomed-in version is a bit pixelated, it looks better. When zoomed out on my 15" laptop infantry look like ants. I hate that. Gameplay wise, b/c of how simple ORA RA is, zoomed out version is actually ruining gameplay. It makes games pretty limited of what you can do to harm opponent.

## Reaction to 5.6
##### Rangers
* sir - 2026-10-12: from one game ive played rangers are too good
* tux: I mean they are good early game in mass. But a ranger ball will die to any blobs im midgame
* moods - 2026-10-15: a 3-5 ranger opener tho cud be deadly. U pick off all those early rifles and few rockets
* Fazzz: Yo, i dunno, even 3-5 would prob be overkill, youre gonna fall behind in harv/tanks so unless you get insane value doesnt seem worth to me. I guess getting 2, and going on rocket snipes with them being abit tankier could be cool.
##### Mechanics
* Tailix - 2026-10-14: Mechanics can't recover husks.
* sir - 2026-10-15: I gotta say, I dont like that mechanics dont recover husks anymore
* .won: yeah, again removing something that is fun
* tux: U can go germany for that
* sir: also mechanics played a big role in being able to stop tier 3 soviets. being able to recover mammoths
* tux: the current state is they cost $500 and most ppl dont build em except to recover husks
* despro: cnt believe sir tried to argue mechanics were the way allies dealt with sov t3. theres like one or two players who do that every 10th game
* .won: I don’t recover husks often I think mech have better value at repairing. But an mcv recover is valuable for sure
##### Spies
* Tailix - 2026-10-14: Spys don't gain vet for infiltrations. British spy cost 500. (its absiclly a spy).
* tux - 2026-10-15: only british spies can get vet. That change was actually from a couple balance patches back
* sir: i dont see any other reason to make a spy [other than vet]. except for tanya
* tux: I agree though [that removing the spy change would be good]
##### Flamers
* Tailix - 2026-10-14: No flamers for russia.
##### Supply Truck
* Tailix - 2026-10-14: Supply truck drops crate, not needed for 1v1. Supply truck descrition dosent sat 10 passanagers.
* sir - 2026-10-15: what does making 10 people fit into a supply truck accomplish?
* tux: Nothing. I just never removed it
* sir: please remove it. if allies want a transport they have the air thing
* tttppp: I'm not opposed to removing the supply truck change
##### Flag decals
* Tailix - 2026-10-14: Faction unit/towers need new art to distingish from normal
##### Shockies
* Tailix - 2026-10-14: Shockies on T2?
* .won: why on earth would there be shockies t2
* Moods: That sounds utterly broken. Even if there nerfed. If they still oneshot inf, they would need a range nerf.. then they might become to shitty
* Amelza: Armor damage is terrible though, but I guess they replace 3-4 rifles, if not more. I agree it is dubious
* Dark: shockies were the things me and tux discussed the most. u dont need to make up hypotheticals, we already played with these. shockie spam was not very good, but there were some other builds that seemed strong to me. and rushing shockies were overall very bad in most of the games
* tux: They do [one shot inf]. But averagre rate of fire is reduced. I gave them burst of 2 but slightly more than double reload time. So spamming them really, really sucks
* sir: going back to the shockies discussion, I played one game with them. they were really good. I had already a tier 1.5 army, made like 10-15 of them. they shredded. once the armor got popped, the infantry doesnt stand a chance
* tux: I mean, if they dont have tanks, their army is likely toast anyway though? I guess it might be quite snowbally though
* sir: i mean like the first 2 tanks that are in front. by the time the other tanks get in front its too late
* tux: Bad positioning will get u killed ig. But yeah maybe the 2x burst was a bit overtuned
* MegaTank - 2026-10-15: a bit more feedback on the balance I watched fiveaces cast of Tux vs Orb and liked the gameplay of seeing Tesla Tanks & shockies used in a 1v1
##### Tank drop
* Moods - 2026-10-15: Think about it its almost like a parabomb lol.. you know your about to  get in an engagement, you send the tank drop on a vector where the badger will fly and tank some rocket shots.. while dropping 2 tanks?
* tux: Its only 2 LT, enough to harass a harv if you arent paying attention
* Moods: Ohh thought it mt. Still tho something to consider.. still very good
##### Gap Generator and Mobile Gap Generator
* sir - 2026-10-15: has there been any gameplay with [GG slow down]?
* tux: Yes. Although mostly from me
* .won: sounds utterly awful
* Unano: Oh wow: Mobile Gap Generator cost 900 (down from 1000), slows enemy units in shroud to 55%. Dude that so OP. I'm maining england for ragl
##### Mammoth
* .won - 2026-10-15: Mammoth speed up, wtf
* sir: the mammoth speed increase feels strong
* tux: Holy fuck you are an idiot. That has been there for years. Including bi4.4 on tg maps
##### Chronosphere
* sir - 2026-10-15: I like the chronosphere change though. german chorno for everyone. it actually makes it useful for other allied factions
* .won: i dont love that but its whatever
* Upps: advanced Chrono for Allies! I always wanted that!
##### Parabombs
* tux - 2026-10-15: Exactly the same as past ragl but badger is a bit faster. But takes a bit longer to come in
* sir: so not much of a change then?
* .won: but cooldown is less. dont love that
* tux: Yeah might have to nerf that back
##### Chronotanks
* .won - 2026-10-15: also c tnaks dont crush is lame
* Upps: Chrono tank AA is probably something which will brake the game. Chrono tank dont attack buildings when control attack move throw bases (probably has something to do with the rocket maybe the same for phase transport?
##### Viewport Limit
* sir - 2026-10-15: is the viewport size gonna the one that on the ladder maps currently? cant zoom out a bit more ?
* Dark: imo a good argument for doing this is that to me it seems the map at least in the contest on average are pretty big compared to the ones it was tested at in rael
##### Tesla Tank
* sir - 2026-10-15: and tesla tanks got their turret shot back?
* tux: I buffed their zapping attack generally but removed crushing
##### Phase Tank
* Unano - 2026-10-15: Oh crap the stank changes are pretty epic
##### Silo
* Upps - 2026-10-15: Silos provide build radius idk about that, its kinda cool but it also messes with maps around like they never were planed to play to, I loved to create maps with some MCV movement earlie on.
##### Turret
* Upps - 2026-10-15: it is fatal to leave france without a turret until T2!

## 5.6.0
##### Country flags added
To distinguish between normal and special variants of units.

## Discussions preceding 5.6
##### Queue limit
* Orb - 2026-07-29: Viewport restriction is a common mechanic in RTS games. Queue limits are not, unless you count the 1 unit queue limit of the original RA *shiver*. I think queue limits is a silly way to add macro complexity to RA. If you truely desire it - you either need to promote more build order variety, or the nuclear option, go multi-queue. But I think part of the reason RA has been so successful as a mod is its simplicity in macro/gameplay.
* dark: i dont agree or disagree i dont have strong opinion on the limits tbh. i think you are right its possible to make macro more interesting, multiqueue sounds good to me
* Medium Tank: Queue limits make sense. But I think it takes APM away from other things that are much more fun and engaging. ... I don’t want to play games for 8 minutes and because someone forget to queue I stomp them or vice versa. It’s not fun to win/lose like that
* happy: Where ild challenge this is keeping your oppenant so busy that they forget queues is a legitimate way to win
* Medium Tank: Which does make sense and I agree. I also know the limits aren’t so far down that it would be a substantial difference iirc. Gut reaction, I don’t think it really needs to be touched. But just my opinion.
##### Migs
* Amelza - 2026-08-28: Btw we don’t talk about migs vs buildings. It’s surprisingly ok. 1 payload kills a power plant, I don’t think any other air unit can do that. And crashing migs do a lot of damage as well iirc
* Yara: Not if you immediately start repairing it after the first shot. I think Migs should be beefed up tbh. They have on paper more firepower, but it takes too long to "drop" it all. Yaks are better as they can use their entire firepower immediately and disappear before the enemy can react.
* Orb - 2026-08-29: I did suggest to change migs to have shorter range but a stronger payload
* mo: Yaks are for buildings and infantry, Migs are for heavy vehicles. Each have their utility. But the problem with Migs is they’re hyper specific. So their only use comes out in high tech low eco games where every unit matters. But you won’t see this type of game in 1v1 and with the types of maps we have on the roster.
* bete: [shorter range but a stronger payload] means more cheesy unit b/c it can snipe faster as surprise, less time to react. And less useful if opponent make AA gun. Shouldn;t it be opposite? Make it more tanky but weaker weapon so you need to micro to get damage.
* Orb: no, the main problem is Migs are too micro heavy. And they're OP if micro'd. You can not make them any stronger without making them broken
* Kalion: isnt that kinda the point for most tech units
* Orb: Hm, not really, at least in RA. At the very least there's no counterplay for Migs
* tux: I think the issue is yaks are too strong. But its kinda fun and also effective usage kinda takes skill. So id be hesitant to nerf
* Kalion - 2026-08-30: lwk should just buff t3 aircraft dmg to buildings. doesnt make sense that t2 aircraft is better at destroying buldings than t3 air

## 5.5.0
##### Parabombs reverted to vanilla, cooldown 4min (down from 5min), badger speed 260 (up from 180), cordon 14c0 (up from 5c0)
Efforts to have three badgers while not being broken or just unfun were
largely unsuccessful. Cordon + speed changes attempt to make them more
useable away from the edges while making them less broken there.
##### Paradrop badger speed 260 (up from 180), cordon 14c0 (up from 5c0)
To match parabombs.
##### Tank drop badger speed 260 (up from 180), cordon 14c0 (up from 5c0)
To match parabombs.
* Cecile - 2026-07-26: I mean 2lt drop is nothing. 2lts can't deal that much damage can it?
* tux: Not rly. Its free units tho. They can defo kill a harv if ur not paying attention
* xaxl: I like the light tank drop.
##### Phase Transport burst 3 (up from 2), damage 4286 (down from 5000), damage vs light 45 (down from 50), reload delay 145 (down from 160), missile speed 388 (up from 248), missile turn rate 62 (up from 57)
The intention was to make them viable harrass units, but they just had way
too little DPS to kill anything.
##### Chrono Tank damage 4286 (down from 5000), damage vs light 45 (down from 50), reload delay 50 (down from 60), missile speed 388 (up from 248), missile turn rate 62 (up from 57)
This keeps DPS nearly the same, but AA interactions are now nerfed;
they either draw with or narrowly lose to a Blackhawk in 1v1. The very slight
DPS increase was so that they can exactly 7-shot harvesters. Missile changes
were because it was pretty much impossible to hit migs with them before.
##### Tesla Tank damage vs heavy 120 (up from 100), vision under Gap Generator 4c0 (down from 5c0)
They were way overnerfed; now they 5-shot harvesters. The Gap Generator
vision change is to make it consistent with other vehicles.
* Orb - 2026-07-31: I'd like the tesla tank heavy attack back but reduce their maneuverability, so they can harass better

## Discussion preceding 5.5
##### Demo Trucks
* Orb - 2026-07-20: [Demos] kept getting nerfed instead of a rework or something. Nerfed until they're no longer built and therefore not a balance problem anymore!
* tux: they seem fairly balanced now. theyre still built for sure. but usually only when you are behind
* Orb: I just remember demo's being more exciting/fun, I guess. I never thought they were OP, but the nerfs happened when I stopped playing. Though I think at one point people were just rallying them across the map and making it work so maybe it was justified. actually I wonder if it could work if we removed them hitting air. 1500 dollar air unit for a 2k vehicle? [blackhawk]
* tux: Do you think yaks should be increased to match. They got huge buffs from engine changes
* anjew: A stat for the percentage of games with Ukraine a demo is built would be interesting. I really don’t think it’s significant. Especially considering a bad one could be exponential worse for whoever builds it

##### Phase Transports
* Amelza - 2026-07-23: it feels like some units that fit a very specific role (I'm thinking about the ranger & phase transport) are being modified to fit a more generic role: they now have ok HP, ok damage, ok speed, etc... On the other hand, what makes them special (cost, speed, vision radius, cloak) gets less and less relevant. thus here's a suggestion: phase transport: price to 850 (down to 1000), stats back to normal. now blocking refineries or just getting some vision is more affordable, there would be less pressure to find value out of it
* Orb: You can chrono phase transports. For crushing, it seems really strong
* Amelza - 2026-07-24: But [ranger is] such a specific support unit, as well as the phase transport, that using it offensively feels wrong
* tux: Ah yes phase transport. Whose only use is transporting tanya. Idk that feels so lame honestly
* sir: and blockinf refs

##### Ranger
* tux - 2026-07-24: Rangers used to be really strong fwiw. They got over-nerfed both by us and engine changes. I slightly mitigated that by reducing rifle light dmg
* Amelza: They should lose to 5 rifles no? It’s not a flak truck that pokes indefinitely, it’s a fast unit that snipes rockets and engies
* tux: It didn't use to lose to 5 rifles. You only say that because in bi4.6 they did

##### Chronotanks
* sir - 2026-07-24: fwiw i think chronotanks should still crush inf
* Amelza: It’s not as if they were dominant rn
* tux: It was pretty fun but they can't be anti-everything
* Amelza: Well, they could be weak to air who knows
* Cecile: They're still not omega strong against air. Allies can use mrj and soviet yaks can kill
* tux: I still want to nerf the AA a bit
* Orb: tbh I'm not a huge fan of the new mobile AA units tbh, but maybe I need to play with them more. But when chronos were used against me I was like...what do I even do to counter this

## 5.4.0
##### Russian Tesla Coil burst 4 (down from 5), damage 7500 (up from 6000)
Tesla spam was still extremely oppressive and completely killed any sort of
multi-pronging hit-and-run action. France is already the turtle faction with
the French Turret and fake building spam; thus the further nerfs here.
##### Viewport limit 38c0 (down from 40c0)
40c0 just looks normal...
* Amelza - 2026-07-24: The work on viewport is nice tho
* sir - 2026-07-29: i dont like this. i thought when people were talking about viewport it would be to make smaller screens be able to zoom out. not the other way around
* Medium Tank: grain of salt, I haven’t played on playtest yet. I think limiting viewport from what it is now is bad. It  allows the player to process more information and that alone separates skill sets. Newer players won’t be able to handle that or will struggle. I’ll try to play a game soon and give a better opinion tho.
* Mo: I actually found limiting viewport makes radar dome even more important because that allows you to navigate more easily over larger distances to see things happening too

## 5.3.0
##### Parabomb fall speed 35 (down from 50), spread 648 (down from 1000)
They were way too strong as expected.

## 5.3.0R
##### Viewport limit 40c0 (up from 35c0)
Based on a lot of feedback that it was way too close for most people to
play comfortably.

* Amelza - 2026-07-13: 40 is good. 35 felt a bit oppresive. 45 might be perfect but I never tried .. [then later a suggestion to go to 50c]
* tux: yea i am having much less of an issue
* Orb - 2026-07-14: If you keep increasing the viewport size - you'll miss the entire point of restricting it in the first place. Which is to not give players an advantage with better monitors. I had a 920p monitor until a couple weeks ago, I don't think it was at 50c
* xaxl: i can only go to Medium 35c, so i am for that xD

## 5.2.0
##### Non-infantry units are faster on higher ranks
The speed boost is almost always desirable for them and is also the most
visible aspect of veterancy.
##### Russian Tesla Coil burst 5 (down from 6), damage 6000 (up from 5000)
With its range, it shut down infantry flanks way too easily.
##### French Turret projectile speed 468 (up from 300), cost 800 (down from 1000)
They were really underperforming vs moving targets.
##### Parabomb badger squad 3 (up from 1), bombs per badger 5 (down from 9), fall speed 40 (down from 50), spread 786 (down from 1000), damage versus None: 30, Wood: 30 (from 40, 60), cordon 8c0 (up from 5c0)
This change brought to you buy the MPGA (Make Parabombs Great Again movement).

* tux - 2026-07-06: No one really liked the new parabombs. Since im buffing everyone else may as well buff ukraine. It was the weakest faction in 5.1.1
* Dark: ?? free damage with single production here is insanely strong. ukraine still feels strong to me. i think this is a bad idea. i already said the flamethrower buff was probably too much because i think they are really strong and parabombs were already imo one of the best things in the game and the reason i play ukraine
* Orb: My idea was to bring back 3 parabombs, since I think it can work, and readjust the other stats. The first idea was to increase the cordon (which Tux did). Could also fiddle with the cooldown. Maybe next version make them 6 minute cooldown, like nuke? If they prove to be pretty strong. I also always disliked all the soviet support powers have the same cooldown, so it'd help with that, too
* Fazzz: I think we should see more games first
* Sigil - 2026-07-12: parabombs are a little polarizing, they feel pretty useless outside the edge of the map and turn the map edge into a complete no-go zone for an opponent. live balance \[(BI-4.6)\] is something like that and less extreme on both ends of it

##### Thief cost 300 (up from 250)
$250 was insanely cheap for what they can do.
##### Tesla Tank turn speed 32 (down from 36), heavy damage 100 (down from 150)
They were way overperforming and outkiting light tanks. Soviets also had no
easy counter once some flaks were up.

## Discussion preceding 5.2

##### Walls

* Amelza - 2026-06-05: walls from 300 to 150. we might see some clutch wall play against early game rushes who knows. We need a counter for mad tank and supply truck spam
* bete: i wanted to write something like that last night...
* Orb: concrete was way more common on smaller maps, not as conducive on these huge maps. used to wall off enemy pillboxes...

##### Yaks

* Orb - 2026-07-05: By the way, for Yaks vs Migs....I think Migs seem weak now cause Yaks got buffed. I wonder if Yaks should get nerfed, they're really strong now 🤔
* Wolffang: Yaks always seemed really strong imo
* Dark: to me yaks seem a bit better than blackhawks but i dont have much experience with blackhawks to be honest. im not good with migs but tux and sir always use them against me where they seem very good
* bete: Yaks are strong once massed but very situational again and it's very late to game.... if you suround infantry with tank from 2-3 sides Yaks can't do anything/waste ammo for example.

## 5.1.1

This has been such a large overhaul, with so many aspects differing from BI5.0,
that we will discuss this release with respect to BI4.6 instead. With that in
mind, the changes here are in the spirit of BI5.0, that is chiefly to make a
larger variety of unit compositions possible, as well to remove some units
from the "meme tier" (such as MAD Tanks). In the current version they may
be slightly overtuned, but care has been taken to always allow for counterplay.

> Everyone complain about Tier 1.5 but then always makes changes assuming
> T1.5 is always meta the entire game. Something is "unbalanced" if it kills
> T1.5
> —Orb

Another goal is to make subfactions more distinct, which will again lead to
more diverse compositions. To aid in this we have carved out three bonuses
per faction, one at each tier.

#### General changes
##### Veterancy is now a 3-tier system with no speed bonuses
Reducing requirements for the highest veterancy tier is motivated by the
difficulty of getting there. Speed differences in infantry cause many of
them to run ahead and ruin a surprise attack or die early, thus the speed
buff was removed. It remains however very useful for vehicles, aircraft,
and naval units, so they may be added back for those in the future.

#### T1 changes
##### Rifleman light damage 30 (down from 40)
Tesla Tanks and especially Chrono Tanks have been made nearly useless against
infantry; this should be helpful in making them slightly less vulnerable.
This also buffs rangers and flak trucks.
* tux - 2026-07-26: Do you know what one of the biggest chamges seems to be? Imo, rifle light 40->30
* Orb: I think this is the best change, as well
##### Technician light damage 30 (down from 40)
Technical detail.
##### Supply Truck can carry 10 passengers, speed 90 (down from 113)
An attept to give a use to a useless unit in 1v1. Needs much more.
##### Light Tank leaves husk
This nerfs light tank spam builds.
##### Mechanic cost 250 (down from 500), health 6000 (down from 8000), can no longer capture husks
Mechanics cost a hefty sum and are very fragile; they take very long to build
especially before 7 barracks, and are usually not built for healing vehicles
as the SD can also repair vehicles cheaply and don't die very easily. Halving
the cost to a bit over that of a medic should provide incentive to build
them. However, being able to this cheaply recover vehicles is a little broken,
especially if all allies can do it while soviets cannot. The HP nerf is due
to the cost nerf; they were insanely tanky for $250.
##### Camo pillbox built only by England, replaces Pillbox, cost 600 (down from 750)
Another underused defence, the cost reduction brings it on par with a regular
pillbox. We have taken the opportunity to grant it to England since it fits
with their theme of counterintelligence. This is genuinely useful as now it
is harder to tell apart fortified positions from weak ones at a glance.
##### Fake buildings health 50% of original (up from 30%), vision 4c0 (up from 1c0)
There exist two camps of people, one of which recognises fake structures as
without much purpose and does not utilise them, while the other argues for
the spamming of fakes as a viable defence and vision wall. The latter camp
consists of exactly one person. This change is an attempt to make them worth
the effort of clicking on the icon to build them.
##### German Mechanic same as Mechanic, can capture husks
Husk recovery is a fun and very useful mechanic. As they now come for only
$250, it seems fair to make them a faction special.
##### Russian Tesla Coil same as Tesla Coil, replaces Tesla Coil for Russia, burst 6 (up from 3), damage 5000 (down from 10000)
This makes them less susceptible to infantry.
##### Flamethrower built only by Ukraine, cost 250 (down from 300), health 5000 (up from 4000)
Flamethrowers are not a bad unit in theory at all, but they are extremely
under-used in RAGL. Reducing cost, as well as buffing their health so they are
in line with other standard infantry should make them slightly more appealing.

#### T2 changes
##### Blackhawk speed 113 (up from 112)
This is a bugfix; it was always meant to have the same speed as Flak Trucks
and Light Tanks, until an engine change prompted a speed refactor. See
[this issue](https://github.com/OpenRA/OpenRA/issues/16682).
##### French Turret same as Turret, cost 1000 (up from 800), power 60 (up from 40), damage 23000 (up from 4000), spread 256 (up from 128), falloff [100, 51, 37, 14, 5, 0] (from [100, 37, 14, 5, 0]), range 7c0 (up from 6c512), turn speed 12 (down from 48), reload delay 75 (up from 30), bullet speed 300 (down from 682)
Honestly this was probably just a fun addition to fulfil France's T2
speciality. However, paired with fakes, this significantly enhances
France's basepushing capabilities.
##### German Tank Drop accessible to Germany from Helipad, cooldown 4min
This was discussed and tested in PBA, where it seemed fairly uncontroversial.
##### Thief cost 250 (down from 500)
No one builds them. This might be broken. We will see.
##### Paradrop cooldown 4min (down from 5min)
See comments on parabombs.
##### Shock Trooper requires Radar Dome and Tesla Coil (instead of Soviet Tech Center and Tesla Coil), damage 2000 (down from 4500), 2 bursts with delay 6 (up from 1 burst), reload delay 160 (up from 70)
After moving them to T2, this change overall makes them much more lethal
against unprotected infantry, but even worse in the presence of armour.
This makes them particularly suited for defence, and should encourage earlier
T2 transitions for Russia (and as a result across the board).
##### Parabombs cooldown 4min (down from 5min), wood damage 50 (down from 60)
There have been multiple calls to un-nerf parabombs from much
earlier. Additionally, being just one minute faster than a missile silo
seemed a little silly.

#### T3 changes
##### Missile Silo charge 6min (down from 9min)
Despite previous reductions in charge time, they are still hardly seen in RAGL.
##### Gap Generator slows all enemy units in shroud to 55%
Formerly useless structure might be a little broken now.
##### Advanced chronosphere replaces Chronosphere for all Allies
The normal chronosphere has always lacked punch; this was previously tested
and received positively in PBA.
##### Longbow anti-ground reload delay 28 (down from 30)
This is purely to make them trade 1-1 with the new AA Chrono Tanks. Previously
they would die halfway through a volley leaving the tank on a sliver of health.
##### Mobile Gap Generator cost 900 (down from 1000), slows enemy units in shroud to 55%
Formerly useless unit might be a little broken now.
##### Phase Transport can target air, burst 2 (up from 1), reload delay 160 (from 100), light damage 50 (up from 34), missile speed 348 (up from 298), missile turn rate 57 (up from 40)
This is to give them a slight possibility for usage as a stealth tank; three
of them can two-shot a harvester. They have been given anti-air mostly for
consistency with Chrono Tanks.
##### Chrono Tank can target air, turn speed 30 (up from 20), chronoshift cooldown 180 (down from 240), chronoshift range 14 (up from 12), light damage 50 (up from 34), cannot crush infantry, missile speed 348 (up from 298), missile turn rate 57 (up from 40)
AA Chrono Tanks have been discussed for a long time; their usage for harassment
has traditionally been severely limited by getting hardcountered by any air
units. As compensation, chrono-crushing has been removed. To further their
harassment capabilities their mobility has also been increased.

* bete - 2026-06-30: Cronotanks pretty cool unit now. Assuming you know how to use them , unlike me
* Orb - 2026-07-05: Chrono tanks are kind of mid. Give them +50%/+100% none damage
* Amelza - 2026-07-13: AA ctanks just feel very weird, they 2 shot longbows and basically if there's nothing to stop it, the longbow is dead, so I guess it pressures air units a lot. I doubt it would be as strong against the faster soviet air units. I'd love to see some CT rush (as TT rushes exist after all) but I don't remember how the gps timer is being revealed
* Orb: btw chronotanks two shotting longbows seems off to me
* tux: the main problem is that i want them to be able to  win a blackhawk 1v1
* Amelza: no AA unit does that, even a flak. I mean, head to head DPS
* tux: you have a point, but also ctanks cost double. currently they lose to longbows 1v1 fwiw
* Orb: you could adjust the damage so they still 2 shot yaks, but push up the shot count for blackhawks/longbows. right now they two shot both yaks and blackhawks, which isn't quite right imo. I'd like to see their none damage increased as well
* bete: None damage is almost irrelevant... But what's point your point then about design - that they should not have so strong aa?? They are light armor right? How'd you solve fact they are almost cleared with air units?
* Orb: I had a thought one time to give every faction the chrono tank. This would give all of the allies subfactions a combat T3 vehicles, and could solve weirdness with only some of the subfactions getting an AA vehicle.

##### MAD Tank can be undeployed and redeployed, cost 1750 (down from 2000), speed 56 (up from 46), damage 4000 (none: 0, wood: 25) (instead of percentage), prones infantry in range, range 9c0 (up from 7c0)
Formerly useless unit might be a little broken now.

##### Mig health 11000 (up from 8000)
They were never bad units, however tended to die way too easily at the slightest
misstep. For units that cost $2000 they should be a little more sturdy.

* Amelza - 2026-07-04: Migs are so good. They just never die. (Until the inevitable micro mistake of course 😅)
* tux: they do suck up attention tho. I try to use them during downtime periods. one mig can take out a harv in a single pass. Longbows cannot do that! U need 2 minimum. Which is already double the cost
* bete: idk why you put Longbow as reference? It's also underused. and need buffs
* Cecile: Longbows are good. Did you guys not watch Upps v Fazzz? Those longbows paid for themselves. multiple times over
* Fazzz: You know I rarely talk about balance, but honestly im not a fan of migs.. just think money is better spent on mammoths or other things. I like longbows though, they offer decent value- upps is someone who uses them very well and tux too I think. Personally I just prefer to get more blackhawks or yaks.
* tux: I agree migs could be buffed. Though I'm not really sure how
* Fazzz: Agreed, they need something to be a little more cost effective
* creo: i think they are the most fun unit in the game design wise, i don't mind some units being harder having a higher skill floor and ceiling = )
* Orb: if you want to lower the micro requirement reduce their payload to two bombs, and set the range to like 0c5 or something. But to be clear, I don't really think the Mig necessarilly needs to be changed

##### Missile Sub health 50000 (up from 40000)
Increases torpedo hits it takes from 4 to 5.

##### Tesla Tank speed 112 (up from 92), turn speed 36 (up from 20 in release, 35 in BI-4.6), health 30000 (down from 40000),
heavy damage 150 (up from 100), cannot crush infantry
The most annoying issue with Tesla Tanks has always been iron-curtained
Tesla-Flak balls being unstoppable. The intent of removing crushing is to make
them into more of a specialised hit-and-run harassment unit, facilitated
by greatly increased mobility. Health has been nerfed as compensation. It
remains to be seen if they are too impractical in the face of enemy air units.

* Orb - 2026-07-04: These Tesla tanks got to change. You can't kill them with ground units, they outrange/outspeed them. Also the extra heavy damage means tanks melt to them, too. This makes tesla-flak more unstoppable, not less
* bete: And i guess TTs are bad against Turrets/Teslas?
* Orb: Not with the +50% heavy buff they aren't, lol
* bete: Also TTs health is nerfed, you should be able to kill them with Flaks/LTs? tho LTs are also heavy armor
* tux: i re-added turreted to tt. I am inclined to agree they are way too strong rn. I was thinking of keeping the damage buff and making them same hp as flak
* Orb: I mean hear me out, just add the turret back in (you already did that), but keep the mobility stats the same as old. You can't buff these mobility stats. Also double turn speed is crazy. I'm not saying revert them completely - I'm saying they're overtuned at the moment
* Orb - 2026-07-05: Also after playing quite a few more matches, TTs aren't quite as strong as I thought they were - reduce their turn rate, but I think the speed is probably fine? The speed was originally reduced because of crushing anyway

## Discussions leading to 5.1

### Full proposed changelog from tux

So what we want with this balance is chiefly to make a larger variety of unit compositions possible, as well to remove some units from the meme tier.
This can be done by making them slightly broken at first, but counterplay must always exist. ie braindead spam of an OP unit should not win you the game. This will make macro more involved.
Currently, t1.5 braindead spam is too strong compared to other options.

Another goal is to make subfactions more distinct, which will again lead to more diverse compositions.

5.1-rc7 CHANGELOG

General changes
Viewport limit 35 (down from unrestricted) (unimplemented on release)
Queue limits50 infantry  (down from 100)
Veterancy is now a 3-tier system with no speed bonuses

T1 changes
Supply Truck can carry 6 passengers
Mechanic cost 250 (down from 500), can no longer capture husks
Camo pillbox built only by England, replaces Pillbox, cost 600 (down from 750)
Fake buildings death threshold 50% up from 10%, vision 3c0 (up from 1c0)
German Mechanic can capture husks
Russian Tesla Coil burst 6 (up from 3), damage 5000 (down from 10000)
Flamethrower built only by Ukraine, cost 250 (down from 300), health 5000 (up from 4000)

T2 changes
French Turret built only by France, replaces Turret, requires Radar Dome, cost 1000 (up from 800), power 60 (up from 40), damage 23000 (up from 4000), spread 256 (up from 128), falloff [100, 51, 37, 14, 5, 0], range 7c0 (up from 6c512), turn speed 12 (down from 48), reload delay 75 (up from 30), bullet speed 300 (down from 682)
German Tank Drop accessible to Germany from Helipad, drops 2x Light Tank from a badger, cooldown 5min
Shock Trooper requires Radar Dome and Tesla Coil (instead of Soviet Tech Center and Tesla Coil), damage 2000 (down from 4500), burst 2 (up from 1), reload delay 160 (up from 70)

T3 changes
Missile Silo charge 6 minutes (down from 9 minutes)
Gap Generator slows all ground units in shroud to 55%
Advanced chronosphere replaces Chronosphere for all Allies
Mobile Gap Generator cost 900 (down from 1000), slows all ground units in shroud to 55%
Phase Transport can target air, burst 2 (up from 1), reload delay to 160 (from 100)
Chrono Tank can target air, turn speed 30 (up from 20), chronoshift cooldown 180 (down from 240), chronoshift range 14 (up from 12), cannot crush infantry
MAD Tank can be undeployed and redeployed, cost 1750 (down from 2000), speed 56 (up from 46), damage 4000 (none: 0, wood: 25) (instead of percentage), prones infantry in range, range 9c0 (up from 7c0)
Missile Sub health 50000 (up from 40000)
Tesla Tank speed 112 (up from 92), turn speed 36 (up from 20), health 30000 (down from 40000), heavy damage 150 (up from 100), cannot crush infantry

### Parabombs

* Cecile - 2026-06-11: Btw what happened to the triple badger. I miss it.
* tttppp: It's been single badger since BI-3.0 - so about five years!
* moods: Yup and after 5 years i still think the new parabombs are ass. Compared to the ol blob eraser. There cuda been a lot of different ways to tone em down without completly changing them. Less bombs per drop. Explosion radius toned down. Increase timer. Make bombs better vs inf and not good vs vehicles or opposite.
* tux: Personally the only issues ive had with paras is the badger getting shot down by 2/3 aa guns in tgs lol
* .won: Yea [the intension was to make it easier to] dodge since they could be game changing free power
* tux: perhaps a health increase on that thing would be good. And making it move a bit faster
* .won: No
* Unano: I think they were really crappy after the initial nerf but since then I feel that engine changes have made their AoE better

### Chronotanks

* .won - 2026-06-12: soviet tier 3 is hard to stop you need allies full arsenal to stop
* tux: yeah but it would be nice if e.g. chrono tanks were made a little more viable. those are good vs mammoths atm, i proposed just making them a bit more mobile
* .won: C-tanks are good as they are now, you could maybe maybe them a bit less expensive
* tux: but they feel annoying to use because of the turn rate, when they get caught off recharge its hard to get away
* moods: One thing ill say about c tanks is they need some more resistance vs bullets man. They die way to fast. Hawks and yaks Eradicate them way to fast
* tux - 2026-06-13: how about AA ctanks. i think the problem with ctanks is that its just not possible to run away from air atm
* goat: Same logic [as having AA phase tanks - would be good to test]
* moods: Ye i think chrono should get AA to . But i dont think it should do the same damage as they do to armor.. where as phases weapon is weak so it could have its damage be universal
* Orb - 2026-06-21: Chronotanks can't shoot air, its already been tried (by me). well, I guess if they can't crush infantry. hm, it might be fine actually
* Cecile: I'm sad about no crush ctanks. Were they that strong in testing?
* Ruckus - 2026-06-22: I think phase transports and chrono tanks getting AA missiles is fine

### Phase Transports

* moods - 2026-06-12: While your trying ambitious changes throw AA on phase tanks and see how that goes too fuck it .l. I always said it would be OP but maybe it would make them used more
* goat - 2026-06-13: It’s something I always thought about too,  but the main concern would just be that it could effectively become really hard to counter them. On the other hand if they stay as tanky as they are now it might be okay having to do these trades
* moods: Yeah cuz there main counter is air forsure.. other then that its hard to properly counter. But jus like chronotanks, hawks and yaks evaporate them . So i think even with AA they would be balanced still
* goat: Yes, that’s what I was trying to say with the trading might being fair (a little similar to air into flaks as an example). So… I think it could be good to test
* mrtbsc - 2026-06-16: phasetank has little offensive use (like harvester hunting with 3 or 4 of them) other than very specific tanyadrop or engineer if the opponent is sleeping
* bete: I also don't know why Phase is so trash tbh
* anjew: Phase is trash because it’s original use was insanely overpowered. The stealth mechanics changes moved it from an unstoppable crusher to utility. What to do with its turret is debated in circles so it’s not really changed. They have never been an equivalent to stealth tank, the ability to carry a Tanya is the main argument against them being similar
You would have to remove that for them to be considered like a stealth tank
* Orb: They weren't detectable by infantry, so they crushed htem. There were some odd ball detectors like mammoth tanks IIRC. I tried to make it so the phase transport could still crush infantry...sometimes...but I probably made it a bit too weak at that
* anjew: [Mammoth tank detection] was added as a counter. It used to be really just dogs and spies. As well as some structures
* bete: [If crushing was removed then] remove detection from infantry and add to specfiic units (dogs, spies, static def, radar, and eventually few others)
* mrtbsc: for stealthtanks that would be ok if their role is shiftet torwards sniping
* Ruckus - 2026-06-22: I think phase transports and chrono tanks getting AA missiles is fine

### Thieves

* Mechanicat - 2026-06-16: what if the Thief had the ability to run faster when under fire ? it would help it getting into Vehicles. in the schwerpunkt mod have seen this on a Infantry unit that uses the TakeCover trait in a reverse way. so that it becomes faster when being shot at

### Allied Mobile AA

* Mechanicat - 2026-06-17: so, on the topic of adding mobile aa for the allies what would you think of this one [Proposed new unit]
* tux: I am strongly against the idea of allied mobile aa, but that's just me
* Pun: it's so much harder to add vehicles to allies as well. They already had APC removed
* mrtbsc: i would be for allied mobile AA, but i am not sure  if it should be an armored tank ..... or at the very least if it is an armored vehicle it should be only as resilient as the light tank, not as fast
* Pinkthoth: I am strongly in favour of allies getting a vehicular aa. The fact that they don't have on restricts allied gameplay a lot. I know it probably won't happen, but it would do good to gameplay if they had one ... vehicular aa shouldn't be heavy armour in regular ra imo
* bete - 2026-06-18: They already have OP AA Gun which makes 2 main factions more assymetric - isn't that good thing? If you add mobile flak and nerf AA Gun, then Allies basepush with AA guns and artilery, in theory, is weaker and discouraged.
* Pinkthoth: But as it is currently, you have to move into base pushing with allies, which I think is bad
* tux - 2026-06-21: What do u think of AA blackhawks
* Pinkthoth: I do think it should be a seperate unit, wouldn't want to make BH spam too good either. But I can respect the fact that new units will not be added, so I suppose BH is a good candidate. LT might me better though.
* Orb: No, longbows already exist. If you want an AA LT, you could give it an autocannon. Though I don't really think you should add an AA vehicle amongst all these other changes.
* Ruckus - 2026-06-22: The solution to an allied lack of AA has always been to weaponize the MCV and push AA guns

### Economy

* tux - 2026-06-21: Queue limits unrestricted (up from 5 buildings, 5 defences, 100 infantry, 20 vehicles, 20 ships, 20 aircraft). Costs paid upfront (instead of trickling) (progress bar bug should be fixed in playtest)
* Orb: You should not change the economy (costs up front) while making many other changes. For example you have killed whatever wf-1st builds are left
* tux: Thats true, safety pillbox becomes pretty untenable
* Sigil: the early game depends on spending the income as it's earned. doesn't work too well with  structures that costs 2k
* Creo: i kind of agree with this actually! i like up front, but i think you may need to change the game a bit for it to work with this = ) as in it could become difficult to test all the changes properly as some might be impacted differently depending on whether it's pay up front or not i think
* tux: lol just had an actual game. i removed the upfront payment
* Ruckus - 2026-06-22: Economic macro in OpenRA is straightforward, but I've yet to hear anyone make a good argument for why that 's a bad thing. The player can easily act on their intention to convert money into army, and I don't know what depth is added to the game by sabotaging the UI to make that artificially more difficult. There are plenty of unexplored spaces for skill expression in Open RA. There's no need to raise the ceiling in an area of the game that's not intended to be challenging or interesting.
* bete: Yes queues are literary braindead as you can queue 1000/500 infantry and 500 tanks and never touch it again and still win game in current Masters division. Economy is also kinda linear due to single-queue. And macro in general is not braindead but pretty easy comparing to other games.
* Fazzz - 2026-06-23: Fwiw I thought queue limits was a great idea, granted I havent played since last ragl.. shame they got removed
* bete: I voted also to remove them (although queue limits are kinda my idea 😆 ). There's no UI or sound indication that you reached limit. And we want players to focus on new factions and units. Queue limits would turn focus from that.
* Creo: aw, they got removed? 🙁 just seconding this! i played that last test tournament which had very strict queue limits and i thought it was the most fun and enjoyable games i've played in openra, so this is rather disappointing
* Fazzz: I didnt even realise they existed in the last ragl, so its hardly a distraction imo

### Mechanics

* tux - 2026-06-21: Mechanic cost 250 (down from 500), can no longer capture husks
* Orb: Also, I would reduce the mechanics health if you're making them cheaper
* Ruckus - 2026-06-22: I vehemently disagree that non-German mechanics should lose the ability to rez husks. Mechanic abuse is IMO one of the biggest unexplored areas of skill expression in competitive RA. Being able to salvage mammoths is also fundamental to the T3 Allied v. Sov balance.
* xaxl: And get the mcv husks back is so good. Maybe change back to normal but make the mechanic cheaper for Germans?
* tux - 2026-06-23: As one of the prime mechanic abusers, i can tell you how good they can be. So good that it deserves to be a faction special. Otherwise all allies having it while soviets don't is quite silly
* Ruckus: ...I have to believe husk management is also a skill ceiling we want to preserve. I get there's a goal of making subfactions more distinct, but I feel like this erodes the faction identity of Allies more than it gives Germany an identity.

### Camo Pillboxes

* tux - 2026-06-21: Camo pillbox built only by England, replaces Pillbox, cost 600 (down from 750)
* Orb: I would not do cheap Camo Pillboxes, they used to be cheap and obnoxious
* tux: Thing about cano pills is they basically reveal themselves in shroud after the first firing. So i honestly don't think they are op; I've also had quite a few games with them and no one has complained yet
* Orb: when camos used to cloak their ghost disappeared IIRC ... It might have been you couldn't target the ghosts
* tux: I was thinking about adding [disappearing ghosts] lol

### French Turret

* tux - 2026-06-21: French Turret built only by France, replaces Turret, requires Radar Dome, cost 1000 (up from 800), power 60 (up from 40), damage 23000 (up from 4000), spread 256 (up from 128), falloff [100, 51, 37, 14, 5, 0], range 7c0 (up from 6c512), turn speed 12 (down from 48), reload delay 75 (up from 30), bullet speed 300 (down from 682)
* Orb: French turret has too much range
* tux: French turret is the same as tesla btw. In testing, it peforms worse vs infantry than a tesla, and a fair bit better against armour, but is on t2. Tesla is 7c0. French turret also
* Orb: oh, it was reduced again? Forgot that (or maybe it was a more recent change...). But yeah that's fine then

### Missile Silo

* tux - 2026-06-21: Missile Silo charge 6 minutes (down from 9 minutes)
* Orb: I don't really think Missile Silo needs any changes - you especially hurt team games.
* tux - 2026-06-25: Mslo change was purely motivated by ragl iirc. Tript was pushing for it and i do think they kinda suck in most 1v1s
* Orb: I'm worried Missile Silo/MAD tank changes will adversely effect large team games without much benefit for 1vs1s

### Tesla Tanks

* tux - 2026-06-21: Tesla Tank speed 112 (up from 92), turn speed 36 (up from 20), health 30000 (down from 40000), heavy damage 150 (up from 100), cannot crush infantry
* Orb: I hated that [tesla tanks aren't turreted], for reference
* tux: No one liked it but blackends tt rush was too strong. After removing crushing it might be ok tho
* creo: i'm inclined to agree with orb, tesla tanks aren't really for harassing(at least not used to be), but they the flak tesla comp could get even scarier with these at least

### Grenadiers

* Orb - 2026-06-21: I did like my grenadier changes. I made their grenades one shot infantry. it wasn't too strong or anything, but made some fun micro moments
* tux: Just sound like really bad flamers then. I'll look over them tomorrow and I'll discuss with the other two on merging some of it xD

### British Spy

* Pinkthoth - 2026-06-21: Also had an idea for the British Spy. How about if it gave an additional permanent bonus, like if you infiltrate a Radar Dome it scrambles the enemy's map, but it also increasea the vision range of your buildings by like 25-50%, or if you infiltrate a Barracks it slowly globally heals your infantry like the hospital, same for Warfactory, but it repairs your vehicles.

### Gap Generator and MGG

* tux - 2026-06-21: Gap Generator slows all ground units in shroud to 55%
* Ruckus - 2026-06-22: The slow-field proposed by 5.1 is interesting, but I'm concerned it might be too oppressive. The role MGG should fill IMO is as protection for artillery/Tanya/undeployed-MCV against air. ... I think MGG's getting some love is interesting


## 5.0

More experimental changes - in particular providing a three tier faction bonus system and buffing several lesser-used units. Also split out queue limits into a separate RAGL balance, along with viewport limit.

### Faction Bonuses

Faction bonuses now have a three tier system to differentiate the feel of each from nearer the start of the game.

| Subfaction | Tier 1 | Tier 2 | Tier 3 |
| --- | --- | --- | --- |
| England | Camo Pillbox | British Spy | MGG |
| France | Fakes | French Turret | Phase Transport |
| Germany | German Mechanic | Tank Drop | Chrono Tank |
| Russia | Russian Teslacoil | Shock Troopers | Tesla Tank |
| Ukraine | Ukrainian Dog | Parabombs | Demo Truck |

* .won - 2026-06-07: wtf did I just miss the whole discussion on all of this, Russian Tesla, French turrent where did all of that come from lol
* Pun - 2026-06-08: Special units with such massive changes warrant visual alterations. You can't just have two unit that have different behaviors look the same. [British spy change from BI-4.2] is also crazy. It was fine when british spy was just cheaper
* tttppp: Those are just ideas to fill out the subfaction bonuses as attempted previously in PBA. Turrets, teslacoils and camo-pbs see a lot less use than PBs and flametowers
* .won: I’m not opposed to the changes, well I don’t even know what they do, just surprised given the fact I never even saw them discussed

#### Camo Pillbox to England only, cost 600 (down from 750)

Previously tested in [PBA](camo-pillbox-to-england-only-england-cant-build-normal-pillbox-700-from-750--30-power-from--20-power-reload-speed-45-from-30).

#### MGG automatically deploys shroud when "attacking"

A buff to make MGG easier to use by automatically deploying the shroud via a dummy weapon with range 6c0.

* tux - 2026-06-12: also i implemented mgg slowdowns

#### French Turret range 9c0 (up from 6c512), damage 15000 (up from 6000), reload delay 45 (up from 30)

The turret for France is moved to radar tech with longer range, higher damage, but longer reload delay. Before T2 then France can still garison rocket soldiers in pillboxes for defence against heavy armour. Inspired by the Grand Cannon.

* Unano - 2026-06-08: French should always have the best turrent
* .won: That’s ra2
* dang_shot: france not having turret before radar (even with rocket in pb) could maybe be a problem but i think its better to just have it tested
* Amelza: Explosive dogs and French mega turret feel odd
* tux: french mega turret has a lot of precedent in the ra universe
* tux - 2026-06-11: some feedback on 5.0: french turrets are even worse than the ganon teslas...
* .won: the reason why we nerfed tesla was it was just so easy to push an ore patch and camp it
* Unano - 2026-06-13: Maybe it should be french turrets are normal, then when you have a radar, they get a mega range increase. Then they can v2 your radar to cripple your turrets

#### German Mechanic repairs 4000 (up from 2000)

Mechanics are often used for recovering husks, but by buffing the repair amount hopefully they will be more common in German armies.

* tux - 2026-06-12: i was thinking maybe restrict husk capture to germany

#### Tank Drop

Germany gets a support power of two light tanks, dropped from a badger, unlocked by helipad.

* creo - 2026-06-08: would've liked to see tank drop for england though
* tux - 2026-06-11: perhaps german lt drop could be vetted up just to match soviet paradrop behaviour. additionally would be fun if they came from a chinook instead; not sure if it's possible tohugh
* tttppp: I did originally plan this, but then I thought it would be confusing, since the chinook is a real unit!

#### Advanced Chronoshift replaces Chronoshift for all Allies

This has been proposed before, and could make chronosphere more appealing by reducing misclicks.

#### Russian Teslacoil zaps 6 infantry (up from 3)

The standard teslacoil is weak to infantry - this is a buff without making it strong against infantry.

* tux - 2026-06-07: Zapping 6 inf abit op ah

#### Shockies unlocked by radar dome and teslacoil, reload delay 100 (up from 70), damage vs heavy 70 (up from 60)

Last time this was tried, the feedback was that Shockies on T2 were too weak against heavy tanks (see [PBA notes](#shock-troopers-requires-radar-dome-rather-than-tech-center-and-teslacoil-400-from-350)).

#### Ukrainian Dog has detonate option

Inspired by anti-tank dogs from WW2 and the unit from Combined Arms.

* Kalion - 2026-06-08: How many Ukraine dogs can kill tank. It may change tank harassment meta
* tttppp: It's currently a lot. 7 for a light tank. They're more effective against power plants - 3 take down a power plant. Rifles take them out though, so I'm not sure if they'll see much use at the moment
* Mechanicat: one thing i cant get is why you want demo dogs to become a thing. that is not the purpose of that unit. i do not understand what makes you want it to become able to attack vehicles. besides the 'i have seen it in CA mod and thought that be cool'
* Amelza: Explosive dogs and French mega turret feel odd
* tux: Dxploding dogs are a bit far. it feels hard to balance and feels quite random
* Pinkthoth: Soviets did it in ww2 🤷‍♀️
* tux: Or u could load them into an apc and 1shot a tech structure. Short of killing the apc before it gets there u really can't stop it
* Creo: this isn't a bad thing. it's already difficult to get in and in an actual game flamer drops (and even tanya) are very similar, you get little reaction time if the drop actually gets there. it's also a costly drop to make
* tux - 2026-06-11: some feedback on 5.0: demo dogs are worse than useless atm, they have a good chance of blowing your own army up, and are useless against armour. would recommend greatly reducing dmg vs none and increasing dmg vs heavy (maybe 5/6 dogs kill a tank?)

### Unit Rework

#### MAD Tank can be redeployed, removed chronoshift, iron curtain and ability to load into transport

MAD Tank has a significant damage and range buff and can be redeployed. It can no longer be rushed into bases via transport ships or chronoshift.

* Moods - 2026-06-08: fwiw if this balance ever goes more mainstream u gotta revert the madtanks transport thing.. i dont think anyones complained about that.. its just chrono Mad. Sovs should have that options to push islands on water maps.
* Pinkthoth - 2026-06-16: I did some testing, and I think it would be possible to have the MAD Tank have this kind of a line attack armament in regular RA. Obviously change the weapon to something else, maybe something effective vs. buildings and not much else?
* tux: idt theres anything wrong with the current circle attack tho
* .won: i like that madd tank. would make it actually useable for something
* anjew - 2026-06-17: I like the idea behind that but it will need to be worth more than having the equivalent cost in V2’s. If it only hits buildings, it may need to be significantly better than something that can also kill blobs. I think there biggest benefit right now is the health and armour
* Pinkthoth - 2026-06-18: Unfortunately this is the best I could do. You have to force fire on the ground in the general direction, it can't attack on it's own because two weapons can't function if one has a minimum range that is higher than another weapon's maximum range.
* Unano: Looks cool
* J MegaTank: This is great news really, would be cool to see them used more in RA (also in 1v1 as a late game unit)
Iron curtain M.A.D Tanks
* Ruckus - 2026-06-22: I think MAD tanks getting a boost is fine though I'm uncertain what it offers over what Sovs can already do with V2's
* bete: As i saw, Mad tanks damage all Tanks in radius of N cells so it's kinda very interesting and useful. Idk if they changed it in last revisions. V2s are only more for infantry and buildins

#### Supply Truck can carry six passengers

This aims to give a purpose to the supply truck.

* anjew - 2026-06-07: I’m gunna assume it can still be refunded via a building. It’s a weird change but I like it. Does it still drop a crate?
* tux: Id like to see sply truck with 10 passengers instead. Just to distinguish it more from apc. But with a significant speed nerf. Because irl tonners are pretty slow too
* tttppp: Yep - currently it still drops a crate. I figured that was a bit weird, but a unique feature of the unit, so it would be worth trying it that way and then removing the crate if it's somehow broken

#### Engineer can recover husks

* tux - 2026-06-11: fwiw i heavily heavily disagree with engi recovering husks
* .won - 2026-06-12: soviets can cap husks? dumb

#### Missile Silo charge 6 minutes (down from 9 minutes in release, and 7 minutes in BI-4.6)

Despite the buff in RAGL S15, there were still very few missile silos in RAGL S17, and no nukes fired at all.

### Ranger health 16000 (up from 15000)

Increase rifle shots it takes from 38 to 40. We tried a larger increase in BI-4.0, but it got mixed reviews.

### Mig health 11000 (up from 8000 in release, up from 10000 in BI-4.6)

Increase mig health in response to feedback that they still die too quickly.

* Unano - 2026-06-08: FWIW i don't think increasing mig hp will make it more usable. That thing is just too easy to lose and too useless. You could double its hp and it will still not turn a game that isnt already over. To make it better it needs to be slower and have more damage / range imo. More range might just make it OP
* moods: Migs useless lol. 4 migs can take out enough armor to where an enemy has to retreat and replenish armor easily without taking a scratch. Im all for the health buff and thats the only thing they need.. should have never been changed to begin with
* dang_shot: it would be good to get someone like inno to play with this change as he was kind of the mig man in recent times
* .won - 2026-06-09: I would say migs are pretty useless. They are a fun unit people only really build when they are ahead
* sir: nah migs are rly good. even making just one can put pressure on opponents eco
* Pinkthoth: You need an APM of 100 in order to manage to use them in an effective manner
* tux: I always build them vs mammoths. They hardcounter the tank then kite and slowly regen playstyle so well
* moods - 2026-06-10: U really dont need 100 apm. You jus play a temporary passive playstyle while microing the mig squad
* Amelza: That’s true, although they do feel exhausting to use. Also the sheer fact of having one gives you an actual spy plane with no cooldown
* bete - 2026-06-21: These Migs are discussion for years. I heard same as you said about them, but I never saw them in action. It's always meme unit when someone has big advantage or someone try to be fancy and lose them by random flak truck or aa gun. At best they kill 1 tank and that's it. And in same time it soaks all APM player have and disables you to do other things
* Orb: EIther way that Mig got annihilated, so I think it could be fine. I wasn't actually a super fan of the HP reduction at the time, anyway
* tux: I still tend to think they shouldnt be as tanky as blackhawks

### Missile Sub health 50000 (up from 40000)

Increase torpedo hits it takes from 4 to 5.

### RAGL Changes (Additions for BI-5.0R)

These changes are split off into a separate file with the intention that they will only be used in competitions.

#### Queue Limits

Same as previously but split out into separate file.

* Buildings/Defences: 5
* Infantry: 100
* Vehicles/Air/Naval: 20

* Moods - 2026-06-08: i hope im not the only one that thinks que limits are dumb af. There must be better ways to widen the gap between player skills without being so restrictive and silly
* tux: actually while we're at it, we could just do away with q limits entirely. Replace it with upfront cash commit. PayUpFront = true in the ProductionQueue trait

#### Viewport Limit

Viewport limit of 35 cells vertically to try to level the playing field between different monitors.


## Changes leading to 5.0

### Production Scaling

* goat - 2025-11-16: faster production would not improve openra, but perhaps infinite (or longer scaling than now) would be good. faster units would work I think
* Upps - 2026-05-17: 3 instead 4 WF for max production speed.

### Missile Subs

* sir - 2025-11-22: we might needa do something about missile subs. they disapear way too quick now
* tux: the dichotomy is they are way too vulnerable to air without the changes. but now nothing can touch them if u dont build a navy yourself
* .won: I think the newest bi for naval is broken. Whatever blackened did should be reversed. I also dont like how you can attack submerged subs

### Queue Limits

* N.N - 2026-04-24: I really dont like items/queue limits. One of the main goals of this project is to modernize UI and control so they are no obstacle. Its the same dumb argument as SC1 is better that SC2 because it allows you select just 12 units.
* JuiceBox: It was introduced to add an extra layer of depth to the macro side of the game rather than the set and forget. If you don’t pay enough attention you can find yourself having to Q at the most inconvenient times of the game. I came back after it was introduced and hated it at first but I have come to understand the reasoning and now find myself stopping at the 100 inf limit on maps that don’t require it
* bete: ORA RA need to add complexity somewhere if you want to make it more "dynamic". At least early/mid game. I think late game is fine. For example adding more units and make factions more asymetric would help. ... Idk why they merged to RAGL... it was just experiment... and ofc 100 limit is pointless
* xaxl: But with this max. 100 queue, soviets have it easier because they can spread it with flamers and with Russian also with shock troopers.
* tux: The queue limits are wonderful ... i think inf queue limit should be hardened to 30 :) Tanks to 10
* milkman: Queue limits were softened to the point where it was a non issue for all players after 5 games. That's why no one resisted them going into ragl balance which made including them pointless after all 🤓  i think no ragl masters game was in any way different with these limits from what it would have been without them
* creo: the most fun i had in ra was with the initial queue limits in bete's tournament. i could totally understand why some would find them too overwhelming, but i thought game felt way more engaging

### Minelayers

* bete - 2026-04-24: I think it's better to invest energy into add new units and make existing ones that are underused more viable (minelayer, supply truck, mad tank, ORE silo, etc.)
* tux: Minelayer Is very viable fwiw. It's just most players incl myself are too slow to use them ... i meant hard to use tacticslly
* creo: minelayers are easy to use, i used htem quite a lot when i was new, but i think they have a negative effect on gameplay
* bete: they would be great if we make them like vultures in Starcraft (less but stronger mines that gives vision. And eventually give Minelayer some weak weapon that require a lot micro)
* creo: yes, that makes them more dynamic. currently they just hinder the game flow too much

### Migs

* tux - 2026-04-24: most players incl myself are too slow to use [migs]. Recently I've been using them a ton vs dark. And they are absolutely broken in the right scenario
* creo: haha, not sold on migs. unless you're maybe inno
* bete: I mean i don't see reason to not give small buff to Migs as well. When you notice they become OP and when you "adict" people to use them, just nerf them/adapt properties
* tux: I think they just need a bit more hp lol
* Yara: Migs are pretty useless imo, but beafing them up is probably not a good idea as late-game soviet seem to have an advantage already

### Chronosphere

* Yara - 2026-04-24: Is the Chronophaere really that useless btw? I am thinking about choosing Allies just to give it a shot. Only Upps seems to ever use Chrono shift in games.
* tux: U can crush an inf blob ig. But u stand to lose like 5 tanks. I guess harv hunting is ok. Idk if makmoth hunting is viable with chrono. Usually they are near an inf blob so u risk losing a lot of tanks
* Yara: I see nobody rushing Chrono though, I think they could be a pleasent suprise in games
* sir - 2026-04-26: i mean yea [Chronosphere is good as it is]. but it would be nice to have a thing like CA so u cant miss. defenitely do not do take the CA chonosphere tho. the chronosphere in CA automatically teleports ur stuff back if they get too low health. even if time isnt up. i think that sucks
* Upps - 2026-05-17: Better Chrono usablity (bigger footprint)
* Pinkthoth: 3x3 chrono with an xxx xxx xxx footprint for everyone would be nice

### Chronotanks

* Ruckus - 2026-04-24: Chrono tanks are a hard one because I want to like them. They're theoretically really good. ... I feel like Chrono tanks randomly sidling around the map just get spotted and swept by yaks
* tux: Ctank is not strong cos of chrono. It's strong cos it has great anti armour
* Yara: yes, that's why it might be a good idea to give Chrono tanks also an AA ability. If Mammoths get it, why not also chrono tanks 🙂 Overall, Allies not having enough mobile AA is something which has bothered since I am playing this game tbh. They are more forced than soviets to base-walk to gain ground which is kinda sad
* Ruckus: I actually kind of like the asymmetry of allies not having [mobile] AA.
* tux - 2026-05-09: what do you think of aa ctanks
* Pinkthoth: It's t3, I would rather see [Allied anti-air on] t1.5 or t2
* tux: i'm thinking of a decent buff to ctanks. aa-missiles + slightly larger blink radius + 20% hp buff. but locked behind chronosphere

### Yaks

* Ruckus - 2026-04-24: the thing that kind of sucks is that yaks are actually good enough at clearing up tanks that they can defensively counter eco raids
* Yara: Do they? I rarely waste my yaks on full-health enemy tanks
* tux: Bh and yak have the exact same dmg to tanks. Which is shit

### MGGs

* tux - 2026-04-24: Fake gap [meaning MGG] is decent. But i do think shld be buffed
* Ruckus: Feels like the only real use of it is to keep Tanya alive
* Pinkthoth - 2026-05-04: What do you guys think of this change to MGG. When it is undeployed it does not generate shroud, but when it is deployed it generates shroud like it does atm. The change is that when it is undeployed it has a dummy weapon, upon firing of which it starts generating shroud around itself. [video demonstration]
* tttppp: I think this looks great. I'm still not sure it's enough to see it used in 1v1s, but it's much easier to use than the existing mgg

### MAD Tanks

* Unano - 2026-04-29: [Reusable area-of-effect MAD Tank idea]
* .won: thats interesting but I dunno... i think madd tanks are strange because they are slow, no weapons so they would just get destroyed. maybe we could give them to Ukraine only but do more, give them more of a mammoth tank role, but less with a special weapon like russia has TT and shockies
* Unano: Well if the time it takes to blow up is increased or its armour (as well as vision), you could get into an engagement, and use it as your tanking power and enemy tank destruction. I guess the trouble is then you wreck your own tanks too :p And just paid like 8k for 4 MADs
* tttppp: If it didn't affect inf then you could use it without your tanks near, or to destroy more assets from the opponent than yourself. IMO the current issues are that it's really hard work to get into a useful position and it doesn't actually destroy anything (it just knocks 33% of health off lots of things). The area is pretty small too - you can see how close it needs to be to a base to work in your gif
* tux - 2026-04-30: I would increase range to 8c512 [to make the MAD tank harder to destroy by opposing forces and to allow you to clean up a retreating army]. also makes logical sense
* .won: its almost impossible to get a madd tank to work because you cant get it into bas
* Unano: its also, when you do it's kinda lame. chrono mad is OP becuase you send 5
* moods: Make em deploy and have a gps effect within a radius. Lol
* Pinkthoth - 2026-05-05: Would be nice to see underused units be made useful. Supply Truck, MAD Tank and Mobile Gap Generator are basically never used.
* Upps: I think there is a good example of Madtanks in CA which are still underused, but very cool.  It slowly selfdestruct with every "earthquake, Bump or however you want to call it" On full health it takes 10 Bumbs until it dies, it takes 6 to destroy a building. With half it hp it shouldnt kill a building, worth to look at. Also does damage to vehicle
* Unano: They should have a french grand cannon on top. So then they become amazing at long range and when they get into an enemy base but are otherwise naff
* moods: Just keep them the same and buff there damage . Nothing else will feel proper lol. 2 should do the same amount of  damage to buildings as a nuke
* Pinkthoth - 2026-05-18: Added a cooldown to it being deployed and redeployed. (It's needed so that the sound and the last thump work properly)
* .won: i mean at the end of the day this is still useless. how are you going to get the madd tank into the base. madd tank should have some kinda weapon with the thump being the alt
* tttppp: I think the area of effect just needs to be larger. Getting it near the base should be cost effective, getting it in should be devastating
* Pinkthoth: You could do like I said, and have buildings within 5 cells be completely destroyed, within 10 cells lose 50% health and within 15 cells lose 25% health or something similiar
* moods: Make em garrisonable lol
* tux: I still think mad tanks should do constant dmg instead of percentage based. Gives significantly wider aoe. It should take a bit longer than a v2 to kill a pillbox

### Supply Truck

* Pinkthoth - 2026-05-01: Bete had the great idea of turning Supply Trucks into infantry transporters. I would support this idea 1000%. There's even precedent in the RA campaign, I think.
* .won: I like the supply truck idea. but maybe give them more speed a bit more armor and make them like a super fast transport no weapons not much armor
* Pinkthoth: Yes, sounds good. What about the second functionality of delivering cash. Three choices imo: 1. Keep it. 2. Remove it. 3. Remove it if there has been troops inside. I would remove the crate it drops.
* .won: i would remove it. I think we can leave if no troops inside we can have it delivery cash like currently but no crate

### Demo Truck

* Pinkthoth - 2026-05-09: I'd lock Demo Trucks behind Missile Silo too
* Cecil - 2026-05-13: Tbf I think this is good if it gets people to build more nukes. We clearly underrate nukes.
* anjew: I just think you’ll see less demos

### Subfaction Bonuses

Previous balancing efforts were attempted in [PBA](#pba-v20220103)

#### Russia

* Kalion - 2026-05-17: Maybe like make tesla coil faster and cheaper to build for Russia
* tux: Fuck no. Theres a reason they were nerfed
* tttppp: I think teslacoils could be buffed against inf without making them OP. They have a three shot attack, which I think can be varied

#### Ukraine

* Kalion - 2026-05-17: Like a cheaper grenadiers and flamethrowers for Ukraine. Just to make t1 armies and strategies a little bit different
* Pinkthoth: MAD Tank for Ukraine, Demo Trucks for everyone, but you need a Missile Silo. Hind for Ukraine, but give it a multiple missile weapon similiar to RA2 IFV
* Pinkthoth: Maybe Grens could have a fire bomb weapon instead for Ukraine
* tttppp: I'd say grens and dogs are the obvious soviet units to mess with, since they're only seen in the early game atm
* Pinkthoth: Exploding dogs for Ukraine?

#### England

* Pinkthoth - 2026-05-17: Give similiar stealth that Thief has to British spy
* tux: Honestly what would spy stealth do tho. Theres never rly a reason for them to ever be standing still right

#### France

* Pinkthoth - 2026-05-17: Chinook delivered paratroopers for some allied subfaction
* tux: Has been discussed with 2x medium tank drop instead

### Light Tank

* Pinkthoth - 2026-05-17: Missile weapon for Light Tank (Furthermore I think Allies should have a mobile AA)

### Engineers

* Pinkthoth - 2026-05-17: Engineers can repair husks


## 4.6.1

Identical balance to BI-4.6, but updated to be compatible with playtest-20260222.

## 4.6

### Veterancy Overhaul for Infantry

Reset veterancy for infantry to be much more in line with release. This is to address concerns around this being a buff to infantry and in particular Tanya. Veterancy for all other units remains as in BI-4.5.

Release:
* +5% (200) Speed/DmgReduction/Damage/Firerate
* +10% (400) Speed/DmgReduction/Damage/Firerate
* +15% (800) Speed/DmgReduction/Damage/Firerate
* +20% (1600) Speed/DmgReduction/Damage/Firerate, healing out of combat

BI-4.5:
* Vet 1 (200): 10% Health, 10% Dmg
* Vet 2 (400): 20% Health, 20% Dmg
* Vet 3 (800): 50% Health, 20% Dmg, 100% firerate, healing in combat

BI-4.6 - Infantry:
* Vet 1 (200): 5% Health, 5% Dmg
* Vet 2 (400): 10% Health, 10% Dmg
* Vet 3 (800): 15% Health, 15% Dmg

* gg - 2025-09-07: I feel like veterancy shouldn't be changed, except maybe healing if full veterancy (which hardly ever happens on infantry units).

### Revert change to MCV requirements

This got mixed feedback, but doesn't seem ready for RAGL. More testing needed.

### Restore Light Tank husk

Nerf to light tank crushing.

### Queue Limits

Generally players were in favour of lowering the queue limits from 999 of each item (though this wasn't unanimous). The limits from RAEL seemed too strict so the proposal for BI-4.6 is conservative. Additionally change to use ItemLimit rather than QueueLimit so that priority queueing is more forgiving.

* Buildings/Defences: 5
* Infantry: 100
* Vehicles/Air/Naval: 20

Feedback:

* TTTPPP - 2025-09-06: [Original BI-4.6 proposal] Buildings/Defences: 5. Infantry: 50. Vehicles/Air/Naval: 10
* .won: I think a good balance is being able to set up your q at the start but not totally forget it. I think 50 inf is too little. i think 100 inf total is good. maybe like 30 veh
* gg - 2025-09-07: Queue limit, I'm not a big fan of that, many others had their doubts also, for me personally the buildings limit is an issue, if you forget it, it messes with your entire build (and your game is over), also, I don't know if casual players are all that interested in these kind of big changes, it diverts alot from  how it always used to be. I mean for Queue limits, 10 (buildings)/50(inf)/20 (vehicles) would probably be fine, if you want to limit it, wouldn't be that bothersome, I feel like you shouldn't queue more anyway, except for buildings
* dang_shot: it was just tested and most competitive players liked it.
* Pun: I can just say that queues shouldn't be limited, there's no reason to limit them. The 999 limit exists and it's basically the same as infinite. Adding a limit is just a straight downgrade for the game. It feels extremely elitist. It doesn't bring any more interesting choices, nor dilemmas. The proper solution to addressing people queueing hundreds of units would be to add more build diversity. Make it so you can't just build a few units and win
* GARG: there are way better ways to make the game harder, but queue limits just feel like a handicap.
when I played RAEL it honestly felt more annoying than anything—APM should go to real gameplay, not dealing with extra hassle.
* anjew: I fail to see how any of the solutions will make it not worthwhile to queue up 100’s of infantry. I’m against the current limits. But I’m pro limits. 300 is too much and with the way infantry currently is, 100 ‘could’ be too little
* dang_shot: i dont disagree with [adding more build diversity being a better solution], but we havent managed to do this yet and like anjew said i just dont see how
* tux - 2025-11-16: I think its okay tbh. Ngl i think inf queue could be capped even more. I have never noticed it
* Happy: I’m quite enjoying the extra difficulty even if I’m sucking
* Ruckus: It's okay because the queue limit is at a place that's large enough to be outside of where most people monitor their queues. I'm probably not going to build 20 medium tanks without needing to click into my vehicle tab at some point. I'll need to p-queue something. ... The people who don't like this, which seems to be a decent chunk of the players, feel more strongly. Why introduce a dividing issue and barrier to entry?
* Happy: [We are] needing ongoing macro checks, making strong macro players distinguishable from sloppy ones, greater differentiation between the skill levels, higher skill ceiling and retain players since they plataeu later, allows some counterplay and making your oppenant mess up their macro
* Fazzz: Tbh I really agree with this
* goat: to me macro should be a distraction/investment from other aspects of the game, especially when micro is quite limited here too


## Discussions leading to 4.6

### Queue Limits

* (Not) New - 2025-07-26: QL are popular among masters level players, and ragl is one of the few chances to gather balance feedback from high-level matches. There is less input from minions, but their feedback is that the game felt too rushed, likely because of betes low cap of 30, or they were indifferent. A conservative cap like 100 would be a good compromise as to not rock the boat. I think there’s a debate for what the cap should be at, but not many reasons to keep it at 999.
* goat: Regarding limits I agree with what creo said actually, even if you dont want limits to impact too much there is simply no reason not to at least have some limit to prevent queueing 999 at the beginning of the game
* (Not) New - 2025-08-25: Queue limits I would be favour in favour of adding, as its a mechanical thing that just requires getting used to

## 4.5

### Tesla tanks Facing tolerance 512 (up from 0)

This allows tesla tanks to zap targets without facing at, but still requires them to be stopped to fire.

### Submarine Torpedos speed 140 (down from 170)

Fairly consistent feedback that torpedos had been buffed too far and needed a speed nerf. They were originally speed 85 and tracking, then they were changed in 4.4 to speed 170 without tracking.

### Mig HP 10000 (up from 8000)

Migs have generally traded down recently in RAGL. Reverting the change from BI-3.0 to give more chance of preserving them. The previous concern was that one or two players were skillful enough to make Migs OP.

### Veterancy Overhaul

Taken from Redux balance changes. Aiming to make unit preservation more attractive and to avoid vetted units charging ahead to their death.

Old:
* +5% (200) Speed/DmgReduction/Damage/Firerate
* +10% (400) Speed/DmgReduction/Damage/Firerate
* +15% (800) Speed/DmgReduction/Damage/Firerate
* +20% (1600) Speed/DmgReduction/Damage/Firerate, healing out of combat

New:
* Vet 1 (200): 10% Health, 10% Dmg
* Vet 2 (400): 20% Health, 20% Dmg
* Vet 3 (800): 50% Health, 20% Dmg, 100% firerate, healing in combat

* goat - 2025-07-26: i think the vet system is a huge mistake. never was a fan of it at all to be honest, but especially in openra its bad. units die do fast its difficult to play around, but what will instead happen is that snowballing will become so much worse as in winning an engagement gives a much bigger bonus with these changes. I would highly encourage you to not implement that, there are some who really likes to push the vet system but its simply not going to work
* dang_shot: i agree, stop trying to make veterancy a thing
* Pun: I wish OpenRA would finally embrace veterancy and make it powerful, instead of nerfing (or keeping) it to a background mechanic. It looks like BI finally agrees. huge 👍 from me
* creo: i'm going to agree with some of the others, not a fan of the veterancy change at all, i don't think the system works with infantry for the current gameplay. infantry isn't really microable, you have a ton that die really fast, i don't think you can align these. in fact i'd go as far as say that this is actually going to promote ... first engagement deciding games
* (Not) New: I’d rather not have a massive snowball mechanic
* Amelza:  I agree on the fact that veterancy shouldn’t be buffed. It is a good gameplay element in missions which is what og RA was made for, but ORA isn’t! As a player it just adds one extra micromanagement thing to consider which isn’t my cup of tea. veterancy in itself is a nice little gimmick, so I wouldn’t like to see it completely removed
* .won: if you spy a structure now you get all vet 1. thats basically gg
* Pun: maybe specifically this new veterancy system does make it matter too much on infantry, in that case a system that better rewards vehicles would be gooder. spy infiltration is still one linchpin that's ruining veterancy
* creo - 2025-07-27: besides the other points already brought up, please do also note that this is a massive buff to tanya
* Mint: Veterancy could be made more nonlinear [bigger reward jump for later promotions]. I really like being rewarded for micro, but I dont really play anymore so there's that.
* anjew - 2025-07-28: I feel like the iconic part of CnC veterancy was how it altered the units visually and allowed some to do things they normally wouldn’t
* (Not) New: I’d remove veterancy from most units, keeping it only for one/two-shot units to make them better at what they’re used for and so reward micro. Rangers would get quicker to be better scouts, MiGs closer/being able to  one-shot harvs, and V2s/artillery larger aoe. Spies, being the exception, I’d either revert the current change, as it’s a bit OP, or tweak it so that the veterancy they grant is stronger but wears off.
* Kalion - 2025-07-29: how abt spying production facilities only gives like 2 mins of veteran production
* Amelza: idk if 2mins is enough, that’s like 10k assets… so if we consider that units get 20% stronger with vet (that’s an approximation ofc) u gain only 2k value, maybe not worth the micro
* Amelza - 2025-08-21: after thoughts, I realize this vet system only rewards combat stats, which isn't ideal
former vet would give buffs that were more or less interesting depending on the unit, and as it buffed every stat then every unit gained something. In the case of ranger/Mig for example, a speed boost is particularly interesting for scouting and dodging rockets

### MCV doesn't require SD

Taken from RAEL 1. Aiming to make early radar dome more practical.


## RAEL 1

### Queue limits (structures: 2; vehicles/air/naval: 5; infantry: 30 - all down from 999)

* tttppp - 2025-07-19: During the course of the three matches of this season I don't feel I got used to the queue limits. This resulted in matches that I feel were worse to spectate.
* fiwo: agree not enough matches to get used to. but something to consider moving forward with more data, maybe. infantry build was always at Zero constantly had to re check, the other Q limits seemed fine for me, limited games played albeit...
* Sigil: not a fan, very artificial attention tax. Also coming from someone who's most familiar with starcraft 2 that has a lot of this
* Duke Bones - 2025-07-20: Infantry queue felt really rough cause if you didn’t constantly check it you just lost pretty much
* Unano: I found them more fun than I expected. The game did feel a bit faster and more dynamic but it feels like a bit of a shitty way to win when the opponent forgot to queue
* creo: i really would have liked to play some more with this, but i stand by my earlier statements - to me this makes the game considerably more fun. I think it keeps the tempo higher and makes it feel more intense and i like the idea you can force mistakes. I certainly get the argument that players don't want it to be a chore, but i do think there is a middleground to be had.
* Yara - 2025-07-22: I don't like it too much. But if others want to try it out to raise the "skill ceiling", I would be ok with it.
* milkman - 2025-07-26: While i see the reasonable arguments for middle ground, from the few games I've played, my personal feeling remains: nothing gained by adding these limits or any in-between, just annoying to the point where I'd probably never started playing openra in the first place
* dang_shot: when you have multiple things to do, it can become harder and mistakes are more likely to happen when pressured. i think the skill ceiling argument is very real in my opinion
* goat: openra already has one of the lowest barriers of rts games, its not really going to change much in that regard and all the biggest rts honestly have a pretty high barrier (too high I think fwiw)
* (Not) New: I’m broadly in favor of queue limits in theory, but you make a point about the existence of a skill ceiling. Top players aren’t playing in QL games despite supporting the idea, and as such, we only have anecdotal evidence and little game data that there is one.

### Starting cash $7.5k (up from $5k)

* tttppp - 2025-07-19: The extra cash was pretty much always invested into extra rifles. Potentially it made WF first slightly more tempting as it reduced the relative army disadvantage against 2ref in the early game
* fiwo: extra cash made early game more intersting and variable i think, but also, yes feel wasted on infantry and eco/ref was pretty much as usual to compensate for the spam. sometimes late tanks and early light vehicles sometimes multple WF early for tanks. more data needed
* Sigil: I thought this was an interesting change, it has the potential to make builds a bit more one dimensional in that you can invest that further down a path of an all in or greed where it could force more early game scouting
* Duke Bones - 2025-07-20: Definitely noticed I basically used it for more rifles and occasionally some grens or a rocket drop which was nice
* Unano: Seemed ok. It gives a little more flexibility in the early game. Right now I feel it favours allies as you can spend the extra on medics and be invincible vs soviets, but that might be different when its figured out
* creo: i can see the concern that it can just increase the spam a little, but it did feel refreshing to me, but would've liked to play some more with it, but initial impression is that it can lead to some more action early
* Yara - 2025-07-22: I liked this one because it creates more action early game without being forced to play the 2ref build order.
* milkman - 2025-07-26: I'm in favour of at least trying this again in some tournament format without the q limits mixed in

### Static defences price increase (+20%)

* tttppp - 2025-07-19: I didn't notice this change. Due to the queue limits I was frequently floating, and so constantly building static d was mandatory
* fiwo: built static defense as usual, no noticbl e difference really
* Sigil: it had no effect because I couldn't tell [the price had increased]
* Duke Bones - 2025-07-20: I agree the queue limit did more damage to what felt like my ability to defend rather than nerfed defenses. Since I was not always producing then it’s hard to say if the need really affected then
* Unano: Didn't notice at all
* creo: it's a little difficult to determine it's exact effects, but overall i felt less limited by base defences in the games i played. they are still strong  even with this nerf, but i think the fact that you were focused on other stuff with this balance also probably made some players a little less spammy with them, which i think is good
* Yara - 2025-07-22: I am always in favor of nerfing defenses structures because I prefer more "mobile play"
* milkman - 2025-07-26: Should be ok but i could not tell a difference in the few games

### MCV doesn't require SD

* tttppp - 2025-07-19: This was fun. The SD still seemed mandatory to pump out tanks, but it gave a potential for build divergence. In theory it might help with come backs if all con yards and the SD is wiped out
* fiwo: auto MCV made things interesting i think. but delayed SD for tank on some games, playing different BO. more games needed
* Sigil: need more games on it, added build diversity was nice but it could be fake and we'd just converge on a new meta opening
* DukeBones - 2025-07-20: I liked this change felt like you could delay SD for a bit
* Unano: I felt by the end of the few games I played, that going SD early was still important for tanks, so I don't know if this really has much impact on the meta
* creo: i actually think this is a helpful change, even though it's not one i use a lot. i'm not a big tech rusher or light vehicle spammer, i kind of prefer my tanks, but i think it's helpful to those who are. I also do like the idea that you can rebuild your mcv even without sd
* Yara - 2025-07-22: While this seems to favor allies a bit more, because they still have a tank if they skip the SD entirely, I still liked it just to spice things up a bit. If long-term this turns out to be a bad idea, we can always change it back.
* milkman - 2025-07-26: I'm in favour of at least trying this again in some tournament format without the q limits mixed in
* (Not) New - 2025-08-02: I’m not in favor of changing mcv requirements for RAGL unless it’s supported by significantly more gameplay data. I prefer entering tournaments with a well practiced build order, and the current meta is experimental, mostly because 4.5 isn’t being actively played and high level matches are scarce. While I’m open to testing it, RAGL is just two months away, and that’s not enough time to adapt meaningfully. On top of that, there’s also the issue of already difficult to counter builds, like triple ref, BH rush in AvA, and Tesla rush, being buffed by this change.
* greengiant - 2025-09-06: BI 4.5 is shit, you can build MCV without service depot
* Therapist - 2025-09-12: it's not shit. How does that drastically change anything? Your builds will mostly be the same. But now you can expand quicker with a second mcv if you'd like, but its not like it doesn't come with a cost.


## Feedback leading to 4.5

### Making Silo more useful

* bete - 2025-02-28: Would it make sense to change how Silo works so you need to build Silo if you want to bank more then like $1500 or $2000? And for every $500 or $1000 you need new one.... That way they'd more usefull
* penev92: That is exactly how they work. You just want to reduce the capacity of refineries?
* bete: What I said is to disable floating more then $1000-1500  without Silos. So according to your above message, it means reduce Ref store to $0 or something small, like $500. So managing eco becomes more complex/dynamic
* penev92: indeed it would. but I very much doubt people would appreciate that
* pchote: we tried something similar to that in TD a very long time ago, it sucked
* tux: Ppl will just spam silos
* Orb - 2025-03-01: Silos make more sense in TD where you can spend cash quickly with some builds. If I wanted to make silos useful in RA I think I'd allow building structures off them , that's how they're used in vanilla RA
* SirCake: Make the silos give 10% interest per minute on stored ore
* bete: Silo gives additional build radius in newest release or BI balance in ORA

### Production bonus

* bete - 2024-11-15: for example, 2nd factory around 75%, 3rd 50% 4th 25%. Ik scouting is hard in ORA but I guess this would force more active early game, more variation and adaptation to opponent's BOs, more light vehicles re-produced
* MlemandPurrs: this is very imbalanced

### Starting cash

* bete - 2024-11-15: Add starting money to $7-10k [to make more build order variations]
* .won: I think upping the money would result in more ALL-Ins. I dont think that is a postive outcome
* Mint: I think 6k starting money might be a little interesting if you want a larger early game, and possibly make wf first slightly more viable.
* .won: the money thing is a thought although i think i would encourage more turtle play
* anjew - 2024-11-16: Early on it might be but you still need expansions with the maps we play
* MlemandPurrs: it should by all means be 10k
* Pun: In CnC games the standard is 10k. If you go there prices will need adjustment
* anjew - 2024-11-17: I don’t think more money will contribute positively. I don’t think it did in TD when 7.5k was made ‘standard’
* dang_shot - 2024-12-30: starting eco to 10k we have tried before, it doesnt really add much in ra especially with how the economy works now, it just adds more spam early gmae. i do think an eco increase can help with some builds, but i dont think increasing it to 10k has ever been proven to really add anything interesting to ra with how it currently plays

### Harvester cost

* Mint - 2024-11-15: If you want more LV action early game wf first needs to be more viable. One way to do this would make harvesters slightly cheaper/faster to produce and/or refs more expensive, because a typical wf first build has you building 2 refs + 3 harvs vs 3 refs + 2 harvs. A typical wf first build takes about 6-7 minutes to catch an equivalent double ref build in army value, so I think the eco shift described above might help bring that time down.
* dang_shot - 2024-12-30: the increase to refinery and harvester [proposed in bete's GO2025] is a doubleedged sword, because it is going to increase snowballing (harder/slower to recover from losing refinery and/or harvester) especially since ra does not feature multiqueue (so it works better in td and so on)

### Rifle damage

* Orb - 2024-11-15: nerfing infantry is tricky. Functionally their effective DPS has gone up, so I'd probably look into nerfing that. Rifle DPS vs light armor would be a relatively harmless one that would help a ton
* bete: isn't my change of starting cash + wf production bonus kinda what you want? Theoretically, idk how realistic, you can go wf 1st into 2 WF and kill opponent with vehicles?
* Orb: Light vehicles don't trade with infantry well anymore, so it doesn't matter if you buff WF. At best you'll just get people spamming light tanks and crushing. Oh also I would buff ranger range a little bit
* Pun: ranger did get a health buff

### Radar changes

* dang_shot - 2025-01-04: i have been thinking about this idea but not sure if it is even possible. but what if we did so radar increased vision of infantry? that way we can keep early vision play with dogs and so on that people like, but then reduce it a bit later plus also give a radar bonus. what it will do is a) reduce vision starvation, b) in fights where armor dies off dps is not reduced which can be a big factor and c) it will also buff rifle scouts which for passive scouting may or may not be ideal with big resolutions
* bete: Just to share that we had some chat recently and when someone suggested increase vision of infantry, someone else complained that it's kinda buff to infantry which is already dominant. (I don't say I am against that just sharing discussions)
* .won: The radar idea isn’t bad tbh. Could lead to earlier radar because you would have an advantage with a smaller blob

### Tesla tanks

* dang_shot - 2024-12-11: shockies (64% win) and tesla tanks (71% win) still have a very strong record compared to russia win ratio, so i really think its player preferences at play here (which could definitely be caused by the tesla tank nerf)
* Unano - 2024-12-12: Yea tesla tanks are useless now
* dang_shot: yes the use is really low and i have seen a lot finding them to be pretty irrelevant, so i think we should explore a different change than the removing the turret
* Fazzz: Yh you literally never even see them in TGs anymore, let alone 1v1s. I don't think they were that OP before, maybe I'm wrong tho
* .won: they were op before I would agree, but only in mass. I think they are useless now so there should be somewhere in between
* Blackened: Sure I'm down to explore other changes/suggestions but I feel like we're very limited with alternatives. Especially if the point is to keep them unique
* Mint: I think their range should be balanced with making them a slower or less agile unit. Which you kinda did but I’d go more so like .1 said.  Less speed, turn radius, etc. maybe a bit lower hp to make easier to kill
* Blackened: They do quite well because they are faster than a MT. Reducing their speed makes them an anti soviet vehicle only.
Ukraine doesn't need to be bullied anymore and allies don't need more indirect buffs
* Fazzz: A bunch of players still think the Ttank is actually bugged because of how it currently is 😅 That just can't be right
* tux 2024-12-13: Again Just remove opp fire on teslas By giving them 360degree facing tolerance So u still have to stutterstep them
* Blackened: if i remember right facing tolerance only works for tracking weapons
* bete: I will never understand issue with TTs. But last few times I massed them (5-10 in 1v1) i was wiped out by air units and was left without actaul armor. I actually never saw example of them being OP in 1v1s...
* bete - 2024-12-14: Out of all games where TTs were used for Masters matches, in last 3 seasons. I found 3 matches where opponents were similar skills: [Blackened beat creo with TT rush. Mint beat anjew because anjew had the wrong composition. creo beat Mint but he already had way more assets]
* tux - 2024-12-15: One idea ive seen before is remove crushing + remove inf targeting
* .won: Nah. Lame. Reduce hp, reduce speed
* Unano: Only attacking one unit type is clunky. Tanya is bad enough for that imo
* Orb - 2025-02-13: I used them. They suck

### Migs

* dang_shot - 2024-12-11: i see migs use increased a bit and has a 88% win ratio. i think it might be affected a lot by some players like i think inno used them a lot and he won most of his games, but still a really high win ratio
* bete - 2024-12-12: In one of [Inno's] games, he has made 3 Migs, killed like 1-2 Harvs and 1 Tanks. Or something like that. If we consider damage dealt and received in cash, it wasn't worth. Ofc, I am aware that it's not always about money - sometimes you cause damage by forcing opponent to build something that he doesn't want or to move army out of position, etc. Also, not only that trades were not good, but I think he also spends a loooot APM on babbysitting them, so other parts of gameplay suffered. So, I don't think i ever saw them used and traded well when opponents are equally skilled and in  time of game when none of players has advantage.
* .won: MiGs are high risk high reward. I don’t think inno used them well, but also I think most ppl know not to build them. Unless you are far ahead
* dang_shot: inno used them well overall actually. yes in some of the games they did not end up trading that well, but then in another game he had like 3 vetted migs. overall he definitely traded up with them in ragl, but there were some games where they did not accomplish anything. they are risky. also for what it is worth in my opinion trading a mig for a harvester isnt the worst trade, you need to take mining time + rebuild into account too. still not a great trade though
* Mint: Migs take awhile to pay off since your probably want 2 for harv hunting. One can be good in engagements though especially if army values are getting small
* .won: migs arent the worse unit in the game but definitely near the top
* TTTPPP - 2024-12-13: I rewatched some of my games with migs in. I think it was a mistake every time I built them - I didn't have the skill to use them well

### Parabombs

* .won - 2024-12-12: i think parabombs are kinda weak at this point however, they used to be a great value( prob too good)
* Sigil: they used to be insane, I think they're fine now
* (Not) New 2024-12-13: demo trucks and parabombs need a buff, ukraine the faction of demolition, never does any demolition

### Demo truck

* (Not) New - 2024-12-13: demo trucks and parabombs need a buff, ukraine the faction of demolition, never does any demolition
* tux: Demo is good currently
* anjew: you saw the winrate, demo sucks, buff that fucker [...] make it speedier

### MCV

* inno - 2024-12-27: this is probably based on very limited knowledge, but if i were to make a suggestion for ra it would be to remove requirement for mcv. ive started to use 2nd and even 3rd mcv a little, but i think if u want to go fast radar u have a little down period where u need to expand and stop building queue, i think being allowed to build an expansion mcv while doing this would help this build flow considerably better. could just be me messing up, but at least that is what has turned me off from the fast tech builds a little
* bete: Yeah, down period+risk to lose mcv forever. Remove SD as prerequisite for MCV was what Ganon suggested as well.
* dang_shot - 2024-12-30: removal of sd is worth testing and has been suggested a lot of times. the cost increase im not really sure about, you dont want to turn it into a td or sp mcv. not new referred to inno and fazzar and they were in favour of using multiple mcvs, but just removing the requirement, but if you also increase the cost (and especially the increase the wf production time), players will just skip it. does not solve the issues raised.


## Redux 2

# Gren Removed buff against heavy, lowered damage against light to +40%

Previously was +20% against heavy and +60% against light in Redux 1.

# Flamethrower lowered buff against none to +10%

Previously was +15% in Redux 1.

# Harvesting rate (delay) 5 (up from 4)

This is an increase in delay, and so a decrease in harvesting speed.

* bete - 2025-03-01: Also what you say so far for harv. capacity change? Eco is weird now... You can go mcv with 4 harvs... And at some point you float and few secs. later you are broke. Or it's about players, which must be case... It's good you can make more light veh. so I guess that was goal actually....
* Orb: I mean if you do the exact same builds then yes, you'll have more money. But I'm still tweaking it. also running out of money is partially a map design problem as well. though I do think too many maps are too cookie cutter with starting eco, there was a greater variety in the past

# V2 damage against None 100 (up from 90)

# Tesla Tank Health 35000 (up from 40000)

* Orb - 2025-03-01: I will note I made the balance change to tesla tanks without considering the turreted aspect.
* bete: yeah remove that imho. People already complain about TT nerf.


## Redux 1

The aim of the balance changes was to improve build order variety, and in particular to buff war factory first build.

* Pun - 2025-01-21: Overall seems like fun changes. Addressees many of the key weirdnesses
* TTTPPP - 2025-01-23: Shifting the balance from 2ref to more WF first builds would be good
* bete - 2025-01-24: wf 1st is definitely more viable, it looks like you can go even with 2 Rangers and to not be broken

### Harvester Cost 1100 -> 1000, +50% Capacity

Also made corresponding cost change to refinery.

* SirCake - 2025-01-22: The harvester change sounds insane^^ Float city.  As if econ wasn't easy enough already. (In theory; didn't play).
* bete - 2025-01-24: I watched some 1v1 replays but it's hard to spot things for me... Just notice People made so many Harvs despite knowing they are buffed significantly and kinda floated like 10k mid game. you can expand with 4 harvs (from wf 1st opener). you need to be more proactive with eco slides late game as patches mine out faster. ref position is less critical. bigger capacity have bigger jumps from being broke up to "floating" comparing to the current balance, it's "weird", but I don't think it's wrong. It's about our habits which shouldn't be limiting factor in my opinion.

### Rifle Damage against light 30 (down from 40)

### Rocket Reload Delay 55 (up from 50)

### All Cannons +33% Projectile Speed

### Thief Moved to Tech Center, +20% Movement, 8000 health

* Pun - 2025-01-21: Thief moved to TC feels incredibly shuehorned
* Orb: I didn't think it was that shoehorned
* TTTPPP - 2025-01-23: From the change log my suggestion is that the thief change will result in even fewer of them (they're rare in RAGL at +6% Movement, 8000 health on radar)
* Orb: Thiefs used to be OP at this speed, but on SD tech without the health boost. Speed is a compounding advantage for thiefs, so its an extremely strong buff. But won't know until we test.

### Grenadier One shot infantry, +20% damage against Heavy, +60% damage against Light, 1/2 Inaccuracy

### Flamethrower +15% damage against None

* TTTPPP - 2025-01-23: the flamethrower change looks very strong (some players are already spamming them). This is the flamethrower post I did following RAGL: https://forum.openra.net/viewtopic.php?p=315891&sid=b0f5a69dbd859a6484aa106859fc8918#p315891
* Orb: They still don't one volley rifleman (made sure of that), so I don't think they'll be OP. People might be building them just to spice things up, as you can see in your data some players don't even build them

### Kennel Cost 100 (down from 200)

### Medic/Mechanic Vision 4 (up from 3), +0.75 Range, +25% repair

This unifies the vision of medics and mechanics with most other infantry

### V2 Reload 220 (down from 240), Damage against Heavy 50 (up from 40)

### Arti Damage against None 65 (up from 60), Damage against Heavy 30 (up from 25)

### Mammoth Tusks Range 7 (up from 6.5)

### Chronosphere Power -150 (down from -200)

### Veterancy Overhaul

Old:
* +5% (200) Speed/DmgReduction/Damage/Firerate
* +10% (400) Speed/DmgReduction/Damage/Firerate
* +15% (800) Speed/DmgReduction/Damage/Firerate
* +20% (1600) Speed/DmgReduction/Damage/Firerate, healing out of combat

New:
* Vet 1 (200): 10% Health, 10% Dmg
* Vet 2 (400): 20% Health, 20% Dmg
* Vet 3 (800): 50% Health, 20% Dmg, 100% firerate, healing in combat


## 4.4.1

Exactly the same as 4.4, but for the playtest.


## 4.4

### Missile Silo charge 7 minutes (down from 9 minutes), power 200 (up from 150)

### Harvester scanning to 9 from ref, 8 from harv (down from 15 from ref, 8 from harv)

This is an increase from BI-4.2/BI-4.3 in which the stats were 8 from ref, 7 from harv.

## Feedback leading to 4.4

### Missile Sub

* KAlION - 2024-08-31: Also it would reasonable to have missile subs anti air like a Sam site. i.e not submerging every time to reload. Also give it a higher reload rate similar to destroyers at least
* Blackened: I'm not opposed to making msub aa more robust. [...] Just a quicker reload and less damage with maybe a turrted aa could do wonders.
* .won: faster reload on missle subs would be good
* .won - 2025-03-14: they time to dive on mis subs is broken on bi 4.4. with micro they  cant be killed with yaks
* Blackened: If its bi force fire should be able to hit and reveal subs


## 4.3

###  Light tank health 23000 (down from 26000), speed 103 (down from 113)

This was meant to be in 4.2, but got missed out.

* Pun - 2024-06-17: LT speed should remain the same, instead relative speeds of other units like flak should be buffed. Vehicles are already too slow... I did a mistake in nerfing flak speed, I should have buffed black hawk speed instead
* anjew: This also includes the damage decrease. So it’s more fragile, slower and does less damage. That’s what u get for crushin perfectly good infantry
* .won: [In reply to Pun] no. nerfing or buffing other things causes more issues. buff flak speed now they chase down air better causes other issue. LT nerf is a direct result of the 3 Ref LT spawn opener. I suggested other nerfs( no husk, small HP decrease)

## Feedback leading to 4.3

### Missile Silo

* Unano - 2024-05-29: any thoughts on reducing nuke timer as you don't see many nukes these days? And maybe allow multiple nukes per player?
* tux: [In reply to the idea of multiple nukes] NO. Thats the worst balance take i have ever heard unano
* TTTPPP: Nuke is built very rarely (in 1v1) and then usually doesn't get fired. I don't think it's the worst balance take tux. Main issue with multiple nukes is that it becomes impossible to stop them by killing one. I wonder if we could allow multiple nukes per player, speed up the timer when a player has multiple nukes, and reset the timer if any of the nukes are lost
* Upps: Thats bs a nuke is a investment that force the enemy to take the initiative. The opposite site has to prepare careful strategies to provent the launch on a minimum on losses. You need the time the timer give you for Chrono/IC operations... The only thing which could get change is the damage a nuke deals.
* TTTPPP: I just did some stats on it, and I don't think there are any surprises: https://forum.openra.net/viewtopic.php?p=315566#p315566
* .won - 2024-05-30: yeah i dont think the nuke needs to be changed at all
* J MegaTank: maybe a 30 second time reduction it takes ages to come out
* Pun: 1 minute reduction + add 100 extra power consumption
* .won: yeah nuke does take ages to come out but then again its a nuke if we just popped them off every 2 mins gonna be lame
* Mint: Just lower timer and radius for nuke by a bit. Make it a bit more tactical.
* TTTPPP - 2024-05-31: Another post with links to all the missile silo plays from RAGL S15: https://forum.openra.net/viewtopic.php?p=315569#p315569
* (Not) New - 2024-08-25: Balance Idea for ragl: Shorten the nuke timer from 7 to 5 minutes, reduce the nuke's area of effect, and increase its power requirement by 100%. Reasoning: Games often become stale in the late-game when both sides amass 50k armies, making flanking nearly impossible. Often the Soviet side IC camps. This change would see more nuke use, and raise the skill ceiling on army management, as players would need to predict nuke strikes and adapt their strategies. It would also make harassment more powerful as power plants would now be a viable target.


## 4.2

### Infantry detection 1c512 (up from 1c0)

Infantry detection is very wonky. Furthest subcells cannot detect a unit in the next direct cell.

* Orb - 2024-04-10: Infantry detection changed without changing phase tanks :P Now tbf no one uses them to crush anyway, but I ran a lot of tests with phase tanks when making that change.

### British spy cost 500 (up from 250), Veterancy infiltrations removed from French and German spies

This provides more of a reason to pick England and nerfs an otherwise incredible value unit (even if people don't use it often enough.)

* Orb - 2024-04-10: I actually quite like the spy change, but in the original game spies could infiltrate all buildings - I think that should remain if possible. Perhaps infiltrating a structure type also reveals all structures on that type on the map (is that even possible?) just a thought.
* Blackened: Making spies do something like the OG or give them vision of just where those production facilities are at was something I'd considered. But if that's even possible it's beyond my yaml capabilities.

### Submarine has turreted attack

Allies no longer have the ability to dictate when a fight happens as they can constantly move around while subs have to stop to shoot. This makes it so surprise attacks are extremely effective but both sides microing becomes very hard to get kills in small battles. Still no tracking on Torpedoes(as in BI 4.1).

* Pun - 2024-04-10: submarines being turreted is definitely weird. Could some facing tolerance be added instead? As well as opportunity fire?
* Orb: You could do like a 45 degree arc in front right or something?
* Blackened: Subs being turreted definitely is wonky. But the reasoning I think makes sense. Allies can just move their ships constantly and since they are turreted the don't have to ever stop. Facing tolerances really don't help.
* .won - 2024-06-13: i just saw the lucky lukje and bia game. that torpedo speed might be too much
* Blackened: torps need to be fast (and they really aren't that fast) because they don't track. So if allies or sovs find idle navy they get free hits but if you're actually microing them its much harder and becomes a postion/numbers game.
* .won: Yeah I understand but I feel like Torp are super fast. Haven’t played against them yet so can’t say for sure
* J MegaTank - 2024-06-19: apparently playing on BI-4.3 balance on Europe map Soviets are OP. Subs are to strong. it's ok in 1v1's but on Europe ffa sucks
* Blackened: Aren't soviets op on euro anyways though?
* .won: nah those torps are just stupid. that needs to be reverted for sure
* tux: no. its ridiculous. now you cant even mrj them. and the nerfs you did to destroyers, idk why but now they dont auto shoot subs when they surface
* KAlION - 2024-08-30: Soviet Navy is so bad. That is not playable. Like I had 20 subs against 4 gunboats and none of the torpedoes hit
* tux: You gta micro it lmao. Also use yaks. For the record, allied navy dont auto target unsubmerged subs now
* Blackened: the last i heard was the untracked torpedoes were actually OP
* .won: soviet navy is for defense really. which is kinda dumb
* Therapist - 2024-03-20: in BI-4.4 soviets have the slight advantage in naval battles. I think if torpedoes were slightly nerfed. A slight decrease to damage dealt or make them slightly slower. This one subtle change would make it pretty close in balance again imo

### Naval transport speed 115 (down from 128)

Help make torpedoes less avoidable.

### Arti changes reverted

The buffs were unwarranted. Now matches release.

### Harvester scanning to 8 from ref, 7 from harv (down from 15 from ref, 8 from harv)

Harvs are known to jump off mines when they really shouldn't. Will allow map makers to have tighter ore field layouts which also helps with non 3 ref builds.

* TTTPPP - 2024-06-13: I've had one complaint that harvs no longer go to ore when they come out of the WF. I assume this is based on where the WF is placed
* Blackened: Yeah wf must have been pretty far away from any source of ore.
* Unano: Yea they seem to do this a lot. Easiest solution is to set the war factory rally
* anjew: How about look at ur wf when it says ‘unit ready’? There is almost always nothing going on during optimal times
* tux: I always rally wf for harvs

### Thief health 8000 (up from 5000), speed 72 (up from 68)

Lets thieves chase retreating tanks easier without dying, lone rifles now have a shorter window to kill thieves.

### Tesla tank turn speed 35 (up from 20), removed turreted attack, gap gen vision 5c0 (down from 6c0)

Makes them more like Ctanks without completely nerfing their other stats. Kiting is still possible but now requires stutter stepping micro. Vision under gap is reduced to equalize them with other units.

### Grenadier cost 150 (down from 160)

Standardized cost. Now let's you build a little faster and without stalling in early game.

* Orb - 2024-04-10: Grenadier change is unnecessary. That's the original price, and I don't think the logic justifies changing it
* Blackened: gren's also being 160 is unnecessary. it goes both ways.

### Mammoth speed 50 (up from 43)

Now only slightly slower than infantry. Allows for quicker retreats/traversing between points.

* Unano - 2024-04-10: Mammy buf might make them a bit OP. As a prolific mammy spammer I think they are in a good place already personally
* despro: mammoths seem fine to me as well
* ZxGanon - 2024-04-11: stat changes are hard to judge. just play them. faster mammoths sounds neat
* .won: yeah not sold on that mammoths are already pretty damn good
* Blackened: Mammoths are good in tight quarters. But can easily fail when you need to rotate with them. Mammoths on big maps are a liability. You're better off just going with more ht
* Mint: I thought mammoths were in a decent spot tbh. But if they are still slower than inf it might not be a huge buff for them.
* Moods: I think the turret speed needs a slight increase maybe not speed i donno thats my opinion
* tux - 2024-07-30: very slight [speed buff] but makes them easier to use, you can feel it
* (Not) New - 2025-07-25: The Mammoth speed buff from a while ago could be reverted. Feedback before the change was mostly against it, and in my own experience, they’re hard to catch over short distances, especially with them having the ability to self-heal.
* dang_shot - 2025-07-26: the feedback before the change is not as relevant as the feedback after the change and i havent heard much of it here at least. they dont seem to be overperforming based on what i can see but i dont play

### MGG creates shroud 7c0 (up from 6c0)

Greater blanket protection.

### Demo truck wood damage 40 then 55 (up from 25 then 50)

Demo trucks can now kill a WF or conyard if close enough. Does not affect damage to other armor types.

* .won - 2024-04-11: I don’t like the demo trucks
* ZxGanon: well blackened is just buffing the demo truck. always felt weird that a nuke cannot blow up a base

### Rifle damage against steel 10 (down from 28)

Rifles were unintentionally doing a lot of damage to steel.

### Light tank damage against steel 30 (down from 40)

Same as rifles.

* .won - 2024-04-14: I think it needs more of a nerf. Maybe husk and reduce crushing rate( if possible). Think that wouldn’t change their main role, hunting tt, hunting falks and arty but it would prob reduce LT spam
* Blackened: I think returning husk would just reintroduce the reason it was removed before. I would lean more towards stripping it's HP buff or a speed nerf since crushes are only half the problem.
* .won: The only thing I don’t like about a speed nerf is it affects other things. Same with hp
* anjew: Dodge % is a joke anyway. You can have 99% dodge rate but if infantry are in the process of dodging, it’s 100% crush rate
* Blackened: 1) Scouting against them is harder than most other rushes/BO's. 2) Crushing swings battles. 3) Unlike apc crushes, LT have decent heavy/wood damage so you aren't just relying on rockets to kill material. 1 is certainly not an easy fix just due to the nature of the game. 2/3 are very connected and act like a multiplier. So my proposed solution would either to: 1) nerf their health/speed slightly. This makes them still good building harassers but makes crushing a bit harder to pull off. 2) Nerf their speed and their wood/heavy damage. This more or less does the same thing
* .won: I agree with blackened, I think my problems are a bit clearer but I like his solutions
* Pun: heavy damage is only a problem in overwhelming numbers. For a single LT it takes a century to kill anything that isn't light armour. I'm not sure if a damage nerf is a good idea
* despro: increase cost
* happy: cost icnrease to [the price of] APC could work
* Blackened: LT do a little bit more than half the damage a MT does to heavy when you factor in heavy damage+ROF. For wood damage LT are actually a fraction of a second faster at killing buildings (than MT)
* (Not) New: A new trait could be introduced for Light tanks so that instead of being crushed outright, the infantry unit  is rolled over and injured. The prone time would be reduced, allowing the infantry to recover and return to firing more quickly.
* Moods: I still think the issue with trip ref is the inf not so much the lt .. but i guess speed nerf cud be kinda good  it shud be slightly slower the flak imo. Trip ref with apc is also insanely strong
* Pun: I think it's fine that mass light tanks can crush infantry blobs. What the issue here is, is that this move is so decisive that it can very quickly lead to a win, and that it's difficult to scout
* (Not) New: i think nerfing health and speed is right way to go

### Gunboat speed 128 (down from 142), range 5c0 (up from 4c768)

Speed reduced to make destroyers/torpedoes better against them.

### Destroyer non-AA range 8c0 (up from 7c512)

To help deal with gunboats while kiting and also shoreline harassment. AA-range remains unchanged.

* Pun - 2024-04-10: won't destroyer now outrange teslacoils in addition to turrets? btw what about making the destroyer depth charge count match the OG?
* Blackened: DD already outranged turrets and tesla coils. This does make it easier though. Making DD have 1 less depth charge makes them the same value as gunboats with less speed/vision/detection.

### V2 reload delay 215 (down from 240)

To help lower the gap between v2's and artillery. Artillery now only shoots 2.5x faster than v2. Makes missed v2 shots slightly less of a concern.

### Silo added build radius

Gives minor utility to silos as a defense tab build radius provider, can help smooth out mistakes in building placement.

* bete - 2024-04-10: Silo change ❤️ 😄
* despro: silo change cud be weird
* Blackened: also silo change helps with wf rushes/wf first builds if ore patches are really far
* anjew: as long we get normal sell value, silo looks good
* Moods: U dont think silo build radius is gunna be abused a little ? ... Well i guess we will see. I like the change.. i will also be someone who abuses it/utilizes it
* .won: It does nothing. Not saying it’s g good or bad but it’s just a change to make a change
* Pun: 1. It's widely used in ore maps 2. It's used by lower skill players by it's intended westwood purpose 3. There's a whole notification signaling you to build them. Adding buildradius is probably fine though

### GPS notification fixes

Makes it so specs can hear when gps is activated/terminated again.


## Feedback leading to 4.2

### Tesla Tanks

* happy - 2024-03-13: ild like to see a drastic hp nerf to Tesla tanks while keeping their damage. Like make them a ground only mega flak. Same hp and armour as a flak just a glass cannon
* Blackened: That would definitely cripple tt deathballs. Not that necessarily bad.  I also thought about maybe making them non turreted like chrono tanks are might make them harder to use without totally changing them.
* .won: you could also reduce TT range. because you cant chase them, even with thier counter(flak/LT). I would want to see a combo of reduced range, reduce speed and maybe reduce HP. but slight on each
* bete: TTs nerf is bad idea. Soviet's long term goal would be to survive early game and then try to use it's tech advantage. TTs and Shookies are easily countered by air units.
* tux - 2024-03-14: Would buff in other ways. Nefr the crushing its quite annoying
* goat: i dont know if i think its overpowered, but i think a rework would be nice. i agree with blackened that the main issue is probably ic though
* despro: blacky thinks tt are strong but he doesnt think the fact that they can crush is the issue as others believe (fwiw i think the crushin is a problem)
* .won: I would agree I dont think crushing is the issue, I think the range/kite is the issue
* Pun (Referencing 2022-08-24): IMO [Tesla Tank] don't synergise with other unit queues. They synergise only with mobile flaks but those are also vehicles. Tesla Tank damage is incredibly low. Except that this is offset by Iron Curtain, which flips the script and carries it to victory. Removing crushing would fix this. Tesla tanks depend on snowballing. TT's provide value incredibly slowly and have no stopping power, so if you don't have many on the field all other units just prove more useful.
* Blackened: TT really only need IC and flaks to be effective at every role. TT damage really isn't that low tbh

### Chronotanks

* tux - 2024-03-13: how about giving chronotanks much better turn rate
* Blackened: ctanks don't need a buff they're solid as is
* despro - 2024-03-14: the thing with ctanks is that sum plebs think they shud be spammed and end up spammin them in allies vs allis (like blackened against me in ragl final) and then mrj ruins them
* Pun (Referencing 2022-08-24): [Chrono Tanks] don't synergise well with army compositions. It does its job really well but regular rocket soldiers + tanks do that job just as well in most cases. The other issue is that you can't attack move them, if they target infantry all of their damage is lost. Chrono crushing as a concept isn't great. This is extremely broken when in higher numbers and we should always keep that in mind when doing changes to CT in the future
* Blackened: CT are kinda like artillery for heavy armor. They absolutely wreck heavy armor. CT also get completely shut down by mrj.
* tux - 2024-05-09: how about giving ctanks heavy armour (and maybe reducing hp). i would build them to eco raid but they can just get cleaned up by air
* despro: great idea mate, make it so nothing counters em. [I use them] mainly to tanya snipe or if opponent has a lot of tanks. i like to use a few if opponent has mammoths. can also always send a couple to harass
* .won: chrono tanks actually counter mammoths pretty well. pair them with a radar jammer and a little bit of inf and

### Arti

* Blackened - 2024-03-15: [Proposed] lesser arty turn increase (just to see if doubling it was maybe too much) though, I'm fine with just no change
* (Not) New - 2024-03-16: I don’t see what impact changing turn speed has on a unit that is heavily guarded and doesn’t depend on speed.
* Blackened: Turn speed would help when arty get caught slightly out of position by letting them quickly retreat. But im just not sure if arty really need anything
* Hans: Arty is cheaper than V2s if my memory doesn't go wrong? Would it work that higher the price for $50 or $100? Or increase the inaccuracy? Or lower the attack speed (slightly longer reload time)?
* (Not) New - 2024-03-20: Cut the splash damage of artillery, it would increase the time it takes artillery to stop infantry attacks and lock down the map.
* Blackened: ftr, what you're describing sounds very similar to TD arty and I think those things are more hated there than here.

### Thief

* Blackened - 2024-03-15: [Proposed] thief getting an HP increase. The only thing they can really get are harvs or if they are very lucky a tank. The fact that they have less effective HP than a rifleman means they can picked off too easily. engi= 3 rifle shots, thieves=4, rifles=6. Moving to SD tech seemed a bit OP. Other options would be a speed increase and or quicker cloak?
* Moods: i was gunna suggest making theives uncrushable.. but then i realized what horrible effects that wud have if a theif is in a cell with 4 other inf, making them also uncrushable
* Blackened: i dont even think that'd be too op considering right now thieves fucking die so damn easily. plus since they're faster than infantry it'd be hard to actually keep them in your blob
* (Not) New - 2024-03-16: Thieves could do with a large buff as they are currently useless. Maybe a rework of how detection works so they are able to hijack vehicles more easily. They need to be able to hijack stuff, true to their original name. At the moment they steal cash and get the odd harvester.
* Kaution: Instead of health buffs or anything like that, wouldn't it be better to make em perma stealth. Inf will still be able to make em visible and I don't think it's too OP
* tux: I think the issue with that is that they can just sneak around and get harvs way way too easily
* Blackened: NN's idea of making them perma stealthed but uncloak on an attack order would be better, but still too OP imo.
* Pun - 2024-03-18: IMO thief should be slightly faster than a medium tank. Currently he can't even catch harvesters. His speed was nerfed when he was on SD tech, but now we can unnerf part of it.
* Unano - 2024-03-19: Something should be done to give something to soviets to make up for allies being able to revive dead mcvs. I thought the hijacker should get that power before but it wasn't very popular so maybe theres another way
* Blackened: I think buffing thieves to just make them viable may be an asymmetrical balance to husk recovery. Allies can recover husks from eco raids, and save an mcv that got killed ... soviets can steal harvs/unprotected tanks.
* (Not) New - 2024-03-20: Simply increasing the HP of the Thief won’t work; opponents will just send out two rifles to eliminate it.  It must also have a speed boost and a prone cut to make hijacking easier. As for cloaking, I propose allowing it to remain permanently stealthed, unless it comes within a certain distance of a vehicle, at which point it becomes uncloaked.
* muleyyy: i dont like the idea of the thief being cloaked up to a distance, i think thats too strong, what about their view range? and cut the lead time before they cloak when stationary. so you can advance and then stop to avoid being spotted, but you are still revealed when moving
* Blackened: I'm thinking increasing the thief hp to 8000 (Which gives it 2 extra rifle shots) and making its speed 85 again is a good start
* goat - 2024-03-21: i think stealth is just a wonky and poor mechanic in openra, i certainly dont think it should be buffed
* Unano - 2024-04-20: make hijackers able to revive husks

### Infantry

* Blackened - 2024-03-15: [Proposed] In a similar vein, infantry stealth detection is quite wonky. Needs to be increase slightly. Current range is 1 cell. But that means units that are in the back subcells cannot detect. I think making it 1.75 cells would fix this irregularity.
* (Not) New - 2024-03-16: Infantry stealth detection changes make sense
* Pun - 2024-03-18: I'm definitely not opposed to increasing stealth detection radius on riflemen

### Demo

* Blackened - 2024-03-15: [Proposed] Controversial, but I think demo needs a slight damage buff. It should be able to kill a conyard/wf on a direct hit. Right now it leaves it with like 5% hp
* anjew: Buff demo damage is the most based thing you’ve ever said
* .won - 2024-03-16: cmon buff demo, nah. demo isnt for targetting structures its for army
* (Not) New: As demolition is the USP of Ukraine, is lacking, and demos are the only demolition unit. They need some series of buffs to make them and the country worth using. Stopping people sitting behind static d with 50k army shouldn’t be discouraged, at the moment 1 rifle can kill a demo

### Minelayer

* Blackened - 2024-03-15: [Proposed] Either give minelayer a weapon so it doesn't run in front of your units anymore or make it slowly do damage to mines to help clear mine fields. Not married to this idea at all. It's more of a QOL change than balance
* Moods - 2024-03-16: Fwiw i like all the other ideas [other than thief]. ( the minelayer idea better be becuz of the moods vs milkman game 😉 i think thats a really good idea )
* (Not) New: minelayer changes make sense
* bete - 2024-04-11: This is nerfing Minelayer isn't it? You take risk to make minelayer instead tank and then you make it easier to counter... not sure
* Blackened: I dont see it having s big effect on 1v1s but more on 3v3+ when minefields can get super big.
* Yara: Would it be technically possible to create/configure certain tanks to (1) detect mines and (2) to ignore them aka they can drive over them without loosing health points? ...  I just thought it could be a nice ability to give certain tanks , maybe mammoth, the ability to ignore them, as mammoths are not that great currently. But the mine layer is also not that great and should perhaps not be weakened any further.
* (Not) New: Currently one minelayer can make a 30 min minefield obsolete. Maybe requiring more micro to make mines harder to detect eg you have to move minelayer to a spot and then press f /shift que it to see if there are mines there?
* mrtbsc - 2024-04-28: bit late on this one but how bout giving rangers and flaktruck the ability to detect mines then?
* Orb: I think that could work

### Grens

* Blackened - 2024-03-15: [Proposed] grens cost decrease to 150. The 160 is a hold over from ra95 and it makes no sense. We've changed the price of other units I see no reason this "tradition" should be kept.
* (Not) New - 2024-03-16: Unless the aim is to make early game gren drops easier, it seems pointless to change the cost of greens for the sake of change

### Mammoth

* Blackened - 2024-03-15: [Proposed] Mammoth tank speed increase ever so slightly. Same reasoning as HT Speed change. Mammoths are so bad on a big map its actually a hinderance to build them.
* (Not) New - 2024-03-16: mammoth changes make sense

### V2

* Blackened - 2024-03-15: [Proposed] V2 projectile slight increase. Would help distinguish them a bit more. Arty has ROF but v2 should have precision/accuracy. This helps them hit their intended targets better.
* tux - 2024-03-16: Maybe v2s could have more spread
* Pun - 2024-03-18: When it comes to V2's I still think their reload delay is too long. About 2 seconds should be shaved off. And I'm not against making the unit a bit more expensive
* Blackened: I don't see a reason to increase the price of v2 though. Just make it better.

### MGG

* Blackened - 2024-03-15: [Proposed] Increase mobile gap shroud. This is from 4.0 but wasn't used in 4.1 Wanted more thoughts.
* (Not) New - 2024-03-16: Unsure about MGG

### Spy

* Blackened - 2024-03-15: [Proposed] 4.0 also had moved british spy to SD but cost 1000 (500 after RD). While it was interesting I'm not sure it's a good gimmick. My suggestion was to remove vet bonus from regular spies and make it a british spy only thing. I think that alone would make the UK a faction worth playing.
* (Not) New - 2024-03-16: British spy needs an ability unique to Britain. Changing the cost doesn’t make much real difference. Removing vet bonus would be too op to make exclusive to Britain though
* Blackened: I think nerfing 2 of the 3 allied factions is a good thing when people say allies are better and it would actually give reason to picking sub factions for allies
* (Not) New - 2024-03-20: I’m not a fan of veterancy, it gives a big boost, akin to a super soldier serum, and there’s no way to reverse it. So I think increasing it is the wrong way to go. For British spies, I suggest maintaining their current veterancy boost while reducing it for other Allied countries. Additionally, British spies should gain the ability to take control of defenses/disable them within a certain range and drive away construction yards. This would help counter defense spam and prevent bases from becoming impregnable. Similar mechanics are already present in missions, so it wouldn’t introduce a new element to the game.
* Blackened: I'm not really a fan of any of those other changes.
* Pun: I disagree with making spy even more niche. I definitely am against making a subfaction unit. in the OG when a spy was next to a production structure it showed what it is producing
* (Not) New: Veterancy has little to no impact afaik, so is a real difference being made?

### GPS

* (Not) New - 2024-03-20: As for GPS, I propose that for France and Germany, it reveals only half of the map and/or it’s duration is cut.

### Light Tanks

* .won - 2024-03-19: i think LT should add back in husks
* Blackened: LT husks would probably help with their mass crushing. Could also give them zero vision like that had a long time ago.
* tux: Idt lt hp shld be nerfed more lol. They are already terrible. Their only roles are rifletanking sub min5 and cheese

### Phase Transport

* tux - 2024-03-21: One thing id like for phasetrans is to revert the weapon. Give it damange back. So it'll have half the dps of a ctank. Then itll be pretty good at harv raiding

### APC

* happy - 2024-04-14: apc needs a cost reduction with an equivilant hp nerf to fit into double ref standard. would be a subtle buff to drop cheese
* Kaution: Yeah fair. Usually flak just feels better in terms of build

### Crushing

* Pun - 2024-04-14: One nerf to crushing could be adding a speed penalty for vehicles when in critical health. Ofc not go fully vanilla which also adds a penalty for <50%
* Blackened: this could work but god I hate having to deal with unit speed differences from veterancy already.
* Pun: Lets change veterancy as part of the same package
* (Not) New: i think this is a great idea, solves the problem and mirrors the real world
* Blackened: I feel like veterancy rework almost needs to be an exclusive fix because its not like it's a few units you're tweaking with but involves pretty much everything.
* .won: And what about air, do they slow down on damage too?
* Pun: I have played with this feature, and it felt fine. Though you definitelly don't get the dopamine rush of escaping with 0 health as often
* ZxGanon: if vehicle crushing is an issue to some degree. rather than adding this slow upon crushing mechanic from CA (which is retarded btw). rather add critical hp slow down
* Blackened: biggest cons to slow on critical imo is you're gonna get even more snowbally games. since retreating is naturally going to cost more.

### Veterancy

* ZxGanon - 2024-04-14: veterancy rework for ra1 is necessary. it will only make RA more fun to play
* (Not) New: veterancy is a pointless mechanic in ra
* Blackened: its certainly not pointless. but the current version makes it unwieldly
* ZxGanon: [Veterancy could have a meaningful impact] by giving vet1: bonus damage, vet2: durability, vet3: selfheal and a new heroic weapon. could also add bonus movement speed to heroic units to make them more microable
* Pun: Only the damage buff in infatry matters
* ZxGanon: ora ra1 is such a weird game that infantry is so important here. also btw a fact for ppl that dont know if there are units with too many different speed stats on the field does harm game performance. so if you limit movementspeed buffs only to heroic you can circumvent that issue
* Pun: One of the issues with current veterancy is that it's too hard to get and you aren't that rewarded for getting them vetted
* Blackened: the first choice of a rework is 100% going to be reducing elite from 4 promotions to 3
* (Not) New: is temporary veterancy eg it wears off after a while, an option to reduce snowball impact? veterancy decay was the one i meant, units lose it if they arent actively engaged in combat for a while as in company of heroes
* Unano: The game is so snowbally already tho. Buffing vets will just make that more
* Pun: I've seen people take up strong stances that they want to keep veterancy this rare. That it makes max rank units a much more special occasion
* Mint: fwiw I like the veterancy idea, a little evolution would make this game interesting
* Moods - 2024-04-15: Interesting vet mechanics will never shine becuz infantry always are doing the killing or dealing the final blow. So you wont see a highly vetted tank
* despro: idk mates i think vet is pretty shitty in a game like openra. theres just too much spam that dies way too fast
* dang_shot: i also think unano is right that buffing veterancy should in theory also increase snowballing which i dont think is ideal
* .won: Yeah despro is right units die too quickly. Like cool general rifle, 1 shot from yak it’s done

### War Factory

* Upps - 2024-04-15: Making vehicle better, cheaper, better scaleable (max production speed on 3 WF). Finally use the Armor class concrete for defences for bunker breaker roles (Tanks, Arty/V2) etc.
* ZxGanon: 3 wf scaling sounds neat but Id argue that vehicles need a speed buff across the board they are way too slow compared to infantry
* tux: that'd make crushing really good though
* Upps: idk about a massive tanks speed buff because thiefs need to catch up, that would make harvester stealing maybe to powerful. dont forget its also easier/cheaper to scale to max production of infantry 7x500=3500$ compared to 4x2000=8000$
* Moods: You never ever see 4 wfs.. There cud definately be a better balance between infs/vehichles then there is now
* happy: as upps said, the investment of 4 wf makes it not worthwhile. infact i rarely go above 2 unless sim leading purely cause i used 2nd wf to bypass the time loss of tanks going to the frontline. its much better macro to go 7 rax or open the air queue. i think the 3wf total idea might be good
* dang_shot: i think a lot of the "newer" players actually often get to 4 wf [in the late game], kav, creo, fazzar and so on
* Moods: The only time 4wf is worth it is for mammoths.. everything else is like a -1 second reduction so even if they do do it, it doesnt make it worth it
* dang_shot: i dont think thats true
* Blackened: nah 4wf is always worth it
* tux - 2024-04-16: i honestly find that infantry kind of become much less relevant in the hyperlategame by that time 4wf is quite likely anyways

### Defences

* Upps - 2024-04-16: What do you guys think about using concrete armor class for defences? Make tanks better against them V2 arty also.  MiG and longbow, too. Reduce rocketman damage against concrete compared to heavy armor. reduce BH and Yak damage against concrete (because AA can get overrun otherwise). Buff turret against heavy armor to stop Mammoths in late game ( check projectile speed)
* ZxGanon: sounds interesting
* (Not) New: As much as I dislike static defences shutting down flanks. It’s hard enough as it is to stop trip ref/mcv skip to tanks, with defences, eg blackened vs happy game 1 last ragl.
* Pun: And also prevent aircraft from sniping aa guns in teamgames. Tbh I always found it weird that anti-tank defences get absolutely obliterated by tanks
* Blackened: Concrete armor defenses would be a huge buff to soviets and make Allies vs allies very hard to break through defensive lines.
* Upps: Depends on the stats we should ignore the anti concrete stats which are current only in use for walls complelty. I wouldnt change the Tesla vs Turret/Turret vs Tesla  counterplay we have
* Blackened: Mt does 1.15x4000=4600 damage value to heavy armor. Ht =9200 Mammoths are 1.2x4000x2=9600. Rockets do 5000. So I don't think giving soviets even more of an edge in base defense clearing is gonna help.

### Tanya

* Unano - 2024-04-20: I think we should put tanya in both factions
* ZxGanon: funny in og ra1 tanya was available for both sides. which is boring


## 4.1

BI-4.1 was produced for and used in RATL S03.

### Iron Curtain cost 2000 (down from 2500 in BI-4.0, up from 1500 in release)

Feedback:

* Blackened - 2024-03-13: Liked

### Tanya cost 1800 (down from 2000 in BI-4.0, up from 1500 in release)

Feedback:

* Blackened - 2024-03-13: Liked

### Teslacoil power 80 (down from 100)

Feedback:

* Blackened - 2024-03-13: Liked

### Heavy tank speed 64 (up from 60)

Feedback:

* Blackened - 2024-03-13: Liked
* bete: Heavy tank has a lot HP, damage, not sure why speed them up?
* tux - 2024-04-15: one thing i do think would be good tho is increase heavy tank speed a little. mediums are 72
* ZxGanon: ez. ht 70 med 85
* Upps: HT good buffed in speed in RATL

### Yak min range 2c512 (down from 3c0)

Feedback:

* Blackened - 2024-03-13: Liked

### Rocket tracking 9c0 (down from 11c0)

Reverting accidental change due to SAM site buff in BI-3.0.

Feedback:

* Blackened - 2024-03-13: Liked

### Technician and Rockets can fire from Pillbox

Feedback:

* Blackened - 2024-03-13: Liked

### Naval transport increased sprite size

Naval transport is carrying much more than in the release, but the visual looked funny. This should help break the immersion less.

### Destroyer

Readjusted stinger/aa to do proper damage (latest release changed the values).

### Naval yard/Sub pen

Reduced naval yard and sub pen detection because subs were getting too easily picked off. Now subs can outrange the detection so you must deliberately put your structure in danger to provide vision.

## Feedback leading to 4.1

### Static ground defences

Feedback:

* Unano - 2023-10-13: Could flame towers be given the same range and vision as pillboxes? pills can decimate your inv without being seen, but the flame tower cant, and can easily just be dodged
* Moods: Flames are shit compared to pills
* .won: flames are good, the only issue with flames is they suck with micro
* happy: That’s what I’ve noticed playing, pills are much better at pushing off some small flanks but when it’s army vs army into my base I prefer the flame towers. its odd to me that vision is atleast not matched
* Moods: In theory it shud be offsetted by teslas being amazing... but they arent
* tux: I do agree [teslas] are pretty bad. pillboxes are still incredibly strong. flametowers are also nice
* .won: nah tesla are fine. they are better than turrents what more do you want
* Margot: splash of flames are wonderful. pills are nice too
* despro: base defences r ridiculous in openra. stop talkn bout buffin tha tshit
* tux: increase tesla range ffs
* despro: if u want to buff tesla thats prob the worst way to do it tux
* Unano - 2023-11-10: Tesla should be cheaper so that it is more viable

### Yaks

Feedback:

* happy - 2023-10-13: the yak is pretty shit also
* despro: yak is not shit
* .won: yaks are pretty good wtf
* tux: yaks are great
* happy: ill take a bh every day of the month vs a yak
* Moods: There jus unreliable with attack move
* Unano: Yea I think this too  - they like 90% kill a v2 then circle around for another pass instead of moving on the the next target - which basically means their suicide run failed
* .won: to snipe stuff they are fine, if you wanna attack blobs yeah, not that good
* anjew: tbh i like the yaks but mainly because you can make crash money. migs are too fast, heli too slow. yak is just right
* goat: i prefer yaks [to blackhawks]
* Blackened - 2023-11-10: Reduce yak minimum range 1/2 a cell. -- this will buff yaks and also make them behave more consistent.
* Unano: Shorter minimum range on yaks sounds like an interesting idea
* Upps: better Yaks im a fan of this

### Rocket air tracking

Feedback:

* Unano - 2023-10-13: Yak just dies no matter what since someone made a balance change that lets rockets follow them 10000miles
* .won: Yeah I dont like that, but thats the same with BH. i think the tracking has to be reduced a bit
* happy: the heat seeking rockets are really annoying
* tux: if you nerf rocket tracking bh rushes just get even worse
* anjew: [This change] introduced a change to the Nike missile, which redeye inherits. i think its an oversight
* .won: you used to be able to out run rockets if you had a distance. now you cant out run them
* dang_shot: i have never played with the previous tracking, i dont mind how it works now but interesting observation that i think anjew is right that it was not the intention
* Unano: Its a huge nerf to yaks as they used to be able to get away sometimes with a bit of micro
* happy: it is [a problem] if the rocket soldier has unknowngly been buffed to 11 cells of AA range and its not recorded anywhere
* Pun: I just went and checked RAGL 11 to see if it contained the bug, and it did
* anjew: yeah i just checked as well. so we've been playing with it for a very long time already
* goat: its an oversight, but i think people are making it a bigger deal than it is (not to say it should not be changed), but it is mainly relevant the closer yak is to the rocket. i personally dont mind the added tracking but i think its justified to change it back as it was not intetional. however for those who think yak is weak i dont think you should expect this change to matter
* Upps - 2023-11-10: Shorter Rocket tracking a yes from me they yaks fall from the sky more often then needed

### Migs

Feedback:

* tux - 2023-10-13: migs are great
* Moods: Migs are fantastic
* Unano: Migs are great until longbows come out
* tux: also why did they get a hp nerf lol
* Moods: I voiced against that.. stupid pointless nerf
* dang_shot: the mig got buffed from 7500 to 10000 hp back in 2020, but then later it proved to cause issues in specific scenarios (i think widow did a lot of talk about this) and it was changed to 8000 for competitive balance like almost 2 years ago. i think migs are fine but they do require babysitting

### Harvesters

Feedback:

* Blackened - 2023-11-10: reduce ore scan radius from harv/ref to 8/10 from 12/24. -- This will fix a lot of maps.

### Tank Speeds

Feedback:

* Blackened - 2023-11-10: I think soviets are desperately in need of some increase in speed.
* happy: I think heavies need to have a speed atleast a bit greater than inf so they stop getting stuck behind. Mediums to get a bit slower I’m also coming around too after being master flanked a couple of times
* Upps: adjusting speed of HT and a slight cost increase of MT im okay with that
* creo: is increasing speed of heavy tanks better than reducing it for mts? heavy tanks are disgusting if they get into ore line. i'm a little skeptical of a speedincrease
* Pun: vehicles need buffs not nerfs
* tux: Tbh i like tanks as they are
* Blackened: I dont think MT needs a cost increase because I think HT needs a slight buff and I don't like the trend of making tanks cost more and more which always seems to happen.
* Pun: 2023-11-20: I wanted to ask isn't it a bit overkill to increase medium tanks cost when heavy tank speed is being buffed?
* i like men: I think from my perspective the logic is more so that currently MT has a better hp/cost than HT and I really think it would make more sense if it was the other way around given you get more medium tanks. IN my opinion the HT speed increase would not change this
* Orb: I'd rather see medium tank lose their health buff than get a cost increase

### Ranger HP increase

* despro - 2023-11-20: i think ranger hp shud be buffed
* Pun: ranger is just too squishy atm, it dies at the sight of infantry
* i like men: the ranger buff is indeed to counteract the infantry turning

### Flak

* Pun - 2023-11-10: I'd like mobile flak to be more tanky as well [as ranger]. but it's anti-air needs to be touched then as well
* Unano: flak should be marginally faster so that it can scout better and has a better chance of trading vs air - which it is supposed to counter
* bete - 2024-03-13: If you increase speed of Flak they will be able to hunt BHs too easily. Tricky.

### Thief

* Upps - 2023-11-10: cost reduction of Thiefs down to 350$
* creo: why cost reduction of thieves? i think their design is a little questionable. their value can be insane. it's the kind of unit i would not like to touch
* tux: Move them back to T1.5 bruh. Bring back the Early apc thief drop rush
* Pun: thieves just need to be slightly faster and cloak quicker. [Thieves on T1.5 were] dark times. The counterplay to thieves at such an early stage was miserable
* creo: i think this is a better change than cost decrease at least = )
* Upps: Thiefs are not likely to catch anything atleast make them cheaper.

## 4.0

Including changes from Total Naval Overhaul 1.0 (TNO 1.0).

### Slow down on crush (50% speed nerf)

Import from Combined Arms - all vehicles get a 50% speed nerf when crushing.

* (Not) New - 2023-11-06: pls leave crushing as it is [in BI-4.0]
* creo - 2023-11-10: some us have already talked a bit about this on the competitive team discord, but personally i believe 50% might be a pretty noticeable nerf to heavy tanks especially. i think the main issues when it comes to crushing are light tanks and tesla tanks and we talked a bit about only doing the nerf to light vehicles which i personally would be a good idea!
* Blackened: slowdown is just in general a nightmare nerf for vehicles. APCs/Lights are gonna die to 1/2 rockets now because they are staying in range 50% longer. Trying to retreat your harvs or mcv but infantry is in the way? too bad they're dead now. Oh your tank tried to run over  technician as you retreat? yeah its dead now too. I don't even want to imagine what a 50% slower mammoth looks like.
* Pun: after the 50% crush speed nerf vehicles could be buffed back up by different stat changes. like making them cheaper

### MGG shroud 7c0 (up from 6c0) and vision 7c0 (up from 6c0) or 5c0 in shroud (up from 4c0)

### Gap Generator shroud 7c0 (up from 6c0) and vision 7c0 (up from 6c0)

* Unano - 2023-11-06: Please take the gap gen buffs out [of BI-4.0]
* Pun: Gap gens should definitelly get a 1 cell buff
* creo - 2023-11-10: i don't think the shroud provides very interesting gameplay in a game where vision is already pretty limited. i think there quite a few issues with targeting and i think this change will be more annoying than fun. i don't think it will cause any real issues in 1v1, but i could see it be rather annoying in teamgames. i also think it promotes a more turtly allies play forcing opponent to engage and for soviet i think it can be rather troublesome as their snipers are only v2 and their actual vision providers in yaks will likely not have a good time as there is likely to be aa gun in the shroud
* Blackened: Gaps can annoying to play against and feel like an unfun mechanic but people say that about vision in general tbh.

### Chronotank and Phase transport removed infantry targetting

* despro - 2023-10-26: the worst change in the latest balance thing is makin chrono autotarget tanks
* Unano - 2023-11-06: and also [take out] the chrono tank [and phase] auto targetting [from BI-4.0]
* Blackened - 2023-11-10: I'm 100% not a fan of chrono/phase tanks losing infantry targeting.
* creo - 2023-11-10: i agree with you about not being a fan, sometimes you might want them to target infantry and i also don't think it's worth it to remove the potential target micro!

### MAD tank removed chronoshift, charge delay 192 (up from 96), spread 14c0 (up from 7c0), damage buff vs heavy and concrete

A single MAD tank now takes out vehicles and structures with heavy or concrete armour.

### Teslacoil vision in shroud 5c0 (down from 6c0)

### Tesla Tank vision in shroud 5c0 (down from 6c0)

### Iron Curtain cost 2500 (up from 1500)

* anjew - 2023-11-10: that IC difference looks to be big
* despro - 2023-11-27: was ic rly only 1500
* Blackened: Yep I said they same thing. Chrono is too but until chrono has better misfire protection it isn't as much as a concern

### Tanya cost 2000 (up from 1500)

### British spy is available from SD with cost 1000 (up from 250 at RD)

The price drops to 500 once radar is built.

* Blackened - 2023-11-10: the british spy change just seems like it wouldn't be worthwhile
* (Not) New - 2024-04-11: It seems like a forced sell for any veterancy structure near your opponents blob else your opponent has veterancy from the beginning of the mid game.
* Blackened: I really don't expect people to suddenly start making 1000$ spies in droves
* Unano: Seems ok - don't think its a game changer tho
* .won: I think spies on sd are fine tbh but I wouldn’t mind a bit more detection
* ZxGanon: spys on sd seems like an aidband fix rather than a proper justification to implement game changing designs. thats boring and lame

### Ranger health 18000 (up from 15000)

Feedback:

* Unano - 2023-11-10: Ranger only really dies to flak / light tank in the early game, and can easily outrun either. Is the idea to make it even easier to keep it alive and give allies a larger advantage with scouting
* Pun: with the infantry targeting changes ranger became way too squishy. this is the compensation
* creo: buffed ranger sounds great to me = )
* Upps: 2023-11-28: why more health for rangers, I dont get it. its a scouting unit not a combat unit. Its great in scouting and deny enemy riflescouts
* Gacius: exactly. only nerf that it needed anyway was vision 8c to 7c
* despro: it got nerfed a lot with the facin changes. this is a welcome buff
* .won: i think ranger was fine as is
* Blackened - 2024-03-13: [RATL S03 Feedback] Didn't like
* bete: Ranger hp increase is kinda ridiculus for me.

### Medium tank cost 900 (up from 850)

This brings the cost per armour closer to the heavy tank.

* Blackened - 2023-11-10: I dont think MT needs a cost increase because I think HT needs a slight buff and I don't like the trend of making tanks cost more and more which always seems to happen.

### Artillery turn speed 16 (up from 8), range 11 (down from 12)

* Fazzz - 2023-11-20: Also I honestly think the Arty change is a nerf
* i like men: The arty change is Pun's change, it only reduces the range by 1 cell but increases mobility by quite a lot. Is it a nerf? Could be, but I personally think it makes them better to use
* Orb - 2023-11-28: if we're changing the arty can we buff its none damage? At the moment it one shots standing infantry but not crawling infantry, it used to but when I nerfed it I didn't consider this. You'll probably have to adjust its AOE (more falloff) to compensate but direct hits should kill crawling infantry. The damage output is inconsistent at the moment because its actually less useful in fights when infantry start going prone
* Pun: But does it need such a buff? One should not forget how cheap it is
* Orb: Well, that's kind of besides the point, it could be nerfed/buffed to be rebalanced if its too strong. I think the range nerf is going to be quite significant
* Blackened: The range nerf makes it better btw not worse. its weaker in arty base wars. But for army vs army the lower ttt is gonna make them more lethal. Coupled with more mobility I'm slight worried tbh
* Unano: Yea I was honestly thinking these arty changes look a bit OP, but was just waiting for a chance to try them out
* Blackened - 2024-03-13: [RATL S03 feedback] Didn't like
* bete: Arty range was op, so reduce range was fine. But they are more mobile now?

### MCV cost 1650 (down from 2000), build speed modifier 60 (up from 50)

This keeps the MCV build time the same (40 seconds with one WF on normal) but means credits are consumed at the same rate as other units.

* Blackened - 2023-11-10: Cheaper mcv also is just kinda random if you keep the same build time. It's not like money is particularly an issue when your building an expo mcv
* Blackened - 2024-03-14: the mcv change just gets away from special modifiers. So it's less of change for the sake of change and more change for the sake of simplification. I dont think a 350 price change is going to have a huge impact.

### Silo protects refinery from infiltration, cannot be infiltrated itself

This has a range of 18c0.

Feedback:

* Unano - 2023-11-10: Also silo protecting refs just sounds so contrived and illogical
* Pun - 2023-11-20: The silo infiltration protection is never getting merged into main openra fwiw. It's way too gimmicky and hidden away
* Kaution: Silo protecting from infiltration of ref seems odd. Trying to make the silo have a purpose just because
* goat: i actually think its a cool interaction
* Orb: seems kind of jank. also spending 100 credits or whatever to remove a game mechanic is also not that interesting. Change name to "Observation Silo" and give it a little camera with some vision. Oh I got it, and it detecs spy
* happy: the change isnt gonna do anything 😄 spies are pretty rare, doubt anyones thinking in their mind fuck i need a silo to defend against spies

### General naval unit changes

Naval units have steel armour type. This is a decrease in damage taken from tanks and infantry, but an increase in damage taken from missiles and artis.

Naval units only autotarget subs with torpedoes or depthcharges.

Subs can be damaged while underwater and surface upon taking damage.

Infantry, ground defences and spy plane have underwater detection

### Sonar pulse available on tech center infiltration

Sonar pulse reveals shroud 10c0, detects subs, must be targetted on water

### Subs cost 750 (down from 950), Turnspeed 24 (up from 16), Speed 85 (up from 78) Cloak delay 20 (down from 50)

Torpedoes no longer seek. Speed 170 (up from 85), spread 320 (down from 426), wood damage 35 (down from 75), Steel damage 65

Feedback:

* Pun - 2024-03-14: Blackened would adding collision to torpedoes solve the issue of them not tracking? Currently they just pass underneath ships that weren't targeted. to me it's the most frustrating issue
* Blackened: I think it would. I did try and play around with close enough to see if I could. Cuz yeah I agree part of the problem I think is visually the torpedo passes underneath the ship but technically thr ship is probably in the next cell. Maybe if torpedoes always explodes when they reached the cell the were fired at could help too. Would make running from subs in a straight line easier though

### Missile Sub tier 2 (down from tier 3), Turnspeed 16 (up from 12), cloak delay 20 (down from 100), Detect Cloak 7c0 (up from 4c0)

Missile Sub Missile reload delay 250 (down from 300), none damage 80 (up from 40), light damage 48 (up from 30), heavy damage 38 (up from 30), steel damage 48, speed 215 (up from 162)

### Gunboat turnspeed 24 (down from 28)

2inch damage 3500 (up from 2500), steel damage 105, speed 682 (up from 426)

Gunboat Depthcharge reload delay 100 (up from 60), range 6c0 (up from 5c0), speed 148 (up from 125), inaccuracy 1c0 (up from 0c128)

### Destroyer turnspeed 24 (down from 28), reveal shroud min 4co (down from 5c0), reveal shroud 5c0 (down from 6c0), detect cloack, 3c0 (down from 4co)

Stinger wood damage 66 (down from 88), light damage 66 (down from 88), heavy damage 100 (down from 120) steel damage 100

StingerAA light damage 58 (down from 100)

DDDepthcharge burst 3 (up from 1), reload delay 150 (up from 60)

8inch none damage 100 (up from 60), light damage 75 (up from 35), heavy damage 35 (up from 25), steel damage 40, speed 215 (up from 204)

### Transport cost 500 (down from 700), health 40000 (up from 35000), capacity 10 (up from 5)

This does not include any weight restrictions, so it's possible (but risky) to include 10 tanks in a single transport.

### Sub pen/Shipyard cost 600 (down from 800/1000), health 75000 (down from 100000), Power 20 (down from 30)

Corresponding changes to fake sub pen and shipyard - both now cost 60 (down from 80/100).

### GPS bug fix

GPS no longer crashes when used alongside lua code.

## 4.0 Planning

See [the pre-4.0 discussion](docs/bi-4.0-planning.md).

## 3.6

### Parabomb wood damage 50 (down from 60)

This is to prevent parabombs from taking out an Allied Tech Center in a single run.

## 3.5.2

Exactly the same as BI-3.5 but for release-20230225.

Includes bug fix for IC footprint (thanks milkman!)

## 3.5.1

Exactly the same as BI-3.5 but for release-20230225.

The new release includes a change to the way speeds of ground units are measured, and so there is now an override for the Ranger to make it match BI-3.5 (speed 164, up from 160 in the release).

## 3.5

### GPS bug fix

Play notification for spectators when any player uses the GPS support power.

## 3.4

### GPS crash fix

Previously there was a bug that caused the game to crash if the Tech Center was killed or sold while the GPS was active.

## 3.3

Feedback:

* Gacius - 2022-04-17: overall BL 3.3 is good aproach
* Blackened - 2022-04-17: 3.3 changes are all fine I think.
* BeTe - 2022-04-17: 3.3. definitely. It's something community is discussing for a long time... It's actually not big difference and should make game more interesting, more "active".

Differences since [BI 3.2](#32):

### All defences can now aim while being build

Importing the [fix from Orb](https://github.com/OpenRA/OpenRA/pull/19731/files) which includes being able to aim the first blast from flame towers.

Feedback:

* Blackened - 2022-04-17: Defenses getting the targeting buff is good

### Pillbox reload time 35 (up from 30)

* i like men - 2022-02-07: I believe we should also give pill box another nerf, most likely just reducing fire rate

Feedback:

* tux - 2022-04-01: hate the def nerf in bi 3.3 :(
* BeTe - 2022-04-01: I don't even notice difference.
* Kaution - 2022-04-17: Defenses needed a nerf so I'm for the slight nerf on it.
* Blackened - 2022-04-17: a slight nerf overall is fine I think since people want less powerful defenses
* Unano - 2022-04-17: vanilla. static defences in theory pays in other ways - for example being static. but tbh the nerf has felt fine so meh

### Flame Tower reload time 70 (up from 65)

Feedback:

* Blackened - 2022-04-17: My initial thoughts on defense nerfs felt that ft got nerfed more than pillboxes. But I don't see how that's possible. So I assume it was just bias
* Widow - 2022-04-17: i deffinitly think that is possible. often the second volley is what kills, if that one comes later, then perhaps medics kick in, or the army that got hit first move further away, thats why we need testing

### Infantry prone duration to 2 seconds (from 4 seconds)

Taken from PBA.

Feedback:

* Gacius - 2022-04-17: it was said before that prone time from 4 to 2 seconds feels good
* Kaution - 2022-04-17: Prone time, feels better and more rewarding to retreat
* Pun - 2022-04-17: Prone time reduction has seen pretty much universal praise. It's just a good change

### GPS initial charge 3 minutes (from 4 minutes), single click use, global timer only during use

After the initial 3 minutes charge then it can be used for 1 minute and then takes 3 minutes to recharge (i.e. the same as BI 3.2).
The global timer for charging has been replaced by a global timer showing when the GPS is in use.
This change allows Allied players to build a tech center in secret, although use of the GPS will still be global.

Most of the work for this, including creating the audio files, was done by Pinkthoth.

Feedback:

* Kaution - 2022-04-17: Satellite changes is refreshing and the adjust timers feels more right.
* Blackened - 2022-04-17: The GPS single click is an improvement. I have no feedback on the time change.
* Unano - 2022-05-14: I like it from what I've seen, but I don't play allies much
* Gacius - 2022-05-14: it's actually good. not OP for being free maphack. and yet low cooldown makes it fresh. also activating it isnt that complicated, two clicks and done, gps for 30 seconds
* Blackened - 2022-05-14: Ava isn't as sluggish as it used to be. But still very very slow
* Widow - 2022-05-14: I think it works as intended which is great, it really makes late game more interesting and way less stale IMO, and because of its faster initial charge time it gives tier 3 an effect way faster which is cool. i also feels like alot of the people who where initially skeptic has turned after playing with it regularly. The other thing is also since B 3.3 the gps timer is hidden from opponent since it makes less sense now, that gps isnt this OP thing you absolutly must kill before the timer is done. that also makes tech rushing as alies way more viable. since you dont have this gps timer poping up telling Tier 1.5 spam opponent to come kill you asap

Against:

* .won - 2022-05-22: I’m not a huge fan of it. Yah it’s good for a v a but not good for a v s


## PBA v20220103

### Shock Troopers further reduced to $300 (from $400 release/$350 v20211230), reload delay 60 (from 70), damage vs heavy 50 (from 60)

### MRJ to France only

### Revert Chronotank changes (back to Germany only)

### Revert Flamethrower changes

### Spyplane reverted to require Airfield

### Paradrop reverted to require Airfield

### Parabombs reverted to Ukraine only and requires Airfield


## PBA (Project Balance Allies) - v20211230

Trying to rework the faction specials and reduce spamming of static defences.

Maps and balance history: https://github.com/erratic-c-programmer/PBA

Feedback:

* Duke Bones - 2021-12-29: The only problem I have with the Power is it kinda screws WF first up. Any lp is crippling
* Kaution - 2021-12-29: Makes a bo less viable imo which makes it less diverse and shouldn't be the case imho
* Gacius - 2021-12-29: I love \[the changes\]. Now every faction has identity, unit variety has been increased for all factions and Allies in late game feels awesome with MGG's, MRJ, Tanya and rest of the arsenal. Shockies and Flamers now will be seen even moree often and will be part of every soviet army
* .won - 2021-12-29: wf first is dead if we do these changes and removing camo Pills removes anyways to deal with arty, and your buffing t2
* Goremented - 2021-12-29: This looks pretty spicy TBH I loved every change

### Advanced Chronosphere to all Allies

### Chronotank to all Allies

### Phase Transport to England only

### Pillbox $700 (from $600), -30 power (from -20 power), reload speed 45 (from 30)

* Kaution - 2021-12-28: I didn't know the power increase was going to be implemented and I dont think it's a good idea since it will mess up BOs
* Pun: As for wf first, rax + ref + wf consumes 80 power, so indeed you'd go low power, same with rax + ref + ref. I'm not sure if it is great, perhaps without the light vehicle buffs it doesn't turn out well. People sell the defence relatively quick after it has been useful anyway, so maybe that's fine
* Bain - 2021-12-29: I'm really not sure about the adding the power nerf it seems a bit over kill and I'm concerned about how this would effect opening build orders and players openings
* DukeBones: The only problem I have with the Power is it kinda screws WF first up. Any lp is crippling
* dang: imo i dont think we will learn anything from discussing this now when we can just test it, i think you might be right of course but i think its best we just test it now. i dont think the power increase is going to hurt wf first as much as cost increase though because you usually end up selling it pretty much right away anyway if you end up placing it
* Kaution: Did anyone even see 3h stream test I did with punsho changes?? Cus I'm starting to believe nobody actually did
* dang: i did watch them and ilm is right that objectively you can spam less, its just math but im not sure it is enough

### Camo Pillbox to England only (England can't build normal Pillbox), $700 (from $750), -30 power (from -20 power), reload speed 45 (from 30)

* .won - 2021-12-29: removing camo Pills removes anyways to deal with arty, and your buffing t2 arty/v2
* Unano: yea tbh i always spam camo pills if im getting arty pushed too. easiest way to stall it

### Flame Tower $700 (from $600), -30 power (from -20 power), reload delay 75 (from 65), burst delay 25 (from 20)

### British Spy is replaced by normal Spy

### Parabombs to France only, requires Radar Dome (rather than Airfield), 4 minute charge time (from 5 minute)

* ZxGanon - 2022-01-01 we made france bombs take only 4 minutes to charge and its on dome tech. feels much better

### Tank Drop to Germany, requires Radar Dome, two Medium Tanks

* ilm - 2021-12-29: Have to say I still think two medium tanks is too much
* Kaution: It is. Should be 1 lt 1 mt or just 2 lt

### Mobile Gap Generator to Germany only, $800 (from $1000)

### Flamethrower to Ukraine only, requires Radar Dome (rather than Flame Tower), $250 (from $300), health 5000 (from 4000), vision 5 cells (from 4 cells), projectile speed 250 (from 170)

* goat - 2022-12-28: initial thoughts are flamers look pretty strong but curious to see them
* ZxGanon: flamers got boosts to compensate for them being T2 now. grens are cheesy T1. so flamers should be stable T2 inf option

### Shock Troopers requires Radar Dome (rather than Tech Center and Teslacoil), $400 (from $350)

Feedback:

* .won - 2021-12-29: I think shockies should go back to t3 with a buff. they are kinda a trap unit in t2
* wippie - 2021-12-29: I remember the shocky/flak combo being OP a long time ago. Carefull with upping dmg vs heavy armor
* Unano - 2021-12-29: yea in general shockies suck. i guess there's prob a good way to use them, but its really hard
* Pun - 2021-12-29: RA already has a ton of trap units, i don't thing it's a problem
* Kaution - 2021-12-29: i watched ganons stream. shockies were just shooting HT, tickling it
* ZxGanon - 2021-12-29: I liked building up shockies in my army. they didnt feel broken and I also dont wanna see ppl succeeding with shockie only spam. just adding a few in the mix can be really nice and devastating
*  ZxGanon - 2021-12-31: shockies might be too expensive or their heavy damage is too low. its either of those
right now they just take up the slot of rocket soldiers

### Spy Plane requires Radar Dome (rather than Airfield)

* Pun - 2021-12-28: There are quite a few advantages to having it on radar. The purple charge bar doesn't support multiple support powers, so having only one per building is beneficial. Another advantage is having it consistent with allies, we add support powers on radar for them. Having spyplane on radar also gives incentive to not shut it down at the moment of building it
* dang: ok thx for explaining, i think that makes a lot of sense

### GPS global timer removed, global notification when launched, charge time 3 minutes (previously 4 minutes in BI 3.1), reveals for 30 seconds (previously 1 minute in BI 3.1)

* ZxGanon - 2021-01-29: the gps rework was overdue anyway since the current version is just boken. the 3 min 30 sec change is btw a specific decision. 1 minute was way too long and basically foces opposiing players to sit a around and do nothing while its active. while also 4 minute charge up time felt too long

Feedback:

* Unano - 2021-12-31: That gps is so cool

### Infantry prone duration to 2 seconds (from 4 seconds)

Feedback:

* Duke Bones - 2022-01-04: Besides the other changes, the prone change I love. You can actually retreat from engagements without losing 1/3 of your Infabtry


## RAGL S11

Based on BI 3.2, but without changes to Migs or GPS.


## 3.2

### Phase Transport uncloak on load

Phase Transport uncloaks on load as well as unload.

* TTTPPP - 2021-09-16: It would be another (small) nerf to the PT, but would hopefully make then less annoying
* SarahSicaria - 2021-09-16: I think its ok
* upps - 2021-09-16: I think thats fair, reduce the cloak time by a bit and im up for that.
* i like men - 2021-09-16: I'm okay with either. I do not think it will have an impact in 1vs1 but can see it being a good change for teamgames

### Bug Fixes

* Spies disguised as Tanya now have the skull icon.


## 3.1

### Mechanics (back to default)

Remove mechanic and most of the husk changes (husks are still restored to 15% though). There were various views on this, but the main issue was that it allowed stealing an allied husk to gain double tech in team games.

* .won - 2021-08-16: Is there a way to stop the time out of a husk on cap starting? I tried to cap a husk and the timer just went to 0 so I couldn't
* SarahSicaria - 2021-08-24: 16 seconds would make it near impossible to capture any husk. thats way too long. even 8 seconds is a lot
* DVoid - 2021-10-01: but surely dealing with mechanics means destroying enemy mcv husks etc to prevent the enemy using a mechanic to bring it back. simple.

### Flame Towers can aim while being built

This avoid flame towers missing with their first shot.

### GPS charge time 4 minutes (previously 8 minutes), reveals for 1 minute (previously no limit)

Allies on T3 were previously incentivised to turtle for 8 minutes and then they got an almost game-breakingingly good support power. This aims to reduce the benefit of turtling, while still providing the option to deploy GPS to prepare for an attack.

Created by Pinkthoth.

* dang_shot - 2021-11-02: i think the gps tested in BI was good and a good compromise, but i understand punshos logic
* ZxGanon - 2021-11-02: I vote for the new and improved gps satelite. pretty good. makes allies interesting to play
* Bain - 2021-11-02: Yeah I like the idea of limiting the time for gps, but I still feel soviet late game is stronger then allies just due to the IC
* i like men - 2021-11-16: overall I think \[8 min permanent GPS\] has a at least in my opinion poor impact on the game as it makes it stall out when the gps gets up and essentially functions as a permanent maphack. I think I dislike the effect it has on the gameplay, so I like the idea of a more dynamic one. I also think it's we will get to see more gps usage with this change because it's pretty rare we get to see a gps survive long enough now
* moods - 2021-11-16 And ill chime in on gps.. the feature is kool too not have permenant... but the timer relly shud be low. Like every 2 mins it reveals for 30 secs or sumthing. Not this 4 minute shit. Cuz thats a huge nerf compared too 8 perma. And since chrono not working properly and IC is still super OP allies need that perma gps too have some leverage lategame

Against:

* DVoid - 2021-10-01: i dont think the gps should be changed either. the enemy can try to destroy the tech centre if they dont like being watched. i use soviets so my opinion on this is unbiased and not for my benefit in fact the opposite.
* Pun - 2021-11-02: I don't think it's a great solution tbh, I'd rather just remove gps from the game

### Medium Tanks (back to default)

By increasing the price we were pushing MTs closer to HTs. Reverting the small change to try to keep them distinct.

### Tanya

Add skull icon to make it slightly easier to snipe Tanya.

Created by Darkademic

* upps - 2021-01-12: Tanya is fine in general... A detection help like a hero symbol for everyone ingame in vision range would be helpful too.
* Blackened - 2021-09-07: idk if its been talked about but a commando icon would go a long way with nerfing tanya without actually nerfing her.
* Longely - 2021-09-07: yeah that is a great idea
* dang_shot - 2021-09-09: tanya is still strong i think. i have several games with nerfed tanya winning game for me
* Unano - 2021-09-22: Skull idea sounds interesting but i dont think it goes far enough personally. The problem isnt spotting tanya, its the fact that a t1.5 - early t2 blob cant get near her to even try to kill her before she kills so much. And the fact she can be churned out so easily to go again

Against:

* happy - 2021-09-09: thats one of the two parts that made tanya good, does this blob have tanya in? and can i get a snipe off before she kills me. which was easily achieved before adding an icon to her. but now as soon as you have vision yes tanyas there run ez
* Kaution - 2021-11-16: I dislike the skull.icon. She gets sniped so easy back yaks or bh now

### Airfield ACC 1.0

Add second exit for slight improvement to left/right balance.

### Bug Fixes

Iron Curtain - Fix hit box and selection box.

## 3.0

Initial release.

### Mechanics

* Mechanics now take 16 seconds to capture husks and cost 400 (down from 500),
* Husks are restored with 15% health (down from 25%)

Mechanics were being built after husks appeared and were hardly ever used for repairing damaged tanks on the battlefield. The low risk for restoring husks could cause Allies to snowball. Conversely they were a risky unit to keep in a blob. More data supporting this change is given based on RAGL Season 10 data: https://forum.openra.net/viewtopic.php?p=313241#p313241

### Medium Tank cost 900 (up from 850)

Slight nerf as MTs were performing slightly better than HTs.

### Demo truck health 2800 (down from 5000), speed 75 (down from 85)

Feedback:

* Blackened - 2022-04-17: I also don't know if the demo change is actually a good change but :person_shrugging:. Either way. I'm just not a huge fan of the hp decrease. Speed change was fine.
* Therapist - 2022-08-23: yes reduce the redius of demos. They can trade by blowing up 3 times it's initial blast radius away from itself. and kill off infantry. It's kind of ludicrous to be honest

### Tanya cost 1500 (up from 1200)

Sniping Tanya had a very small impact because she could be rebuilt very quickly.

Feedback:

* happy - 2021-09-07 from what ive played so far she already seems nerfed enough
* .won - 2021-09-07 although i do agree with happy i think tanya is in a pretty good spot. especially in the BI

### Mine health 5000 (down from 10000)

The aim is to make it easier to sweep a minefield.

### MGG has deployable shroud

The MGG generally acted as a reverse GPS - allowing the opponent to track a blob through the fog of war.

### Parabomb rework

They now come from a single badger (down from 3), with health 40000 (up from 30000) and 10 bombs (up from 5)
Each bomb has range 6c0 (up from 3c0), fall speed 50 (up from 40), spread 1000 (up from 768), damage vs none 40 (up from 30) and vs wood 60 (up from 30)

* Pun - 2021-09-13 as for parabombs, I just though it would be better if there was a clear way to dodge them, this change also nerfs map edge performance. The slow bombs weren't cutting it

Feedback:

* Pun - 2021-11-03: we've seen really good parabombs in goat vs kav
* ZxGanon - 2021-11-03: parabombs in kav vs goat looked fine
* dang_shot - 2021-11-03: i like the change a lot
* Duke Bones - 2021-11-03: I don’t mind the new parabo[mb]s but a wider area would be nice even if it’s not as wide as before. Most people don’t line their buildings up in such a neat row and the wider spread could hit more. I’d be fine if it were the same damage but spread out a little wider
* Pinkthoth - 2021-04-17: Parabombs is a free dmg support power that no other faction has, I think the 1 badger change is great.

Against:

* Unano - 2021-11-03: my opinion of the update is its far too easy to dodge
* Blackened - 2022-04-17: It's the parabombs from previous iterations I don't like. They got overnerfed

### Mig health 8000 (down from 10000)

Against:

* Moods - 2021-09-24: Migs already take more babysitting then any unit. Your nerfing health which means you gotta be even more perfect with a unit that already requires perfection for 2000 a pop lol.. its jus gunna result in even less ppl making them... its already an exlusive unit only a few ppl use

### Dog chew time 20 (down from 45), jump 3c0 (up from 2c0)

Small buff to the dog attack, although it's expected they'll still mainly be used for vision.

### SAM missile max range 11c0 (up from 9c0)

Often missiles explode before reaching their target. By increasing the max range then players will have to be more careful not to fly near to SAM sites.

* memers.club - 2021-07-21: The SAM site is crap compared to all other options IMO
* .won - 2021-07-21: I also think currently the SAM is a bit shit, defs the worst of all AA options
* poop - 2021-07-21: i always thought sam sites fukin sucked

Against:

* Pun - 2021-07-21: SAM currently is ridiculously good, it just can't handle MiGs. Like the only reason you dont build them is because flaks are mobile and sams are not

### Iron Curtain footprint is now 2x2 (up from 2x1) and duration is 400 ticks (down from 500)

Previously it was possible to hide a SAM site or missile silo behind the IC. The new footprint prevents this and also matches the Chronosphere.

For:

* goat - 2021-09-22: just here to say that i think the ic change is really good
* i like men - 2021-09-22: I thought the IC nerf was the best change actually hehe. Was not aware some were opposed to it

Against:

* SarahSicaria - 2021-09-21: Not sure why this is being nerfed, the IC is in a perfect spot imo. If the IC really must be nerfed, increasing the recharge time would be better, not decreasing the effect duration
* Major Kusanagi Motoko - 2021-09-21 +1. this suggestion makes more sense. The effect duration is already moderately short, while the cooldown of 2 mins is rather quick.
* Orb - 2021-10-11 The footprints are really important for nostalgia reasons. Like we had a pretty long discussion about changing the adv powerplant footprint in TD. I think you need a strong reason to change the footprint and the stated reasons I don't think justify it enough. I've never had an issue with people "hiding" things behind the IC
* Therapist - 2022-08-25: I think sarah is right about the ic. Lasts 500 ticks, slightly longer recharge time.

### Modified production queue timings (except vehicles): 100, 86, 75, 67, 60, 55, 50 (rather than 100, 85, 75, 65, 60, 55, 50)

### Ranger speed 160 (down from 170), vision 7c0 (down from 8c0)

Included from RATL/S10 balance.

### Radar Dome cost 1500 (down from 1800)

Included from RATL/S10 balance.

### Longbow anti-ground reload delay 34 (up from 30), burst delay 10 (up from 7)

Included from RATL/S10 balance.

### Phase Transport uncloak on unload

This is to fix a bug introduced in the release.



# Historical Balance Versions

## Official release-20210321 Balance

Some of the changes from BAIN 2.0 were included in the release. See https://github.com/OpenRA/OpenRA/pull/18236/files

### Teslacoil vision and range 7c0 (down from 8c0)

### Turret vision and range 6c512 (down from 7c0)

### Light Tank health 26000 (up from 22000) and removed husk

### Medium Tank health 46000 (up from 45000)

Slightly smaller buff than BAIN 2.0.

### Chinook health 14000 (down from 20000)


## RAGL S10 Balance

This was the same as RATL balance, but without the changes to barracks, WF and production queues.


## RATL Balance (Based on release-20200503)

This was BAIN 2.0 but with some changes.

### Ranger speed 160 (down from 170), vision 7c0 (down from 8c0)

### War Factory cost 1825 (down from 2000)

### Barracks cost 600 (up from 500)

### Radar Dome cost 1500 (down from 1800)

### Longbow anti-ground reload delay 34 (up from 30), burst delay 10 (up from 7)

### All production queue timings to 100, 83, 71, 63, 56, 50 (rather than 100, 85, 75, 65, 60, 55, 50 and 100, 75, 60, 50 for WF)


## BAIN 2.0 Balance

Feedback: https://github.com/OpenRA/OpenRA/files/4740507/BAIN_FEEDBACK.pdf

### Teslacoil vision MR 6c0/R 7c0 (down from R 8c0)

### Turret vision MR 5c0/R 6c512 (down from R 7c0)

### Light Tank health 26000 (up from 22000) and removed husk

### MRJ speed 78 (down from 85)

This means the MRJ doesn't rush to the front of a blob.

### Medium Tank health 47000 (up from 45000)

### Chinook health 14000 (down from 20000)
