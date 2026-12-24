# Titan IPTV

Lecteur vidéo pour smartphones, tablettes et box Android TV à partir d’Android 7.1. L’application est fournie sans chaîne, playlist ni abonnement.

## Titan IPTV 0.29 pour Android

Sur l’installation existante, ouvrez **Sources → Vérifier les mises à jour** et acceptez la version 0.29. La mise à jour est aussi proposée au démarrage après vérification. Il n’est pas nécessaire de désinstaller ni de ressaisir vos accès. En cas de besoin, ouvrez l’APK correspondant à votre appareil par-dessus l’ancienne version.

[APK ARM](https://github.com/oxmaka/Titan-IPTV/releases/download/v0.29/Titan-IPTV.apk) · [APK universel](https://github.com/oxmaka/Titan-IPTV/releases/download/v0.29/Titan-IPTV-universal.apk)

Depuis l’accueil, ouvrez **Votre espace**. Il est également accessible dans **Sources → Réglages → Votre espace**. Sur les fiches, utilisez **Votre espace** pour ajouter un titre, suivre une série et régler son générique. Rouvrez l’application pour renouveler la sélection personnalisée.

Pendant la lecture locale, ouvrez **Options** pour les sous-titres externes (lien ou fichier via le sélecteur Android) ou l’enregistrement du direct. Captures de 5, 15, 30, 60 ou 120 minutes, dans l’espace de l’application. Utilisez **Votre espace → Enregistrements** pour arrêter une capture, la lire ou la supprimer. Le Cast ne transmet pas les sous-titres externes ajoutés au lecteur.

## Ce que vous pouvez essayer

- **Pour vous** s’appuie sur les favoris, les lectures et la liste personnelle. La sélection privilégie les genres ou catégories que vous consultez. En l’absence d’historique, elle présente les ajouts récents. Les calculs se font sur l’appareil.
- **À regarder plus tard** permet de conserver films et séries indépendamment des favoris.
- **Calendrier des séries** affiche les dates de diffusion connues. Dans une fiche série, choisissez **Suivre sur TVmaze**, vérifiez le titre avant envoi et sélectionnez la bonne série. Le titre saisi puis le numéro de série TVmaze servent à interroger ce service. Aucun identifiant de playlist n’est nécessaire. Suivi limité à 12 séries.
- **Nouveaux épisodes** regroupe les diffusions survenues depuis le dernier relevé. Une alerte s’affiche dans le lecteur à la prochaine actualisation. Actualisez le calendrier à la demande. Vous ne recevrez pas de notification système avec l’application fermée. Une diffusion annoncée ne garantit pas la disponibilité chez votre fournisseur. Données de [TVmaze](https://www.tvmaze.com/api), sous [licence CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/), dates adaptées à l’heure locale.
- **Générique automatique** mémorise le début et la fin en secondes sur la fiche d’une série. Exemple pour un générique de 10 à 55 secondes, saisissez 10 puis 55. Ce passage sera sauté pendant la lecture locale des épisodes compatibles. Si les génériques changent de place, modifiez le repère ou désactivez-le. Le lecteur ne réalise pas d’analyse visuelle de la vidéo.
- **Masquer les doublons** conserve la première version d’un même titre de même type et année dans le catalogue affiché. Des flux différents ou des homonymes peuvent être regroupés. **Restaurer les doublons** les réaffiche. Aucune suppression chez le fournisseur.
- **Sous-titres externes** accepte des fichiers SRT et WebVTT UTF-8. Utilisez un lien HTTPS direct ou une recherche par titre dans votre propre catalogue JSON. Le fichier du catalogue est téléchargé et la recherche s’effectue localement. Utilisez uniquement des sources de confiance et des sous-titres que vous êtes autorisé à employer. Aucun annuaire payant ni identifiant tiers n’est intégré.
- **Enregistrements** concerne les directs MPEG-TS accessibles en clair pour lesquels vous avez explicitement le droit d’enregistrer. Une deuxième connexion peut être utilisée. Confirmez avant la capture, gardez l’application ouverte et assurez-vous d’avoir suffisamment d’espace libre. Les flux HLS, les flux protégés et l’enregistrement programmé ne sont pas pris en charge. La lecture dépend des codecs de l’appareil.
- **Langue** permet de choisir français, anglais ou espagnol pour la navigation et les principales commandes. Certains écrans, dialogues et diagnostics restent en français. Le lecteur ne traduit pas les contenus des fournisseurs.

### Format du catalogue de sous-titres

Dans **Votre espace → Catalogue de sous-titres**, indiquez l’adresse HTTPS d’un fichier suivant ce modèle. Les liens ci-dessous sont fictifs. Chaque entrée associe un titre, une langue et un lien direct vers un fichier.

~~~json
[
  { "title": "Voyage S01E01", "lang": "fr", "url": "https://example.test/voyage-fr.vtt" },
  { "title": "Voyage S01E01", "lang": "es", "url": "https://example.test/voyage-es.srt" }
]
~~~

### Retour de test

Indiquez le modèle, la version du système, celle de l’application et les étapes pour reproduire le problème. Ne publiez aucun mot de passe, code d’accès, URL de playlist, sauvegarde ou capture contenant ces informations.

## Installation avec Downloader

1. Sur la box Android TV ou le Fire TV Stick, ouvrez **Downloader** et saisissez le code **3321148**.
2. Choisissez **Go**, attendez la fin du téléchargement puis sélectionnez **Installer**.
3. Dans **Sources**, ajoutez une playlist M3U, saisissez vos identifiants Xtream ou choisissez la connexion par code si votre abonnement est compatible.

Le code télécharge la dernière version pour processeurs ARM 32 et 64 bits, notamment sur Xiaomi Mi Box S et Fire TV Stick sous Fire OS 6 ou supérieur. Utilisez uniquement des contenus auxquels vous avez accès légalement.

### Fire TV Stick

À partir de Titan IPTV 0.25, l’APK ARM accepte Android 7.1 (API 25), la base de [Fire OS 6](https://developer.amazon.com/docs/fire-tv/fire-os-overview). Si la version 0.24 a affiché « Un problème est survenu lors de l’analyse du paquet », relancez le téléchargement avec **3321148**. Ouvrez le nouveau fichier **Titan-IPTV.apk**. L’ancien fichier reste incompatible.

**Catalogue en attente sur Fire OS 6**

Installez la version 0.26 ou une version ultérieure par-dessus Titan, sans désinstaller l’application ni effacer ses données. Ouvrez Titan. Si les rubriques restent vides et que le bouton **Restaurer maintenant** apparaît, sélectionnez-le une seule fois. Titan utilise la source conservée pour télécharger et vérifier le catalogue. Une fois les chaînes et les affiches revenues, vous pouvez quitter et rouvrir l’application.

En cas d’échec, relevez uniquement le message et le repère **R1** (fichier local), **R2** (source), **R3** (contenus) ou **R4** (rubriques). Ne partagez ni code d’abonnement, ni identifiants, ni lien de playlist.

Le mini-lecteur de Titan est disponible pendant la navigation. Le mode image dans l’image en dehors de Titan dépend de l’appareil. Les modèles sous Fire OS 5 ou [Vega OS](https://developer.amazon.com/apps-and-games/blogs/2026/10/port-your-tv-app-to-react-native-with-adbt) ne peuvent pas installer cet APK.

## Téléchargement direct

- [Titan IPTV pour smartphone, tablette et box ARM](https://github.com/oxmaka/Titan-IPTV/releases/latest/download/Titan-IPTV.apk)
- [Version universelle pour ARM, x86 et x86-64](https://github.com/oxmaka/Titan-IPTV/releases/latest/download/Titan-IPTV-universal.apk)

Ouvrez le fichier APK sur votre appareil Android et sélectionnez **Installer**.

## Mettre à jour Titan IPTV

Installez la mise à jour sur l’application existante pour conserver vos playlists, vos favoris et vos positions de lecture. **Ne désinstallez pas Titan IPTV et n’effacez pas ses données**. Si vous avez la version 0.12 ou une version antérieure, utilisez Downloader ou le lien ci-dessus.

Dès la version 0.13, Titan IPTV vérifie au démarrage si une nouvelle version stable est disponible, en arrière-plan. Choisissez **Mettre à jour** ou **Plus tard**. Android demande confirmation avant l’installation. Vous pouvez aussi lancer la vérification dans **Sources → Vérifier les mises à jour**.

## Conserver ses playlists entre les versions

À partir de la version 0.14, Titan IPTV conserve aussi une copie chiffrée de l’adresse de chaque playlist sur l’appareil, séparément du catalogue. Les listes déjà enregistrées sont prises en compte dès leur première ouverture. La mise à jour de l’application ne modifie pas la date de la prochaine actualisation.

Si un catalogue manque ou devient illisible, Titan IPTV planifie sa restauration. **Restaurer maintenant** permet de relancer uniquement les listes concernées sans ressaisir vos accès. Le fournisseur ou le fichier d’origine doit encore être accessible.

Retirer une playlist supprime sa copie de restauration. Désinstaller l’application ou effacer ses données supprime toutes les copies locales.

## Connexion par code

1. Dans **Sources → Connexion par code · IRON TV MAX**, saisissez le code d’activation de votre abonnement. Le code Downloader sert uniquement à télécharger l’application.
2. Choisissez le serveur indiqué par votre fournisseur dans l’export **API Xtream Code**. Le premier des deux serveurs est sélectionné par défaut.
3. Appuyez sur **Continuer**, vérifiez l’adresse complète puis choisissez **Se connecter**. Si vous avez déjà importé cette playlist, Titan propose de l’actualiser.

Le fournisseur reçoit le code et l’identifiant d’installation de Titan pour l’activation. Les identifiants obtenus servent à vérifier l’abonnement et à importer la playlist sur le serveur choisi. **Les échanges en HTTP circulent en clair.** Utilisez un réseau de confiance. Titan ne tente pas l’autre serveur en cas de refus.

**Voir mon ID Titan** affiche l’identifiant déjà enregistré sur cet appareil sans relancer l’activation. Gardez cet identifiant et votre code privés.

## Actualiser les playlists

Chaque playlist est actualisée en arrière-plan trois jours après sa dernière mise à jour réussie, y compris si vous l’avez lancée manuellement. Android peut différer l’opération si l’appareil est hors ligne ou en veille. En cas d’échec du téléchargement, Titan IPTV garde la liste précédente et prévoit un nouvel essai six heures plus tard.

Au lancement, Titan IPTV ouvre la bibliothèque enregistrée sur votre appareil. **Après une mise à jour depuis la version 0.11 ou une version antérieure, appuyez une première fois sur Actualiser** pour enregistrer les catalogues Xtream complets.

- **Actualiser** en haut de l’écran met à jour toutes les listes. Pour une seule liste, utilisez **Sources → Gérer → Actualiser**.
- Pendant le téléchargement, la barre indique le volume reçu. Le pourcentage s’affiche lorsque la taille totale est connue.
- Dans **Films** et **Séries**, sélectionnez une catégorie dans la colonne de gauche sur grand écran ou dans la rangée au-dessus des affiches. Chaque rubrique présente ses propres titres, les plus récents en premier.

## Lecture

Touchez la vidéo ou appuyez sur **OK** pour afficher les commandes et passer en plein écran. **Retour** réduit la vidéo dans une fenêtre pour parcourir le catalogue sans interrompre la lecture.

## Recevoir une playlist avec Titan Manager

À partir de la version 0.28, une TV, une box ou un téléphone Android peut recevoir une playlist depuis un navigateur sur un autre réseau. Cette option est facultative. Le gestionnaire est réservé à la personne qui détient sa clé privée.

1. Sur l’appareil Android, ouvrez **Sources → Titan Manager · Recevoir une playlist → Associer cet appareil**. Le code à 10 chiffres reste valable cinq minutes.
2. Sur le téléphone ou l’ordinateur, le gestionnaire se connecte au [panel Titan Manager](https://titan-manager.titan-manager.workers.dev/) et sélectionne **Associer une TV**. Il saisit le code et choisit un nom pour l’appareil.
3. Vérifiez que le numéro à **6 chiffres** est identique sur les deux écrans. En cas de différence ou de demande inattendue, refusez l’association.
4. Le gestionnaire choisit **Envoyer une playlist**, puis **Lien M3U / M3U8**, **Xtream Codes** ou **Code IRON MAX**. Vérifiez le nom et le fournisseur sur la TV avant d’accepter.
5. Pour vérifier manuellement, ouvrez **Sources → Titan Manager → Vérifier les demandes**. Les demandes expirent après 24 h.

Seules les playlists envoyées pendant cette association sont gérables à distance. Les modifications et les retraits nécessitent votre confirmation. **Dissocier cet appareil** arrête les transferts et conserve les listes présentes.

Le navigateur chiffre les accès avant leur transmission à l’appareil. Le service utilise un identifiant aléatoire et conserve la dernière date de contact ainsi que l’état chiffré des playlists gérées. Les vidéos sont lues directement chez le fournisseur. Si celui-ci utilise HTTP, la connexion entre l’appareil et ce fournisseur reste en clair. Ne partagez jamais votre clé privée, vos codes ou vos liens de playlist en public.

## Télécommande TV

Depuis la version 0.27, **↑** et **↓** ne changent plus d’épisode. Pour passer volontairement à l’épisode voisin, utilisez **Précédent** ou **Suivant** dans la barre de lecture.

| Pendant la lecture | Touches |
| --- | --- |
| Film ou épisode | **↑** ouvre **Audio et sous-titres**. **↓** ou **OK** affiche les commandes de lecture. |
| Barre de lecture sélectionnée | **↑** sélectionne le bouton **Audio et sous-titres**, puis **OK** ouvre le menu. |
| Choix des pistes | **↑** et **↓** parcourent les langues puis les sous-titres. **OK** valide le choix. **Retour** ferme le menu. |
| Chaîne en direct | **↑** ou **CH+** passe à la chaîne suivante. **↓** ou **CH−** revient à la précédente. |
| Mini-lecteur dans Titan | Depuis la vidéo, **Retour** réduit l’image. Appuyez de nouveau sur **Retour** pour arrêter la lecture et rester dans la rubrique ouverte. La touche **Stop** arrête aussi la lecture. |

Si vous avez choisi **PiP Android hors de l’application**, ouvrez les commandes de la fenêtre flottante et choisissez **Fermer**. L’accès à ces commandes dépend de l’appareil.

## Audio et sous-titres

Sur téléphone ou tablette, touchez l’image puis **CC**. Sur TV, appuyez sur **↑** pendant la vidéo. Vous pouvez aussi utiliser **Options → Audio et sous-titres** ou les touches audio et sous-titres si votre télécommande en dispose.

- Dans **Piste audio**, choisissez la langue ou la version disponible. Les mentions *5.1*, *Stéréo*, *Commentaires* ou *Audiodescription* apparaissent si le fichier fournit ces informations.
- Dans **Sous-titres**, choisissez une piste ou **Désactivés** pour les masquer. Sélectionnez **Fermer** pour revenir à la vidéo.

Le choix s’applique à la lecture en cours. Les pistes disponibles dépendent du contenu et du lecteur. En diffusion Google Cast, seules les pistes indiquées par le récepteur sont proposées. Le bouton CC ne peut pas masquer du texte déjà incrusté dans l’image.

## Diffuser depuis un smartphone avec Google Cast

1. Connectez le smartphone Android équipé des services Google Play et le récepteur Google Cast au même réseau Wi-Fi.
2. Sur le téléphone, lancez une chaîne, un film ou un épisode. Touchez la vidéo pour afficher les commandes, puis l’icône **Cast** en haut du lecteur.
3. Sélectionnez votre TV et choisissez le mode de diffusion.
   - **Chaînes en direct** — Essayez **Via le téléphone**. Ce mode apparaît si la TV indique une adresse privée sur le réseau local. Gardez Titan IPTV ouvert sur le smartphone. La préparation du direct demande quelques secondes. Le téléphone envoie les segments vidéo à la TV par une adresse HTTP locale temporaire. Utilisez un réseau de confiance.
   - **Films et séries** — Appuyez sur **Diffuser**. Pour une chaîne, **Cast direct** conserve le fonctionnement précédent. Dans ces deux cas, la TV reçoit le lien de lecture qui peut contenir vos identifiants. Sélectionnez uniquement un appareil de confiance.
4. Utilisez les commandes du téléphone pour piloter la lecture. Touchez **Reprendre sur le téléphone** pour quitter la diffusion.

Le relais prend en charge les chaînes MPEG-TS et les flux HLS simples avec segments TS non protégés. Il ne convertit pas les codecs. En cas de problème, essayez une version HD en H.264 avec son AAC. Certains flux utilisent un format ou des paramètres d’accès que le récepteur ne prend pas en charge. Consultez les [formats compatibles avec Google Cast](https://developers.google.com/cast/docs/media).

## Personnaliser Titan IPTV

Ouvrez **Sources → Réglages** pour choisir un thème, régler la lecture automatique ou organiser les catégories. Vous pouvez renommer, déplacer et masquer les groupes séparément dans Direct, Films et Séries. La commande **Organiser** est aussi disponible au-dessus des affiches. Pour dicter un titre, ouvrez **Rechercher → Recherche vocale** sur un appareil disposant d’un service de reconnaissance vocale.

## Tablettes, catégories et saisons

En paysage sur tablette, touchez une catégorie dans la colonne de gauche de **Films** ou **Séries**. Vous pouvez aussi ouvrir **Catégories ▾** au-dessus des affiches. En mode portrait, faites défiler les catégories horizontalement.

Pour choisir un épisode, ouvrez la fiche de la série, appuyez sur **Saisons et épisodes ▾**, puis ouvrez **Choisir la saison ▼**. Le menu indique le nombre d’épisodes par saison. Titan retient la dernière saison sélectionnée.

La grille présente les fiches des séries. Titan utilise les saisons Xtream et regroupe les épisodes M3U numérotés d’un même titre et d’une même catégorie. Les formats reconnus incluent `S01E02`, `1x02` et `Saison 1 Épisode 2`. Cette présentation s’applique au catalogue déjà enregistré.

## Reprendre un film ou une série

- **Continuer à regarder** affiche jusqu’à 18 titres avec leur progression. Sélectionnez une série pour reprendre l’épisode en cours. Les ajouts des sept derniers jours portent le badge **Nouveau** quand la date est fournie.
- En fin d’épisode, le suivant démarre après dix secondes. Choisissez **Annuler** ou **Lire maintenant**. Vous pouvez désactiver l’enchaînement dans les réglages. Il utilise l’ordre des épisodes Xtream, ou les numéros S01E01 des titres M3U d’un même groupe.
- Un appui long sur un film ou un épisode permet de le marquer vu ou non vu.
- Sur la fiche d’un film ou d’une série, la bande-annonce démarre avec le son si la source fournit son identifiant et si YouTube autorise la lecture intégrée. Titan masque la barre de commandes de l’aperçu et conserve le volume de l’appareil. Pour accéder aux commandes ou si la lecture automatique est bloquée, sélectionnez **Bande-annonce** pour ouvrir YouTube. Vous pouvez désactiver les aperçus dans les réglages.
- Les notes identifiées comme IMDb ou TMDB sont indiquées avec leur origine. Une étoile seule indique une note du fournisseur. Pour compléter les notes IMDb, vous pouvez enregistrer une clé personnelle [OMDb](https://www.omdbapi.com/) sur l’appareil. Cette option envoie à OMDb le titre et, si elle est disponible, l’année de sortie.

## Trouver les films et séries d’une personne

Ouvrez la loupe, saisissez ou dictez un nom comme **Denzel Washington**, puis lancez la recherche. Vous pouvez aussi toucher un nom sur la fiche d’un film ou d’une série. Titan affiche d’abord les résultats du catalogue, puis ajoute automatiquement les titres retrouvés grâce à la filmographie de la personne.

Choisissez **Acteurs et actrices** pour limiter les résultats à la distribution, **Réalisation** pour les réalisateurs ou **Scénario et création** pour les auteurs. **Tous les champs** inclut aussi les titres, les groupes, les genres et les années.

Les recherches validées qui ressemblent à un nom sont envoyées à [Wikidata](https://www.wikidata.org/wiki/Wikidata:Data_access). Titan utilise ensuite l’identifiant public de la personne et compare les titres français, anglais et originaux avec votre bibliothèque sur l’appareil. La playlist et les identifiants IPTV ne sont pas transmis à Wikidata.

En cas d’homonymie non résolue ou d’indisponibilité du service, les résultats locaux restent accessibles. Certains titres peuvent manquer si leur nom ou leur année diffère selon la source.

## Chaînes et guide TV

Sur smartphone, balayez la vidéo en direct **vers la gauche pour la chaîne suivante**, **vers la droite pour la précédente**. Touchez brièvement l’image pour afficher ou masquer les commandes. Dans le mini-lecteur, le glissement sert toujours à déplacer la fenêtre.

Titan télécharge automatiquement le guide TV en arrière-plan pour les chaînes ayant un identifiant de programme. Il utilise le guide du fournisseur Xtream ou l’adresse XMLTV indiquée par une playlist M3U distante sur le même serveur. Les identifiants Xtream sont transmis au fournisseur pour charger son guide. Sur une connexion HTTP, ils circulent en clair.

Une actualisation est prévue toutes les 12 heures, selon le réseau et les restrictions d’Android. La bibliothèque s’ouvre sans attendre le téléchargement. Si celui-ci échoue, Titan garde le dernier guide valide. Pour désactiver le téléchargement, ouvrez **Sources → Réglages → Guide automatique**.

Quand vous changez de chaîne, le bandeau indique le titre de l’émission en cours, ses horaires et sa progression. Pour le revoir, appuyez sur **OK** ou touchez l’écran. Pendant un Cast, ces informations figurent aussi dans les commandes du téléphone.

Titan consulte d’abord le guide XMLTV déjà chargé. Si l’émission est absente, Titan demande le programme de la chaîne au fournisseur Xtream, quand la playlist le permet. Si aucun horaire ne correspond, le bandeau indique **Programme non renseigné**.

Ouvrez **Direct → Guide** pour consulter la grille. Le bouton **Actualiser** permet aussi de charger manuellement un fichier XMLTV ou un guide Xtream. Le guide affiche les programmes en cours et à venir sur 24 heures pour les chaînes dont les identifiants correspondent. Avancez par heure et choisissez une émission pour ouvrir sa fiche ou lancer la chaîne en direct.

Pendant une diffusion Google Cast, utilisez les commandes précédente et suivante pour changer de chaîne en gardant la TV sélectionnée. Le lecteur propose aussi un **Diagnostic de lecture** dans son menu. Il affiche la connexion, le lecteur actif et les incidents récents sans révéler les liens des flux.

## Replay des chaînes

Après la mise à jour, sélectionnez **Actualiser** une fois pour récupérer les durées de replay indiquées par votre fournisseur. À l’ouverture de **Direct**, Titan affiche en priorité **France FHD** ou **France Full HD**. Si cette catégorie est absente ou masquée, Titan cherche **France HD**, puis affiche toutes les chaînes visibles si nécessaire.

1. Ouvrez **Direct → Replay**. Les chaînes de la catégorie en cours apparaissent en premier. Vous pouvez aussi maintenir **OK** sur une chaîne ou faire un appui long sur son nom, puis choisir **Replay**.
2. Choisissez une chaîne, une date et une émission terminée. La mention **↶ 7 j** ou **↶ 14 j** indique la durée annoncée pour cette chaîne. Les émissions les plus récentes du jour apparaissent en premier.
3. Si le guide ne donne aucun horaire pour la journée, **Choisir une heure** permet, lorsqu’il est disponible, de sélectionner une heure de début et une durée.
4. Pendant la lecture, ouvrez **Options → Retour au direct** pour retrouver la chaîne.

Le replay utilise les archives du fournisseur. La durée et les émissions disponibles varient selon la chaîne, l’abonnement et les informations fournies par Xtream ou la playlist M3U. Titan ne fait aucun enregistrement local des émissions.

## Synchroniser le téléphone et la TV

Installez la même playlist sur les deux appareils et connectez-les au même réseau local de confiance. Ouvrez **Sources → Réglages → Synchroniser téléphone et TV** sur les deux.

1. Sur la TV, sélectionnez **Afficher un code**.
2. Sur le téléphone, choisissez **Saisir un code** et recopiez l’adresse avec son port ainsi que les 16 chiffres affichés sur la TV. Le code est valable deux minutes.
3. Lancez la synchronisation. Les deux appareils échangent les favoris, l’historique, les contenus vus et les dernières positions pour les mêmes identifiants de contenu. Les accès IPTV restent sur chaque appareil.

Cette opération est ponctuelle. Relancez-la lorsque vous souhaitez reprendre sur l’autre appareil. Elle nécessite des adresses IPv4 privées et un réseau qui permet aux appareils de communiquer.

## Sauvegarde chiffrée

Dans **Sources → Réglages → Sauvegarde chiffrée**, choisissez un emplacement puis un mot de passe de dix caractères minimum. Le fichier contient les catalogues, les adresses de connexion, les favoris, la progression et les réglages de lecture et d’affichage. Conservez le mot de passe à part. Il ne peut pas être récupéré.

Pour restaurer, choisissez le fichier dans le même menu. Les listes correspondantes et les réglages sauvegardés seront remplacés. Les autres playlists seront conservées. La clé OMDb et les fichiers XMLTV importés manuellement doivent être ajoutés séparément. Pour les fichiers M3U locaux, l’accès au fichier d’origine peut devoir être accordé de nouveau sur le nouvel appareil.

## Bibliothèques

[AndroidX Media3](https://github.com/androidx/media), [OkHttp](https://github.com/square/okhttp), [Google Cast](https://developers.google.com/cast), [Bouncy Castle](https://www.bouncycastle.org/) et [LibVLC](https://www.videolan.org/vlc/libvlc.html).
