# LOWLIGHT — SQUADRON: Mission Mars

Shoot'em up spatial 3D arcade autonome, en un seul `index.html` WebGL, sans asset externe : six mondes, une ceinture d'astéroïdes, une station orbitale, un méga-boss final et un escadron ami, **NOVA, ORION et VEGA**.

- **Version stable : V3.12 — menu pause plein écran (V3.11), bombe nova 3 s et tonneau net**, fusionnée dans `main` le 28 décembre 2026 (PR n°17).
- **Jouer / tester :** ouvrir `index.html` dans un navigateur récent avec WebGL. Le lien de test en mobilité de la branche en cours est épinglé sur le SHA exact dans la PR ; fermer l'ancien onglet avant de tester pour éviter le cache.
- **GitHub Pages :** activé côté réglages, adresse `https://fff3347.github.io/SQUADRON-Mission-Mars/` (production = `main`). Pour tester une branche, utiliser le lien épinglé sur le SHA exact dans la PR, jamais l'adresse de production.

## Version 3.13 — soutien PayPal (en test, non fusionnée)

- Bouton discret **♥ Soutenir via PayPal** dans l'onglet **Sortie** du menu pause, avec la mention « Facultatif. Le jeu reste gratuit. » Lien ouvert dans un nouvel onglet. Aucun impact sur le gameplay.
- Badge **V3.13 · SOUTIEN PAYPAL**. Aucune fusion sans validation de Fred en mobilité.

## Version 3.12 — bombe 3 s + tonneau net (fusionnée)

- **Bombe nova en projectile** : lancée devant le vaisseau, elle file loin (environ 90 unités en 3 s, traînée et clignotement en fin de course) et n'explose qu'au bout de **3 s**, au point d'arrivée — fini l'explosion instantanée à courte portée. Dégâts de zone inchangés, centrés sur la détonation.
- **Tonneaux revus** : rotation complète 360° monotone et lissée, échelle du vaisseau constante. La bulle d'invulnérabilité qui entourait le vaisseau pendant le tonneau (l'effet « gonflement ») ne s'affiche plus pendant la manœuvre ; l'invulnérabilité, elle, est conservée.
- Mentions « En mobilité » / « Tactile » dans l'interface. Badge **V3.12 · BOMBE 3S + TONNEAU NET**. Aucune fusion sans validation de Fred en mobilité.

## Version 3.11 — menu pause plein écran (fusionnée dans V3.12)

- Pause plein écran sur scène figée (le temps de jeu, la distance et la qualité adaptative s’arrêtent tant que le menu est ouvert), voile flouté laissant voir la scène derrière.
- Quatre onglets : **Mission** (bouclier, bombes, score, cibles, temps, boost, état NOVA / ORION / VEGA avec rôles), **Contrôles** (clavier, manette, tactile), **Réglages** (volumes musique/effets, qualité graphique, commandes manette/tactile, son global — enregistrés sur l’appareil, appliqués immédiatement), **Sortie** (recommencer la mission en cours, retour accueil).
- Barre d’actions toujours visible en bas, **REPRENDRE** mis en avant. Ouverture/fermeture : bouton tactile Ⅱ, P, Échap ou Start manette ; LB/RB ou ←/→ changent d’onglet en pause, A/B reprennent.
- Recommencer repart du début de la mission en cours avec le score du début de mission (avant : repartait de Mars). Qualité manuelle désormais respectée (l’adaptation automatique ne l’écrase plus). Badge **V3.11 · MENU PAUSE** visible en bas à gauche pendant le test.
- Aucune fusion sans validation de Fred en mobilité.

## Version 3.9 — rôles escadron + mondes seed (fusionnée dans V3.10)

