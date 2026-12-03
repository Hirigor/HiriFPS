<!-- SPDX-License-Identifier: LicenseRef-AGPL-3.0-only-OpenSSL -->

# Chemin vidéo du client de bureau chiaki-ng

Audit de la révision `43728af2e639fecb8a7af1cd68c29820a40de973`. Le projet CMake annonce 1.10.1. Les symboles et chemins ci-dessous désignent cette révision. Le graphe décrit le client Qt de bureau.

## Du paquet à l’écran

```mermaid
flowchart TD
    T["stream_connection_takion_av"] --> V["chiaki_video_receiver_av_packet"]
    T --> A["Récepteur audio Opus"]
    T --> H["Récepteur haptique"]
    V --> F["Assemblage et récupération FEC"]
    F --> D["FFmpeg et signal FfmpegFrameAvailable"]
    D --> P["pull_frame sur le thread de trames"]
    P --> C["prepareFrameForPresentation"]
    C --> W["QmlMainWindow::presentFrame"]
    W --> Q["File libplacebo"]
    W --> B["Dernière trame en mode bypass"]
    Q --> R["Rendu libplacebo et composition Qt Quick"]
    B --> R
    R --> S["Soumission et permutation de la swapchain"]
```

| Étape | Source | Comportement observé |
|---|---|---|
| Réception | `lib/src/streamconnection.c`, `stream_connection_takion_av` | Distribue les paquets Takion aux récepteurs vidéo, audio et haptique. |
| Assemblage | `lib/src/videoreceiver.c`, `chiaki_video_receiver_av_packet` et `lib/src/frameprocessor.c`, `chiaki_frame_processor_flush` | Réassemble les unités, tente la récupération FEC et remet les données compressées, les pertes et l’indicateur de récupération au callback vidéo. |
| Décodage | `lib/src/ffmpegdecoder.c`, `chiaki_ffmpeg_decoder_init`, `chiaki_ffmpeg_decoder_video_sample_cb` | Sélectionne le codec et éventuellement le contexte matériel FFmpeg. Attribue des timestamps synthétiques aux paquets, appelle `avcodec_send_packet`, signale la disponibilité. |
| Livraison | `gui/src/streamsession.cpp`, `FfmpegFrameCb` et `StreamSession::TriggerFfmpegFrameAvailable`. `gui/src/qmlbackend.cpp`, `QmlBackend::createSession` | Le gestionnaire sur le thread de trames appelle `chiaki_ffmpeg_decoder_pull_frame`. Cette fonction draine `avcodec_receive_frame` et retient la dernière image disponible. `ChiakiFfmpegFrame` contient un `AVFrame *`, un PTS, une durée en secondes et un indicateur de récupération. Les pertes remontent séparément. |
| Préparation | `gui/src/qmlbackend.cpp`, `frame_can_use_direct_render` et `QmlBackend::prepareFrameForPresentation` | Les images Vulkan peuvent rester sur le GPU. VAAPI peut suivre cette voie sous Linux avec le rendu Vulkan. Pour les formats matériels hors de ce chemin ou si la copie est forcée, le backend utilise `av_hwframe_transfer_data` et copie les propriétés. |
| Présentation | `gui/src/qmlmainwindow.cpp`, `QmlMainWindow::presentFrame` et `QmlMainWindow::render` | Le backend envoie la trame à la fenêtre via `QMetaObject::invokeMethod`. Chemin normal par `pl_queue_push`, `pl_queue_update` et `pl_render_image_mix`. Le bypass peut remplacer une image en attente avant `pl_render_image`. Le mapping utilise `pl_map_avframe_ex`. La fenêtre coordonne Qt Quick via `QQuickRenderControl` et la swapchain libplacebo. Les chemins Vulkan et OpenGL existent. |

## Services maintenus en amont

| Service | Points d’entrée et données |
|---|---|
| Enregistrement, réveil, connexion | `gui/src/qmlbackend.cpp` contient `QmlBackend::registerHost`, `wakeUpHost`, `connectToHost` et `createSession`. Le flux d’enregistrement appelle `chiaki_regist_start`. Les dialogues `RegistDialog.qml` et `PSNLoginDialog.qml` vivent dans `gui/src/qml/`. |
| Profils | `gui/src/settings.cpp` utilise QSettings et des espaces distincts par profil. `GetVideoProfileLocalPS5`, `GetVideoProfileRemotePS5` et leurs équivalents PS4 construisent le profil vidéo. `gui/src/qmlsettings.cpp` fait le pont avec QML. |
| DualSense | `gui/src/controllermanager.cpp` active les capteurs SDL et traite les événements. `StreamSession::SendFeedbackState` transmet l’état par `chiaki_session_set_controller_state`. Le retour passe notamment par `Controller::SetTriggerEffects` et `StreamSession::PushHapticsFrame`. |
| Son | `gui/src/streamsession.cpp` relie le décodeur Opus à `AudioSettingsCb` et `AudioFrameCb`. Le chemin de lecture utilise `SDL_QueueAudio`. Maintenir l’audio et les entrées indépendants du futur travail GPU. |
| Statistiques | `StreamSession::TriggerFfmpegFrameAvailable` publie le débit mesuré. Un minuteur échantillonne la perte de paquets toutes les 200 ms. `StreamView.qml` et `StreamMenuWindow.qml` affichent notamment débit, perte et trames abandonnées. |

