<p align="center">
  <img src="logo.png" width="120" alt="Logo Pocket Torrent">
</p>

<h1 align="center">Pocket Torrent</h1>

<p align="center">
  Client BitTorrent pour Windows, avec VPN intégré et téléchargements directs.<br>
  Rapide, privé, sans compte ni télémétrie.
</p>

<p align="center">
  <a href="https://github.com/Zyko0w/pocket-torrent-releases/releases/latest"><b>⬇️ Télécharger la dernière version</b></a>
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-0.6.0-7C3AED">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white">
  <img alt="Mises à jour signées" src="https://img.shields.io/badge/mises%20%C3%A0%20jour-sign%C3%A9es-2EA043">
</p>

---

## Présentation

Pocket Torrent est un client BitTorrent léger pour Windows, construit sur un moteur Rust. Il gère les liens magnet,
les fichiers `.torrent` et les liens directs, protège la connexion avec un VPN WireGuard intégré, et peut mettre
les fichiers terminés en ligne avec un lien de partage.

Ce dépôt contient les versions publiées : installateurs signés et fichiers de mise à jour.

## Fonctionnalités

### ⬇️ Téléchargement
- Liens magnet, fichiers `.torrent` (y compris par glisser-déposer) et liens directs HTTP(S) avec reprise.
- Sélection et ordre de priorité des fichiers, avant et pendant le téléchargement.
- File d'attente à trois niveaux de priorité, qui déterminent l'ordre de démarrage et la part de bande passante.
- Limites de vitesse globales et par téléchargement, planificateur horaire.
- Catégories avec dossier dédié ; dossier des téléchargements en cours en option (déplacement à la fin).
- Flux RSS de séries : ajout automatique des nouveaux épisodes, avec filtres simples ou expressions régulières
  (RSS, Atom, Jackett, Prowlarr).
- Trackers privés : trackers de secours utilisés dans l'ordre du `.torrent`.
- Liens magnet copiés proposés à l'ajout au retour sur la fenêtre.
- Partage avec ratio et durée maximum.
- Création de torrents à partir d'un fichier ou d'un dossier, partagés aussitôt : lien magnet à copier et
  fichier `.torrent` à enregistrer (public ou privé, trackers au choix). Les fichiers d'origine ne sont jamais
  effacés par l'application.

### 🛡️ Confidentialité
- Liaison stricte à l'interface du VPN, avec arrêt immédiat en cas de coupure et reprise automatique.
- Tunnel WireGuard intégré (import du fichier `.conf` du fournisseur), limité aux téléchargements.
- Proxy SOCKS5 : tout le trafic des téléchargements passe par lui, sans fuite.
- Redirection de port ProtonVPN (NAT-PMP).
- Chiffrement des échanges entre pairs (MSE), DNS chiffré (DNS over HTTPS).
- Mode discret et mode confidentialité renforcée.
- Liste de blocage d'IP, détection des fichiers dangereux, analyse Microsoft Defender en option.
- Aucune télémétrie, aucun compte.

### 🎮 Utilisation
- Mode jeu : ralentissement ou pause automatique au lancement d'un jeu.
- Arrêt du PC à la fin des téléchargements.
- Démarrage avec Windows, association des liens magnet et `.torrent`, notifications.
- Mise en ligne avec lien de partage (optionnel, sans compte) sur storage.to, GoFile, VikingFile ou son propre
  hébergeur (import des fichiers `.sxcu` de ShareX) : automatique une fois terminé, ou à la demande depuis un
  téléchargement terminé ; sur storage.to, durée de vie et effacement après N téléchargements au choix.
- Graphique du débit en direct (global et par téléchargement), statistiques, état des trackers.
- Export et import de la liste de téléchargements.