- **NOVA · PORTEUR** : nacelle cargo visible sous le vaisseau, largue un power-up devant le joueur toutes les ~18 s (réparation si bouclier faible, sinon boost/tir triple en alternance), annonce radio.
- **ORION · SOUTIEN** : feu de suppression plus rapide, priorité tourelles et renforts, marqueur vert au-dessus de sa cible.
- **VEGA · RÉPARATEUR** : se rapproche quand le bouclier passe sous 70 %, faisceau de réparation vert, +2,2 bouclier/s, annonce radio. Rôles affichés au menu et dans les pastilles HUD.
- **Surfaces des mondes par seed** (idée MapSynth du vivier, recréée) : un preset + une seed par monde, couleurs des tuiles de terrain variées de façon déterministe — strates de rouille Mars, failles Europa, régolithe Lune, dunes Titan, soufre Io, glace Encelade, roche Orbite. Zéro mémoire texture en plus, identité des mondes conservée.
- **Feux d'artifice de victoire** (idée Amsterdam du vivier) pendant l'orbite 360°, désactivés si « Réduire les flashs ».
- Vitesses V3.8, explosions V3.6, tourelles destructibles, clipping réduit, musique par monde et contrôles deux pouces inchangés. Badge **V3.10 · BOMBE X + TONNEAUX GÂCHETTES** au menu.

## Version 3.8 — déplacement encore plus vif (fusionnée)

- **Vitesse latérale encore +25 % et verticale +10 % depuis la V3.7** à la demande de Fred, sur tous les niveaux : coefficients d'accélération latérale 24 → 30 (niveaux planétaires) et 19,5 → 24,375 (niveau spatial), verticale 16,9 → 18,59 et 14,3 → 15,73. L'amortissement est inchangé, donc la vitesse de croisière latérale/verticale et la réactivité augmentent exactement dans ces proportions depuis la V3.7, sans changer le temps de réponse du manche.
- Bornes du couloir, inclinaisons (roll/pitch/yaw), explosions V3.6, clipping/tourelles V3.5, orbite V3.4 et identité des mondes V3.3 inchangés.
- Marqueur **V3.8 · VITESSE ENCORE +25/+10** visible au menu et dans le HUD, validation iPhone avant merge. Fusion seulement après V3.6 (PR n°13) puis V3.7 (PR n°14).

## Version 3.7 — déplacement plus vif (en cours, PR brouillon empilée sur V3.6)

- **Vitesse latérale +50 % et verticale +30 %** à la demande de Fred, sur tous les niveaux : coefficients d'accélération latérale 16 → 24 (niveaux planétaires) et 13 → 19,5 (niveau spatial), verticale 13 → 16,9 et 11 → 14,3. L'amortissement est inchangé, donc la vitesse de croisière latérale/verticale et la réactivité augmentent exactement dans ces proportions, sans changer le temps de réponse du manche.
- Bornes du couloir, inclinaisons (roll/pitch/yaw), explosions V3.6, clipping/tourelles V3.5, orbite V3.4 et identité des mondes V3.3 inchangés.
- Marqueur **V3.7 · VITESSE +50/+30** visible au menu et dans le HUD, validation iPhone avant merge. Fusion seulement après la V3.6 (PR n°13).

## Version 3.6 — explosions lisibles, traînées de missiles (en cours, PR brouillon depuis main)

- **Retour visuel de destruction enfin lisible, style 32 bits léger :** chaque explosion combine un flash blanc-orange bref, des étincelles émissives qui refroidissent au rouge sombre, des éclats métalliques qui culbutent sous gravité, une fumée courte qui monte, grossit et se fond dans le brouillard du monde, et — pour les vraies destructions (ennemis, tourelles, modules et boss) — un anneau de choc face caméra qui s'étend en s'affinant. Le boss et le méga-boss ont une explosion renforcée multi-flash qui survit dans l'orbite de victoire au lieu d'être effacée au passage en victoire.
- **Traînées de missiles :** les missiles à tête chercheuse des boss laissent une traînée alternée flamme/fumée émise à cadence fixe derrière le missile, avec ailettes rouges et nez lumineux pour les repérer plus tôt.
- **Système maison plutôt que three.quarks** (idée du vivier sources, licence MIT) : coût GPU iPhone non mesuré et rendu WebGL maison en une passe sans alpha ; le système procédural original est plafonné (320 particules, 10 anneaux, fumée/traînées anciennes abandonnées en premier, octaèdres plats de 8 triangles) pour ne pas inonder une frame lors de la mort d'un boss. Aucun asset externe copié.
- Marqueur **V3.6 · EXPLOSIONS** visible au menu et dans le HUD, validation iPhone avant merge.

