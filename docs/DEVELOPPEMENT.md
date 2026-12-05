# Vanta — documentation développeur

> Présentation et téléchargement : voir le [README](../README.md).

Navigateur Windows pensé pour les joueurs, écrit en Rust avec **WebView2** (le moteur Chromium
d'Edge déjà installé sur Windows 10/11). L'interface est en HTML/CSS dans une WebView dédiée,
toute la logique (onglets, limiteurs, bloqueur, stockage) est en Rust.

## Compiler et lancer

```powershell
cd "D:\Documents(D)\Browser"
cargo run --release
```

Prérequis : Rust (toolchain MSVC) + Visual Studio Build Tools, et le runtime WebView2 Evergreen
(présent par défaut sur Windows 10/11). Le premier build prend quelques minutes (SQLite, adblock).
L'exécutable final est `target\release\vanta.exe`.

Runtime C de Microsoft intégré aux exécutables (`.cargo/config.toml` : `+crt-static`) : `vanta.exe`
et `VantaSetup.exe` ne dépendent pas du « Visual C++ Redistributable » (sans ça : erreur 0xc000007b
ou « VCRUNTIME140.dll introuvable » chez certains). `publish-release.ps1` lit la table d'importation
des deux `.exe` et refuse de publier s'ils dépendent de `vcruntime*`, `msvcp*` ou `api-ms-win-crt-*`.
Ne pas définir la variable d'environnement `RUSTFLAGS` (elle remplacerait ce réglage).

## Créer l'installateur

```powershell
.\build-installer.ps1
```

Compile Vanta puis l'installateur et produit `dist\VantaSetup.exe` (un seul fichier, qui
embarque Vanta). L'installateur permet de choisir **n'importe quel dossier** (un
sous-dossier `Vanta` est ajouté si besoin ; il demande les droits administrateur seulement
pour un dossier protégé comme `C:\Program Files`), crée les raccourcis Bureau / menu
Démarrer, peut activer le lancement au démarrage de Windows, et inscrit Vanta dans
*Paramètres > Applications* avec un désinstalleur (`uninstall.exe`) qui propose de garder
ou supprimer les données. Relancé sur une installation existante, il fait une mise à jour.

## Mises à jour automatiques