### ⚙️ Moteur
- Basé sur [librqbit](https://github.com/ikatson/rqbit) (Rust), étendu pour Pocket Torrent.
- DHT, PEX, trackers HTTP/UDP, µTP, sources web (BEP 19), extension Fast (BEP 6), partage partiel (BEP 21),
  sélection des pièces les plus rares, réciprocité d'envoi, fin de partie (end-game), priorité des pairs
  (BEP 40), identifiants DHT sécurisés (BEP 42), perçage de NAT (BEP 55).
- Ouverture automatique du port sur le routeur (UPnP, NAT-PMP).

## Historique des versions

### Nouveautés de la 0.6.0

- Création de torrents : bouton « Créer » dans la zone d'ajout, à partir d'un fichier ou d'un dossier. Le torrent
  est partagé tout de suite ; son lien magnet se copie et son fichier `.torrent` s'enregistre (public ou privé,
  trackers au choix). Tes fichiers restent où ils sont : l'application ne les déplace ni ne les efface jamais.
- « Enregistrer le fichier .torrent… » dans le menu ⋯ de chaque torrent.
- Envoi en ligne plus rapide : le zip est préparé sans compression (à la vitesse d'une copie), et les envois vers
  storage.to et VikingFile partent en plusieurs morceaux à la fois. Durée et débit de chaque envoi dans le journal.
- Interface plus légère : les barres de progression n'occupent plus le processeur, même avec beaucoup de
  téléchargements en cours.
- Correctifs : une clé d'API d'hébergeur personnalisé n'est plus transmise à un autre site en cas de redirection ;
  un torrent dont le déplacement vers le dossier final est refusé ne reste plus affiché incomplet.
- Moteur torrent, Tauri et dépendances mis à jour : failles connues corrigées.

### Nouveautés de la 0.5.3

- Envoi en ligne d'un dossier de plusieurs fichiers : tout est mis dans un seul zip avant l'envoi (un seul lien,
  dossiers gardés). Un programme seul (.exe…) part aussi dans un zip : storage.to refuse les exécutables.
- Envoi trop gros pour le service choisi (plus de 25 Go pour storage.to) : refusé avec « choisis un autre
  hébergeur », vérifié dans la fenêtre d'envoi à chaque choix de service.

### Correctifs de la 0.5.2

- Envoi en ligne refusé par storage.to : la raison donnée par le service est affichée, au lieu de
  « réponse de storage.to illisible ».
- Un téléchargement terminé reste dans « Terminés » pendant son envoi en ligne et après un échec ;
  l'envoi peut y être relancé (« Réessayer », ou « Envoyer en ligne… » pour changer de service ou de réglages).

### Correctifs de la 0.5.1

- Vitesse au démarrage d'un torrent : elle n'alterne plus entre ~39 Ko/s et 0 quand les premières données
  arrivent au compte-gouttes. Mesurée sur une seconde à débit normal, sur quelques secondes quand il est
  très faible ; le temps restant est plus stable aussi.

### Nouveautés de la 0.5.0

- Mise en ligne sur d'autres services que storage.to : GoFile (un dossier et un seul lien par
  téléchargement) et VikingFile (un lien par fichier), avec compte facultatif. Le service se choisit
  dans Réglages › Envoi en ligne, ou à chaque envoi depuis le menu ⋯.
- Hébergeurs personnalisés : n'importe quel service qui accepte un envoi par formulaire ou en PUT et
  renvoie un lien, à configurer à la main, depuis un modèle (catbox.moe, litterbox, 0x0.st) ou en
  important un fichier `.sxcu` de ShareX. Les clés d'API sont rangées dans le Gestionnaire
  d'identification de Windows.
- Zone d'ajout : « Enregistrer sur ce PC » et « Mettre en ligne une fois fini » remplacent
  « Garder sur le PC » et « Envoyer sur storage.to ».

### Nouveautés de la 0.4.3

- Bouton « Copier le lien storage.to » sur la ligne d'un téléchargement envoyé (lien du dossier complet
  s'il y en a un, sinon du fichier ; désactivé une fois le lien expiré).
- Fenêtre d'envoi sur storage.to : les listes (durée de vie, nombre de téléchargements) s'ouvraient
  derrière la fenêtre et ne pouvaient pas être utilisées.

### Nouveautés de la 0.4.2

- Envoi sur storage.to à la demande : menu ⋯ d'un téléchargement terminé, avec durée de vie du lien,
  effacement après N téléchargements et, en option, effacement des fichiers du PC.
- Nouveau réglage storage.to : effacement des fichiers en ligne après N téléchargements.