## Version 3.5 — clipping réduit, tourelles destructibles (en cours, PR brouillon empilée sur V3.4)

- **Tourelles enfin destructibles par le joueur :** au sol, leur centre était à y=-3,15 avec un haut de hitbox à y=-2,03, alors que le tir le plus bas du joueur vole à y=-1,47 — intouchables, seuls les ailiers pouvaient les endommager. Elles sont maintenant montées sur un piédestal enterré, tête dans la ligne de tir (centre y=-1,95), hitbox verticale élargie, collision des tirs balayée (plus de traversée entre deux images à bas FPS), flash d'impact, fumée et tête noircie quand elles sont endommagées, explosion renforcée à la destruction. Les modules-tourelles des boss laissent une souche calcinée au lieu de disparaître dans la coque.
- **Clipping réduit :** plage de profondeur resserrée (near 1,35 / far 260 au lieu de 1,5 / ~2400, la scène ne dépasse pas ~237 unités) pour supprimer le z-fighting des surfaces proches ; fondu brouillard de la tuile de terrain de premier plan qui disparaissait d'un coup en traversant la caméra ; tablier de sol abaissé de 5 cm sous la surface des tuiles (plus de bande coplanaire scintillante en bas d'écran) ; ennemis, tirs ennemis et power-ups retirés juste derrière le joueur au lieu d'être tranchés par le plan caméra ; soulèvement doux du joueur et des ailiers au-dessus du terrain échantillonné pour ne plus traverser les parois du canyon en vol bas latéral.
- Marqueur **V3.5 · CLIPPING RÉDUIT · TOURELLES DESTRUCTIBLES** visible au menu et dans le HUD, validation iPhone avant merge. Fusion seulement après V3.3 puis V3.4.

## Version 3.4 — orbite de victoire 360° sans mur (en cours, PR brouillon empilée sur V3.3)

- **Cause corrigée :** l'orbite de fin de mission (rayon 11) traversait les parois du canyon/tranchée et le terrain derrière l'escadron était absent, d'où un mur dans le dos à l'arrivée.
- **Correctif :** rayon resserré dans le couloir de vol (9 → 8,6) avec élévation progressive, parois proches retirées pendant l'orbite (sol et horizon lointain conservés), sol prolongé derrière l'escadron, triangles derrière la caméra virtuelle éliminés, formation de victoire resserrée dans le plan du joueur.
- Marqueur **V3.4 · ORBITE 360 CORRIGÉE** visible au menu et dans le HUD, validation iPhone avant merge. Fusion seulement après V3.3.

## Version 3.0 — ailiers qui tirent, escadron pendant les boss (en cours, PR brouillon)

- **NOVA, ORION et VEGA combattent vraiment :** ils restent en couverture rapprochée pendant toute la mission au lieu de se disperser, choisissent des cibles scriptées et proches, tourelles et chasseurs d'abord, et tirent des traçantes distinctes, cyan, vertes et orange.
- **Équilibrage anti-vol de partie :** un tir d'ailier toutes les ~0,7 s par vaisseau, dégâts réduits, score réduit à 35 % sur leurs destructions, aucun multiplicateur de combo gagné par eux et aucun power-up généré par leurs kills. Le joueur reste l'arme principale.
- **Escadron pendant les boss et le méga-boss :** formation de tir élargie, modules destructibles répartis entre les ailiers, puis point faible, appels radio dédiés, esquives latérales face aux tirs entrants, aucune collision avec le joueur.
- **Perte d'ailier scénarisée, légère :** en phase 2 d'un boss classique, un ailier décroche en fumant environ 11 s puis revient en formation ; en phase 3 du méga-boss, VEGA décroche jusqu'à la victoire. Aucune perte en mode enfant, retour de tout l'escadron en formation de victoire.
- **HUD escadron :** pastilles NOVA / ORION / VEGA en bas à gauche, ailier décroché barré et grisé.
- Marqueur **V3.3** visible au menu et dans le HUD, validation iPhone avant merge.


