# Titan IPTV

Lecteur vidéo pour smartphones et box Android TV à partir d’Android 8. L’application est fournie sans chaîne, playlist ni abonnement.

## Installation avec Downloader

1. Sur la box Android TV, ouvrez **Downloader** et saisissez le code **3321148**.
2. Choisissez **Go**, attendez la fin du téléchargement puis sélectionnez **Installer**.
3. Ouvrez Titan IPTV et ajoutez votre playlist M3U ou vos identifiants Xtream dans **Sources**.

Le code télécharge la dernière version pour processeurs ARM 32 et 64 bits, notamment sur Xiaomi Mi Box S. Utilisez uniquement des contenus auxquels vous avez accès légalement.

## Téléchargement direct

- [Titan IPTV pour smartphone et box ARM](https://github.com/oxmaka/Titan-IPTV/releases/latest/download/Titan-IPTV.apk)
- [Version universelle pour ARM, x86 et x86-64](https://github.com/oxmaka/Titan-IPTV/releases/latest/download/Titan-IPTV-universal.apk)

Ouvrez le fichier APK sur votre appareil Android et sélectionnez **Installer**.

## Mettre à jour Titan IPTV

Installez la mise à jour sur l’application existante pour conserver vos playlists, vos favoris et vos positions de lecture. **Ne désinstallez pas Titan IPTV et n’effacez pas ses données**. Si vous avez la version 0.12 ou une version antérieure, utilisez Downloader ou le lien ci-dessus.

Dès la version 0.13, Titan IPTV vérifie au démarrage si une nouvelle version stable est disponible, en arrière-plan. Choisissez **Mettre à jour** ou **Plus tard**. Android demande confirmation avant l’installation. Vous pouvez aussi lancer la vérification dans **Sources → Vérifier les mises à jour**.

## Conserver ses playlists entre les versions

À partir de la version 0.14, Titan IPTV conserve aussi une copie chiffrée de l’adresse de chaque playlist sur l’appareil, séparément du catalogue. Les listes déjà enregistrées sont prises en compte dès leur première ouverture. La mise à jour de l’application ne modifie pas la date de la prochaine actualisation.

Si un catalogue manque ou devient illisible, Titan IPTV planifie sa restauration. **Restaurer maintenant** permet de relancer uniquement les listes concernées sans ressaisir vos accès. Le fournisseur ou le fichier d’origine doit encore être accessible.

Retirer une playlist supprime sa copie de restauration. Désinstaller l’application ou effacer ses données supprime toutes les copies locales.

## Actualiser les playlists

Chaque playlist est actualisée en arrière-plan trois jours après sa dernière mise à jour réussie, y compris si vous l’avez lancée manuellement. Android peut différer l’opération si l’appareil est hors ligne ou en veille. En cas d’échec du téléchargement, Titan IPTV garde la liste précédente et prévoit un nouvel essai six heures plus tard.

Au lancement, Titan IPTV ouvre la bibliothèque enregistrée sur votre appareil. **Après une mise à jour depuis la version 0.11 ou une version antérieure, appuyez une première fois sur Actualiser** pour enregistrer les catalogues Xtream complets.

- **Actualiser** en haut de l’écran met à jour toutes les listes. Pour une seule liste, utilisez **Sources → Gérer → Actualiser**.
- Pendant le téléchargement, la barre indique le volume reçu. Le pourcentage s’affiche lorsque la taille totale est connue.
- Dans **Films** et **Séries**, sélectionnez une catégorie dans la colonne de gauche sur grand écran ou dans la rangée au-dessus des affiches. Chaque rubrique présente ses propres titres, les plus récents en premier.

## Lecture

Touchez la vidéo ou appuyez sur **OK** pour afficher les commandes et passer en plein écran. **Retour** réduit la vidéo dans une fenêtre pour parcourir le catalogue sans interrompre la lecture.

## Diffuser depuis un smartphone avec Google Cast

1. Connectez le smartphone Android équipé des services Google Play et le récepteur Google Cast au même réseau Wi-Fi.
2. Sur le téléphone, lancez une chaîne, un film ou un épisode. Touchez la vidéo pour afficher les commandes, puis l’icône **Cast** en haut du lecteur.
3. Sélectionnez votre TV et choisissez le mode de diffusion.
   - **Chaînes en direct** — Essayez **Via le téléphone**. Ce mode apparaît si la TV indique une adresse privée sur le réseau local. Gardez Titan IPTV ouvert sur le smartphone. La préparation du direct demande quelques secondes. Le téléphone envoie les segments vidéo à la TV par une adresse HTTP locale temporaire. Utilisez un réseau de confiance.
   - **Films et séries** — Appuyez sur **Diffuser**. Pour une chaîne, **Cast direct** conserve le fonctionnement précédent. Dans ces deux cas, la TV reçoit le lien de lecture qui peut contenir vos identifiants. Sélectionnez uniquement un appareil de confiance.
4. Utilisez les commandes du téléphone pour piloter la lecture. Touchez **Reprendre sur le téléphone** pour quitter la diffusion.

Le relais prend en charge les chaînes MPEG-TS et les flux HLS simples avec segments TS non protégés. Il ne convertit pas les codecs. En cas de problème, essayez une version HD en H.264 avec son AAC. Certains flux utilisent un format ou des paramètres d’accès que le récepteur ne prend pas en charge. Consultez les [formats compatibles avec Google Cast](https://developers.google.com/cast/docs/media).

## Bibliothèques

[AndroidX Media3](https://github.com/androidx/media), [OkHttp](https://github.com/square/okhttp), [Google Cast](https://developers.google.com/cast) et [LibVLC](https://www.videolan.org/vlc/libvlc.html).
