# Music Assistant TV Player — Manuel utilisateur

Version 0.9.11 · TV LG (testée sur webOS 5.x et 2.x)

Music Assistant TV Player transforme votre TV LG en lecteur de votre serveur Music Assistant :
elle joue la musique, affiche la pochette et les paroles, et pilote vos lumières Home Assistant.

**Sommaire** : [Installation](#1-installation) · [Configuration](#2-configuration) · [Utilisation](#3-utilisation) · [FAQ](#4-faq)

---

## 1. Installation

L’application n’est pas sur le LG Content Store. Elle s’installe avec le **mode développeur** de la TV, depuis un ordinateur.

### Ce qu’il faut

- Une TV LG sous webOS 5.x, ou sous webOS 2.x (prise en charge nouvelle : la TV choisit seule une version allégée, et les écrans de veille y sont moins fluides). webOS 3.x et 4.x ne sont pas encore validés ; webOS 1.x n’est pas pris en charge.
- Un serveur **Music Assistant** sur le même réseau que la TV.
- Un ordinateur avec **Node.js** et les outils **webOS CLI** (`ares-*`) de LG.
- Un compte développeur LG (gratuit).
- Facultatif : **Home Assistant**, pour la météo et les scènes lumineuses.

### Préparer la TV

1. Installez l’application **Developer Mode** depuis le LG Content Store.
2. Ouvrez-la, connectez-vous avec votre compte développeur LG.
3. Activez **Dev Mode Status** ; la TV redémarre.
4. Rouvrez l’application et activez **Key Server**. Notez l’adresse IP de la TV et la phrase secrète affichée.

### Préparer l’ordinateur

```powershell
npm install -g @webos-tools/cli
```

```powershell
ares-setup-device
```

Ajoutez la TV (nom de votre choix, son adresse IP, port `9922`, utilisateur `prisoner`), puis récupérez la clé avec la phrase secrète :

```powershell
ares-novacom --device NOM_DE_LA_TV --getkey
```

### Installer l’application

Avec le fichier `.ipk` fourni :

```powershell
ares-install -d NOM_DE_LA_TV chemin\vers\com.musicassistant.tvplayer.dev.ipk
```

```powershell
ares-launch -d NOM_DE_LA_TV com.musicassistant.tvplayer.dev
```

L’application apparaît ensuite dans la liste des applications de la TV.

> **Important** : la session du mode développeur a une durée limitée. Prolongez-la régulièrement dans l’application Developer Mode, sinon la TV désinstalle les applications de développement.

---

## 2. Configuration

### 2.1 Page de démarrage

À chaque ouverture, cinq étapes sont vérifiées :

| Étape | Signification |
| --- | --- |
| Music Assistant TV Player | L’application est prête |
| Serveur Music Assistant | Le serveur est configuré |
| Serveur Home Assistant | **Prêt**, **Non connecté** ou **Non configuré** (facultatif, ne bloque jamais) |
| Sendspin | La liaison audio est établie |
| Sortie audio | La TV est prête à jouer |

Quand tout est prêt, appuyez sur **Lancer**. Le bouton **Langue**, en haut à droite, change la langue à tout moment.

### 2.2 Connexion à Music Assistant

Au premier lancement, deux possibilités :

- **Découverte automatique** : la TV cherche les serveurs sur votre réseau. Choisissez le vôtre, puis saisissez votre identifiant et votre mot de passe Music Assistant.
- **Configuration manuelle** : saisissez l’adresse du serveur (`192.168.x.x` ou `https://…`), le port Music Assistant (`8095`), le port Sendspin (`8927`), l’identifiant et le mot de passe.

Le mot de passe sert uniquement à obtenir un jeton d’accès.

Chaque TV apparaît dans Music Assistant sous un nom propre, de la forme `MA-LG-player_[nom de la TV]`.

### Appairage avec Music Assistant (facultatif)

L’application se connecte et joue normalement sans appairage. L’appairage n’améliore ni le son ni la synchronisation : il renforce la sécurité. Sans lui, la liaison est chiffrée, mais un autre appareil du réseau pourrait s’interposer entre la TV et le serveur. Avec lui, la TV et Music Assistant se reconnaissent grâce à une clé connue d’eux seuls. Il est surtout utile si vous ne faites pas confiance à tous les appareils de votre réseau.

L’appairage se fait une seule fois par serveur :

1. Sur la TV, ouvrez **Réglages > Aide et maintenance**. Dans la fiche **Serveur Music Assistant**, choisissez **Afficher le code**.
2. Dans Music Assistant, relancez la configuration de ce lecteur et choisissez l’appairage (**Pair device**).
3. Recopiez le code exactement, en entier, quand Music Assistant demande le jeton d’appairage (**pairing token**), puis choisissez **Masquer le code** sur la TV.

> **Ce code, qui commence par SP:0, est un secret.** Ne le partagez pas et ne le laissez pas visible sur une photo ou une capture d’écran.

Si la TV perd sa clé, Music Assistant refuse de jouer sur ce lecteur. Refaites alors l’appairage. Pour jouer sans appairage, retirez-le dans les réglages du lecteur dans Music Assistant (**Unpair**). S’il ne joue toujours pas, relancez la configuration du lecteur dans Music Assistant et autorisez-le sans appairage. **Réinitialiser la configuration** ne supprime pas la clé.

### 2.3 Réglages

Ouvrez les réglages avec le bouton en haut à droite, à côté de l’heure.

| Rubrique | Contenu |
| --- | --- |
| **Connexions** | Music Assistant, Home Assistant |
| **Affichage** | Style d’interface **Moderne** ou **Classique**, **intro de lancement** (oui/non, prise en compte au prochain démarrage ; non jouée non plus avec les animations réduites), **animations réduites**, atténuation de l’écran après inactivité (5, 10, 2 minutes ou jamais), **écran de veille** (oui/non), qui affiche un spectre audio. Sur « oui », ses réglages apparaissent dessous : **Délai avant déclenchement** (1, 2, 5, 10 ou 15 minutes), **Style**, **Alterner les styles** et **Synchro du spectre**. Il s’affiche si une musique joue, avec l’heure, la date, le titre et l’artiste. **Style** propose douze dessins : Miroir, Soleil, Sonar, Montagnes, Barres couchées, Vinyle, Spectrogramme, Bulles, Crêtes empilées, Pulsation, Ville de nuit et Karaoké (ligne de paroles précédente, en cours et suivante). **Alterner les styles** (jamais par défaut, ou toutes les 1, 3, 5 ou 10 minutes) passe au style suivant. **Synchro du spectre** (−60,0 à +60,0 s, avec « - » et « + » ; des appuis rapprochés accélèrent le réglage) affine le calage sur le son. Une touche de la télécommande le ferme. Pour le lancer à la main, sélectionnez la **jaquette** sur l’écran du lecteur et appuyez sur OK |
| **Date et météo** | Format de la date et de l’heure, icône météo, température, source (Open-Meteo avec une ville, ou Home Assistant). Données météo : [Open-Meteo.com](https://open-meteo.com/), sous licence CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) |
| **Light Scene** | Lumières de chaque scène (nécessite Home Assistant connecté) |
| **Accessibilité** | Taille du texte, contraste renforcé |
| **Langue et région** | Automatique, français, anglais, espagnol, allemand, italien, portugais (Brésil), russe, turc, indonésien, vietnamien, polonais, néerlandais, hongrois, chinois simplifié, japonais, coréen |
| **Aide et maintenance** | Fiches de la TV, de l’application et des serveurs, recherche de mise à jour, état des services, bouton **Actualiser** dans la fiche du serveur Music Assistant (relance les vérifications sans quitter les réglages), rapport de diagnostic, journaux, réinitialisation |

Le bouton **Mode d’emploi** ouvre un **mode d’emploi interactif** : rubriques, visite guidée des écrans et démonstration de la télécommande, dans les 16 langues (la langue se choisit en haut à droite). Son bouton **Manuel complet** affiche le présent texte.

### Rapport de diagnostic

**Réglages > Aide et maintenance > Rapport de diagnostic** vérifie la TV, l'application, le serveur et le son, puis affiche un rapport en anglais. Il ne lance aucune lecture et ne contient ni mot de passe ni adresse.

Pour l'envoyer au développeur, choisissez **Envoyer au développeur** : scannez le code QR avec un téléphone connecté au même réseau, téléchargez le rapport, puis joignez-le à un e-mail pour support.musiconlan@gmail.com. La page se ferme quand vous quittez la fenêtre.

Le rapport dit aussi comment le son est arrivé pendant la dernière lecture (réseau stable ou irrégulier) : écoutez d'abord quelques minutes avant de le demander.

Si le démarrage échoue ou reste bloqué plus de 30 secondes, un bouton **Diag** apparaît sur l'écran de démarrage : il ouvre le même rapport.

### 2.4 Home Assistant (facultatif)

1. Dans Home Assistant, créez de préférence un compte réservé à la TV, **sans droits d’administrateur**.
2. Dans **Réglages > Connexions > Home Assistant**, saisissez l’adresse (`http://192.168.x.x:8123` ou `https://…`) ou lancez la recherche automatique.
3. Saisissez l’identifiant et le mot de passe, puis le code de double authentification s’il est demandé.

Avec une adresse `http`, le mot de passe circule sans chiffrement sur votre réseau.

### Notifications à l’écran

Home Assistant peut afficher un message sur le lecteur : un bandeau en haut de l’écran, avec un texte défilant. L’option est **désactivée au départ** : activez-la dans **Réglages > Connexions > Home Assistant > Notifications à l’écran**.

Dans une automatisation, envoyez une **notification persistante** dont l’identifiant commence par `musiconlan_` :

```yaml
action: persistent_notification.create
data:
  notification_id: musiconlan_alerte_20s_porte
  title: Porte d’entrée
  message: La porte est restée ouverte
```

- Niveau : `info`, `alerte` ou `urgence`, juste après `musiconlan_`.
- Durée facultative : `20s` (10 secondes sans précision). Le texte défile toujours au moins une fois en entier.
- La suite de l’identifiant est libre : deux identifiants différents font deux messages.

Avec un compte **administrateur**, l’événement `musiconlan_notify` fonctionne aussi, avec les données `title`, `message`, `level` et `duration`. Un compte sans droits d’administrateur suffit pour les notifications persistantes.

- **Retour** ou un clic sur le bandeau le ferme.
- Les urgences passent devant et sortent de l’écran de veille ; les autres messages attendent son arrêt. Cinq messages au plus patientent.
- Rien ne s’affiche si l’application est fermée. À son ouverture, seules les notifications de moins de 10 minutes sont montrées.
- La TV ne fait que lire : la notification reste dans Home Assistant.

### 2.5 Light Scene

Dans **Réglages > Light Scene**, choisissez une scène puis cochez ses lumières. Quatre scènes sont fournies :

- **Ambiance** : couleurs tirées de la pochette, au rythme de la musique. Cinq réglages, visibles quand l’onglet Ambiance est sélectionné, adaptent l’effet à vos goûts (ils s’appliquent tout de suite, même scène en cours) :
  - **Plage du son** : *Automatique* adapte l’intensité de la lumière au morceau, des passages calmes aux plus forts, pour que le rythme se voie mieux ; *Fixe* garde une échelle constante.
  - **Détection des basses** : suit la grosse caisse et la basse plutôt que le volume général. Les temps forts font monter la lumière, qui retombe entre deux.
  - **Intervalle entre les changements** (curseur, de 250 ms à 1 s) : plus il est court, plus les lumières réagissent vite. Utilisez les flèches gauche et droite de la télécommande. Au-delà de quelques changements par seconde, certaines ampoules ne suivent plus : si l’effet devient saccadé, allongez l’intervalle.
  - **Changement de couleur** (curseur, de lent à rapide) : rythme auquel les couleurs de la pochette se succèdent.
  - **Quand la musique est en pause** : garder une lumière douce, ou la dernière intensité.
- **Soirée**, **Cinéma**, **Nuit** : éclairages prédéfinis.

Vous pouvez avoir **10 scènes au maximum** :

- **Nouvelle scène** : un nom (saisi ou choisi dans la liste), une icône, une à huit couleurs parmi 30, une luminosité maximale (5 à 100 %), et au choix le suivi du rythme de la musique : les cinq réglages du rythme apparaissent alors, propres à cette scène. Cochez ensuite ses lumières.
- **Scènes Home Assistant** : ajoute une scène créée dans Home Assistant, avec ses propres réglages. Seules les scènes faites uniquement de lumières, et dont Home Assistant donne la liste, sont acceptées ; toutes leurs lumières doivent être disponibles. La liste ne montre que les scènes qui peuvent être ajoutées ; désactiver « Seulement les scènes à ajouter » montre aussi celles déjà ajoutées et celles qui ne peuvent pas l’être.
- **Modifier** et **Supprimer** agissent sur la scène sélectionnée. Ambiance ne se supprime pas ; **Rétablir les scènes d’origine** fait revenir Soirée, Cinéma et Nuit.

Avant d’activer une scène, la TV mémorise l’état de chaque lumière et le rétablit à la désactivation. La couleur d’une lumière éteinte au départ ne peut pas être restaurée.

> **Ne choisissez pas les ampoules déjà pilotées par le plugin Hue de Music Assistant.** Deux commandes simultanées sur les mêmes ampoules se gênent : les couleurs sautent et l’état d’origine est mal restitué. Réservez les scènes aux lumières que Music Assistant ne pilote pas (ou désactivez d’abord la synchronisation Hue pour ces ampoules).

### 2.6 Informations et mises à jour (version bêta)

**Réglages > Aide et maintenance** commence par quatre fiches :

- **Votre TV LG** : version de webOS, modèle, adresse IP de la TV et profil utilisé par l’application (moderne, ancien ou prudent, choisi automatiquement selon ce que la TV sait faire).
- **Music Assistant TV Player** : version installée, bouton de recherche de mise à jour et bouton du mode d’emploi (le mode d’emploi s’affiche en français ; pour toute autre langue de l’interface, c’est la version anglaise).
- **Serveur Music Assistant** : état (Connecté, Déconnecté ou Non configuré), adresse, port de Music Assistant, identifiant utilisé pour se connecter, port SendSpin, état de SendSpin et du pont audio local (actif ou inactif), nom du lecteur tel que Music Assistant le voit, nombre de lecteurs détectés par Music Assistant et code d’appairage de ce lecteur (affiché seulement quand vous appuyez sur **Afficher le code**, et masqué dès que vous changez de rubrique).
- **Home Assistant** : état, adresse et identifiant utilisé.

L’identifiant d’un serveur n’apparaît que lorsque la TV y est connectée. Pour Music Assistant, il est mémorisé à la connexion : si la fiche indique « Non mémorisé » alors que vous êtes connecté, reconnectez-vous une fois (**Réglages > Connexions**) pour qu’il s’affiche.

Dans **Réglages > Aide et maintenance**, choisissez **Rechercher une mise à jour**. La TV consulte la liste des versions publiées sur GitHub, uniquement à ce moment-là. Elle ne télécharge ni n’installe rien. Un message indique soit que vous avez la dernière version, soit qu’une mise à jour est disponible.

Si une nouvelle version est disponible, téléchargez son fichier `.ipk` sur votre ordinateur et installez-le comme à la première fois (commande `ares-install`). Vos réglages sont conservés.

---

## 3. Utilisation

### 3.1 L’écran du lecteur

À gauche : pochette, titre, progression et commandes (favori, lecture aléatoire, précédent, lecture/pause, suivant, répétition, lecture continue ∞, volume et coupure du son). La barre de volume suit le volume de la TV. La lecture continue (Autoplay) laisse Music Assistant compléter la file tout seul : elle est désactivée au premier lancement, s’allume d’un appui et reste indisponible tant que la répétition est active.

À droite, les onglets :

| Onglet | Ce qu’on y fait |
| --- | --- |
| **File d’attente** | Voir les titres à venir ; lire maintenant, lire ensuite, retirer, enregistrer la file |
| **Paroles** | Paroles synchronisées quand elles sont disponibles |
| **Bibliothèque** | À découvrir, favoris, titres, artistes, albums, playlists et recherche (titres, artistes, albums et playlists, dans la bibliothèque et chez vos fournisseurs de musique ; depuis Favoris, dans vos favoris seulement) . Choisir un titre, un artiste, un album ou une playlist propose : lire maintenant (remplace la file), lire ensuite, ajouter à la file, ou ajouter à une playlist (existante ou nouvelle) |
| **Enceintes** | Transférer la lecture ou grouper des lecteurs |
| **Home Assistant** | Activer ou arrêter une scène lumineuse (grisé si Home Assistant n’est pas connecté) |

### 3.2 Transférer et grouper

- **Transférer** : choisissez un lecteur, puis **Confirmer le transfert**.
- **Créer un groupe** : choisissez les lecteurs, puis **Ajouter au groupe**.
- **Dissoudre** : sur la carte du **Groupe actif**, choisissez **Dissoudre le groupe**.

Seuls les lecteurs compatibles entre eux, selon Music Assistant, peuvent être groupés.

### 3.3 Télécommande

| Touche | Action |
| --- | --- |
| Flèches | Se déplacer |
| OK | Sélectionner ; sur un champ de texte, ouvrir le clavier |
| Retour | Revenir en arrière ; depuis le lecteur, revenir à l’onglet puis quitter |
| Lecture, pause, stop | Commandent la lecture |
| Retour / avance rapide | Reculer ou avancer de 10 secondes |
| Volume de la télécommande | Règle le volume de la TV uniquement |

---

## 4. FAQ

**Le serveur n’est pas trouvé automatiquement.**
Utilisez la configuration manuelle. La découverte ne fonctionne pas avec l’application « Music Assistant » installée dans Home Assistant.

**« SendSpin ne répond pas ».**
Vérifiez l’adresse du serveur et que le port `8927` est accessible depuis la TV.

**Le bouton « Lancer » n’apparaît pas.**
Regardez quelle étape reste en attente. Vérifiez que Music Assistant est démarré, puis relancez l’application.

**L’onglet et le réglage « Light Scene » sont grisés ; les choisir affiche un message.**
Home Assistant n’est pas configuré ou ne répond pas. Vérifiez **Réglages > Connexions**.

**Les couleurs de mes lumières sautent pendant une scène.**
Ces lumières sont probablement aussi pilotées par le plugin Hue de Music Assistant. Retirez-les des scènes (voir la section 2.5).

**Les paroles sont en retard ou en avance.**
Elles suivent la position fournie par Music Assistant. Vérifiez qu’il s’agit bien de la même version du titre : les paroles d’une autre édition peuvent être décalées.

**Certains titres n’ont pas de paroles.**
Aucune source n’en propose pour ces titres.

**Le transfert vers une enceinte échoue.**
L’enceinte doit pouvoir atteindre l’adresse du fichier audio fournie par Music Assistant. Ce point dépend de la configuration de votre serveur.

**L’application a disparu de la TV.**
La session du mode développeur a expiré. Réactivez-la, puis réinstallez le fichier `.ipk`.

**Comment tout effacer ?**
**Réglages > Aide et maintenance > Réinitialiser la configuration**. L’adresse du serveur et les accès sont effacés ; l’identité du lecteur, l’appairage et la langue sont conservés.

**Où trouver la version installée ?**
**Réglages > Aide et maintenance**.