### Correctifs de la 0.4.1

- Notifications : elles ne s'affichaient pas (application non déclarée à Windows). Le bouton de test
  indique désormais pourquoi une notification ne peut pas s'afficher.
- Double-clic sur un fichier `.torrent` : association rétablie, fenêtre affichée au premier plan,
  fichier transmis même pendant le démarrage.
- Analyse Microsoft Defender : résultat affiché sous chaque téléchargement terminé, bouton de test.

### Nouveautés de la 0.4.0

| Ajouté | Retiré |
| --- | --- |
| Proxy SOCKS5 | Lecture pendant le téléchargement (bouton « Lire ») |
| Dossier des téléchargements en cours | |
| Filtres RSS en expressions régulières | |
| Perçage de NAT (BEP 55), fin de partie, BEP 40 et 42 | |

Sécurité : audit et test d'intrusion complets ; une dizaine de failles corrigées, dont deux sérieuses
(un paquet réseau pouvait arrêter la DHT ; un fichier de réglages abîmé désactivait le VPN obligatoire).

### Correctifs de la 0.2.2

- Plantage de l'application lors de la lecture du presse-papiers (retour sur la fenêtre).
- Fenêtres de console qui s'ouvraient pendant l'analyse Microsoft Defender et l'arrêt programmé du PC.

### Nouveautés de la 0.2.1

| Ajouté | Retiré |
| --- | --- |
| Envoi en ligne sur storage.to | Envoi sur Cloudflare R2 |
| Flux RSS de séries | Création de torrents (« Partager en torrent ») |
| Limite de vitesse par torrent | |
| Proposition des liens magnet copiés | |
| Graphique du débit en direct | |

Retirés dans la 0.2.0 : dossiers surveillés, programmes externes (commandes à l'ajout ou à la fin
d'un téléchargement), import des réglages de la version web.

## Installation

1. Téléchargez `PocketTorrent_<version>_x64-setup.exe` depuis la
   [dernière version](https://github.com/Zyko0w/pocket-torrent-releases/releases/latest).
2. Lancez l'installateur. Aucun droit administrateur n'est requis.
3. Si Windows SmartScreen affiche un avertissement : **Informations complémentaires**, puis **Exécuter quand même**.
   L'installateur n'est pas signé par un certificat Microsoft (Authenticode).

Configuration requise : Windows 10 ou 11, 64 bits.

## Mises à jour

Les nouvelles versions sont proposées au démarrage et ne s'installent qu'après accord. Chaque mise à jour est
signée ; l'application vérifie la signature avant installation et refuse tout fichier modifié.

| Fichier | Rôle |
| --- | --- |
| `PocketTorrent_<version>_x64-setup.exe` | Installateur |
| `PocketTorrent_<version>_x64-setup.exe.sig` | Signature de l'installateur (mises à jour automatiques) |
| `latest.json` | Description de la dernière version (mises à jour automatiques) |

## Connexions réseau

Pocket Torrent n'établit que les connexions suivantes :

- pairs, trackers et nœuds DHT des torrents ;
- serveurs DNS chiffrés (Cloudflare, Quad9, Google) ;
- GitHub, pour la recherche de mises à jour (désactivable) ;
- routeur, pour l'ouverture du port (UPnP, NAT-PMP ; désactivée avec le VPN et en mode renforcé) ;
- serveur VPN, pour la redirection de port (si activée) ;
- proxy SOCKS5 choisi dans les réglages (s'il est activé, tout le trafic des téléchargements passe par lui) ;
- hébergeur choisi pour la mise en ligne (storage.to, GoFile, VikingFile ou personnalisé), seulement pour les envois demandés ;
- serveurs des flux RSS configurés (par le même chemin réseau que les téléchargements).

## Désinstallation

**Paramètres Windows › Applications › Pocket Torrent › Désinstaller.** Les fichiers téléchargés sont
conservés. Une option de l'assistant permet d'effacer aussi les réglages et la liste de téléchargements.

## Utilisation responsable

Pocket Torrent est un outil de partage de fichiers. Son utilisation doit se limiter aux contenus que vous
êtes autorisé à télécharger et à partager.