## Insertion proposée pour J2 et J3

J2 instrumenterait la lambda de `QmlBackend::createSession`, juste après le succès de `pull_frame` et avant `prepareFrameForPresentation`. Ce point donne accès à la surface matérielle avant un éventuel rapatriement CPU. En mode désactivé, exécuter directement le trajet existant. Mesurer séparément livraison source, soumission d’une image distincte et rafraîchissement du moniteur. Une soumission réussie indique un envoi au compositeur. Mesurer l’apparition physique par caméra.

En J3, le futur module `src/framegen/` détiendrait des références FFmpeg explicites, traiterait les paires sur un worker dédié et remettrait les sorties ordonnées au chemin de préparation. Limiter les travaux en vol et abandonner les résultats périmés avant présentation. Étendre la barrière de `QmlBackend::teardownSession` au worker et identifier chaque génération de session pour écarter les anciennes sorties. Compter les pertes réseau une seule fois par source.

| Risque | Vérification prévue |
|---|---|
| Le décodeur peut sauter des images. Une récupération, un retour de PTS, une coupe ou un changement de format invalide la paire. | Injecter ces événements dans le futur passe-plat et vérifier la reprise sur deux images consécutives valides. Tester aussi le mode bypass qui écrase son image en attente. |
| Une interpolation bidirectionnelle attend la seconde image. À 30 Hz, les sources sont espacées de 33,33 ms. | Comparer les timestamps de présentation du mode normal et du mode interpolé, selon la phase réellement affichée. Consigner médiane et p95 en millisecondes et préciser si le budget est exprimé en images source ou sortie. |
| Une texture FFmpeg exploitable par libplacebo ne garantit aucune interopérabilité avec DirectML. | Vérifier sur l’adaptateur réel format, export/import, synchronisation GPU et durée de vie. Tracer CPU↔GPU, conversion YUV/RGB, plage, matrices, transfert HDR et copie de sortie. |
| Les PTS synthétiques ne datent pas le rendu sur la console. Le débit du flux peut également dépasser la cadence des images uniques du jeu. | Distinguer cadence décodée et cadence de contenu. Mesurer le segment client sur horloge monotone. Pour le délai bouton→photons, utiliser une caméra et indiquer son incertitude. Une valeur console isolée nécessite un signal de référence supplémentaire. |
| Les profils lourds peuvent mettre le rendu en retard ou désynchroniser l’audio. | Tester une surcharge puis un retour au profil léger. Journaliser durée GPU, profondeur et âge de file, durée du repli et dérive A/V. |
| Licences du modèle et du runtime | Avant J3, identifier le fichier de poids exact, sa provenance, son empreinte et les conditions de redistribution des poids et de l’export ONNX. Aucun poids ajouté en J0. |

## Plan de J1 à exécuter après validation de J0