## Version 2.9 — ponts ancrés, textures suivant la structure, musique actuelle

- **Ponts et arches ancrés :** piliers enterrés sous le terrain échantillonné autour de leur emprise, semelles enterrées, poutre qui monte avec les parois du canyon et arche supprimée quand les parois sont trop hautes. L'arche sans piliers de l'avant-poste a disparu. Aiguilles rocheuses, antennes, plateformes, épaves et cristaux sont aussi posés sur le terrain échantillonné.
- **Textures suivant la structure 3D :** projection triplanaire en coordonnées monde réelles (x, hauteur, progression de mission) pour le terrain et les structures, échelle cohérente par matériau, plus aucun glissement lié au défilement ni retournement d'orientation sur les pentes. UV attachées aux objets pour vaisseaux et boss, fondu vers les UV pendant la rotation de victoire. Atlas procédural léger conservé, qualité adaptative conservée.
- **Musique encore plus moderne :** 808 saturées syncopées avec glissandos, basse reese désaccordée, kick punchy, caisse claire doublée d'un clap, charley en doubles-croches avec ouvertures en contretemps et rolls trap, sidechain plus profond et rapide, lead supersaw, arpèges gatés, silence pré-drop et montée de caisse claire avant le drop, tempos relevés. Identité héroïque conservée, aucun asset externe.
- Marqueur **V2.9** visible au menu et dans le HUD, validation iPhone avant merge.

## Version 2.8 — musique modernisée

- Production moderne, identité héroïque escadron conservée : sidechain léger sous le kick, basse synthé punchy avec sub et filtre d'attaque, drums trap et breakbeat dosés (rolls de charley, ghost notes, kick syncopé), arpèges synthwave en doubles-croches à haute intensité.
- Pads larges enrichis en 7e et 9e, réverbération générée en code, écho pointé synchronisé au tempo, lead expressif avec vibrato et glissando en début de phrase, accords plaqués en contretemps.
- Montées (risers) en fin de phrase, impacts et drops au début des phrases boss, couches dynamiques selon l'intensité, limiteur renforcé pour iPhone. Aucun asset externe, touche M et bouton SON du menu conservés, bandeau TEST / SON retiré en V3.3.
- Marqueur **V2.8** visible au menu et dans le HUD, validation iPhone avant merge.

## Version 2.7 — finition production console

- Logo studio fictif original **LOWLIGHT WORKS**, letterbox cinématique, titres de chapitre, transitions en fondu, portraits radio colorés pour NOVA, ORION et VEGA, bips radio synthétisés, traînées de réacteur, lens flare discret et vibrations haptiques si l'appareil les propose.
- Sauvegarde locale de la progression, reprise de campagne, médailles et rangs S/A/B/C, écran de résultats, galerie des boss vaincus, mode Arcade score ×2, tutoriel intégré et options qualité/accessibilité persistantes.
- Aucune marque, aucun logo et aucun asset PlayStation ou Star Fox copiés : identité, noms et visuels originaux, tout généré en code.
- Marqueur **V2.7** visible au menu et dans le HUD.

## Version 2.6 — accueil, boss variés, niveau spatial et méga-boss

