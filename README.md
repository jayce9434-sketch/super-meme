# Ant Gore

A 3D gore game in the browser. Watch eight bug colonies live their lives, or pull the bugs apart piece by piece: ants, termites, beetles, mosquitoes, fireflies, pillbugs, crickets and spiders. Each one has a skull, brain, spine, ribs, heart, stomach and a venom or blood sac inside.

It runs on WebGL 2 and needs no build step and no libraries. It works on desktop and on phones.

## Run it

Open `index.html` in a browser. It also works straight from GitHub Pages: push these files to a repository, then turn on Pages for the main branch.

The game is three files:

| File | What it is |
| --- | --- |
| `index.html` | Page, layout and menus |
| `game.js` | Renderer, physics, gore, AI and game modes |
| `assets.js` | The eight bug rigs (`.glb`) and the sound effects, embedded as base64 |

## Modes

- **Life**: a life simulator on a big map. Eight species each start with a nest and a queen. You can follow any bug, spawn more bugs, weapons, food and water, and still tear anything apart. Choose from four maps: sandbox, bathtub, cellar and lab, all much bigger than before.
- **Swarm**: waves march on a sugar cube. Beetles and mosquitoes join from the later waves.
- **Geography**: ants, beetles and mosquitoes each have a nest on one big meadow. Colonies gather food, grow, push out their borders, upgrade their jaws, shells and legs, form alliances and go to war. A fallen strawberry in the middle is the richest food on the map. You lead one colony. Win by destroying both other nests, or by holding more than half the meadow for 30 seconds. The minimap shows borders, nests, armies and battles, and you can tap it to jump there. Bugs near the centre of the screen turn into full ragdolls that you can tear apart in the middle of a battle.

## Tools

| Key | Tool | What it does |
| --- | --- | --- |
| 1 | Rip | Drag a part to pull it off. Hold two parts of the same bug to split it, for example the two halves of the head. |
| 2 | Slice | Swipe fast across legs, feelers or necks. |
| 3 | Pin | Pins a part down. A pinned bug will tear itself free. |
| 4 | Crush | Drops a rock, brick or weight. |
| 5 | Flick | Sends a bug flying into a wall. |

Other keys: N, G, H, J, K, U, I, R, Q and E spawn a worker, soldier, queen, beetle, mosquito, pillbug, firefly, termite, cricket or spider. X, V and Z drop a toothpick, razor blade or marble. L switches the lights, F floods or drains the bathtub, O opens the fun options, B bursts a bug, T turns on slow motion, C cleans up and M mutes the sound. In Geography, W A S D move the camera.

## Life

- **Colonies**: ants, termites, beetles, mosquitoes, fireflies, pillbugs, crickets and spiders each have a nest with a queen. Queens stay home and lay eggs when the colony has food. Workers carry food and water home. Soldiers patrol, chase strangers off and fight anything that attacks the colony. If a queen dies, the oldest adult takes over.
- **Life stages**: ants, beetles, mosquitoes and fireflies go from egg to larva to pupa to adult. Termites and crickets hatch as small nymphs and moult twice, leaving their old skins behind. Spiders hatch from an egg sac as spiderlings. Pillbug mothers carry their eggs in a pouch. Adults grow old and die of old age.
- **Names, sexes and feelings**: every bug has a name and is male or female. They feel joy, love, fear, anger, loneliness and grief, and you can see it in how they move and in the icons over their heads. The card shows who a bug is, what it is doing and who its partner is.
- **Friendships and love**: nestmates who spend time together become friends, and close friendships can turn into crushes. Sometimes a bug confesses. A yes makes both of them overjoyed, and the couple can later start a family. A no leaves the bug heartbroken: it mopes on its own, cries and loses its spark until friends come to comfort it. Rarely, a couple is the same sex.
- **Food chain**: every species is Weak, Average, Strong or Apex. Hungry predators hunt weaker bugs or the species they like to eat, and then eat the body piece by piece. Weaker bugs run from predators. Bugs are safe from hunters inside their own nest.
- **Termite empires**: termites dig mud and build towers around their nest, join them with walls, and found a second mound once the first is big enough.
- **Helping each other**: a badly hurt bug goes looking for help instead of running away. Nestmates pull out pins, lick wounds and carry the wounded to their queen, who can even save a bug that is dying.
- **Grief**: bugs mourn friends that die, and losing a partner breaks their heart.
- **Night**: with the lights off, most bugs go home to sleep, while fireflies, crickets, mosquitoes and spiders stay out.