1. Créer une branche de travail issue de l’audit. Garder `upstream-sync` alignée par avance rapide sur l’amont. Comparer les rebasages au dernier SHA testé. Choisir le nom public au début de J1, le cahier des charges contient encore un emplacement réservé.
2. Modifier le nom affiché dans `gui/src/main.cpp` aux deux endroits, y compris le suffixe de profil. Définir les identifiants de paquet, icônes et métadonnées du dérivé dans `CMakeLists.txt`, `gui/CMakeLists.txt`, `gui/chiaking.desktop` et le modèle Windows `gui/chiaking.rc.in`. Conserver initialement le nom de cible CMake pour les scripts. Définir un espace QSettings propre au dérivé et proposer au premier lancement une importation locale, explicite et unique depuis Chiaki. Vérifier deux installations côte à côte, un profil vierge, un profil existant et l’absence de secrets dans les journaux.
3. Reprendre le texte exact de `LICENSES/AGPL-3.0-only-OpenSSL.txt` dans le fichier LICENSE de distribution, conserver COPYING, les en-têtes et les crédits. Ajouter NOTICE.md, CONTRIBUTING et CHANGELOG, puis la mention « Non affilié ni approuvé par Sony Interactive Entertainment » dans README. Inventorier séparément les œuvres réellement reprises. Ajouter au menu d’aide le lien vers la source correspondant à la version installée.
4. Adapter la CI amont sur Windows x64 et Linux x86_64. Sur chaque plateforme, configurer Release avec GUI et tests, construire les cibles chiaki et chiaki-unit, lancer CTest, empaqueter, vérifier le chargement du client en environnement propre. Séparer les permissions de build et de publication. Fixer la provenance des dépendances et actions pour la release, y compris FFmpeg, libplacebo, Qt et les sous-modules. Vérifier le manifeste, les empreintes des binaires et la reconstruction depuis les sources archivées.
5. Comparer avec J0 sur la même console, le même réseau et le même profil. Vérifier enregistrement, réveil, reconnexion, image, son et DualSense en USB. Consigner versions et résultats LAN/internet séparément. Valider le commit J1 après compilation et tests sur les deux plateformes. Exécuter le test d’endurance et mesurer mémoire et temps de connexion sur la configuration d’acceptation.

## Registre de validation de J0

