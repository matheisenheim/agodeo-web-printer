# Changelog

Historique de toutes les versions de **PawPrint**, de la plus récente à la plus ancienne.
Ce fichier est mis à jour à chaque nouvelle version (le numéro affiché dans l'en-tête de l'app correspond à la dernière entrée).

## [3.3.38] — 2026-12-09
- **Carrousel de photos** : quand ≥ 2 photos sont sélectionnées, un carrousel de miniatures (◀ ▶ + clic) s'affiche dans le sous-onglet Image ; l'aperçu principal suit la photo choisie et la photo en cours d'impression est surlignée pendant l'enchaînement

## [3.3.37] — 2026-12-09
- **Impression de plusieurs photos à la suite** : sélection multiple dans le sélecteur de fichiers (`multiple`) → file `photoQueue` ; « Imprimer » enchaîne toutes les photos (× Copies). **Entre deux photos**, attente que la tête refroidisse sous **50 °C** (`HEAD_TEMP.betweenPhotosMax`, `waitForHeadCool(50)`) ; entre deux copies d'une même photo, seuil 45 °C conservé. Aperçu = dernière photo sélectionnée, orientation Portrait/Paysage appliquée à chaque

## [3.3.36] — 2026-12-09
- **Retour arrière : plus de découpage en blocs** — le découpage en blocs de 512 lignes créait un blanc entre les blocs (éjection fixe du firmware après chaque `AA`, même en mode 0, non compensable proprement). `printLines()` envoie à nouveau l'image entière en **un seul `A9`** (height LE16, max 65 535 lignes). Conservés : le retry `A9` (3 essais avec attente moteur, v3.3.34), la pause à 55 °C retirée (plus de blocs), le mode forcé retiré. FAQ mise à jour

## [3.3.35] — 2026-12-09
- **Fix « blanc entre les blocs » des longues photos** : le mode 1 (« éjection réduite ») provoquait une petite éjection du papier après le `AA` de chaque bloc de 512 lignes → blanc au milieu de l'image. Pour toute impression > 512 lignes (multi-blocs), le mode est automatiquement forcé à **0 (1 bit rapide)** dès le rendu, avec re-render des lignes et notification

## [3.3.34] — 2026-12-09
- **Fix « photos coupées » avec le découpage en blocs** : le `A9` d'un bloc suivant pouvait être refusé par le firmware (moteur encore actif après le `AA` du bloc précédent) et stoppait l'impression. `A9` maintenant réessayé jusqu'à 3 fois, avec `_waitIdle()` entre chaque essai, avant d'abandonner. Log « nouvel essai i/3 » dans le journal BLE

## [3.3.33] — 2026-12-09
- **FAQ** : entrée « Énergie / densité » ajoutée au menu « ❓ Aide / FAQ » — puissance de chauffe de la tête envoyée en % via `A2`, curseur 25–100 %, défaut 49 152 (75 %)

## [3.3.32] — 2026-12-09
- **Menu déroulant « ❓ Aide / FAQ »** (`<details>`) dans l'onglet ✏️ Contenu, à la place des hints texte : préchauffe MXW01, DPI fixe 203, FAQ « photo paysage toute petite » (orientation Paysage), « photo tronquée » (blocs 512 + pause 55 °C) et « Copies » (attente < 45 °C)

## [3.3.31] — 2026-12-09
- **Pause anti-surchauffe entre les blocs** des longues impressions : avant chaque bloc de 512 lignes (sauf le premier), lecture A1 ; si la tête dépasse **55 °C** (`HEAD_TEMP.pauseAbove`), attente du refroidissement sous 45 °C via `waitForHeadCool()` **sans aucune commande moteur** — le papier ne bouge pas et le bloc suivant s'imprime à la suite : pas de discontinuité dans l'image

## [3.3.30] — 2026-12-09
- **Plus de troncature des grandes photos** : `printLines()` découpe désormais en blocs de **512 lignes max par A9** (limite du buffer firmware ; `height` LE16 autorise 65535 lignes en théorie mais le firmware tronque au-delà) — une photo haute s'imprime en plusieurs blocs complets, le feed ne s'applique qu'au dernier. Log « bloc i/N » dans le journal BLE

## [3.3.29] — 2026-12-09
- **Orientation photo Portrait / Paysage** dans le sous-onglet Image de l'onglet ✏️ Contenu : « Paysage » pivote la photo de 90° (`sourceToCanvas` dans `js/image.js`, propagé au photobooth) — l'aperçu (384 px) montre exactement le rendu imprimé, la photo n'est plus « toute petite » en paysage. S'applique à l'aperçu (`refreshPreview`) et à l'impression (`printCurrent`)

## [3.3.28] — 2026-12-09
- **Seuil de refroidissement entre copies à 45 °C** (`HEAD_TEMP.betweenCopiesMax: 50 → 45`)

## [3.3.27] — 2026-12-09
- **Impression multiple (copies)** : nouveau champ « Copies » (1–50) dans l'onglet ✏️ Contenu ; `printCurrent()` boucle sur les copies. **Entre deux copies**, attente que la tête refroidisse sous **50 °C** (`HEAD_TEMP.betweenCopiesMax`, timeout 120 s, poll A1 toutes les 0,5 s) via la nouvelle méthode `CatPrinter.waitForHeadCool()` — évite la surchauffe en impression répétée

## [3.3.26] — 2026-12-09
- **Avance finale A3 à 10 steps** (`preheatCompensate: 20 → 10`)

## [3.3.25] — 2026-12-09
- **Avance finale A3 réduite à 20 steps** (`preheatCompensate: 48 → 20`) — compense uniquement le recul A4 de 20, l'impression reprend donc juste après la zone de préchauffe (les zones de préchauffe étant visuellement superposées, l'avance de 48 avançait le papier de beaucoup trop)

## [3.3.24] — 2026-12-09
- **Préchauffe compacte** : `preheatHead()` passe `minRows: 0` à `_printMxw()` — chaque cycle envoie exactement 48 lignes (plus de padding `MIN_ROWS=90`), le papier avance donc de 48 lignes par cycle au lieu de 90 ; les zones noires de préchauffe sont espacées de 28 lignes (48 − recul 20) au lieu de 70

## [3.3.23] — 2026-12-09
- **Avance finale A3 ramenée à 48 steps** (`preheatCompensate: 200 → 48`) quand la préchauffe a eu lieu

