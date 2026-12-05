## Vanta 0.4.0 (en préparation)

### Espaces de travail
- Range tes onglets par **espace** (Jeu, Travail, Perso…) : la fenêtre n'affiche que les onglets de l'espace choisi, chacun garde son dernier onglet ouvert.
- Crée un espace avec le **+** en haut de la barre latérale ; clic droit (ou clic sur l'espace affiché) pour le renommer, choisir son icône et sa couleur, le déplacer ou le supprimer (ses onglets rejoignent l'espace précédent, rien n'est fermé).
- **Ctrl+Maj+1 à 9** pour passer d'un espace à l'autre ; clic droit sur un onglet › *→ Nom de l'espace* pour l'y ranger. Les espaces de chaque fenêtre sont restaurés au redémarrage.

### Onglets verticaux
- *Paramètres › Apparence › Mise en page › Onglets : Sur le côté* : les onglets passent dans une colonne à côté de la barre latérale, le titre de la page s'affiche dans la barre de titre.
- La colonne se **réduit aux icônes** d'un clic (bouton en bas de la colonne). Groupes, onglets épinglés et glisser-déposer fonctionnent comme en haut ; glisser un onglet hors de la colonne l'ouvre dans une nouvelle fenêtre.

### Mods de pages
- Comme les mods d'Opera GX : des retouches de style pour tes sites, activables d'un clic dans *Paramètres › Apparence › Mods de pages*, appliquées aussitôt aux onglets ouverts.
- Fournis : **YouTube sans Shorts**, YouTube sans commentaires, YouTube sans suggestions, YouTube grand écran, Twitch épuré, Wikipédia confortable, barres de défilement à ta couleur d'accent, sites sans animations.
- **Crée tes mods** (nom, sites, CSS), modifie-les, **exporte**-les en fichier `.vantamod` et **importe** ceux des autres. Un mod ne contient que du CSS : il change l'apparence d'un site, jamais son fonctionnement.

### Alertes de live
- Suis tes streamers **Twitch** et **YouTube** : Vanta te prévient par une notification quand l'un d'eux lance un direct (bouton *Regarder*).
- Bouton **Lives** dans la barre latérale : qui est en direct (avec le titre du live), clic pour regarder, **Suivre** la chaîne de l'onglet ouvert en un clic, ou colle le lien d'une chaîne. Une pastille rouge compte les chaînes en direct.
- La **photo de profil** de chaque chaîne s'affiche dans la liste.
- Aucun compte ni connexion : Vanta lit la page publique de la chaîne toutes les 5 minutes. Alertes désactivables, liste aussi dans *Paramètres › Jeux › Lives* (50 chaînes au plus).

### Onglets gourmands
- Vanta surveille les onglets que tu ne regardes pas : si l'un d'eux utilise trop le **processeur** (pendant 30 s) ou la **mémoire**, une notification te propose de le **mettre en pause** (il se recharge quand tu y reviens) ou d'ignorer ce site.
- Ou laisse Vanta les mettre en pause tout seul. Seuils réglables (processeur 15 à 80 %, mémoire 500 Mo à 4 Go), liste des sites ignorés : *Paramètres › Performances › Onglets & batterie*. Les onglets qui jouent du son ne sont jamais touchés.

### Mode batterie
- PC portable débranché : Vanta passe en **mode batterie** (badge vert **ÉCO** dans la barre de titre) : onglets d'arrière-plan en veille après 2 min et déchargés après 20 min, animations et fonds animés arrêtés, musique d'ambiance coupée. Il se désactive quand tu rebranches le PC.
- Réglable : quand le PC est sur batterie (par défaut), toujours ou jamais.

### Clips et GIF
- **Ctrl+Maj+G** : un **GIF animé** de la vidéo de la page (ou de la partie visible, pour un jeu ou une animation). Appuie encore pour arrêter (20 s au plus). Il arrive dans *Images › Vanta*.
- **Clip de la vidéo avec le son** (menu de capture d'écran) : jusqu'à 60 s de la vidéo en cours, en WebM, dans *Vidéos › Vanta*.
- Le fichier est **copié** : colle-le directement dans Discord ou une conversation (Ctrl+V). Un badge rouge montre le chronomètre ; un clic dessus arrête l'enregistrement.
- Les vidéos protégées (Netflix, Disney+…) ne peuvent pas être enregistrées.

### Assistant de premier lancement
- Refait avec les nouveautés : **thèmes complets** (couleurs, fond animé, sons, musique) avec sons de frappe et musique au choix, **disposition** (onglets en haut ou sur le côté, barre latérale à gauche ou à droite, barres compactes), mode sombre et **mods de pages**, **alertes de live** (suivre une première chaîne), alertes de prix, onglets gourmands et mode batterie, nouveaux raccourcis. Relançable depuis *Paramètres › À propos*.

### Lecteur réduit
- Plus de bouton à l'icône de **WebView2** dans la barre des tâches : le lecteur réduit fait partie de Vanta.
- **Revenir sur l'onglet de la vidéo** la ramène aussitôt à sa place : le lecteur réduit se ferme.
- **Quitter la page de la vidéo** (retour arrière, autre page du site) ferme le lecteur réduit ; la vidéo suivante en lecture automatique, elle, y reste.

### Sécurité
- Un **mod de pages** importé ou collé ne peut plus charger d'images ou de polices depuis un autre site (il aurait pu suivre chaque page visitée, voire lire des champs de formulaire) : seules les images intégrées sont acceptées.
- Enregistrement d'un clip : la taille annoncée par la page est plafonnée (une page ne peut plus faire saturer la mémoire de Vanta).
- GIF, clip et lecteur réduit : les scripts de Vanta ne donnent plus à la page le droit d'ouvrir des fenêtres ou de passer en plein écran.
- Une page en arrière-plan ne peut plus déclencher les sons de frappe ; les noms de chaînes ne peuvent plus maquiller une notification (caractères d'inversion du texte retirés).
- Composants mis à jour : SQLite (faille corrigée), analyseur d'adresses `url` (plantage sur certaines adresses blob:), client Tor Arti 0.49.
- **VPN : l'adresse IP réelle ne peut plus fuir par WebRTC.** Une page pouvait débloquer WebRTC elle-même ou retrouver le constructeur d'origine ; c'est corrigé, et les connexions WebRTC déjà ouvertes sont coupées dès que le VPN s'active.
- **Fenêtres popup** (connexion Google, Discord…) : avec le VPN activé ou dans la fenêtre Tor, elles s'ouvrent dans un onglet de Vanta (avec toutes ses protections) au lieu d'une fenêtre sans protection, d'où l'adresse IP réelle pouvait fuir.
- **Protection contre les empreintes** renforcée : le brouillage ne peut plus être retiré par le site, et couvre aussi OffscreenCanvas.
- **Fenêtre Tor** : aucune application externe ne peut être lancée depuis une page (elle se connecterait sans Tor) ; si le relais Tor ne démarre pas, la fenêtre ne s'ouvre pas du tout au lieu de naviguer en direct.
- **Icônes de sites en ligne** : Google n'est plus contacté ; option désactivée par défaut sur les nouvelles installations.
- **Effacer l'historique** l'efface vraiment du disque (avant, les adresses restaient lisibles dans le fichier).
- Pages internes : aucun code ne peut plus s'exécuter depuis le HTML (politique de sécurité stricte) ; liens `microsoft-edge:` bloqués (ils ouvraient la page dans Edge, hors du VPN) ; fichiers .rdp, .theme et autres formats dangereux traités comme des programmes ; liens http tentés d'abord en https ; Vanta ne parle qu'à une instance lancée par le même compte Windows.

### Tes données protégées
- **Chiffrement sur le disque** : favoris, réglages, onglets, historique, notes, thèmes, mods, liste de souhaits et autorisations des sites sont chiffrés avec la protection de Windows liée à ton compte. Copiés sur un autre PC, un autre compte Windows ou dans un cloud, ces fichiers sont illisibles. Les noms des icônes en cache ne révèlent plus les sites visités, et l'historique interne du moteur web (en clair) est effacé à chaque lancement.
- **Sauvegardes automatiques** : une copie par jour (7 jours gardés), restaurable en un clic dans *Paramètres › Sauvegardes* (l'état actuel est gardé avant chaque restauration). Un fichier illisible n'est jamais écrasé : il est mis de côté.
- Les données des versions précédentes sont converties au premier lancement (une sauvegarde est faite avant). Attention : une version plus ancienne de Vanta ne sait pas lire les données converties.

### Corrections
- **Ctrl+Maj+B** (afficher / masquer la barre de favoris) ne faisait rien.
- Double-cliquer sur un groupe d'onglets ouvrait un nouvel onglet.

---

### Texte « Nouveautés de cette version » pour le Microsoft Store (copier-coller)

Espaces de travail (Jeu, Travail, Perso…) avec leurs propres onglets, Ctrl+Maj+1 à 9. Onglets verticaux en option, réductibles aux icônes. Mods de pages : YouTube sans Shorts, Twitch épuré, Wikipédia confortable… et tes propres mods à créer et partager. Alertes de live : une notification quand tes streamers Twitch et YouTube lancent un direct. Onglets gourmands mis en pause, mode batterie pour les PC portables. GIF et clips vidéo en un raccourci, prêts à coller dans Discord. Sécurité renforcée : plus aucune fuite d'adresse IP par WebRTC ou par les fenêtres popup avec le VPN, protection contre les empreintes plus robuste.

### "What's new in this version" for the Microsoft Store (copy and paste)

Workspaces (Gaming, Work, Personal…) with their own tabs, Ctrl+Shift+1 to 9. Optional vertical tabs that collapse to icons. Page mods: YouTube without Shorts, clean Twitch, comfortable Wikipedia… and your own mods to create and share. Live alerts: a notification when your Twitch and YouTube streamers go live. Greedy tabs paused, battery mode for laptops. GIFs and video clips in one shortcut, ready to paste into Discord. Stronger security: no more IP leaks through WebRTC or popup windows while the VPN is on, sturdier anti-fingerprinting.