| Vérification | Résultat et provenance |
|---|---|
| Windows x64, MSYS2 | Le job [Build windows msys2 version](https://github.com/chiaki-ng/chiaki-ng/actions/runs/42585189271/job/129053323399) de la CI amont a configuré, compilé et empaqueté le client au SHA audité. Ce job construit la cible chiaki. Il ne lance pas chiaki-unit. Aucun runner Windows natif accessible dans cet espace de travail. |
| Linux x86_64, distribution amont | Le job [Build chiaki-ng appimage_x64](https://github.com/chiaki-ng/chiaki-ng/actions/runs/42585189271/job/129053323385) a réussi au même SHA. Le script appelé, scripts/build-appimage.sh, compile et exécute build_appimage/test/chiaki-unit avant l’empaquetage. |
| Linux x86_64, compilation locale | Construits en Release sous Debian 13 dans un environnement de dépendances isolé, sans changement du code. GCC 14.2, Qt 6.8.2, libplacebo 7.349.0, libavcodec 61.19.101, SDL 2.32.4. Cibles chiaki et chiaki-unit liées. Le binaire graphique répond à --help avec le plugin Qt offscreen. Ce contrôle ne teste ni la fenêtre de streaming ni le GPU physique. |
| Tests locaux | CTest a passé sa suite unit. Une exécution directe suivante a obtenu 124/125, par expiration du délai de 5 s à test/takion.c:311 lors de l’attente du signal de déconnexion. Les cinq exécutions complètes suivantes ont chacune obtenu 125/125. Cause non établie. La répétition doit rester visible dans le suivi des régressions. |
| Session console | L’utilisateur confirme sur sa PS5 avec le client v1.10.1 une bonne image, un bon son et une DualSense fonctionnelle. Transport LAN/internet, OS du client, durée et effets avancés individuels non précisés. Le tag v1.10.1 pointe sur f30da0aaeb96fc0026cc03683153f682352e7d7c. La comparaison Git complète avec le SHA audité montre uniquement des changements de workflows, de documentation et de cible de déploiement macOS arm64. Les sources du client et les révisions des sous-modules sont identiques. La session du binaire produit localement reste à vérifier sur matériel. |

### Commandes de reproduction

Depuis le clone amont à la révision indiquée, avec Qt, FFmpeg et les autres dépendances de développement disponibles. Les commandes Linux correspondent aux cibles et options réellement utilisées, avec un chemin de build relatif au dépôt.

```bash
git submodule update --init --jobs 6 --depth 1 -- test/munit third-party
cmake -S . -B ../build-j0 -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build ../build-j0 -j4 --target chiaki-unit chiaki
ctest --test-dir ../build-j0 --output-on-failure
../build-j0/test/chiaki-unit
QT_QPA_PLATFORM=offscreen ../build-j0/gui/chiaki --help
```

Sous Windows, préparer MSYS2 et les dépendances avec le job x64 de .github/workflows/build-weekly.yaml. Les deux premières commandes ci-dessous reprennent sa configuration. Les deux dernières constituent le contrôle Windows supplémentaire à exécuter sur un runner du dérivé.

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCHIAKI_ENABLE_CLI=OFF
cmake --build build --config Release --clean-first --target chiaki
cmake --build build --config Release --target chiaki-unit
ctest --test-dir build -C Release --output-on-failure
```

Le document historique doc/platform-build.md cite Qt 5 et AppVeyor. Le CMake actuel de gui/ exige Qt 6. Les workflows de cette révision et les scripts qu’ils appellent donnent les recettes exécutées.

### Contrôle complémentaire de J0

Le ZIP portable x64 du commit audité a été téléchargé depuis la release amont. Vérifications locales réussies des CRC de l’archive, de l’en-tête PE x86-64 de chiaki.exe et de la présence du plugin Qt platforms/qwindows.dll. SHA-256 mesuré et identique à la valeur publiée par GitHub : `9017d97417003ff7de120fd656124981772b00fe07dd717a3fe5368486def7af`. Le paquet ne contient pas l’exécutable des tests.

La recette Windows MSYS2 manuelle dans `.github/workflows/build-msys2.yml` construit désormais chiaki et chiaki-unit, lance CTest avant le déploiement et conserve le rapport JUnit et le journal brut. L’exécution native sur le dépôt du dérivé reste en attente d’un runner Windows. Le code de test amont exclut explicitement le cas de déconnexion concerné sous Windows (`MUNIT_SKIP`).

Sous Linux, une nouvelle exécution de `ctest --test-dir ../build-j0 --output-on-failure --repeat until-fail:20` s’est arrêtée au troisième passage après deux succès. Même assertion à test/takion.c:311. Une piste à examiner en amont est la synchronisation de la demande d’arrêt dans chiaki_takion_send_buffer_fini (lib/src/takionsendbuffer.c) avant la jonction du thread. La cause du délai observé reste à confirmer. Aucun changement de libchiaki.

## Résultat de la compilation Windows du fork

La [CI Windows x64 du fork](https://github.com/Hirigor/HiriFPS/actions/runs/47227150468) a terminé avec succès sur `audit/j0`, au commit `bbec6a96023296278bd6d393641bdb8e4aaf76a2`. Le runner a compilé le client et chiaki-unit, exécuté CTest, puis produit le rapport windows-unit-results, le ZIP portable et l’installeur. Le résultat concerne les tests pris en charge sous Windows. Le cas intermittent de déconnexion sous Linux reste ouvert. Une nouvelle exécution locale de CTest sous Linux a réussi (1 suite sur 1, 0,41 s). L’essai matériel déjà rapporté concerne la distribution amont v1.10.1 ; un essai du paquet de ce fork sur la PS5 reste à consigner.

## Validation matérielle du paquet Windows J0

Essai du paquet du fork sur PS5 en LAN, confirmé par l’utilisateur : image et son corrects, commandes DualSense Edge fonctionnelles, fermeture et reconnexion réussies. Le parcours de référence Remote Play Windows/LAN est validé. L’intermittence du test Linux de déconnexion reste ouverte. La session d’endurance de deux heures et le parcours internet restent à mesurer.

### Diagnostic de déconnexion sous Linux

Le test isolé `/chiaki/takion/send_after_receive_error` a expiré au 18e lancement du binaire amont. Dans `chiaki_takion_send_buffer_fini`, le thread de fermeture écrit `should_stop` et signale la condition hors mutex, alors que le worker vérifie le prédicat sous mutex avant de se mettre en attente. Un signal peut ainsi être perdu. Un binaire expérimental a été relié avec une copie temporaire de cette fonction prenant le mutex avant l’écriture et le libérant après le signal, avant la jonction du thread. Sur le même hôte, 500/500 lancements isolés et 125/125 tests de la suite complète ont réussi avec cette modification. Ce résultat étaye la cause proposée sans prouver quelle séquence exacte a eu lieu lors du timeout. Le code distribué du fork conserve libchiaki amont.

## Clôture de J0

Le correctif autorisé de fermeture du thread est intégré au commit `63e2429f`. Le build `ed3b2193` a passé 500 exécutions isolées du test de déconnexion et 20 suites CTest consécutives sous Linux. Commandes après configuration :

```bash
cmake --build ../build-j0 --parallel 4 --target chiaki-unit chiaki
for i in {1..500}; do ../build-j0/test/chiaki-unit /chiaki/takion/send_after_receive_error || exit 1; done
ctest --test-dir ../build-j0 --repeat until-fail:20 --output-on-failure
```

La [CI Windows x64](https://github.com/Hirigor/HiriFPS/actions/runs/47229604706/attempts/2) a compilé le client, passé CTest et produit les deux paquets après une première tentative interrompue au téléchargement des dépendances MSYS2. L’essai réel PS5/LAN documenté ci-dessus portait sur le paquet précédent. Les essais internet et d’endurance restent à effectuer.
