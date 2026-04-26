# 🎮 Cheat Sheet Minecraft (Java Edition)

Aide-mémoire complet pour survivre, construire et dominer dans Minecraft.
Compatible Java Edition 1.20+.

---

## 📜 Commandes essentielles

> Active les cheats à la création du monde, ou via LAN ouvert (`Esc → Ouvrir au LAN`).

| Commande | Effet |
|---|---|
| `/gamemode creative` | Mode créatif (vol, ressources illimitées) |
| `/gamemode survival` | Mode survie |
| `/gamemode spectator` | Mode spectateur (traverse les blocs) |
| `/gamemode adventure` | Mode aventure (pas de casse de blocs) |
| `/give @s minecraft:diamond 64` | Te donne 64 diamants |
| `/tp <x> <y> <z>` | Téléportation à une position |
| `/tp @s @p` | Te téléporte vers le joueur le plus proche |
| `/time set day` / `night` / `noon` | Change l'heure |
| `/weather clear` / `rain` / `thunder` | Change la météo |
| `/difficulty peaceful` | Pas de monstres |
| `/effect give @s night_vision 99999 1 true` | Vision nocturne perma |
| `/setblock <x> <y> <z> <block>` | Pose un bloc précis |
| `/fill <x1 y1 z1> <x2 y2 z2> <block>` | Remplit une zone |
| `/locate structure minecraft:village` | Trouve un village |
| `/seed` | Affiche la seed du monde |
| `/keepInventory true` | Garde l'inventaire à la mort (via `/gamerule`) |
| `/gamerule doDaylightCycle false` | Bloque le cycle jour/nuit |
| `/summon minecraft:wither ~ ~ ~` | Invoque un mob |
| `/xp add @s 30 levels` | Ajoute 30 niveaux d'XP |

**Sélecteurs** : `@s` (soi), `@p` (plus proche), `@a` (tous), `@e` (toutes les entités), `@r` (aléatoire).

---

## ⛏️ Premier jour de survie (checklist)

1. **Bois** → 4 bûches → 4 planches → établi
2. **Outils bois** : épée + pioche + hache
3. **Pierre** : 8 cobble → outils pierre
4. **Charbon** + bois → torches (4 torches par charbon)
5. **Nourriture** : tuer cochon/vache/poulet, ou trouver des baies
6. **Abri avant la nuit** (jour = ~10 min IRL)
7. **Lit** : 3 laine + 3 planches → saute la nuit

---

## 🛠️ Recettes incontournables

```
Établi (4 planches)        Four (8 cobble)         Coffre (8 planches)
[P][P]                     [C][C][C]               [W][W][W]
[P][P]                     [C][ ][C]               [W][ ][W]
                           [C][C][C]               [W][W][W]
```

| Objet | Recette |
|---|---|
| **Torche** | 1 charbon + 1 bâton |
| **Bâton** | 2 planches verticales |
| **Pioche** | 3 matériau en haut + 2 bâtons |
| **Épée** | 2 matériau + 1 bâton |
| **Pelle** | 1 matériau + 2 bâtons |
| **Hache** | 3 matériau (L) + 2 bâtons |
| **Lit** | 3 laine + 3 planches |
| **Échelle** | 7 bâtons (forme H) |
| **Seau** | 3 lingots fer (V) |
| **Boussole** | 4 fer + 1 redstone |
| **Carte** | 8 papier + 1 boussole |
| **Enclume** | 3 blocs fer + 4 lingots fer |
| **Table d'enchantement** | 4 obsi + 2 diamants + 1 livre |
| **Bibliothèque** | 6 planches + 3 livres |
| **Hopper** | 5 fer + 1 coffre |
| **Beacon** | 3 verre + 1 étoile du Wither + 3 obsi |

---

## ⚒️ Tiers d'outils (durabilité / vitesse)

| Matériau | Durabilité pioche | Vitesse | Notes |
|---|---|---|---|
| Bois | 59 | x2 | Casse pierre lentement |
| Pierre | 131 | x4 | Minimum pour fer |
| Fer | 250 | x6 | Minimum pour diamant/redstone |
| Or | 32 | x12 | Très fragile, mais rapide + enchantements |
| Diamant | 1561 | x8 | Minimum pour obsidienne/ancient debris |
| Netherite | 2031 | x9 | Flotte dans la lave, +knockback resist |