Les versions sont publiées sur **GitHub Releases**. Vanta vérifie au démarrage puis toutes
les 6 h, télécharge la nouvelle version en arrière-plan, vérifie sa **signature Ed25519**,
puis propose « Redémarrer » (ou l'installe à la fermeture). Réglable dans
*Réglages > Mises à jour* : télécharger puis proposer (défaut), installer automatiquement,
prévenir seulement, ou jamais. L'installateur télécharge lui aussi la dernière version
(repli sur la version incluse s'il est hors ligne).

### Mise en place (une seule fois)

1. Crée un dépôt GitHub **public** (ex. `vanta`) et indique-le dans `release.json` :
   `"github_repo": "ton-pseudo/vanta"`.
2. Installe GitHub CLI : `winget install GitHub.cli`, puis `gh auth login`.

### Publier une version

```powershell
.\publish-release.ps1 -Version 0.2.0 -Notes "Nouveautés…"
```

Le script met à jour le numéro de version, compile, **signe** `vanta.exe`, compile
l'installateur et publie la release (`vanta.exe`, `vanta.exe.sig`, `VantaSetup.exe`).
Avec `-Store`, il crée aussi le paquet Microsoft Store (`dist\Vanta-<version>.msix`, signé par
Microsoft après envoi dans le Partner Center). Voir [SIGNATURE.md](SIGNATURE.md).
Lien permanent vers le dernier installateur :
`https://github.com/<pseudo>/vanta/releases/latest/download/VantaSetup.exe`.

Au premier lancement, il crée la clé de signature : privée dans
`%APPDATA%\VantaRelease\signing.key` (**à sauvegarder**, jamais dans le dépôt), publique
dans `assets\update-public.key` (à garder dans le dépôt). Sans la clé privée, plus aucune
mise à jour ne sera acceptée par les installations existantes.

> Les versions compilées **avant** la configuration (sans `release.json` ni clé) ne se
> mettent pas à jour : réinstalle une fois avec un `VantaSetup.exe` publié.

## Fonctionnalités V1

| Domaine | Détail |
|---|---|
| **Vanta Core** | Limiteur **RAM** (suspension puis déchargement des onglets les plus anciens), plafond **CPU** strict (Job Object Windows), limiteur **réseau** par onglet (DevTools Protocol), suspension auto des onglets inactifs, graphiques en direct |
| **Mode jeu** | Détection auto d'un jeu plein écran (exclusif ou fenêtré sans bordure) → limites renforcées + suspension des onglets d'arrière-plan. Modes Auto / Forcé / Off |
| **Bloqueur** | adblock-rust (moteur de Brave) avec EasyList, EasyPrivacy, uBlock filters et Liste FR, masquage cosmétique, liste blanche par site (clic sur le bouclier) |
| **Panneau latéral** | Discord, YouTube Music, Spotify (sessions conservées, la musique continue en arrière-plan) + apps perso dans les réglages. Chaque appli s'affiche en **version mobile portrait** (émulation téléphone) ou bureau, avec zoom, largeur réglable (glisser le bord) et ouverture en onglet |
| **Onglets** | Session restaurée en **chargement paresseux**, réordonnancement par glisser, muet, dupliquer, décharger, rouvrir (Ctrl+Maj+T), clic molette pour fermer |
| **Écran partagé** | Bouton dans la barre d'outils ou **Ctrl+clic** sur un onglet |
| **Hub gaming** | Page d'accueil avec jeux gratuits (Epic, Steam, GOG, Prime, itch.io via GamerPower), sites favoris, statistiques |
| **Import** | Favoris + historique depuis Chrome, Edge, Brave, Opera, Opera GX |
| **Extensions** | Extensions Chrome décompressées (dossier `%APPDATA%\Vanta\extensions`) |
| **Favoris** | Gestionnaire vanta://bookmarks : dossiers et sous-dossiers, renommage (F2 / double-clic), glisser-déposer (favoris et dossiers), sélection multiple (Ctrl/Maj), déplacement groupé, annulation de suppression ; dossiers affichés dans la barre de favoris |
| **Téléchargements** | Gestion native WebView2 (téléchargement parallèle activé), menu déroulant sous le bouton ↓ avec progression, taille, vitesse et temps restant, pause / reprise / annulation / réessai, double-clic pour ouvrir ou exécuter, anneau de progression sur le bouton |
| **Démarrage** | Option « Lancer Vanta au démarrage de Windows » (clé `Run` de l'utilisateur) et « Démarrer réduit » |
| **Navigation privée** | Fenêtre privée (Ctrl+Maj+N, bouton masque de la barre latérale, action d'onglet, clic droit sur un lien) : processus séparé en mode InPrivate, rien n'est conservé à la fermeture (historique, cookies, cache, session, liste des téléchargements, icônes) ; thème violet et badge PRIVÉ |
| **VPN (Tor)** | `src/tor.rs` : relais SOCKS5 local (127.0.0.1, port au hasard) toujours actif, donné à WebView2 (`--proxy-server`, réseau local en direct) et à ureq (`ALL_PROXY=socks5h://…`) ; VPN coupé = connexion directe (Happy Eyeballs simplifié), activé = Arti (Tor en Rust, lancé au 1er usage), jamais de repli en direct ; chaque bascule coupe les connexions ouvertes (`watch` de génération). WebRTC refusé pendant le VPN : garde injectée dans toutes les pages (`webrtc_guard_js`, fonction secrète par session appelée à chaque bascule). Bouton `#vpn` à côté du bouclier, menu `vpn` du flyout (interrupteur, progression, « Nouvelle identité » = `isolated_client`), Ctrl+Maj+E ; `Settings.vpn` retenu (pas en privé) |
| **Lecteur réduit** | Bouton « Lecteur réduit » au survol des vidéos et dans la barre d'outils : picture-in-picture natif de Chromium (geste utilisateur via DevTools `Runtime.evaluate`), repli sur une fenêtre Vanta toujours au premier plan (WebView de l'onglet déplacée avec `reparent`) ; option automatique au changement d'onglet |
| **Sites fréquents** | Retirables depuis l'accueil (×, annulable) : `hidden_sites.json`, l'historique n'est pas modifié |
| **Divers** | Historique SQLite, téléchargements, plein écran vidéo, DevTools (F12), couleur d'accent |

## Raccourcis

`Ctrl+T` nouvel onglet · `Ctrl+W` fermer · `Ctrl+Maj+T` rouvrir · `Ctrl+Tab` / `Ctrl+Maj+Tab` changer ·
`Ctrl+L` / `F6` barre d'adresse · `Alt+Entrée` (dans la barre) ouvrir dans un nouvel onglet ·
`Ctrl+D` favori · `Ctrl+H` historique · `Ctrl+J` téléchargements · `F12` DevTools ·
clic droit sur un onglet : actions (dupliquer, écran partagé, son, décharger, fermer).

## Architecture

```
src/
  main.rs        point d'entrée
  storage.rs     paramètres, favoris, session, téléchargements, réglages par site (JSON)
                 + historique (SQLite)
  suggest.rs     suggestions du moteur de recherche (option, désactivée par défaut)
  crx.rs         extensions des magasins : adresse de téléchargement, vérification CRX3
                 (signature RSA du développeur), décompression ZIP sûre, autorisations en clair
  diag.rs        journal de diagnostic local (logs\vanta.log, panique, rapport)
  extinfo.rs     manifestes des extensions (nom traduit, popup, options, identifiant)
  security.rs    règles de sécurité testables partout : origine des pages internes, fenêtres
                 ouvertes par les sites, schémas externes bloqués, téléchargements à risque
  blocker.rs     listes de filtres, 2 moteurs adblock-rust (pubs / traqueurs EasyPrivacy)
  import.rs      import Chromium (Bookmarks JSON, History SQLite)
  blocker.rs     (détail) 2 moteurs adblock (pubs + cosmétique / traqueurs) + table compacte de
                 domaines HaGeZi Pro (protection renforcée : noms à l'envers, triés, codés par préfixe
                 par blocs de 32, ~2,8 Mo au lieu de 5,3 ; fichier `VDS2`) + règles VANTA_STRONG / VANTA_MAX
                 (niveaux renforcé / maximal, `$third-party`) dans le moteur traqueurs ; requête bloquée = adresse
                 détournée vers https://0.0.0.0:1/ (échec réseau immédiat), 403 vide pour cadres
                 et images (repliés dans la page), ressource de remplacement servie en 200 pour
                 les règles `$redirect=` ; masquage générique : COSMETIC_JS (pages.rs) signale les classes / id,
                 commande web « cosm » -> hidden_class_id_selectors ; scriptlets (`##+js(...)`) :
                 ressources de uBlock Origin (docs/ubo/resources.json, GPLv3, téléchargées comme
                 les listes, listes uBO « de confiance » pour les `trusted-*`), précédées de la
                 garde MIT `src/adguard.js` (API du lecteur YouTube nettoyée, pubs YouTube passées,
                 cadres bloqués repliés, Global Privacy Control, anti-empreinte canvas / WebGL /
                 audio avec une graine tirée à chaque lancement : `blocker::set_farbling`) ; garde =
                 UN script de document par onglet (`guard_script(whitelist)` : sites autorisés
                 vérifiés dans la page avec `location.ancestorOrigins`), puis les scriptlets
                 des seuls sites de la page affichée qui en ont (`scriptlets_for(url)`, vide
                 pour la plupart, cache par nom d'hôte) ; native.rs `prepare_scriptlets` :
                 retirés à chaque nouvelle page, tout refait quand le bloqueur, son état ou
                 les sites autorisés changent ; le moteur anti-traqueurs ne garde que les
                 ressources de redirection
  games.rs       flux des jeux gratuits (GamerPower, cache 1 h) + tri des nouveaux pour l'alerte
  wishlist.rs    liste de souhaits (wishlist.json, 100 jeux) et prix CheapShark (recherche, 25 jeux par
                 requête, cache 1 h, noms des boutiques 7 j) ; `alert_for` : seuil, plus bas historique, une
                 alerte par offre ; liens = page de redirection CheapShark (condition de son API)
  theme.rs       thèmes complets (palettes) servis en vanta://theme.css
                 + thème « custom » (fond, texte, arrondi) dont les autres couleurs sont
                 dérivées par mélange (`mix`), clair ou sombre selon la luminance du fond
  mods.rs        mods de pages : mods fournis + mods.json (`user-<ms>`), sites nettoyés
                 (`clean_site`), CSS ≤ 64 Ko ; `script()` = une feuille « adoptée »
                 (CSSStyleSheet, non bloquée par la CSP des sites) remplacée à chaque réévaluation ;
                 win/pagemods.rs : script dans les onglets (`refresh_mods`), commandes `mod_*`
  clip.rs        clips et GIF : `rect_js` (plus grande vidéo visible, sinon la page), `frame_params`
                 (Page.captureScreenshot réduit à 480 px), `encode_gif` (crate gif, NeuQuant,
                 délais d'après l'heure des images), scripts MediaRecorder `clip_start_js` /
                 `clip_stop_js` (WebM en base64 dans la page) / `clip_chunk_js` (lu par 2 Mo) ;
                 win/clip.rs : `App.rec`, `Ev::Rec(RecEv)` (routé vers la fenêtre de l'onglet),
                 GIF ~12 images/s (20 s max, arrêt si on quitte l'onglet), clip 60 s max,
                 fichier copié en CF_HDROP (`native::set_clipboard_file`), badge #rec-badge
  live.rs        alertes de live sans API : `parse_channel` (twitch.tv/<login>, youtube.com/@x,
                 /channel/UC…), Twitch = aperçu static-cdn.jtvnw.net/previews-ttv/live_user_<login>
                 (200 en direct, redirection sinon) + titre lu dans og:description ; YouTube = page
                 <chaîne>/live (cookie SOCS=CAI) : lien canonique watch?v= + isLiveNow ou
                 itemprop isLiveBroadcast sans endDate ; `Settings.live_channels` (50 max)
  packs.rs       thèmes complets (« mods ») : thèmes fournis + themes.json, fichiers dans
                 themes\<id>\ (wallpaper.<ext>, sound-<événement>.<ext>), export / import
                 .vantatheme (JSON + base64, noms de fichiers en liste blanche, tailles plafonnées)
  shot.rs        captures d'écran : décodage PNG sans dépendance (pour le bitmap CF_DIB du
                 presse-papiers), scripts injectés (zone dans une racine fantôme fermée,
                 horodatage local, taille du document), paramètres de Page.captureScreenshot
  i18n.rs        langue (fr / en / celle de Windows) ; dictionnaire ui/i18n-en.json servi avec le
                 traducteur ui/i18n.js en vanta://i18n.js, et tr() pour les textes natifs
  notes.rs       bloc-notes du panneau latéral (notes.json, limites)
  sysmon.rs      RAM (mémoire privée) / CPU de Vanta + ses processus WebView2
  win/mod.rs     fenêtre tao, WebView enfants, IPC, politique mémoire, limiteurs
  win/native.rs  COM WebView2 (requêtes, CDP, suspension, audio, extensions, plantages,
                 zoom, autorisations), Job Object CPU, détection de jeu plein écran ;
                 raccourcis : `shortcut_for` (table unique, aussi utilisée par l'interface via la
                 commande `key`) ; menus contextuels : `install_page_menu` (onglets : nouvel
                 onglet, fenêtre privée, image, recherche de la sélection, traduire, lecture ;
                 pages internes sans outils) et `install_ui_menu` (interface : menu d'édition
                 dans les champs seulement, « Coller et y aller » dans la barre d'adresse,
                 presse-papiers lu par `clipboard_text`)
  win/windows.rs plusieurs fenêtres : état propre à chaque fenêtre dans `WinState` (`App.w` =
                 fenêtre traitée, `App.others` = les autres, `switch_to` les échange) ;
                 `route` dirige chaque événement vers sa fenêtre (onglet, interface) ou celle
                 au focus ; création dans la boucle d'événements (`pending_windows`) ; onglet
                 détaché = `take_tab` + `adopt_tab` (WebView2 `reparent`, sans rechargement) ;
                 2e lancement : canal nommé `vanta-main-<utilisateur>` (`private::forward` /
                 `listen_main`), message « window » ou une adresse
  win/private.rs fenêtre privée (`--private`, canal « private ») et fenêtre Tor = `--private --tor`
                 (`is_tor`, canal « tor », `open_tor`) : relais forcé sur Tor (dossier
                 tor-window, profil WebView2-Tor), proxy sans contournement (`<-loopback>`),
                 --lang en-US, CDP fuseau UTC + langue (`native::tor_harden`, à chaque page),
                 recherche `storage::DDG_ONION` ; .onion ouvert ailleurs -> fenêtre Tor
                 (`security::is_onion`, garde de navigation). Arti avec `onion-service-client`
  win/workspaces.rs espaces de travail : liste dans `Settings.workspaces` (commune aux fenêtres),
                 `Tab.ws`, espace affiché `WinState.ws_active` (+ dernier onglet par espace
                 `ws_last`), gardés dans la session ; `activate` passe à l'espace de l'onglet,
                 `close_tab` / Ctrl+Tab / Ctrl+1..9 restent dans l'espace ; commandes `ws_*`, `tab_ws`.
                 Onglets verticaux : purement dans ui/chrome.html (`html.vtabs`, #tabs déplacé
                 dans #vtabs ; la page suit le rectangle de #content)
  win/omni.rs    suggestions de la barre d'adresse (onglets, favoris, historique, complétion)
  win/site.rs    zoom mémorisé par site, demandes d'autorisation (bulle) et menu du cadenas
                 ; mode sombre forcé (CDP Emulation.setAutoDarkModeOverride par onglet,
                 réappliqué à chaque navigation ; exception par site = autorisation « dark »)
  win/sounds.rs  sons de frappe (script `KEY_SOUND_JS` ajouté aux onglets seulement si activés ;
                 la page envoie {cmd:"ks", k:"key|space|enter|back"}, jamais la touche),
                 musique jouée par l'interface de la fenêtre au premier plan (`update_music`,
                 coupée en mode jeu / onglet sonore), commandes `pack_*`, `sound_*`, `snd_test` ;
                 ui/sounds.js : synthèse Web Audio des packs et des 4 musiques, sons importés
                 servis en /sound/<nom>
  win/shot.rs    capture : Runtime.evaluate (zone / taille) puis Page.captureScreenshot ;
                 enregistrement et presse-papiers (PNG + CF_DIB) dans un fil à part ;
                 seules les captures récentes s'ouvrent depuis la notification
  win/crash.rs   récupération après plantage (rechargement, page « Oups », redémarrage)
  win/extensions.rs  bouton Extensions : liste et popup d'extension sous le bouton
  win/pages.rs   pages internes vanta:// embarquées + script injecté dans les onglets
  win/notify.rs  notifications : modèle unique, centre (cloche), actions gardées côté Rust
  win/groups.rs  groupes d'onglets (couleurs, onglets toujours côte à côte)
  win/gamealert.rs  alerte jeux gratuits (question unique, vérification toutes les 3 h)
  win/livealerts.rs alertes de live : vérification toutes les 5 min (fil + `Ev::LiveResult`),
                 notification au passage en direct (résumé si plusieurs), menu « live » du
                 bouton de la barre latérale (aligné « side »), commandes `live_*` ;
                 `apply_settings` garde `live_channels` (gérées seulement par `live_*`) ;
                 photo de profil = og:image de la page (CDN Twitch / YouTube seulement,
                 `valid_avatar`), cherchée à l'ajout puis une fois par session si absente
  win/greedy.rs  onglets gourmands : toutes les 10 s, `native::page_metrics` (CDP Performance :
                 TaskDuration, Timestamp, JSHeapUsedSize) sur les onglets d'arrière-plan de
                 toutes les fenêtres (pas son, pas suspendus, pas PiP, pas sites ignorés) ->
                 `Ev::TabPerf` ; CPU ≥ seuil 3 mesures de suite ou mémoire JS ≥ seuil ->
                 notification (« ask ») ou `discard_tab` (« auto »), 15 min entre deux alertes
  win/battery.rs mode batterie : `native::on_battery` (GetSystemPowerStatus) toutes les 20 s ;
                 actif = délais de veille 2 min / déchargement 20 min (`shorter`), animations
                 coupées et halo retiré (`eff_reduce_motion` / `eff_glow` dans `theme_key`),
                 musique coupée, fond de l'accueil figé (`vantaBattery`), badge #bat-badge
  win/pricealert.rs commandes `wish_*` de l'accueil, alerte de prix (toutes les 6 h, 1re après 90 s)
  win/tip.rs     infobulles de l'interface (petite fenêtre flottante sans focus ni clics)
  favicons.rs    cache des icônes de sites
ui/              interface (chrome.html), pages internes (start, settings, history…),
                 menu déroulant (flyout.html : téléchargements, bouclier, notifications,
                 dossiers de favoris en cascade, recherche d'onglets, suggestions de la barre
                 d'adresse, autorisations, cadenas), pile de notifications
                 (notify.html), mode lecture (reader.html), listes déroulantes arrondies (select.js)
ui/vendor/       Readability.js (Mozilla, licence Apache 2.0) pour le mode lecture
assets/          icône de l'application (vanta.ico, app-icon.svg)
installer/       VantaSetup : installateur / désinstalleur (Rust + WebView2)
crates/vanta-update/  mises à jour : GitHub Releases, téléchargement, signature Ed25519
tools/release/   vanta-release : clé de signature + signature des versions
release.json     dépôt GitHub des mises à jour
```

Le menu déroulant et les notifications sont des **fenêtres flottantes transparentes**
rattachées à la fenêtre principale : la page dessine elle-même les coins arrondis et
l'ombre, et le menu peut déborder de la fenêtre (sous-menus des dossiers).

Toutes les WebView partagent **un seul environnement WebView2** (mêmes processus navigateur/GPU).
Les onglets masqués passent en `MemoryUsageTargetLevel::Low`, et les onglets restaurés ne sont
créés qu'au premier clic.

Données : `%APPDATA%\Vanta` (settings.json, bookmarks.json, session.json, history.db,
block_stats.json, notes.json…, profil WebView2). Depuis la 0.4.0, ces fichiers sont chiffrés
(DPAPI, `src/vault.rs`, en-tête `VANTA-DPAPI1`) ; l'historique est une base SQLite en mémoire
enregistrée chiffrée (au plus une fois par minute et à la fermeture). Sauvegardes quotidiennes :
`backups\AAAA-MM-JJ` (`src/backup.rs`). Pour tester sans toucher au vrai profil :
`$env:VANTA_DATA_DIR="D:\VantaTest"`.

## Traductions

Le texte source est en **français**, directement dans le code. L'anglais vient d'un dictionnaire :

- `ui/i18n-en.json` : `exact` (texte français -> anglais) et `patterns`, des modèles avec
  trous numérotés (`["{1} favori(s)", "{1} bookmark(s)"]`) ;
- `ui/i18n.js` : chargé en premier par chaque page interne (`vanta://i18n.js`, précédé de la
  langue et du dictionnaire), il traduit les textes et les attributs `title`, `placeholder`…
  dès qu'ils apparaissent (MutationObserver). Un élément `data-notr` (titres de pages, notes,
  favoris) n'est jamais traduit ; `data-en-html` donne la version anglaise d'un titre mis en forme ;
- `src/i18n.rs` : `tr()` pour les textes affichés par Windows (boîtes de message, menu
  contextuel, titres de fenêtres) ;
- l'installateur a son propre dictionnaire (`installer/ui/setup-en.json`) et réutilise `ui/i18n.js`.

Pour ajouter un texte : l'écrire en français, puis ajouter sa traduction dans le dictionnaire.

## Sécurité

- Les pages internes `vanta://` ont accès à l'API de Vanta ; Rust vérifie l'**origine exacte**
  (`https://vanta.localhost/`) de chaque message, les pages web n'y ont pas accès.
- Mode lecture : l'article extrait d'un site est nettoyé (liste blanche de balises, liens et
  images http(s) seulement) puis affiché dans une iframe `sandbox` sans script, avec sa propre CSP.
- Raccourcis clavier capturés **nativement** (WebView2 `AcceleratorKeyPressed`) : une page ne
  peut pas les déclencher.
- Pages internes servies avec une CSP stricte, `frame-ancestors 'none'` et `nosniff` ;
  l'interface et le menu déroulant ne peuvent pas quitter leur page.
- Toutes les données affichées sont échappées ; seules les adresses `http(s)` sont acceptées
  pour les favoris, applis du panneau et liens externes (pas de `javascript:`).
- SmartScreen (Microsoft) actif par défaut, désactivable dans les réglages.
- Mises à jour signées (Ed25519 sur version + SHA-256) : un fichier modifié ou une ancienne
  version renommée est refusé, même si le dépôt GitHub était compromis.
- `cargo audit` : aucune vulnérabilité connue dans les dépendances.

## Limites connues (V1)

- La RAM d'un onglet reste celle de Chromium : le gain vient de la suspension/déchargement et du
  chargement paresseux, pas d'un moteur plus léger.
- Le plafond CPU s'applique à tout Vanta (interface comprise), pas onglet par onglet.
- Extensions : pas de bouton d'extension dans la barre ; le popup s'ouvre dans un onglet
  (bouton ↗ dans les réglages, chemin `popup.html` supposé).
- Pas encore de suggestions dans la barre d'adresse ni de menu clic droit natif sur les onglets
  (une barre d'actions le remplace, car les menus HTML seraient masqués par la page).

## Tests de sécurité

- `cargo test` : paquets CRX de test de Chromium (`tests/data/crx`, licence BSD) pour la
  vérification des extensions ; règles de `security.rs` (origine exacte des pages internes, liens externes
  bloqués, téléchargements trompeurs, accès aux ressources internes…).
- `tools/xss-test` : charge chaque page de `ui/` dans un navigateur simulé (jsdom) avec des
  titres, adresses, noms de fichiers et suggestions piégés, et vérifie qu'aucun code ne peut
  s'y exécuter ; `autoplay-test.js` vérifie la garde de lecture automatique. Nécessite Node.js :

  ```powershell
  cd tools\xss-test
  npm install
  npm test
  ```

## Tests du bloqueur

- `cargo test blocker` : règles de Vanta, scriptlets (liste ordinaire / de confiance, garde,
  cache), ressources `$redirect=`, exception LinkedIn ; avec les listes et ressources réelles si
  elles sont dans `/tmp/lists` et `/tmp/ubo-resources.json` (pubs vidéo YouTube : json-prune).
- `node tools\adguard-test\test.js` : garde anti-pubs (`src/adguard.js`) dans une page
  simulée : réponses fetch / XHR du lecteur YouTube, `ytInitialPlayerResponse`, pub passée,
  cadre replié, GPC, anti-empreinte (export bruité stable, original intact, audio). Sans dépendance.
- `docs/ubo/resources.json` se régénère depuis un clone de uBlock Origin (le code n'est jamais
  exécuté, seulement lu) :

  ```powershell
  git clone --depth 1 https://github.com/gorhill/uBlock $env:TEMP\ubo
  python tools\ubo-resources\build.py $env:TEMP\ubo docs\ubo\resources.json
  ```

  puis mettre à jour le commit dans `docs/ubo/LICENSE.txt` et lancer `publish-readme.ps1`.
- `publish-readme.ps1` **signe** `docs/ubo/resources.json` avec la clé de publication
  (`vanta-release sign-file docs\ubo\resources.json ubo-resources` → `resources.json.sig`) et
  envoie les deux fichiers. Ces scriptlets sont du code exécuté dans les pages : Vanta refuse un
  fichier sans signature valide (il garde alors la version déjà téléchargée), même s'il vient du
  dépôt GitHub. Une compilation sans `assets/update-public.key` ne vérifie rien (développement).