- **Accueil élaboré :** titre animé, planète, étoiles, escadron en formation, briefing Mars, présentation de NOVA, ORION et VEGA, menu Jouer / Reprise rapide / Carte galactique / Mode enfant / Son / Crédits. Introduction scénarisée d'environ 12 secondes, appels radio, passage en un tap, animations réduites si le système le demande.
- **Boss distincts, phases 66 % et 33 %, point faible exposé, barre segmentée :** Mars tourelles destructibles puis cœur ; Europa noyau de glace qui se fissure et invoque des drones ; Lune anneau rotatif et tirs radiaux avec brèche ; Titan cônes lance-missiles à tête chercheuse lente ; Io trois modules orbitaux destructibles ; Encelade geysers télégraphiés qui masquent et repoussent.
- **Niveau spatial original :** après Encelade, ceinture d'astéroïdes destructibles en gravité nulle, planète en fond, puis approche progressive guidée par balises cyan et tranchée d'une station orbitale géante, tourelles et cœur de station. La transition ceinture d'astéroïdes → tranchée est étalée et fondue (parois qui convergent, astéroïdes qui s'écartent, caméra, brouillard et musique qui glissent), sans apparition brusque. Aucun asset ni design copié d'une franchise existante. Accès rapide depuis l'accueil : **TEST : NIVEAU ESPACE**.
- **Méga-boss final :** introduction théâtrale, alerte, obscurcissement, musique coupée puis montée, escadron radio, silhouette immense, nom affiché, quatre modules destructibles, attaques radiales, murs de tirs avec brèche, missiles lents, renforts, point faible et fanfare de victoire. Accès rapide : **TEST : BOSS FINAL**.
- Marqueur **V2.6** visible au menu et dans le HUD. Mode enfant conservé, validation iPhone avant merge.

## Version 2.2 — textures 32 bits légères

- Atlas procédural unique 512×256 généré en canvas au démarrage, environ 0,7 Mo avec mipmaps : roche stratifiée, sable, glace fissurée, métal, panneaux de coque, technologie sombre et cristal. Aucun asset externe.
- Normales par face, éclairage directionnel et hémisphérique, spéculaire Phong léger, relief simulé par le canal alpha de l'atlas, rim light cartoon, brouillard exponentiel, étalonnage et vignettage.
- Qualité adaptative selon le FPS mesuré : DPR 1,75 / 1,35 / 1,05 et détail shader réduit si nécessaire, pour garder la légèreté sur iPhone.

## Version 2.1 — musique dynamique enrichie

- Le style synthétique héroïque d'origine est conservé, mais la boucle de 16 notes devient une partition adaptative de 4 mesures : progression i–VI–III–VII, pad harmonique, basse suivant les accords, arpèges et batterie synthétisée (kick, caisse claire, charley).
- Chaque monde a sa tonalité, son tempo et son timbre : Mars ré mineur, Europa mi mineur cristallin, Lune do mineur dépouillé, Titan fa mineur chaud, Io sol mineur plus agressif, Encelade la mineur lumineux.
- L'intensité monte progressivement avec les zones, la pression ennemie, le combo, le boost et le boss, sans changement brutal de tempo. Signal d'alerte boss, fanfare d'escadron pendant la victoire 360°, écho généré en code et limiteur de bus pour éviter la saturation sur iPhone.
- Aucun asset audio externe, aucune licence tierce : tout est synthétisé en WebAudio après interaction, touche M et bouton SON du menu conservés, bandeau TEST / SON retiré en V3.3.
- Marqueur **V2.1** visible au menu et dans le HUD.

## Version 2.0 — lots 0+1 : debug visuel et consistance