---

## 🎯 Niveaux Y (où miner)

| Y | Quoi |
|---|---|
| **Y=320** | Plafond du monde (nouveau) |
| **Y=64** | Niveau de la mer |
| **Y=15** | Diamant rare |
| **Y=-16** | Diamant **fréquent** ⭐ |
| **Y=-58 à -63** | Pic de spawn diamant |
| **Y=-64** | Bedrock (fond) |
| **Y=8 à 22 (Nether)** | Ancient debris (Netherite) |

**Strip mining** : creuse à Y=-58, tunnels parallèles espacés de 3 blocs.

---

## 🧪 Brassage de potions

**Setup** : Alambic + blaze powder (carburant) + bouteilles d'eau.

### Base
- **Potion étrange** = bouteille d'eau + verrue du Nether

### Effets (à partir de potion étrange)
| Potion | Ingrédient |
|---|---|
| Soin | Melon scintillant |
| Force | Poudre de blaze |
| Vitesse | Sucre |
| Saut | Patte de lapin |
| Vision nocturne | Carotte dorée |
| Respiration aquatique | Poisson-globe |
| Régénération | Larme de Ghast |
| Résistance au feu | Crème de magma |
| Lenteur (jet) | Œil de cyclope fermenté |
| Poison | Œil d'araignée |
| Faiblesse | Œil de cyclope fermenté |

### Modificateurs
- **Redstone** → durée x2
- **Glowstone** → puissance II (mais durée réduite)
- **Poudre à canon** → potion **lançable** (splash)
- **Plumage** → potion **persistante** (lingering, nuage)

---

## ✨ Enchantements clés

### Outils
- **Fortune III** (pioche) : x4 drops sur diamants/émeraudes/redstone
- **Toucher de soie** : récolte le bloc tel quel (verre, ruche...)
- **Efficacité V** : casse super vite
- **Solidité III** : +durabilité

### Armes
- **Tranchant V** : +3 dégâts (mobs normaux)
- **Châtiment V** : +12.5 dégâts vs morts-vivants
- **Fléau des arthropodes V** : vs araignées
- **Pillage III** (épée) : +3 drops mobs
- **Aspect du feu II** : enflamme

### Armure
- **Protection IV** sur les 4 pièces = ~64% reduction
- **Réflexion III** (épines) : renvoie dégâts
- **Marche aquatique III** : creuse l'eau autour
- **Marche du givre II** (bottes) : gèle l'eau
- **Pieds légers III** (bottes) : pas de chute
- **Respiration III** (casque) : tient sous l'eau
- **Affinité aquatique** : mine vite sous l'eau

### Arc
- **Puissance V** : +3 dégâts par flèche
- **Infinité** : flèches infinies (1 suffit)
- **Multishot** (arbalète) : 3 flèches
- **Perforation IV** (arbalète) : traverse mobs

---

## 👹 Mobs : PV, dégâts & XP

| Mob | PV | Dégâts | XP |
|---|---|---|---|
| Zombie | 20 | 3 | 5 |
| Squelette | 20 | flèches | 5 |
| Creeper | 20 | explosion | 5 |
| Araignée | 16 | 2 | 5 |
| Enderman | 40 | 7 | 5 |
| Blaze | 20 | 6 | 10 |
| Wither Skeleton | 20 | 8 | 5 |
| Piglin | 16 | 8 | 5 |
| Ghast | 10 | boules de feu | 5 |
| Witch | 26 | potions | 5 |
| Iron Golem | 100 | 21 | 0 |
| **Ender Dragon** | 200 | 10 | 12000 |
| **Wither** | 300 | 8 | 50 |
| **Warden** | 500 | 30 | 5 |

---

## 🐉 L'End (Ender Dragon)

1. **12 yeux d'Ender** (ender pearl + blaze powder) → trouver le portail
2. Forteresse souterraine → portail de l'End
3. Détruire les **cristaux** (arc) sur les piliers obsidienne
4. Frapper la tête quand elle se pose au portail
5. Drop : 12 000 XP + portail de retour + œuf
6. Portails secondaires → **city End** → elytra + shulker

