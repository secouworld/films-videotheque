# Tutoriel : organiser une vidéothèque locale avec Jellyfin

Jellyfin est un serveur multimédia libre. Ce guide configure une bibliothèque
locale pour des vidéos que vous avez créées ou que vous êtes autorisé à
stocker et lire. Aucun film, sous-titre, flux ou fichier média n’est fourni ou
téléchargé par ce dépôt.

**Coût :** le serveur Jellyfin est gratuit; cet exemple ne requiert ni
abonnement Jellyfin ni service hébergé. Un ordinateur et un espace de stockage
restent nécessaires.
**Vérification des liens et licence :** 2026-12-18.

## 1. Installer le serveur sous Windows

1. Ouvrir la [page officielle des téléchargements serveur](https://jellyfin.org/downloads/server/).
2. Choisir la version **Stable**, puis Windows, et télécharger l’installateur
   depuis le site officiel.
3. Exécuter l’installateur. La
   [documentation Windows](https://jellyfin.org/docs/general/installation/windows/)
   indique que le serveur démarre après l’installation.
4. Sur le même ordinateur, ouvrir `http://localhost:8096`; pour un autre
   appareil du réseau local, utiliser l’adresse IP locale de l’ordinateur
   serveur suivie de `:8096`.
5. Suivre l’assistant de première configuration. Choisir un mot de passe
   unique pour l’administrateur et ne pas réutiliser un secret utilisé ailleurs.

Ne pas exposer le port ou l’interface d’administration à Internet pour cet
exercice. Les autres systèmes ont leurs propres étapes; utiliser les liens
Linux, macOS ou Docker depuis la page officielle plutôt que de transposer les
commandes Windows.

## 2. Ranger les fichiers

1. Créer un dossier pour les médias autorisés, par exemple `Videos`.
2. Placer chaque film dans son propre sous-dossier. Exemple de nommage avec
   des champs fictifs :

   ```text
   Videos/
   └── Titre fictif (année)/
       └── Titre fictif (année).mp4
   ```

3. Éviter les caractères que la documentation Jellyfin signale comme sources
   de problèmes dans les noms de fichier : `< > : " / \ | ? *`.
4. Garder les documents attestant la provenance et les droits en dehors du
   dossier que le serveur indexe.

Le guide officiel des
[noms et dossiers de films](https://jellyfin.org/docs/general/server/media/movies/)
explique le format `Titre (année)` et la correspondance entre nom du dossier
et fichier vidéo.

## 3. Ajouter la bibliothèque

1. Dans l’interface Web, ouvrir **Admin > Dashboard**.
2. Aller dans **Server > Libraries**, puis choisir **Add Media Library**.
3. Sélectionner le type **Movies** et indiquer le dossier créé à l’étape 2.
4. Enregistrer et attendre la fin de l’analyse.
5. Ouvrir la bibliothèque et vérifier que chaque titre et chaque jaquette
   correspondent bien au fichier voulu.

Jellyfin recommande des bibliothèques séparées par type plutôt qu’une
bibliothèque « Mixed », car la reconnaissance des métadonnées y est moins
fiable. Les métadonnées peuvent venir de fournisseurs externes; vérifier leurs
conditions et les réglages de confidentialité si cela importe.

## 4. Tester la lecture et limiter les droits

1. Lire un fichier autorisé depuis le navigateur de l’ordinateur serveur.
2. Si une autre personne du foyer doit y accéder, créer un compte local
   distinct plutôt que partager le compte administrateur.
3. Laisser désactivée la permission de supprimer des médias sauf nécessité :
   Jellyfin précise que cette option peut également supprimer le fichier du
   système de fichiers.
4. Confirmer que le visionnage fonctionne depuis le réseau local; arrêter là
   plutôt que d’ouvrir des ports Internet.

La documentation sur les
[utilisateurs](https://jellyfin.org/docs/general/server/users/) indique que
les comptes sont locaux; les connexions ne transmettent pas les informations
de compte à un serveur distant. Cela ne couvre pas les éventuelles requêtes
faites par des fournisseurs de métadonnées.

## 5. Contrôle avant partage

- [ ] Tous les fichiers ont une provenance et des droits de stockage/lecture
  vérifiés.
- [ ] Les dossiers et noms correspondent aux fichiers.
- [ ] Les médias personnels sont hors du dossier GitHub public.
- [ ] L’administrateur utilise un mot de passe unique.
- [ ] Les comptes inutiles n’ont pas l’autorisation d’administrer ou de
  supprimer des fichiers.
- [ ] Le serveur est réservé au réseau local pour cette configuration.

## Sources vérifiées

- [Téléchargements officiels Jellyfin](https://jellyfin.org/downloads/server/) — version stable et choix de plateforme, vérifiés le 2026-12-18.
- [Installation Windows](https://jellyfin.org/docs/general/installation/windows/) — lancement et adresse locale, vérifiés le 2026-12-18.
- [Bibliothèques](https://jellyfin.org/docs/general/server/libraries/) — ajout d’une bibliothèque, vérifié le 2026-12-18.
- [Nommage des films](https://jellyfin.org/docs/general/server/media/movies/) — règles de fichiers et dossiers, vérifiées le 2026-12-18.
- [Comptes utilisateurs](https://jellyfin.org/docs/general/server/users/) — droits et portée locale des comptes, vérifiés le 2026-12-18.
- [Dépôt Jellyfin](https://github.com/jellyfin/jellyfin) — code sous GPL-2.0, contrôlé le 2026-12-18.