## [3.3.22] — 2026-12-09
- **Fix « A3 de 200 envoyée mais papier immobile »** : l'avance de compensation était envoyée juste après le recul A4, alors que l'état A1 était encore « avance du papier » (0x02) — le firmware ignore les commandes moteur tant que le moteur tourne (même cause que le A9 refusé). Nouvelle méthode `_waitIdle()` (poll A1 jusqu'à veille 0x00, 0,5 s, timeout 10 s), utilisée avant **A9** (dans `_printMxw`) et avant **l'avance A3** de compensation dans `waitForHeadTemp()`

## [3.3.21] — 2026-12-09
- **Avance A3 de 200 steps dès qu'un cycle de préchauffe a eu lieu** (`didPreheat`), même si la plage 40–60 °C n'est pas atteinte au timeout de 30 s — sinon (tête qui stagne à ~33 °C) les reculs A4 n'étaient jamais compensés et aucune avance n'était envoyée. Le log indique si la plage était atteinte ou non

## [3.3.20] — 2026-12-09
- **Bouton « Reconnecter à … » supprimé** de la page d'accueil (ne fonctionnait pas) : bouton retiré de `index.html`, handler + `showReconnectButton()` + sauvegarde `localStorage` (`LAST_KEY`) retirés de `app.js`, mentions enlevées du README. La méthode `CatPrinter.reconnect()` reste disponible dans `js/printer.js`

## [3.3.19] — 2026-12-09
- **Recul A4 à 20 steps** (`preheatRetract: 18 → 20`) et **avance finale A3 à 200 steps** (`preheatCompensate: 58 → 200`) quand la plage 40–60 °C est atteinte

## [3.3.18] — 2026-12-09
- **Recul A4 réduit à 18 steps** (`preheatRetract: 24 → 18`) ; avance finale `A3` ajustée à **58** (`preheatCompensate: 64 → 58` = 18 pour sortir de la zone noire + 40 points/5 mm de blanc)

## [3.3.17] — 2026-12-09
- **Zone de chauffe conservée à 48 lignes** (`preheatRows: 24 → 48`) avec recul `A4` maintenu à 24 steps — la zone de chauffage garde sa longueur tout en ne faisant pas sortir le papier de la tête (les cycles se chevauchent alors sur 24 lignes au lieu de se superposer exactement). Avance finale `A3` inchangée à 64 (24 + 40 points/5 mm)

## [3.3.16] — 2026-12-09
- **Recul réduit pour ne plus faire sortir le papier de la tête** : `preheatRows: 48 → 24` et `preheatRetract: 48 → 24` (`A4`) — les zones de préchauffe restent superposées sur une même zone (recul = lignes imprimées), avec un recul deux fois moindre. Avance finale `preheatCompensate: 88 → 64` (`A3` = 24 pour sortir de la zone noire + 40 points/5 mm de blanc)

## [3.3.15] — 2026-12-09
- **Zones de préchauffe superposées** : `preheatRetract: 16 → 48` (`A4`) — le recul égale les 48 lignes imprimées, chaque cycle réimprime au même endroit (une seule zone noire au lieu de N zones décalées). **Avance finale `preheatCompensate: 56 → 88`** (`A3`) = 48 pour sortir de la zone noire + 40 points (5 mm à 8 pts/mm) de blanc avant l'impression, qui ne démarre donc plus dans une zone de préchauffe

## [3.3.14] — 2026-12-09
- **Avance de compensation réglée à 56 lignes** (`HEAD_TEMP.preheatCompensate: 128 → 56`, `A3`) : avec le recul de 16 steps (A4) du dernier cycle, cela donne exactement **5 mm de blanc** (40 lignes à 8 pts/mm) entre la fin de la zone de préchauffe et le début de l'impression

## [3.3.13] — 2026-12-09
- **Avance de compensation portée à 128 lignes** (`HEAD_TEMP.preheatCompensate: 64 → 128`, `A3`) quand la plage 40–60 °C est atteinte — blanc plus large (~2 cycles de préchauffe) entre la zone noircie des cycles et le contenu imprimé

## [3.3.12] — 2026-12-09
- **Fix log attente moteur** : le message « moteur encore actif » n'est plus affiché quand l'état A1 est déjà redevenu « veille » (0x00) après la relecture — la boucle sortait correctement, seul le log était trompeur. Note : `crcOk=false` sur les réponses A1/A7 est normal sur MXW01 (dir=0x03, fin de trame en `00 00`), le payload est utilisé quand même

## [3.3.11] — 2026-12-09
- **Zone de préchauffe portée à 48 lignes noires** (`HEAD_TEMP.preheatRows: 12 → 48`) par cycle de 0,5 s — chauffe plus large pour monter plus vite dans la plage 40–60 °C

## [3.3.10] — 2026-12-09
- **Zone de préchauffe réduite à 12 lignes noires** (`HEAD_TEMP.preheatRows: 24 → 12`) par cycle de 0,5 s — chauffe plus douce, moins de papier consommé par cycle

## [3.3.9] — 2026-12-09
- **Avance de compensation portée à 64 steps** (`HEAD_TEMP.preheatCompensate: 32 → 64`, `A3`) quand la plage 40–60 °C est atteinte après préchauffe

## [3.3.8] — 2026-12-09
- **Fix « A9 refusé (01) » pendant la préchauffe** : `_printMxw()` attend désormais que l'état A1 repasse à « veille » (0x00) avant d'envoyer la demande d'impression — poll A1 toutes les 0,5 s, timeout 10 s. Cause : après le recul A4 de 16 steps, le moteur était encore en « avance du papier » (0x02) quand A9 était envoyé, et le firmware refuse l'impression tant que le moteur tourne. Nouvelle méthode `getStatusRaw()` (A1 brut), `getHeadTemp()` réutilise A1

## [3.3.7] — 2026-12-09
- **Cycles de préchauffe à 0,5 s** (`HEAD_TEMP.pollMs: 2000 → 500`) et **avance de 32 steps (A3) uniquement si la température est dans la plage 40–60 °C** (plus d'avance systématique en fin de boucle) : si la plage est atteinte après préchauffe, on avance de 32 steps pour compenser les reculs A4, puis l'impression se lance normalement

## [3.3.6] — 2026-12-09
- **Avance de compensation systématique** : l'avance de 32 steps (`A3`) n'est plus conditionnée à la température atteinte dans la plage — elle est envoyée dès qu'au moins un cycle de préchauffe a eu lieu (même en cas de timeout à 30 s), avec un délai de 300 ms et un log explicite de la trame, pour compenser les reculs `A4`. Cause probable du « papier qui n'avance pas » : si la tête n'atteignait jamais 40 °C, la condition précédente était fausse et aucune avance n'était envoyée

## [3.3.5] — 2026-12-09
- **Compensation du recul après préchauffe** : si au moins un cycle de préchauffe a eu lieu et que la tête est dans la plage 40–60 °C, `waitForHeadTemp()` envoie une **avance de 32 steps** (`A3`, `HEAD_TEMP.preheatCompensate`) avant de rendre la main à l'impression réelle — le contenu ne démarre donc pas dans la zone noircie/reculée des cycles de chauffe

## [3.3.4] — 2026-12-09
- **Préchauffe renforcée** : zone d'impression élargie à **24 lignes noires** (`HEAD_TEMP.preheatRows`, au lieu de 6) pour monter plus haut en température, et **recul du papier rétabli à 16 steps** (`HEAD_TEMP.preheatRetract`, `A4`) après chaque cycle — la boucle toutes les 2 s avec analyse `A1` est inchangée

## [3.3.3] — 2026-12-09
- **Préchauffe sans rétraction + boucle toutes les 2 s** : `preheatHead()` n'envoie plus le recul du papier (`A4`) après les lignes noires — `waitForHeadTemp()` réécrit 6 lignes noires puis ré-analyse la température (`A1`) toutes les 2 s (`HEAD_TEMP.pollMs`), jusqu'à entrer dans la plage 40–60 °C (timeout 30 s) ; si la tête dépasse 60 °C, simple attente du refroidissement. `HEAD_TEMP.preheatRetract` supprimé

## [3.3.2] — 2026-12-09
- **Nouvelle icône « PawPrint »** : empreinte de patte (4 coussinets + coussinet principal, chocolat `#5d3a26`) sur fond crème arrondi `#faf4ec`, avec une bande de papier terracotta `#c96f4a` en haut (2 lignes imprimées) — `icon-192.png` et `icon-512.png` régénérés (déjà référencés par `manifest.webmanifest`)

## [3.3.1] — 2026-12-09
- **Titre de l'app simplifié** : le h1 n'affiche plus que « PawPrint » (la mention « mini imprimante Agodeo / FunPrint » est retirée du titre ; `<title>` = « PawPrint » depuis v3.3.0)

## [3.3.0] — 2026-12-09
- **Renommage de l'application en « PawPrint »** : `<title>` et h1 (`index.html`), `manifest.webmanifest` (name/short_name/description), `package.json` (name `pawprint`), cache service worker `pawprint-v3.3.0`, clé localStorage `pawprint-last-device`, log de démarrage et texte de la page de test. Le dépôt GitHub garde son nom `agodeo-web-printer` (les URLs ne changent pas)

## [3.2.30] — 2026-12-09
- **Branche unique `main`** : suppression des branches `vibe/…` (PR #1 et #2 déjà mergées) → README ne cite plus que `main` (clone, Pages, mise à jour) et workflow CI déclenché sur `main` uniquement

## [3.2.29] — 2026-11-26
- **Attente de la température optimale de la tête avant impression** (case « Attendre la température optimale de la tête (40–60 °C) avant d'imprimer », onglet ✏️ Contenu) : si cochée, `printCurrent()` appelle `waitForHeadTemp()` avant `printLines()` — lecture de la température via A1 (octet 4, °C), plage visée **40–60 °C** (`HEAD_TEMP` dans `protocol.js`), timeout 30 s. **Préchauffe active** : si la tête est < 40 °C, `preheatHead()` imprime 6 lignes noires (`0xFF`) à énergie max puis rétracte le papier (A4, 64 steps) pour ne rien gaspiller, puis re-lit A1 toutes les 1,5 s ; si la tête est > 60 °C (risque surchauffe), attente passive du refroidissement. Sans effet sur les modèles « cat » classiques (pas de capteur de température → `getHeadTemp()` renvoie `null`, impression lancée quand même)

## [3.2.28] — 2026-11-26
- **Bouton 📸 visiblement grisé quand bloqué** : le style rouge `#btnCapture` (sélecteur par ID) écrasait la règle générique `button:disabled` → règle dédiée `#btnCapture:disabled` (gris `#b9a58f`, opacité 0,55, bord affaibli) + idem pour `#btnShot` en plein écran (`body.camfs #btnShot:disabled`)

## [3.2.27] — 2026-11-26
- **Photobooth : 📸 bloqué pendant l'impression** — tant qu'une impression est en cours (`printBusy`), le bouton 📸 est désactivé (et le handler ignore le clic, même le minuteur 3-2-1 ne démarre pas) ; il est réactivé à la fin de l'impression (ou à l'arrêt de la caméra)

## [3.2.26] — 2026-11-26
- **Compteur A7 en décimal dans l'onglet 🏠 Accueil** : le message de connexion affichait `impressions (A7) : 0x63 73 36 a9 4d b4` sans la valeur décimale → réutilise `formatQueryCount()` (`protocol.js`) : `0x63 73 36 a9 4d b4 (LE16=29539)`

## [3.2.25] — 2026-11-26
- **Caméra par défaut selon l'onglet** : 🎞️ **Photobooth → Face (`user`)** et 📷 **Photo → Dos (`environment`)** — `startCamera(video, deviceId, media, defaultFacing)` ; repli automatique sur l'autre caméra si absente (ex. PC sans caméra avant). Le libellé 🔁 du photobooth vaut « Face » par défaut quand le facing n'est pas rapporté par le navigateur. Le miroir selfie reste automatique (Face uniquement)

## [3.2.24] — 2026-11-26
- **Menu Contenu** : la case « Dithering Floyd-Steinberg (photos) » est maintenant **sur la même ligne que son libellé** (`inline-flex`, coche centrée) ; et en **mode HD (mode 2)** elle est automatiquement **décochée et désactivée** (infobulle « 16 niveaux de gris réels, pas de tramage ») — `currentDither()` force `false` en mode 2, l'aperçu garde le tramage pour rester fidèle au rendu mono
- **Fix régression v3.2.20** : les règles CSS `#view-printer` (mise en page épurée) n'étaient plus appliquées après le renommage → sélecteurs passés à `#view-admin`, et `#view-home` limité à 620 px centré comme Admin

## [3.2.23] — 2026-11-26
- **Ordre des onglets** : 🛠️ Admin déplacé **en dernier, tout à droite** — barre : 🏠 Accueil, ✏️ Contenu, 📷 Photo, 🎞️ Photobooth, 🛠️ Admin

## [3.2.22] — 2026-11-26
- **Fix mise en page de la Page de test** : les 8 lignes de texte partaient **avant le cadre** (`textAlign` restait à `center` avec x=24 → texte centré en 24, débordant à gauche) → `textAlign: 'left'`, police 12 px et ligne raccourcie pour tenir dans 384 px ; le **QR chevauchait la 8ᵉ ligne** (hauteur fixe 560, QR posé à `h - side - 24`) → hauteur de la carte calculée dynamiquement (`h = qy + side + 18`) et QR placé **sous** le bloc de texte avec une marge

## [3.2.21] — 2026-11-26
- **Fix « Page de test » sans imprimante** : le clic bascule automatiquement sur le sous-onglet **Image** avant le rafraîchissement de l'aperçu — avant, si l'onglet actif était Texte/QR/Modèles, `refreshPreview()` écrasait la source et la page de test n'apparaissait jamais dans l'aperçu

## [3.2.20] — 2026-11-26
- **Nouvel onglet 🏠 Accueil** (onglet par défaut) : menu de connexion BLE (préfixe, Connecter/Déconnecter/Reconnecter, statut). **Une fois l'imprimante connectée, un message d'infos s'affiche dans l'Accueil** : `✅ Connecté : MXW01 — état/batterie/tête — firmware — type — impressions (A7)` (récupéré via `getState` + `getInfo` à la connexion ; masqué à la déconnexion)
- **Onglet 🛠️ Admin** : tout le reste de l'ancien onglet Imprimante (état détaillé, infos B0/B1/A7, annuler l'impression, avancer le papier + auto, sonde USB, labo protocole, journal BLE). Barre d'onglets passée à 5 onglets : Accueil / Admin / Contenu / Photo / Photobooth

## [3.2.19] — 2026-11-26
- **Par défaut, la photo est une trame de l'aperçu live** : si aucun réglage manuel n'est modifié (et pose auto désactivée), 📸 capture directement une trame de la vidéo (`captureFrame`) — plus de flux dédié ni de `takePhoto()` dans ce cas. Le flux de capture dédié + `takePhoto()` n'est utilisé que quand des réglages manuels sont actifs (sliders/modes « dirty ») ou pose auto > 0
- **« ↺ Auto » remet vraiment tout par défaut** : les flags dirty des sliders et des sélecteurs de mode sont effacés (et la pose auto est décochée) → la photo suivante redevient une trame de l'aperçu

## [3.2.18] — 2026-11-26
- **Capteur de lumière ambiante (ALS) aussi utilisé pour la pose auto** : si le téléphone en a un, l'app lit le lux via `AmbientLightSensor` (Generic Sensor API, avec demande de permission `ambient-light-sensor`) et/ou l'événement `devicelight` (DeviceLightEvent, avec `requestPermission` sur iOS). La pose auto = **max(pose déduite de la luma caméra, pose déduite du lux ambiant)** — mapping log : 0 lx → pose max (8 s), ≥ 1000 lx → pose min. Le lux courant s'affiche à côté de la pose (« 3.20 s (42 lx) »). Sans capteur ALS, retombe sur la luma caméra seule

## [3.2.17] — 2026-11-26
- **Pose auto selon la luminosité** (menu manuel ⚙️, case à cocher dans « Exposition ») : quand elle est active, le slider Pose est verrouillé et sa valeur affichée est **mesurée en direct** toutes les 500 ms — luminance moyenne de l'aperçu (`measureLuma`, canvas 64×36, coefficients Rec.709) → pose = min + (max−min)·(1−L/255)², max plafonné à 8 s (scène sombre → pose longue). À la capture : pose > 2 s → accumulation pendant la durée mesurée ; pose ≤ 2 s → `exposureTime` injecté dans les contraintes du flux de capture dédié. Le flux d'aperçu n'est jamais modifié (visée 100 % live)
- **Accumulation : moyenne pondérée au lieu de somme additive pure** — les trames sont accumulées avec alpha 1/N (pas d'écrêtage intermédiaire) puis un gain `brightness(pose / pose-auto)` borné ×1…×8 est appliqué en sortie (≈ vraie pose longue, sans tout brûler)

## [3.2.16] — 2026-11-26
- **Menu manuel ⚙️ : Résolution et FPS séparés** — les deux sélecteurs étaient côte à côte sur une même ligne (facile à confondre) ; ils sont maintenant dans leur propre section « Flux caméra (redémarre la caméra) », **empilés verticalement** (un par ligne pleine largeur, libellé à gauche, valeur à droite), FPS renommé « FPS (images/s) »

## [3.2.15] — 2026-11-26
- **Bouton Image non fonctionnel pendant qu'une image est en cours** : l'onglet **Image** et le sélecteur de fichier sont désactivés pendant le décodage d'une image importée (`imageSource`) et pendant toute la durée d'une impression d'image (y compris depuis le photobooth) — réactivés ensuite. Garde-fou anti double import / double impression (flag `imageBusy` + `printBusy`, bouton Imprimer déjà verrouillé pendant l'impression) ; erreur d'import affichée en popup au lieu d'une exception silencieuse

## [3.2.14] — 2026-11-26
- **Pose longue émulée par accumulation des trames live (onglet 📷)** : sur ce téléphone, `takePhoto()` ignore la pose manuelle du track (photo en 2,6 s malgré « pose appliquée 19,4 s ») et le HAL caméra partagé blanchissait l'aperçu pendant la pose. Si la pose réglée dépasse 2 s, la photo est désormais construite par **accumulation additive des trames de l'aperçu live** (`accumulateLongExposure`, composite `lighter` sur canvas, ~10 trames/s) pendant toute la durée de la pose : **la visée reste 100 % live** (jamais blanc, aucun réglage appliqué au flux), le guide ● gyroscope fonctionne pendant la prise, et la photo prend réellement la durée de la pose (20 s → « Photo prise en ~20 s (pose appliquée 20,0 s) »). Comportement de vraie pose longue : les hautes lumières s'écrêtent, le bougé floute
- Pose ≤ 2 s (ou non réglée) : inchangé — `takePhoto()` sur flux de capture dédié, aperçu intact

## [3.2.13] — 2026-11-26
- **Fix pose longue < 1 s (onglet 📷)** : les contraintes `advanced` passées à `getUserMedia` sont ignorées/clampées par certains drivers — la pose est maintenant **aussi ré-appliquée sur le track du flux de capture** via `applyConstraints({ advanced })`, et l'app **attend que `getSettings().exposureTime` atteigne la valeur demandée** (jusqu'à 2 s) avant `takePhoto()` : une pose de 20 s bloque réellement la capture ~20 s (ou la valeur max du driver si elle cape). Le flux d'aperçu reste intact (visée live, jamais blanc)
- **Fix z-index plein écran** : `.cam-controls` (menu manuel ⚙️ compris) passe en `z-index: 20`, au-dessus des overlays de la vidéo (guide ●, grille, compte à rebours) — quand le menu manuel et le guide sont affichés ensemble, le guide apparaît **derrière** le menu

## [3.2.12] — 2026-11-26
- **Visée live pendant toute la prise de photo (onglet 📷)** : la capture passe par un **flux de capture dédié** (second `getUserMedia` sur la même caméra, réglages manuels — dont la pose — passés dans les contraintes initiales `advanced`), photo via `ImageCapture.takePhoto()` sur ce flux, flux fermé aussitôt. Le flux d'aperçu n'est **jamais** modifié par la pose : plus d'écran blanc pendant la pose longue, la visée reste en direct même si on bouge le téléphone pendant la capture, et le retour au live est instantané (plus de `restorePose` nécessaire sur le flux d'aperçu)
- **Pose réellement appliquée** : les contraintes initiales du flux dédié sont le moyen le plus fiable d'obtenir une vraie pose longue (14 s demandés → capture ~14 s au lieu de ~4 s). La valeur réellement appliquée est relue dans `getSettings().exposureTime` du flux de capture : le compte à rebours défile sur la durée réelle et le statut affiche « Photo prise en X s (pose appliquée Y s) »
- **Repli** : si le flux dédié est refusé (caméra déjà occupée) ou `takePhoto` échoue, retour à l'ancien comportement (pose sur le flux live + restauration juste après)