**Tips** : lit dans le Nether ❌ — mais **lits explosifs** = combo dégâts dragon ⭐

---

## 🔥 Le Nether (essentiel)

- **Portail** : 10 obsidienne (4×5 sans coins) + briquet
- **Lave casque** : casque de Netherite + Resist Feu = très solide
- **Carte ne fonctionne pas** correctement (tourne)
- **Boussole/horloge** ne fonctionnent pas
- **Lit explose** ☠️
- **Ratio 1:8** : 1 bloc Nether = 8 blocs Overworld (pour les transports)
- **Piglins attaquent** sauf si tu portes 1+ pièce d'or
- **Wither** : 4 sable d'âme (T) + 3 têtes de wither skelette

---

## 🟥 Redstone : bases

| Composant | Tick (s) |
|---|---|
| Repeater (par défaut) | 0.1 s (1 tick) |
| Repeater max | 0.4 s (4 ticks) |
| Comparator | détecte / soustrait |
| Observer | détecte changement bloc |
| Hopper transfert | 0.4 s (8 ticks) |
| Piston extension | 0.15 s (3 ticks) |

**Portée du fil** : 15 blocs avant de s'éteindre (utiliser un repeater pour reboost).

### Portes logiques rapides
- **NOT** : levier → torche redstone
- **AND** : 2 inputs → 2 torches → 1 torche finale
- **OR** : 2 inputs convergents sur même fil
- **XOR** : 2 inputs → comparator side / repeater back

---

## 🌾 Fermes essentielles

| Ferme | Rendement |
|---|---|
| Blé/carotte/patate auto | nourriture infinie |
| Canne à sucre (observer + piston) | papier/livres |
| Fer (golem/villageois) | fer infini |
| XP (mob spawner / raid) | enchantements |
| Bambou | combustible four |
| Kelp | nourriture ou os via composteur |

---

## 🏹 Combat — combos clés

- **Crit** = sauter + frapper en chute (+50% dégâts)
- **Cooldown** : attends que la jauge soit pleine (1.9+)
- **Bouclier** : clic-droit, bloque flèches & mêlée
- **Strafe** : tourner autour du mob en frappant
- **Pearl-stack** : ender pearl + lit/respawn = checkpoint rapide
- **Totem d'immortalité** : main secondaire = 2nde vie

---

## 🎁 Trading villageois utile

| Métier | Trade clé |
|---|---|
| Bibliothécaire | livres enchantés (Mending, Unbreaking III...) |
| Fermier | émeraudes ↔ légumes, gâteau, pomme dorée |
| Forgeron armes | diamants → émeraudes, épée diamant enchantée |
| Forgeron outils | pioche diamant enchantée |
| Forgeron armure | armure diamant enchantée |
| Cartographe | cartes au trésor (forêt manoir, monument océan) |
| Clerc | lapis, redstone, ender pearls, glowstone |

**Mending** (réparation) > tout. Cherche un bibliothécaire et reroll en cassant son lutrin jusqu'à l'avoir à 1 émeraude.

---

## 🧱 Astuces de speedrun / efficacité

- **F3** : debug screen (coords, biome, fps)
- **F3+B** : hitboxes
- **F3+G** : limites de chunks
- **F3+N** : toggle créatif/spectateur (cheats on)
- **F3+T** : reload textures
- **Tab** : ping / liste joueurs
- **F1** : cacher HUD (screenshots)
- **F2** : screenshot
- **F5** : 3e personne
- **Ctrl + clic molette** (créatif) : copie le bloc avec NBT

---

## 🌍 Coordonnées utiles à noter

```
Spawn         : 0, ~, 0
Base          : ___, ___, ___
Portail Nether: ___, ___, ___
Village       : ___, ___, ___
Forteresse    : ___, ___, ___ (Nether → blaze)
Stronghold    : ___, ___, ___ (yeux d'Ender)
Fortress      : ___, ___, ___
End portal    : ___, ___, ___
```

---

## 🔗 Pour aller plus loin

- Wiki officiel : https://minecraft.wiki
- Recettes complètes : crafting in-game (livre `📕`)
- Mods utiles : JEI / REI (recettes), Sodium (perfs), Iris (shaders)

Bon mining ⛏️