- **Lot 0, debug visuel :** caméra clampée au couloir du canyon, plus aucune géométrie dessinée derrière le joueur (z > 8), plan proche relevé, LOD sans saut, tourelles posées au sol, victoire 360° recentrée avec fondu du terrain et easing.
- **Lot 1, consistance :** missions de 2 min 30 avant boss, spawn scénarisé en formations et vagues (lignes, V, colonnes, croix, tourelles, champs d'astéroïdes/cristaux, convois), mini-événements par zone, power-ups réparation / tir triple / boost, multiplicateur de score ×1 à ×5, difficulté graduée par monde. Le boost accélère le défilement sans raccourcir le minuteur de mission. Mode enfant conservé.
- **Escadron ami (inspiration Star Fox) :** NOVA, ORION et VEGA décollent en formation au début de chaque mission, appels radio courts, dispersion après environ 11 s, retour en formation de victoire pendant la rotation 360°. Vaisseaux non hostiles, aucun tir possible sur eux, couleurs distinctes.
- Marqueur **V2.0** visible au menu et dans le HUD.

## Version 1.7 — boost hyperespace

- **Accélération du gameplay :** le boost multiplie la vitesse de simulation par 2,25 (défilement, ennemis, tirs, boss et animations).
- **Effet hyperespace :** surimpression animée et traînées cyan en 3D qui traversent le champ de vision.
- **Réacteurs et commandes conservés :** clavier, manette et joystick tactile utilisent toujours la même commande de boost.
- La jauge se vide à son rythme habituel, indépendamment de l'accélération du jeu.

Prototype autonome de **shoot'em up spatial 3D arcade**, dans un canyon martien.

## Jouer

Ouvrir `index.html` dans un navigateur récent avec WebGL activé. Aucun serveur ou téléchargement de ressources externes n'est requis.

### Commandes

| Touche | Action |
|---|---|
| Flèches / WASD | Piloter |
| Espace | Laser |
| Maj | Boost |
| P | Pause |
| M | Son |
| Échap | Menu |

Campagne : Mars, Europa, Lune, Titan, Io, Encelade, niveau spatial ceinture d'astéroïdes puis station orbitale, et méga-boss final LE DÉVOREUR D'ORBITE. Boss distincts par monde avec phases et point faible, power-ups, multiplicateur de score, mode enfant invulnérable, mode Arcade score ×2, sauvegarde locale de progression, galerie des boss et musique générative moderne synthétisée en WebAudio, sans asset externe. Sur iPhone, pilotage et tir à deux pouces, qualité graphique adaptative selon le FPS.

## Mise à jour 1.1 — terrain et rendu

- Défilement du canyon corrigé pour stabiliser les raccords des segments et rochers.
- Textures procédurales de roche, sable et strates directement dans le shader WebGL, sans images externes.
- L'édition reste entièrement autonome dans `index.html`.

## Correctif 1.2 — stabilité de l'image

- Projection avec découpage de proximité réel, sans écrasement des sommets derrière la caméra.
- Textures de terrain ancrées aux coordonnées du monde pour éviter qu'elles glissent lorsque le canyon défile.
- Détails procéduraux adoucis à distance pour limiter le scintillement et les bavures.
- Les rochers et le sol utilisent seuls le matériau rocheux ; le vaisseau et les objets mobiles n'en héritent plus.

## Version 1.6 — Reliefs procéduraux et optimisation

- **Relief fractal stable** : reliefs plus organiques obtenus par trois couches de bruit lissé (inspiration FastNoise, sans dépendance externe).
- **Géométries réutilisables** : le maillage de chaque portion fixe de terrain, ses rochers et ses installations est calculé une seule fois et conservé en cache pendant son passage à l'écran.
- **LOD distant** : les portions de terrain éloignées utilisent une grille transversale plus légère ; les zones rapprochées conservent leurs détails.
- **Cache borné** : les portions qui quittent le champ sont libérées pour éviter une croissance permanente de la mémoire.
- **Tampon WebGL réutilisé** : la zone mémoire pour les sommets est redimensionnée seulement lorsqu'elle devient insuffisante ; les mises à jour utilisent `bufferSubData`.
- **Fonctionnalités préservées** : Mars, Europa, musique, contrôles et rotation de victoire à 360°.

L'architecture reste un seul `index.html` autonome. Il s'agit d'une implémentation maison inspirée des principes des outils cités, **pas** d'une intégration de FastNoise2, de meshoptimizer ou de Terrain3D.

**Validation restante** : essais WebGL réels, stabilité des textures aux jonctions, performances et restitution audio sur le matériel cible.

## Version 1.5 — campagne Mars + Europa

- **Couloir deux fois plus large :** la largeur de tous les biomes et la plage latérale de pilotage ont été multipliées par deux.
- **Victoire cinématique :** caméra orbitale à **360° autour du vaisseau** pendant 6,6 secondes après chaque boss.
- **Mission 2 — Europa :** lancement automatique après la victoire sur Mars, avec palette glacée, aiguilles de glace, installations scientifiques, grande silhouette de Jupiter, nouveau boss plus résistant et tonalité musicale adaptée.
- Le score et les cibles détruites sont conservés entre les deux missions ; une victoire finale termine la campagne.
- Le jeu conserve son fonctionnement autonome et la touche M ainsi que le bouton SON du menu.

**À vérifier en navigateur :** cadrage du vaisseau pendant la rotation, rendu des décors d'Europa, commandes, son et transitions complètes.

## Version 1.4 — Décors martiens enrichis

La mission progresse désormais à travers six zones :

1. **Entrée du canyon** — reliefs ouverts et rochers bas.
2. **Gorges étroites** — falaises rapprochées et arches élevées.
3. **Aiguilles rocheuses** — pics minéraux, colonnes et passages sous arches.
4. **Avant-poste ennemi** — plateformes, antennes radar et structures industrielles.
5. **Bassin des tempêtes** — zone plus ouverte, dunes et épaves.
6. **Forteresse martienne** — fortifications, pylônes et approche du boss.

Le profil du canyon varie progressivement entre les zones. Les éléments de décor sont liés aux segments de terrain pour conserver une position stable pendant le défilement. Cette mise à jour ne modifie pas le moteur audio ni le pilotage. Vérification visuelle sur navigateur toujours requise.

## Développement et état

- Le jeu tient dans un unique fichier `index.html`.
- La syntaxe JavaScript a été vérifiée.
- Les tests de rendu et de gameplay dans un navigateur n'ont pas pu être menés à leur terme dans l'environnement de test ; la jouabilité réelle doit être validée.
- Dépôt public. Description, sujets et page GitHub : voir les réglages du dépôt, hors contenu versionné. GitHub Pages activé mais encore en 404 au dernier contrôle, voir en tête de ce README.

## Attribution

Projet inspiré de l'univers de **[LOWLIGHT par Kevin Ngo](https://github.com/kevintngo/lowlight)**, dont la licence MIT est conservée dans [LICENSE](LICENSE). Cette nouvelle déclinaison n'est pas un fork GitHub formel de l'original et ne revendique aucune affiliation avec Star Fox ou Nintendo.

---

# English

**LOWLIGHT — SQUADRON: Mission Mars** is a self-contained 3D arcade space shooter. Stable V2.9 on `main`; V3.3 wingmen-fire branch in draft PR, iPhone validation before merge. Open `index.html` in a modern WebGL-enabled browser. Arrow keys/WASD steer; Space shoots; Shift boosts; P pauses; M mutes; Escape returns to the menu. GitHub Pages was still returning 404 at last check despite being enabled, so use the PR's pinned test link.

This is an independent fan-made derivative concept acknowledging Kevin Ngo's MIT-licensed LOWLIGHT project. Visual, audio, and gameplay testing is still required.


## V3.3 — identité des mondes

Chaque mission a une signature visuelle et sonore originale : objet céleste, météo ambiante procédurale, repères signature, noms de zones propres, motif mélodique, ligne de basse et groove distincts, même production moderne. Aucun asset externe.


## V3.10 — Bombe X + tonneaux gâchettes

- Bombe nova : touche X clavier, bouton X manette Xbox 360, bouton BOMBE tactile. Stock 3, max 5, HUD ●●●, zone, efface les tirs ennemis, dégâts boss.
- Tonneaux latéraux : gâchettes LT/RT manette, Q/E clavier, boutons ↺/↻ tactiles. Esquive latérale, invulnérabilité courte, retour à l'assiette.
- Manette : A tir, B boost, X bombe, LT/RT tonneaux.