## [3.2.11] — 2026-11-26
- **Point ◎ au centre tant qu'on n'a pas appuyé sur 📸** : le gyroscope ne déplace le point que **pendant la capture** (`capturing`) — à la visée le point est parfaitement centré ; pendant une pose longue il montre en direct si le téléphone bouge
- **Aperçu toujours live** : la pose n'est jamais appliquée au flux de visée ; au 📸 elle est appliquée, `takePhoto()` tourne, puis le track est restauré **immédiatement** après (moins de latence de retour au live)
- **Compte à rebours = pose réellement appliquée** : lu dans `getSettings().exposureTime` après `applyConstraints` (et converti s/mm) — si le driver cape (ex. 14 s demandées → 4 s réelles), le compteur affiche la vraie durée

## [3.2.10] — 2026-11-26
- **Repère ◎ = niveau live (stabilisation)** : le cercle reste fixe au centre de l'aperçu, mais le **point se déplace en direct** selon le gyroscope (`deviceorientation`, gamma/beta, via rAF) — il suffit de ramener le point au centre du cercle pour stabiliser le téléphone. Demande de permission capteur gérée (iOS). Toujours guide-only : rien sur la photo
- **Anti-superposition** : le compte à rebours de pose (`#shotCountdown`) passe **plus haut (12vh) et plus petit (44 px)** pour ne plus recouvrir le guide ◎