Tap an egg or larva to squash it. Colonies (Y) lists every nest with its queen, young, food and water, and takes you there. Double-click or double-tap the ground, or use W A S D, to look around the map.

## Weapons

Toothpicks, razor blades and marbles lie around the Playground, and more can be spawned from the Spawn menu. Grab one with Rip and swing it into a bug. The point of a toothpick stabs, a razor blade cuts off whatever it hits, and a marble thrown hard enough smashes a head or an abdomen. A weapon only does damage while it is moving.

## The bugs

- **Termite**: builds towers. Termite queens have a huge swollen abdomen.
- **Cricket**: jumps with its big back legs.
- **Spider**: eight legs, fangs whose bite paralyses, and the top of the food chain.

- **Pillbug**: armoured and slow, with seven pairs of legs. When it is scared, hurt, grabbed or something comes for it, it rolls up into a ball. Bites barely get through a rolled-up pillbug, and attackers lose interest.
- **Firefly**: its lantern flashes every few seconds, and nearby fireflies fall into step with each other. Each flash lights up the ground around it. Rip the lantern off and it keeps glowing for a while.
- **Mosquito**: now drinks until its abdomen is swollen and red. When it is full, it flies off to digest. With no victim around, it drinks from blood puddles. Pop a full one and the blood sprays everywhere.

## Lights, hunger and the flood

- **Lights**: turn the lights off and you get a torch that follows the camera. Pitch black leaves only the fireflies to see by.
- **Hunger and thirst**: every bug in the Playground gets hungry and thirsty. Crumbs, berries, leaves, water drops and bottle caps of water are spread around the map. Bugs go and eat and drink by themselves, and they starve or die of thirst if there is nothing left.
- **Flooding the bathtub**: on the bathtub map, the Flood button turns on the tap. Bugs can't swim: they sink, hold their breath for a few seconds and drown. A sponge, a bar of soap and a stone stick up out of the water as islands, and bugs run for them when the water rises. Blood clouds the water red. Drain empties the tub.

## Fun options

Lights, gravity (normal, low, moon), new bug size (small up to giant), blood amount (up to insane), fights on or off, hunger and thirst on or off, and bugs that explode when they die. There are also quick buttons: battle royale, firefly night, rain weapons, drop food and water, giant brawl and flood the tub.

## Gore

- Pull a head off a living ant and the spine comes out with it, one vertebra at a time, ribs and all.
- Cut or crush the neck and the head comes off clean.
- Organs only show once a bug is opened up. You can grab them and tear them out. A torn-out heart keeps beating for a while.
- Bugs die easily, but not right away. They walk headless, crawl on stumps and bleed out. Fresh stumps spurt in time with the heartbeat.
- Shells crack around wounds before they give way. Torn bodies spill fat and silvery breathing tubes along with the guts.
- Pins can come back out. Drag a pin head up with Rip or Pin, and the wound opens up behind it.

## Fights between species

Bugs never fight their own kind. In Life, fights come from the food chain and from defending the nest. Battle royale in the fun options makes every species fight on sight for a while. Pillbugs never start a fight and roll up instead. Fights can be turned off in the fun options. A bite tears at the nearest leg, feeler or jaw until it comes off, or opens a wound in the body. Ants call their nestmates and mob big enemies. Mosquitoes land on a victim to drink, and the victim's nestmates pull them down.

## Rescue and healing

Every species looks after its own kind. Pinned nestmates get the pins pulled out, flip over ants stuck on their backs and lick wounds to slow the bleeding. Ants carry badly hurt nestmates to the queen, who closes their wounds and gets them walking again. Beetles and mosquitoes have no queen, so a nestmate stays and nurses the injured one back to health. Small wounds also clot and scab over by themselves. Lost legs and other missing parts never grow back.

## Credits

The bug rigs and sound effects are the uploaded assets, embedded without changes.
