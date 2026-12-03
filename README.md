<div align="center">

<img src="docs/logo.png" width="96" alt="Logo de Vanta">

# Vanta

**Le navigateur gaming léger pour Windows.**
Il se fait discret quand tu joues, bloque les pubs par défaut et garde tes applis préférées à portée de clic.

[![Dernière version](https://img.shields.io/github/v/release/iZeyros/Vanta-browser?label=version&color=ff1f4b)](https://github.com/iZeyros/Vanta-browser/releases/latest)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0c0c0f)
![Écrit en Rust](https://img.shields.io/badge/Rust-WebView2-0c0c0f)

### [⬇ Télécharger Vanta pour Windows](https://github.com/iZeyros/Vanta-browser/releases/latest/download/VantaSetup.exe)

[![Faire un don](https://img.shields.io/badge/%E2%99%A5%20Faire%20un%20don-Ko--fi-ff5e5b?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/izeyros)

**Français** · [English](docs/README.en.md)

</div>

<br>

![Interface de Vanta : page d'accueil](docs/screenshots/interface.png)

![Thème Synthwave : fond animé, sons et musique](docs/screenshots/theme-synthwave.png)

## Pourquoi Vanta ?

Vanta est un navigateur pensé pour les joueurs, écrit en **Rust** et basé sur **WebView2**,
le moteur Chromium d'Edge déjà présent dans Windows. Résultat : un installateur léger, une
compatibilité avec tous les sites, une consommation de RAM surveillée de près et des outils
pour jouer sans que le navigateur te ralentisse.

## Fonctionnalités

### 🎮 Pensé pour le jeu
- **Vanta Core** : limite la **RAM**, le **CPU** et le **réseau** utilisés par le navigateur, avec graphiques en direct.
- **Mode jeu automatique** : dès qu'un jeu passe en plein écran, Vanta resserre ses limites et met en veille les onglets en arrière-plan. Il redevient normal quand tu quittes le jeu.
- **Onglets en veille** : les onglets inactifs sont suspendus puis déchargés (processus fermé), et ceux de la dernière session ne se chargent qu'au premier clic. Les applis du panneau latéral sont fermées quand tu fermes le panneau, sauf la musique (Spotify, ou toute appli qui joue du son).
- **Lecture automatique bloquée** : une vidéo ou un son qui démarre tout seul est mis en pause tant que tu n'as pas cliqué dans la page (réglable, exceptions par site depuis le cadenas).
- **Démarrage rapide** : le bloqueur est gardé prêt à l'emploi sur le disque (quelques millisecondes au lieu d'une demi-seconde).
- **RAM au plus bas** : un seul processus par site (l'interface et ses menus en partagent un), pas de pages préchargées en cachette, mémoire libérée en jeu et quand Vanta reste réduit, et onglets d'arrière-plan déchargés automatiquement si Windows manque de RAM.
- **Hub gaming** : la page d'accueil liste les jeux gratuits du moment (Epic, Steam, GOG, Prime Gaming, itch.io).
- **Alerte jeux gratuits** (au choix, désactivée par défaut) : une notification dès qu'un jeu devient gratuit sur les boutiques que tu suis, avec un bouton pour le récupérer.
- **Liste de souhaits et alertes de prix** : ajoute des jeux depuis l'accueil, Vanta affiche le meilleur prix toutes boutiques (Steam, Epic, GOG, Humble…, via CheapShark) et te prévient quand l'un d'eux passe en promo (réduction minimale au choix, plus bas historique toujours signalé).
- **Mode immersif** (F11) : plein écran sans aucune barre ; approche la souris du haut de l'écran pour les faire réapparaître.
- **Thèmes complets** : Vanta, Minuit, Néon, Forêt, Braise et Noir OLED changent toutes les couleurs de l'interface, en plus de la couleur d'accent.

### 🛡️ Confidentialité
- **Bloqueur de pubs et de traqueurs** intégré (moteur de Brave, listes EasyList, EasyPrivacy, uBlock Origin et Liste FR, plus 230 000 domaines de pubs, traqueurs, télémétrie et arnaques en protection renforcée ; niveau Maximal en option pour les bandeaux de cookies, boutons de partage et discussions d'assistance). Les requêtes bloquées échouent vraiment, comme avec uBlock Origin, y compris dans les iframes, les emplacements de pubs sont masqués sur tous les sites et les scriptlets de uBlock Origin sont pris en charge (pubs vidéo YouTube avant, pendant et après les vidéos, détection des bloqueurs). Signal Global Privacy Control envoyé aux sites. Un clic sur le bouclier ouvre son menu : pubs et traqueurs bloqués sur la page, domaines concernés, total depuis l'installation et interrupteur pour le site.
- **Protection contre les empreintes** : les sites qui identifient ton navigateur par le dessin d'une image (canvas) ou un son calculé reçoivent un résultat légèrement brouillé, différent sur chaque site et à chaque lancement.
- **Navigation privée** (Ctrl+Maj+N) : fenêtre séparée dont l'historique, les cookies et les données de sites sont effacés à la fermeture.
- **Fenêtre Tor** (bouton oignon du panneau latéral, ou Ctrl+Maj+X) : fenêtre privée où tout passe par le réseau Tor, sans pouvoir le couper. Accès aux **sites en .onion**, recherche par DuckDuckGo en .onion, fuseau horaire et langue standardisés, WebRTC bloqué, empreinte brouillée. Un lien .onion ouvert ailleurs s'y ouvre tout seul.
- **VPN intégré** (bouton VPN à côté du bouclier, ou Ctrl+Maj+E) : en un clic, tout passe par le réseau Tor et ton adresse IP est cachée aux sites, sans rien installer ni créer de compte. Tes onglets et tes connexions aux sites sont gardés ; bouton « Nouvelle identité » pour changer d'adresse.
- **Mots de passe et formulaires** : Vanta propose d'enregistrer tes mots de passe et remplit les formulaires (réglable, effaçable).
- **Autorisations des sites** : micro, caméra, position, notifications… Vanta te demande avant (« Autoriser » / « Bloquer ») et retient ton choix pour chaque site. Le cadenas de la barre d'adresse permet de changer d'avis.
- **Téléchargements surveillés** : un programme ou un script demande confirmation avant d'être ouvert, un faux document (« facture.pdf.exe ») est bloqué, un programme reçu sans chiffrement (http) est mis en pause, et chaque fichier est marqué comme venant d'Internet pour que Windows le vérifie.
- **Liens dangereux bloqués** : les liens qui lancent des outils de Windows utilisés par des attaques (`ms-msdt:`, `search-ms:`, `ms-appinstaller:`…) sont bloqués ; un site ne peut pas ouvrir les pages de réglages de Vanta.
- **Protection SmartScreen** de Microsoft activée par défaut.

### 🧭 Navigation
- **Mots-clés de recherche** : `yt minecraft` cherche sur YouTube, `w Paris` sur Wikipédia, `steam`, `tw`, `r`, `gh`, `amz`, `maps`… et tes propres mots-clés.
- **Extensions du Chrome Web Store et des modules Edge** : sur la page d'une extension, clique sur **+ Ajouter à Vanta** dans la barre d'adresse. Vanta télécharge le paquet officiel, vérifie sa signature, te montre ce qu'elle pourra faire, puis l'installe ; elle se met ensuite à jour toute seule.
- **Bouton Extensions** : active une extension, ouvre son popup sous le bouton ou ses options, en un clic.
- **Barre d'adresse intelligente** : suggestions tirées de tes onglets ouverts, favoris et historique, complétion automatique du site (« yout » → youtube.com) et, en option, suggestions du moteur de recherche.
- **Onglets épinglés** : compacts, toujours à gauche, gardés dans la session et jamais déchargés par la mise en veille automatique (clic droit sur un onglet › « Épingler »).
- **Zoom par site** : Ctrl+molette ou Ctrl+plus / moins, retenu pour chaque site (Ctrl+0 pour revenir à 100 %).
- **Récupération après un plantage** : une page qui plante se recharge toute seule, un onglet en arrière-plan est simplement rechargé quand tu y reviens, et si le moteur web s'arrête entièrement, Vanta redémarre et restaure tes onglets.
- **Bloc-notes** dans le panneau latéral : notes enregistrées automatiquement sur ton PC (codes, builds, astuces…).
- **Panneau latéral** : Discord, YouTube Music, Spotify ou tes propres sites, en version mobile ou bureau, avec largeur et zoom réglables. La musique continue pendant que tu navigues.
- **Lecteur réduit** : survole une vidéo (YouTube, Twitch…) et clique sur « Lecteur réduit ». Elle flotte au-dessus de toutes tes fenêtres, même en jeu.
- **Écran partagé** : deux pages côte à côte (Ctrl+clic sur un onglet).
- **Groupes d'onglets** : nom, couleur, repliables d'un clic (clic droit sur un onglet › « Nouveau groupe »).
- **Recherche d'onglets** (Ctrl+Maj+A) : retrouve un onglet ouvert, un favori ou une page de l'historique.
- **Barre de favoris en glisser-déposer** : range tes favoris et dossiers dans l'ordre que tu veux, dépose-y un onglet, un lien d'une page ou un favori de la page des favoris. Un clic sur un dossier ouvre son menu, avec ses sous-dossiers en cascade.
- **Mode lecture** (F9) : l'article seul, sans pub ni menu, avec taille, police et thème réglables. **Traduction** des pages en un clic.
- **Fonds d'écran d'accueil** : aurore, grille rétro, particules, ou ton image, GIF ou vidéo.
- **Thèmes complets** (comme les mods d'Opera GX) : Lofi, Synthwave, Espace, Sakura, Arcade… couleurs, police, forme des onglets, fond d'écran animé, **sons de frappe** et **musique de fond** composée en direct (aucun fichier). Crée les tiens, exporte-les en `.vantatheme`, importe ceux des autres, ou utilise tes propres sons.
- **Espaces de travail** (Jeu, Travail, Perso…) : chaque espace a ses onglets, Ctrl+Maj+1 à 9 pour passer de l'un à l'autre.
- **Mods de pages** : YouTube sans Shorts, Twitch épuré, Wikipédia confortable… activables d'un clic ; crée et partage les tiens (fichiers `.vantamod`).
- **Alertes de live** : suis tes streamers Twitch et YouTube, Vanta te prévient quand ils lancent un direct (sans compte).
- **Onglets gourmands et mode batterie** : un onglet d'arrière-plan qui abuse du processeur ou de la mémoire est signalé ou mis en pause ; sur batterie, Vanta économise l'énergie.
- **Clips et GIF** : Ctrl+Maj+G pour un GIF de la vidéo ou de la page, clip vidéo avec le son ; copiés, prêts à coller dans Discord.
- **Onglets verticaux** en option, dans une colonne réductible aux icônes.
- **Paramètres avec recherche** : tape « musique », « pub » ou « ram » pour trouver le bon réglage.
- **Personnalisation poussée** : thème sur mesure (fond, texte, arrondi), boutons de la barre d'outils et blocs de la page d'accueil (horloge, recherche, sites fréquents…) à afficher et à ordonner, mode compact, largeur des onglets, barre latérale à gauche, à droite ou masquée.
- **Capture d'écran** (Ctrl+Maj+S) : une zone, la partie visible ou la page entière, enregistrée dans *Images › Vanta* et copiée dans le presse-papiers.
- **Mode sombre forcé** : assombrit les sites qui n'ont pas de thème sombre, avec des exceptions par site (cadenas).
- **Favoris avec dossiers** (sélection multiple), historique, et menu des téléchargements avec progression et temps restant.
- **Import** des favoris et de l'historique depuis Chrome, Edge, Brave, Opera et Opera GX, et **export** des favoris en fichier HTML standard.
- **Journal de diagnostic** local (aucune télémétrie) : en cas de problème, *Réglages › Diagnostic › Copier le rapport* pour ouvrir un ticket.
- **Notifications regroupées** : téléchargements, mises à jour, mode jeu… s'affichent toutes au même endroit, dans le même style, et restent consultables dans le centre de notifications (cloche).
- **En français ou en anglais** : la langue de Windows est choisie automatiquement, modifiable dans *Réglages › Général*.
- **Assistant de premier lancement** : langue, thème, recherche, bloqueur, jeux gratuits et import de tes favoris en quelques clics.
- **Infobulles, menus et notifications** au style de Vanta, et réglages appliqués immédiatement partout, sans recharger les pages.

![Alertes de live Twitch et YouTube](docs/screenshots/lives.png)

![Onglets verticaux et espaces de travail](docs/screenshots/onglets-verticaux.png)

![Mods de pages](docs/screenshots/mods.png)

![Bloc-notes dans le panneau latéral et thème Minuit](docs/screenshots/notes.png)

![Assistant de premier lancement](docs/screenshots/assistant.png)

![Gestionnaire de favoris](docs/screenshots/favoris.png)

## Installation

1. Télécharge **[VantaSetup.exe](https://github.com/iZeyros/Vanta-browser/releases/latest/download/VantaSetup.exe)**.
2. Lance-le et choisis **n'importe quel dossier** : un autre disque, un dossier de jeux… Pour un dossier protégé comme `C:\Program Files`, il demande les droits administrateur.
3. Choisis tes options : raccourcis sur le Bureau et dans le menu Démarrer, lancement au démarrage de Windows.

**Version Microsoft Store :** Vanta est aussi publié sur le Microsoft Store. Cette version est signée par
Microsoft (aucun avertissement de Windows) et mise à jour par le Store.

L'installateur télécharge toujours la dernière version. **Vanta se met ensuite à jour tout seul** : il télécharge la nouvelle version en arrière-plan puis te propose de redémarrer (réglable dans *Réglages › Mises à jour*).

**Configuration requise :** Windows 10 ou 11 (64 bits) avec le composant Microsoft Edge WebView2, déjà présent sur Windows 11 et sur les Windows 10 à jour.

**Désinstallation :** *Paramètres Windows › Applications › Vanta › Désinstaller*. Tu peux choisir de garder ou d'effacer tes données.

## Raccourcis clavier

| Raccourci | Action |
|---|---|
| `Ctrl+T` | Nouvel onglet |
| `Ctrl+N` | Nouvelle fenêtre |
| `Glisser un onglet` | Hors de la fenêtre : nouvelle fenêtre ; sur une autre fenêtre : il la rejoint |
| `Ctrl+W · Ctrl+F4` | Fermer l'onglet |
| `Ctrl+Maj+T` | Rouvrir le dernier onglet fermé |
| `Ctrl+Tab · Ctrl+Maj+Tab` | Onglet suivant · précédent (aussi Ctrl+PgSuiv / PgPréc) |
| `Ctrl+1…8 · Ctrl+9` | Aller à l'onglet n · au dernier onglet |
| `Ctrl+Maj+PgSuiv / PgPréc` | Déplacer l'onglet à droite / à gauche |
| `Ctrl+M` | Couper ou rétablir le son de l'onglet |
| `Clic du milieu · Ctrl+clic` | Ouvrir un lien dans un onglet en arrière-plan (Ctrl+Maj+clic : au premier plan) |
| `Ctrl+L · F6 · Alt+D` | Barre d'adresse |
| `Ctrl+Maj+A` | Rechercher un onglet, un favori, l'historique |
| `Ctrl+D` | Ajouter aux favoris |
| `Ctrl+Maj+B` | Afficher ou masquer la barre de favoris |
| `Ctrl+Maj+O` | Gestionnaire de favoris |
| `Ctrl+H · Ctrl+J` | Historique · téléchargements |
| `Alt+P` | Paramètres |
| `Ctrl+Maj+Suppr` | Effacer les données de navigation |
| `Alt+Début` | Page d'accueil |
| `Ctrl+Maj+N` | Fenêtre de navigation privée |
| `Ctrl+Maj+X` | Fenêtre Tor (anonyme, sites .onion) |
| `Ctrl+Maj+1` … `9` | Passer à l'espace de travail 1 à 9 |
| `Ctrl+Maj+E` | Activer ou couper le VPN |
| `Ctrl+Maj+S` | Capture d'écran d'une zone de la page |
| `F5 · Ctrl+R` | Actualiser |
| `Alt+← · Alt+→` | Page précédente · suivante |
| `Ctrl+F` | Rechercher dans la page |
| `Ctrl+molette · Ctrl+plus / moins · Ctrl+0` | Zoom de la page (retenu pour le site) · 100 % |
| `F9` | Mode lecture |
| `F11` | Mode immersif (plein écran sans barres) |
| `Ctrl+U` | Source de la page |
| `F12 · Ctrl+Maj+I` | Outils de développement (sur les sites) |

Tous les raccourcis sont aussi listés dans *Paramètres › Raccourcis clavier*.

## Sécurité des mises à jour

Chaque version est **signée** avec une clé que seul l'auteur possède. Vanta vérifie cette
signature, qui couvre le numéro de version et le contenu exact du fichier, avant toute
installation : un fichier modifié ou une ancienne version déguisée est refusé.

## Questions fréquentes

**Vanta consomme-t-il moins de RAM que Chrome ?**
Une page consomme autant que dans n'importe quel navigateur Chromium. La différence vient
de la gestion des onglets : veille, déchargement, chargement à la demande et plafonds de Vanta Core.

**Pourquoi le Gestionnaire des tâches n'affiche-t-il que quelques Mo pour `vanta.exe` ?**
`vanta.exe` ne contient que l'interface. Les pages tournent dans les processus
« Microsoft Edge WebView2 » que Vanta lance : déplie le groupe Vanta dans le Gestionnaire
des tâches pour les voir. Vanta Core additionne les deux et affiche le détail
(interface / moteur web), en mémoire privée comme la colonne « Mémoire » du Gestionnaire.

**Un site du panneau latéral s'affiche mal ?**
Clique sur « Mobile » dans la barre du panneau pour passer en version bureau, puis ajuste la largeur ou le zoom.

**Où sont mes données ?**
Dans `%APPDATA%\Vanta`, uniquement sur ton PC. Vanta n'a pas de compte et n'envoie aucune statistique
(voir la [politique de confidentialité](docs/CONFIDENTIALITE.md)).

**Windows affiche « Windows a protégé votre ordinateur » ?**
L'installateur de GitHub n'est pas signé : clique sur *Informations complémentaires › Exécuter quand même*.
Si ton PC utilise le *contrôle intelligent des applications*, qui bloque sans proposer de contourner, installe
plutôt la version du **Microsoft Store** : elle est signée par Microsoft et n'est jamais bloquée.

## Soutenir Vanta

Vanta est gratuit, sans publicité ni télémétrie, et le restera. Si tu l'apprécies, tu peux soutenir son développement par un petit don : ça aide à y consacrer plus de temps.

<a href="https://ko-fi.com/izeyros"><img src="https://img.shields.io/badge/%E2%99%A5%20Faire%20un%20don%20sur%20Ko--fi-ff5e5b?style=for-the-badge&logo=kofi&logoColor=white" alt="Faire un don sur Ko-fi"></a>

## Développement

La compilation, l'architecture et la publication des versions sont décrites dans
[docs/DEVELOPPEMENT.md](docs/DEVELOPPEMENT.md), la publication sur le Microsoft Store dans [docs/SIGNATURE.md](docs/SIGNATURE.md).

## Licence

Vanta est un logiciel libre sous [licence MIT](LICENSE). Le mode lecture utilise
[Readability](https://github.com/mozilla/readability) de Mozilla (licence Apache 2.0).

---

<div align="center">Vanta</div>