## [3.2.9] — 2026-11-26
- **Repère centre ◎ = guide de visée uniquement** : le cercle+point ne sont plus dessinés dans la photo capturée (paramètre `markCenter`/`drawCenterMark` retirés de `captureStill`/`captureFrame`) — il reste uniquement l'overlay fixe au centre de l'aperçu live

## [3.2.8] — 2026-11-26
- **Repère centre ◎** (bouton ◎ dans l'onglet 📷) : cercle jaune + point fixe **au centre de l'aperçu live** (overlay DOM `#centerMark`) ; si activé, le cercle+point sont aussi **dessinés au centre de la photo capturée** (`drawCenterMark` dans `captureStill`/`captureFrame`, paramètre `markCenter`) → gravé dans la photo téléchargée/imprimée. Idéal pour cadrer sans bouger le téléphone

## [3.2.7] — 2026-11-26
- **Compte à rebours de pose** : si la pose réglée (slider « Pose (capture seule) ») dépasse 2 s, un **gros chiffre plein écran** (`#shotCountdown`, 8.0 → 0.0) défile pendant la capture `takePhoto()` ; statut « Pose 8.0 s… »
- **Le menu manuel (⚙️) se ferme automatiquement** quand on appuie sur 📸

## [3.2.6] — 2026-11-26
- **Fix virage bleu de la balance des blancs** : à la capture, seuls les réglages **effectivement modifiés par l'utilisateur** (flag dirty sur sliders et sélecteurs de mode) sont appliqués — avant, `applyManualNow()` forçait tous les modes en manuel (WB à la valeur K courante du capteur → bleu). Les modes non touchés restent en auto (`continuous`)
- **Pose** : slider désactivé avec mention « non supportée » si `capabilities.exposureTime` absent ou min==max (téléphone qui ne permet pas la pose manuelle)

## [3.2.5] — 2026-11-26
- **Fix pose longue** : la photo de l'onglet 📷 passe par **`ImageCapture.takePhoto()`** (nouveau `captureStill()` dans `photobooth.js`, repli sur la trame d'aperçu si indisponible) au lieu de `drawImage(video)` — une pose de 8 s est maintenant réellement appliquée à la photo (la promesse ne rend qu'après la pose), puis redimensionnée à 384 px. Statut « Capture en cours… » pendant la pose

## [3.2.4] — 2026-11-26
- **Pose affichée en secondes** (toujours `x.xxx s` : si les capacités sont en ms, conversion /1000 pour l'affichage)
- **Menu manuel plus user friendly** : panneau découpé en sections « Exposition » (mode + EV/pose/ISO), « Focus » (mode + focus manuel), « Couleurs & image » (WB + K + luminosité/contraste/saturation/netteté), titre + bouton **↺ Auto** en tête, sliders plus hauts (`accent-color` terracotta), libellés/valeurs plus lisibles

## [3.2.3] — 2026-11-26
- **Pose (`exposureTime`) uniquement à la capture** : le slider de pose n'a plus aucun effet sur le flux live (il ne fait que mémoriser la valeur, libellé « Pose (capture seule) ») ; à chaque photo, `applyManualNow()` applique la pose (+ `exposureMode: manual`) 250 ms avant la capture, puis `restorePose()` remet la pose initiale juste après — tous les autres réglages (focus, EV, ISO, WB, image…) restent appliqués **en direct** sur l'aperçu

## [3.2.2] — 2026-11-26
- **Réglages manuels ré-appliqués au moment de la capture** : avant chaque photo (📷), `applyManualNow()` renvoie tous les sliders + modes (focus/expo/WB) via `applyConstraints`, puis une latence de 250 ms laisse le driver intégrer les réglages à la trame capturée — la photo reflète maintenant les réglages, pas seulement l'aperçu continu

## [3.2.1] — 2026-11-26
- **Fix pose (exposureTime) / ISO / focus manuel / WB manuel** : ces réglages ne sont pris en compte par la caméra que si le mode correspondant est `manual` — déplacer le slider passe maintenant automatiquement le mode en `manual` (exposureTime/iso → `exposureMode`, focusDistance → `focusMode`, colorTemperature → `whiteBalanceMode`) et synchronise le sélecteur. Affichage de la pose adapté à l'unité réelle des capacités (s → affiché en ms si max < 10)

## [3.2.0] — 2026-11-26
- **Mode manuel ⚙️ dans l'onglet 📷 Photo** : panneau rétractable avec sliders construits dynamiquement depuis `getCapabilities()` (chaque réglage n'apparaît que s'il est supporté, borné min/max/step) : focus manuel (`focusDistance`), exposition EV (`exposureCompensation`), pose (`exposureTime`), ISO, balance des blancs (`colorTemperature` K), luminosité/contraste/saturation/netteté — appliqués en live via `applyConstraints({ advanced })`
- Sélecteurs de **mode** focus / expo / balance des blancs (valeurs lues dans les capacités), **résolution** (640×480 → 4K selon capacités) et **FPS** (15/24/30/60) avec redémarrage de la caméra
- Bouton **↺ Tout remettre en auto** (modes `continuous`, torch off, zoom au min, valeurs initiales restaurées depuis `getSettings()` au démarrage)
- Nouveaux exports `photobooth.js` : `trackCaps()`, `trackSettings()`, `applyAdvanced()` ; `startCamera(video, deviceId, media)` accepte width/height/frameRate

## [3.1.4] — 2026-11-26
- Auto-démarrage de la caméra **uniquement dans l'onglet 📷 Photo** ; en 🎞️ Photobooth, l'utilisateur doit appuyer lui-même sur « Démarrer la caméra »

## [3.1.3] — 2026-11-26
- **Caméra activée automatiquement** à l'entrée dans les onglets 🎞️ Photobooth et 📷 Photo (plus besoin de cliquer « Démarrer la caméra ») — `startBoothCamera()`/`startCamTab()` appelés depuis `showView`. Repli : si le navigateur bloque (1ʳᵉ autorisation à valider), popup ❌ invitant à appuyer sur le bouton

## [3.1.2] — 2026-11-26
- **Caméra de dos par défaut** : `facingMode: 'environment'` au démarrage (repli sur 'user' si pas de caméra arrière, ex. PC) — dans le photobooth ET l'onglet Photo ; libellé 🔄 = **Dos** par défaut, miroir inactif par défaut
- **Tap-to-focus aussi dans l'onglet 📷 Photo** : tap sur l'aperçu → `pointsOfInterest` (X inversé en Face) + carré jaune `#focusRing2`

## [3.1.1] — 2026-11-26
- **Onglet 📷 Photo en plein écran** (comme le photobooth) : `body.camfs` masque header/tabbar, vidéo en `object-fit: cover`, **✕ Quitter** en haut à droite (retour à l'onglet précédent), 🔦 flash en haut à gauche
- Gros boutons utilisables : **📸 rond 96 px au centre en bas**, colonnes de boutons à gauche (Démarrer/Arrêter, 🔄 Face/Dos) et à droite (⏱️ minuteur 3 s et ▦ grille 3×3 en toggles), **slider de zoom en pleine largeur** au-dessus
- Aperçu photo (télécharger/imprimer) en overlay centré plein écran

## [3.1.0] — 2026-11-26
- **Nouvel onglet 📷 « Photo » (appareil photo)** : aperçu live, **zoom** (slider borné par `capabilities.zoom`, `applyConstraints({ advanced: [{ zoom }] })`), **flash 🔦** (torche si supportée), **switch caméra 🔄 Face/Dos**, **minuteur 3 s**, **grille 3×3**, tap-to-focus, miroir auto (Face seulement)
- Capture → aperçu de la photo avec **💾 Télécharger** (PNG) ou **🖨️ Imprimer** directement
- La caméra est arrêtée automatiquement en quittant l'onglet

## [3.0.24] — 2026-11-26
- **Focus caméra** : `focusMode: 'continuous'` appliqué (best-effort) à chaque démarrage/switch de caméra via `applyConstraints({ advanced })`
- **Tap-to-focus** : un tap (sans balayage) sur l'aperçu envoie `pointsOfInterest: [{ x, y }]` à la caméra (coordonnée X inversée en caméra Face à cause du miroir) + carré jaune animé `#focusRing` au point touché

## [3.0.23] — 2026-11-26
- **Miroir uniquement en caméra Face** : en 🔄 **Dos** (caméra arrière), ni l'aperçu ni la photo imprimée ne sont retournés ; en 🔄 Face le miroir reste actif. Détection via `facingMode`/libellé au démarrage et à chaque switch

## [3.0.22] — 2026-11-26
- **Bouton ⛶ plein écran dans l'en-tête** (onglets Imprimante et Contenu uniquement — l'en-tête est masqué en Photobooth) : API Fullscreen (`requestFullscreen`/`exitFullscreen`), icône qui passe en 🗗 quand actif

## [3.0.21] — 2026-11-26
- **Refonte visuelle : palette chaude** (crème `#faf4ec`, terracotta `#c05f33`, chocolat `#5d3a26` pour header/tabbar, journal ambré) — variables CSS dans `style.css`, `theme-color` meta + manifest mis à jour
- **Onglet Imprimante plus épuré** : colonne centrée 620 px, cartes arrondies à ombre douce, titres de section en petites capitales, boutons d'action (État / Infos / Annuler) en grille 3 colonnes, boutons USB et labo en style « ghost » (contour terracotta), statuts en pastilles

## [3.0.20] — 2026-11-26
- **Stickers emoji retirés** (rendu non concluant) : suppression des 4 filtres overlay (Bonnet/Neige/Chat/Chien), du canvas d'aperçu overlay, du paramètre `overlayDraw` de `captureFrame`, et des assets `vendor/twemoji/` + entrées SW. Le carousel revient aux **7 filtres couleur** uniquement

## [3.0.19] — 2026-11-26
- **4 premiers stickers Twemoji** (assets SVG officiels embarqués dans `vendor/twemoji/`, licence CC-BY 4.0) : 🎩 **Bonnet Noël** (🎅 `1f385` qui dépasse du haut), ❄️ **Neige** (cadre rouge + 🎄 `1f384` + flocons ❄️ `2744` animés), 🐱 **Chat** (🐱 `1f431` + moustaches), 🐶 **Chien** (🐶 `1f436` + moustaches + nez)
- Préchargement des emoji (`preloadFilters()`) au démarrage et à l'entrée dans l'onglet ; SVG ajoutés à la liste `ASSETS` du service worker (PWA hors ligne OK)

## [3.0.18] — 2026-11-26
- **Stickers (Noël/Festif/Anniversaire/Nature/Animaux) retirés du carousel** — ils seront refaits **un par un**, cette fois avec des visuels trouvés sur Internet et embarqués en local : **Twemoji** (jdecked/twemoji, graphismes **CC-BY 4.0**, SVG officiels téléchargeables dans `vendor/`) ou chargés via jsDelivr. Le mécanisme overlay (canvas live + dessin dans la photo 384 px) reste en place. Le carousel ne contient plus que les 7 filtres couleur

## [3.0.17] — 2026-11-26
- **Overlays « stickers » dans le carousel de filtres** (nouveau module `js/filters.js`) : 🎄 Noël (bonnet + flocons animés + cadre rouge), 🎉 Festif (confettis + ballons + cadre doré), 🎂 Anniversaire (gâteau 2 étages + bougies + ballons), 🌿 Nature (feuilles + fleurs + cadre vert), 🐱 Animaux (oreilles de chat + moustaches)
- Aperçu live via un canvas overlay animé (rAF) par-dessus la vidéo ; à la capture, l'overlay est **dessiné dans le canvas 384 px** (après le miroir, non filtré) → imprimé tel quel

## [3.0.16] — 2026-11-26
- **Carousel de filtres** dans le photobooth : **balayer l'écran horizontalement** (tactile ou souris) sur la vidéo pour cycler entre Aucun / N&B / Sépia / Chaud / Froid / Contraste / Inversé (retour en boucle) ; un appui sur le libellé du filtre en haut au centre avance aussi d'un cran. Le filtre s'applique à l'aperçu (CSS) **et** à la photo imprimée (`ctx.filter` à la capture)

## [3.0.15] — 2026-11-26
- **Fix visibilité du compte à rebours pendant le flash écran** : l'overlay blanc était au niveau `body` (z-40) donc au-dessus de tout l'onglet photobooth (z-10) — les chiffres restaient cachés. L'overlay est déplacé dans `#camWrap` (même contexte d'empilement, z-40) : le compte à rebours (z-45, noir sur blanc via `body.flashing`) est maintenant bien visible par-dessus le blanc

## [3.0.14] — 2026-11-26
- Flash écran (🖥️) : l'écran blanc s'allume désormais **pendant tout le minuteur 3-2-1 et jusqu'à la capture** (compte à rebours affiché en noir sur blanc), au lieu d'un éclair imperceptible à la capture. Comportement identique que l'imprimante soit connectée ou non — le flash ne dépend pas de l'imprimante

## [3.0.13] — 2026-11-26
- **Un seul bouton flash** en haut à gauche : 🔦 torche LED si la caméra active la supporte, **sinon 🖥️ écran blanc** (plein blanc pendant le minuteur + capture) — ex. caméra Face sans flash. Le bouton est caché quand la caméra est arrêtée ; l'icône/état suivent le switch de caméra

## [3.0.12] — 2026-11-26
- **Flash écran** (simulation de flash sur téléphone) : bouton 🖥️ en haut à gauche — pendant le minuteur 3-2-1 et la capture, l'écran passe **plein blanc** (overlay) ; **Wake Lock** (`navigator.wakeLock`) actif dans l'onglet Photobooth pour empêcher l'assombrissement automatique. Note : aucune API web ne peut régler la luminosité système au max — la combine plein blanc + wake lock est le maximum atteignable (luminosité à régler manuellement au max)

## [3.0.11] — 2026-11-26
- **Flash / torche de la caméra** : bouton 🔦 en haut à gauche du photobooth (visible uniquement si la caméra active expose la capacité `torch`) — fonctionne sur téléphone Android (Chrome) et sur les webcams PC qui le supportent, via `applyConstraints({ advanced: [{ torch }] })`

## [3.0.10] — 2026-11-26
- Photobooth : barre du bas réorganisée — **📸 au centre, 50 % plus grand** (114 px), « Démarrer la caméra » à **gauche** et 🔄 à **droite**, les 3 alignés tout en bas

## [3.0.9] — 2026-11-26
- **Fix position du bouton ✕ Quitter** en plein écran : le conteneur caméra (`#camWrap`) gardait `margin: 0 auto`, donc il se centrait sur la largeur intrinsèque de la vidéo — le bouton était décalé vers le milieu et **bougeait au switch de caméra** (résolutions différentes). `#camWrap` est maintenant forcé en `width: 100%; margin: 0` en mode plein écran : ✕ collé à droite de l'écran, fixe

## [3.0.8] — 2026-11-26
- **Fix switch caméra** : le premier appui sur 🔄 bascule vraiment de caméra (la caméra active est maintenant identifiée via `deviceId` du flux, au lieu de retomber sur `cameras[0]` = la caméra déjà active)

## [3.0.7] — 2026-11-26
- Photobooth : **miroir selfie toujours actif** et **minuteur 3-2-1 toujours actif** (plus de cases à cocher)
- Photobooth : **cadre + date supprimé** autour de la photo (photo brute, 384 px)
- **Popup ✅ de réussite** après une impression réussie (comme les erreurs ❌)
- **Plus de barre d'état nulle part** : tous les retours (erreur, succès, avancement) passent par la popup centrée fermable

## [3.0.6] — 2026-11-26
- Erreurs affichées en **popup centrée fermable** (bouton OK ou clic à côté)
- Bouton **📸 rond en bas à droite** ; « Démarrer la caméra » et 🔄 **empilés à gauche**

## [3.0.5] — 2026-11-26
- Photobooth : **on ne quitte plus l'onglet** après la photo
- Message d'erreur ❌ si l'imprimante n'est pas connectée ou ne répond pas

## [3.0.4] — 2026-11-26
- Badge caméra en haut à gauche et messages caméra en bas supprimés
- Le **libellé du bouton 🔄 affiche la caméra active** : 🔄 Face / 🔄 Dos

## [3.0.3] — 2026-11-26
- Photobooth plein écran : texte d'info du bas supprimé
- Badge **Face/Dos en haut à gauche** (symétrique du bouton ✕ Quitter)

## [3.0.2] — 2026-11-26
- Bouton **✕ Quitter** pour sortir du photobooth plein écran (retour à l'onglet précédent)
- **Un seul bouton 🔄 Changer de caméra** qui bascule recto/verso (remplace la liste déroulante)

## [3.0.1] — 2026-11-26
- Photobooth : mode **A9=1 (mono, éjection réduite) forcé par défaut** (au lieu du HD 2)

## [3.0.0] — 2026-11-26
- **Navigation par onglets** (barre du bas) : 🖨️ Imprimante / ✏️ Contenu / 📸 Photobooth
- Photobooth **plein écran**, switch caméra recto/verso, « Prendre la photo » **imprime directement**

## [2.7.9] — 2026-11-25
- Mode **A9=1** (mono, « less post-print feed ») sélectionné par défaut — réduit l'avance automatique du papier faite par le firmware après chaque impression
- PR #1 fusionnée dans `main` (validée)

## [2.7.8] — 2026-11-25
- **Flow control MXW01** : une notification `AE` reçue pendant l'envoi des données `AE03` met l'envoi en pause 150 ms (sinon les grosses impressions 4 bits sont tronquées — buffer plein)
- `A7` rebaptisé « ID série » (6 octets)

## [2.7.7] — 2026-11-25
- **Feed post-impression (A3) désactivé par défaut** — le papier n'avance plus automatiquement après une impression ; bouton manuel « Avancer le papier » conservé

## [2.7.6] — 2026-11-25
- Helpers `val()`/`isChecked()` avec valeurs par défaut — l'app ne plante plus si un élément HTML manque (vieux cache)

## [2.7.5] — 2026-11-25
- Case « Avancer après chaque impression » : le feed A3 post-impression devient optionnel (0 si décoché) — évite le papier qui avance tout seul en différé quand AA est manqué

## [2.7.4] — 2026-11-25
- **Fix alignement image MXW01** : données `AE03` envoyées par **lignes complètes** (48/192 octets), **padding à 90 lignes minimum**, 4 bpp : pixel pair dans le demi-octet **haut** (high nibble)

## [2.7.3] — 2026-11-25
- L'ID série / compteur **A7 aussi affiché dans l'état** (bouton manuel + polling 30 s), via `formatQueryCount` (hex + LE16)

## [2.7.2] — 2026-11-25
- **Fix parser MXW01** : les réponses arrivent **sans `0xFF` final** (capture réelle) — parser désormais basé sur la longueur, footer FF optionnel ; ack A9, statut A1 et fin AA reconnus

## [2.7.1] — 2026-11-25
- Diagnostic bouton Connecter : `window.onerror` affiché dans l'UI, log « app prête », service worker en network-first (évite les versions désynchronisées en PWA)

## [2.7.0] — 2026-11-25
- Photobooth : **miroir selfie + minuteur 3-2-1**
- **Page de test** (mire) en un clic
- Compteur d'impressions **A7** affiché dans Infos appareil (avec B0/B1)

## [2.6.0] — 2026-11-25
- **Panneau Labo protocole** : envoi de trames brutes (cmd/payload hex) sur AE01, boutons rapides A7/AB/A4/B1, réponses dans le journal BLE
- Procédure de reverse engineering (jadx sur l'APK FunPrint, snoop HCI) dans le README

## [2.5.1] — 2026-11-25
- Mode **HD (4 bits) sélectionné automatiquement** dans l'onglet Photobooth, mode précédent restauré en quittant

## [2.5.0] — 2026-11-25
- **Onglet Photobooth** : webcam live (`getUserMedia`), capture 384 px, cadre + date + texte optionnel, impression en un clic

## [2.4.0] — 2026-11-25
- **Onglet Modèles** : 3 templates vectoriels thème thé (cadre bas-relief + feuilles + QR optionnel, médaillon sceau, bandeau branche), champs dynamiques, aperçu live

## [2.3.0] — 2026-11-25
- **QR codes hors ligne** (onglet dédié, génération locale)
- **PWA installable** (manifest + service worker + icônes)
- **Reconnexion auto** au dernier appareil (un clic)
- **Polling d'état 30 s** avec alerte batterie < 20 %
- **CI GitHub Actions + tests unitaires du protocole** (`npm run ci`)

## [2.2.1] — 2026-11-25
- **Sonde WebUSB** : boutons « Autoriser un appareil USB… » et « Sonder l'USB » listant les périphériques (VID:PID) via `navigator.usb` — le MXW01 n'expose aucun port de données USB (USB-C = charge seule), documenté

## [2.1.1] — 2026-11-25
- État de l'imprimante interrogé **automatiquement dès la connexion** (en plus du bouton manuel)

## [2.1.0] — 2026-11-25
- **Choix du mode d'impression** : mono 1 bit vs **16 niveaux de gris 4 bits « HD »** (A9 mode 2, 192 octets/ligne)
- Note DPI fixe ~203 dpi réels (384 points sur 57 mm, « 300 DPI » = marketing) dans l'UI et le README

## [2.0.1] — 2026-11-25
- Notifications sur **toutes** les caractéristiques notify/indicate du service (AE02+AE04+AE05), statut A1 ré-essayé, log de chaque trame reçue décodée

## [2.0.0] — 2026-11-25
- **Support du protocole MXW01 (Agodeo/FunPrint)** en plus du « cat » classique : détection auto via la caractéristique de données `AE03` (trames `22 21`, commandes sur `AE01`, réponses `AE02`, image `AE03`)

## [1.4.1] — 2026-11-25
- Log du canal BLE choisi, erreur explicite si pas de canal d'écriture, écriture avec acquittement privilégiée, prise en charge AF01/AF02

## [1.4.0] — 2026-11-25
- Écritures BLE découpées en morceaux de 20 octets (MTU 23), pauses de 80 ms entre commandes d'init

## [1.3.0] — 2026-11-25
- Version 1.3.0 (suivi interne)

## [1.2.0] — 2026-11-25
- **Numéro de version affiché dans l'en-tête** et dans le journal BLE au démarrage

## [1.1.0] — 2026-11-25
- Diagnostic au chargement (contexte non sécurisé / navigateur incompatible / Bluetooth éteint), robustesse BLE : réassemblage des notifications fragmentées, handshake à la connexion, GATT 3 tentatives, service AF30, message explicite si l'imprimante est connectée ailleurs

## [1.0.0] — 2026-11-25
- **Première version** : app web statique Web Bluetooth pour imprimante Agodeo/FunPrint (protocole « cat printer » `51 78`), connexion, état, impression texte/image, avance du papier, journal BLE en hex
