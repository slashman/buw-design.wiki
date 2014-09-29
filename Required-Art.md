All art contributed to the project is subject to CC by SA license.

## Enemies
For each enemy we need the following 4 frames animations:
* Front, walking towards the player
* Attacking the player
* Taking damage
* Dying

Enemy Size: The frame size for enemies is 64x64, however depending on the enemy size its sprite size may vary as follows.
* Normal: About 48x48
* Big: 64x64

This is the list of enemies, taken from http://wiki.ultimacodex.com/wiki/Ultima_IV_Monster_Data

For each enemy there's a reference image, name, size, attack type and whether it's a flying enemy. Flying enemies are drawn a bit higher and woobling up and down. Swimming enemies are drawn inside bodies of water, so only the upper part of their body is shown.

The reference 16x16 image (obtained from the xu4 project) can be used as basis for the new one. Palette should be limited to 8 colors per sprite (not including black or transparency)

* ![](http://wiki.ultimacodex.com/images/b/bc/XU4-rat_anim.gif) Giant Rat, Normal, Bite
* ![](http://wiki.ultimacodex.com/images/7/76/XU4-bat_anim.gif) Giant Bat, Normal, Bite
* ![](http://wiki.ultimacodex.com/images/a/ac/XU4-spider_anim.gif) Giant Spider, Normal, Bite
* ![](http://wiki.ultimacodex.com/images/2/20/XU4-ghost_anim.gif) Ghost, Normal, Ranged Spell, Flying
* ![](http://wiki.ultimacodex.com/images/0/0b/XU4-slime_anim.gif) Slime, Normal, Bite
* ![](http://wiki.ultimacodex.com/images/5/5f/XU4-troll_anim.gif) Troll, Big, Throws Stones
* ![](http://wiki.ultimacodex.com/images/1/17/XU4-gremlin_anim.gif) Gremlin, Normal, Punch

![](http://wiki.ultimacodex.com/images/thumb/b/ba/Gramlin.gif/168px-Gramlin.gif)
* ![](http://wiki.ultimacodex.com/images/c/c8/XU4-mimic_anim.gif) Mimic, Normal, Bite
* ![](http://wiki.ultimacodex.com/images/3/3c/XU4-reaper_anim.gif) Reaper, Big, Ranged Spell

![](http://wiki.ultimacodex.com/images/thumb/8/81/Reap.gif/168px-Reap.gif)
* ![](http://wiki.ultimacodex.com/images/1/17/XU4-insects_anim.gif) Insects, Normal, Swarm, Flying
* ![](http://wiki.ultimacodex.com/images/6/6b/XU4-gazer_anim.gif) Gazer, Big, Ranged Spell, Flying

![](http://wiki.ultimacodex.com/images/thumb/c/cb/Gaffer.gif/168px-Gaffer.gif)
* ![](http://wiki.ultimacodex.com/images/7/7d/XU4-phantom_anim.gif) Phantom, Normal, Attack with weapon
* ![](http://wiki.ultimacodex.com/images/e/e2/XU4-orc_anim.gif) Orc, Normal, Attack with weapon
* ![](http://wiki.ultimacodex.com/images/1/11/XU4-skeleton_anim.gif) Skeleton, Normal, Attack with weapon
* ![](http://wiki.ultimacodex.com/images/a/ad/XU4-rogue_anim.gif) Rogue, Normal, Attack with weapon
* ![](http://wiki.ultimacodex.com/images/4/47/XU4-python_anim.gif) Python, Normal, Bite
* ![](http://wiki.ultimacodex.com/images/4/4d/XU4-ettin_anim.gif) Ettin, Big, Throws Rocks

![](http://wiki.ultimacodex.com/images/thumb/f/fc/Ettin%282%29.gif/168px-Ettin%282%29.gif)
* ![](http://wiki.ultimacodex.com/images/6/63/XU4-headless_anim.gif) Headless, Normal, Slash
* ![](http://wiki.ultimacodex.com/images/4/43/XU4-cyclops_anim.gif) Cyclops, Big, Throws Rocks
* ![](http://wiki.ultimacodex.com/images/0/07/XU4-wisp_anim.gif) Wisp, Normal, Shine, Flying
* ![](http://wiki.ultimacodex.com/images/4/45/XU4-mage-evil_anim.gif) Mage, Normal, Ranged Spell
* ![](http://wiki.ultimacodex.com/images/7/7c/XU4-liche_anim.gif) Liche, Normal, Ranged Spell
* ![](http://wiki.ultimacodex.com/images/3/30/XU4-lavalizard_anim.gif) Lava Lizard, Normal, Spit Acid

![](http://wiki.ultimacodex.com/images/thumb/5/52/LavaLiz.gif/168px-LavaLiz.gif)
* ![](http://wiki.ultimacodex.com/images/d/d1/XU4-zorn_anim.gif) Zorn, Normal, Bite

![](http://wiki.ultimacodex.com/images/thumb/8/8a/Zorn.gif/168px-Zorn.gif)
* ![](http://wiki.ultimacodex.com/images/6/6c/XU4-daemon_anim.gif) Daemon, Big, Ranged Fire, Flying
* ![](http://wiki.ultimacodex.com/images/9/92/XU4-hydra_anim.gif) Hydra, Big, Ranged Fire
* ![](http://wiki.ultimacodex.com/images/9/91/XU4-dragon_anim.gif) Dragon, Big, Ranged Fire, Flying
* ![](http://wiki.ultimacodex.com/images/8/85/XU4-balron_anim.gif) Balron, Big, Ranged Bolt, Flying

![](http://wiki.ultimacodex.com/images/thumb/9/95/Balrog.gif/168px-Balrog.gif)
* ![](http://wiki.ultimacodex.com/images/1/1a/XU4-nixie_anim.gif) Nixie, Normal, Ranged Spell, Swimming

![](http://wiki.ultimacodex.com/images/thumb/3/39/Nixie.gif/168px-Nixie.gif)
* ![](http://wiki.ultimacodex.com/images/8/80/XU4-squid_anim.gif) Giant Squid, Big, Attack with tentacles, Swimming
* ![](http://wiki.ultimacodex.com/images/2/2d/XU4-serpent_anim.gif) Sea Serpent, Big, Ranged Bolt, Swimming

![](http://wiki.ultimacodex.com/images/thumb/c/c0/Monster-seaserpent.gif/168px-Monster-seaserpent.gif)
* ![](http://wiki.ultimacodex.com/images/b/b4/XU4-seahorse_anim.gif) Seahorse, Normal, Ranged Bolt, Swimming

## Viewport Weapons
This collection refers to mid resolution (Viewport is 208*127) animated textures to be used in the viewport for the weapons. Each weapon type requires an attack animation (It is assumed that the last frame of the attack animation can be used for the stand by image for the weapon)

There are basically 4 weapon types, variations in color and texture can be applied for the upgraded versions.

* Dagger
* Mace
* Axe
* Sword
* Magic Sword
* Mystic Sword

## Projectiles
Items in this collection are textures to be used as projectiles for ranged weapons

* Rock
* Arrow
* Crossbow Bolt
* Energy Bolt
* Magic Axe (Throwing axe)

Projectiles are animated along a 30 degrees path going into the center of the viewport.

## Terrain Textures
* 64x64
* 20 different textures