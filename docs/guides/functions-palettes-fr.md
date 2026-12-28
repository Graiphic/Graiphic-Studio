# Créer et distribuer une palette de fonctions

[English guide](functions-palettes.md)

Une palette personnelle donne accès aux FROG sur ton poste. Pour la partager, prépare tes fonctions dans une bibliothèque Studio (`.frlib`) et construis un paquet versionné (`.frp`). Le destinataire installe ce paquet avec la commande dédiée du Hub ou le gestionnaire **Bibliothèques locales** de Studio, selon sa version. Il retrouve ensuite les fonctions dans le diagramme. Ton dossier de développement peut ensuite être hors ligne.

Ce tutoriel crée une palette **Calculs**. Le client voit **Somme** et **Difference**. Somme appelle aussi **Init**, qui reste privé. Deux téléchargements permettent de suivre le parcours de ton choix.

- <a href="../../assets/examples/projects/Calculs-author-1.0.zip" download>Bibliothèque modifiable pour l’auteur</a>. Extrais-la dans un dossier de travail et ouvre **Functions.frlib**. Les trois FROG, l’icône, la palette et la licence de l’exemple sont inclus. Pour modifier cette palette déjà préparée, ouvre **Propriétés de la bibliothèque → Palettes** et édite la palette existante.
- <a href="../../assets/examples/projects/Calculs-Studio-384.zip" download>Deux paquets et un programme pour le client</a>. Extrais-les dans un autre dossier. Tu peux commencer directement à l’étape 5.

## 1. Partir de ses FROG

Pour construire l’exemple toi-même, enregistre trois FROG dans un même dossier. Chacun possède deux entrées numériques DBL **x** et **y** et une sortie DBL sur son connecteur. Dans **Init.frog**, relie x et y à une addition et renvoie la somme. Dans **Public Addition.frog**, appelle Init avec les deux entrées et renvoie son résultat. Dans **Subtract.frog**, renvoie x moins y. Teste les deux fonctions publiques avec 7 et 5 avant de préparer la palette. Tu peux aussi partir de tes propres fonctions.

**Depuis une palette personnelle.** Ouvre **Fonctions** sur le diagramme. Pour créer une palette, fais un clic droit dans une zone libre à la racine et choisis **Nouvelle sous-palette…**. Le mode manuel accepte des FROG de différents dossiers. Le mode lié suit les fichiers directement dans le dossier choisi. Une fois la sous-palette remplie, fais un clic droit sur celle-ci, choisis **Préparer pour distribution…**, puis crée une bibliothèque ou sélectionne ton fichier `.frlib` existant.

![La fenêtre Préparer pour distribution affiche le nom de la sous-palette et le choix de bibliothèque](../../assets/screenshots/functions-palettes/prepare.png)

**Depuis un dossier.** Dans l’explorateur de projet, ouvre **Propriétés de la bibliothèque → Palettes → Depuis un dossier…**. Choisis un dossier sur le même lecteur que la bibliothèque. **Inclure les sous-dossiers** détermine quels FROG sont recherchés. **Conserver l’arborescence** reproduit leurs dossiers dans la palette. Tu peux donc rechercher dans toute une arborescence et présenter les fonctions sur un seul niveau.

## 2. Sélectionner les fonctions publiques

Dans **Fonctions à distribuer**, coche les fonctions à proposer au client. Pour l’exemple, coche **Public Addition.frog** et **Subtract.frog**, puis laisse **Init.frog** décoché. Comme Somme l’appelle, Init fait partie de la bibliothèque avec un accès privé. Un fichier décoché, inutilisé et extérieur à la bibliothèque peut rester hors du paquet. Si un appel vise un voisin absent de la sélection initiale, active la recherche des FROG appelés dans le même dossier.

![Deux des trois FROG sont cochés, Init reste privé](../../assets/screenshots/functions-palettes/choose-functions.png)

Dans **Membres**, vérifie l’accès effectif. La sauvegarde de la bibliothèque enregistre l’appartenance dans les FROG sources. Travaille sur une copie pour ce premier essai. Dans un paquet **Source**, le fichier d’un membre privé fait partie des sources remises au client.

## 3. Organiser la palette

Nomme la palette **Calculs**. Renomme les deux tuiles **Somme** et **Difference**. Tu peux ajouter un dossier, déplacer une tuile vers ce dossier ou la faire monter et descendre dans la liste. **Choisir une icône…** permet d’utiliser un SVG situé dans le dossier du descripteur de palette ou dans un sous-dossier. **Aperçu…** montre l’ordre, les noms et les icônes que verra le client.

![L’aperçu affiche Somme et Difference avec leurs deux icônes](../../assets/screenshots/functions-palettes/preview.png)

Confirme l’éditeur et enregistre la bibliothèque. Retirer une tuile agit sur la présentation. Pour changer le droit d’appel d’une fonction, modifie son accès dans **Membres**. Sur le diagramme, le nœud d’appel garde l’icône du FROG.

## 4. Construire le paquet

1. Dans l’onglet général des propriétés, règle la version de bibliothèque, par exemple **1.0.0**. Choisis **Créer le paquet…**.
2. Saisis ton identifiant d’éditeur, l’expression de licence applicable et le fichier de licence correspondant. Pour cet exemple, choisis le mode **Source** et un nouveau fichier **Calculs-1.0.0.frp** dans un dossier existant.
3. Dans **Aperçu du paquet**, compare la palette du destinataire et la liste des fichiers. Les deux tuiles sont publiques et **Init.frog** doit aussi figurer parmi les fichiers. Vérifie les dépendances externes, notamment les DLL éventuellement requises.
4. Lance la construction. Dans **Paquet prêt à partager**, choisis **Essayer ce paquet**. Studio installe le `.frp` dans un profil temporaire et ouvre **Bibliothèques locales** dans une seconde instance. Pour **Calculs 1.0.0**, tu dois voir **Somme** et **Difference**. **Init** reste privé. Le catalogue habituel de l’auteur garde son contenu.
5. Pour le partager, transmets le `.frp` indiqué dans la fenêtre et les éventuelles dépendances externes. La section suivante décrit l’installation dans le profil du destinataire.

## 5. Installer et câbler chez le client

Extrais le <a href="../../assets/examples/projects/Calculs-Studio-384.zip" download>ZIP du destinataire</a>. Conserve les deux paquets `.frp` tels quels. Commence par **Calculs-1.0.0.frp**, la version utilisée par **Consommateur.frog**.

### Depuis Graiphic Hub

Avec Studio **0.0.12.390**, la commande d’installation des bibliothèques locales est disponible dans les versions **0.3.0.47 et 0.3.0.48** du Hub. Télécharge Calculs séparément et extrais le ZIP en laissant les fichiers `.frp` intacts.

**Si la commande est absente**, enregistre ton travail, puis ferme Studio et ses outils. Ouvre Graiphic Hub depuis le menu Démarrer. Sur une installation connectée, conserve les modules sélectionnés et vérifie la version proposée pour le Hub avant de cliquer sur **Apply**. Depuis la **0.3.0.42**, accepte d’abord la **0.3.0.44** et rouvre le Hub. Si le catalogue propose la **0.3.0.48**, tu peux y passer depuis la **0.3.0.44**, la **0.3.0.45** ou la **0.3.0.47**. Rouvre Studio pour installer la bibliothèque.

1. Depuis le diagramme, ouvre **Outils → Graiphic Hub…** (**Tools → Graiphic Hub...** en anglais).
2. À côté de **Choose kit…**, clique sur **Installer une bibliothèque locale…**. Au clavier, appuie sur **Tab** depuis **Choose kit…** pour atteindre ce bouton. Avec le filtre **Bibliothèque Graiphic (\*.frp)**, sélectionne **Calculs-1.0.0.frp** et clique sur **Ouvrir**.
3. Dans **Installer la bibliothèque locale**, vérifie le nom **Calculs**, la version **1.0.0** et l’empreinte SHA-256 du fichier. **Non** est présélectionné. Si tu reconnais la provenance du paquet, clique sur **Oui**.
4. Attends **Bibliothèque locale installée** puis clique sur **OK**. La bibliothèque est maintenant disponible hors ligne pour cet utilisateur Windows. Clique sur **Close** en bas du Hub. Laisse Studio ouvert. Dans le même diagramme, rouvre **Fonctions → Calculs**. **Somme** et **Difference** apparaissent dès la réouverture de la palette.

**Choose kit…** demande le dossier d’un kit contenant `Catalogue.cms` et `objects`. **Function libraries** filtre le catalogue. **Outils → Installer un widget local...** accepte les widgets `.wfrog`. Ces trois commandes ne permettent pas d’ouvrir un fichier `.frp`.

### Si Studio affiche directement Bibliothèques locales…

Choisis **Outils → Bibliothèques locales… → Installer un paquet FROG…** et sélectionne **Calculs-1.0.0.frp**. La capture suivante montre ce gestionnaire intégré.

![Le catalogue installé contient les deux fonctions et la version 1.0.0](../../assets/screenshots/functions-palettes/installed.png)

### Poser les deux fonctions et exécuter le programme

1. Sur un diagramme vierge, fais un clic droit et ouvre **Fonctions → Calculs**. Choisis **Somme** et pose l’appel. Recommence avec **Difference**. Ces deux tuiles sont publiques. **Init** est inclus dans la bibliothèque pour que Somme puisse l’appeler, et reste invisible dans la palette.
2. Ouvre le programme déjà câblé **Consommateur.frog** du dossier extrait. Sur la face avant, saisis **x = 7** et **y = 5**. Clique sur **Exécuter** (**Run**). Vérifie **Calcul A (+) = 12** pour Somme et **Calcul B (-) = 2** pour Difference.
3. Ferme Studio. Si tu as seulement ressaisi les valeurs de l’exemple et que Studio propose d’enregistrer, choisis **Don't Save** pour conserver le fichier original. Rouvre **Consommateur.frog** et relance le calcul. Tu dois retrouver **12** et **2** sans réinstaller Calculs.

Sur la version Windows 11 testée, **Somme** montre un **+** dans la palette, puis l’icône générique de Studio sur le diagramme. Les deux appels du diagramme vierge doivent être câblés avant exécution. Le consommateur fourni est déjà prêt à lancer.

Pour refaire le câblage toi-même, ajoute au diagramme de l’étape 1 deux commandes numériques DBL et deux indicateurs DBL. Relie **x** à l’entrée x des deux appels et **y** à leurs entrées y. Relie la sortie de chaque appel à son propre indicateur. Tu obtiens six connexions. Enregistre ton FROG séparément.

![Les six connexions entre les commandes, les appels et les indicateurs](../../assets/screenshots/functions-palettes/wired.png)

![Après réouverture, les entrées 7 et 5 produisent 12 et 2](../../assets/screenshots/functions-palettes/run.png)

## 6. Publier une version suivante

Côté auteur, rouvre la même bibliothèque. Passe à **1.1.0**, renomme la tuile **Somme** en **Addition**, puis déplace-la dans un dossier **Operations**. Conserve le membre d’origine et son connecteur. Contrôle l’aperçu et construis le paquet avec le même identifiant d’éditeur. La palette personnelle liée peut continuer à suivre tes fichiers, tandis que le client reçoit les changements lorsqu’il installe la nouvelle version.

Côté client, installe **Calculs-1.1.0.frp** en conservant la **1.0.0**. Dans un nouveau diagramme, pose **Calculs 1.1.0 → Operations → Addition**. Rouvre ensuite le consommateur de la 1.0. Ses références visent toujours la version installée à l’origine. Ses six connexions restent intactes et Run doit encore donner **12** et **2**.

![La tuile Addition dans Operations pour la version 1.1.0](../../assets/screenshots/functions-palettes/updated.png)

## Si une commande ou une tuile manque

| Ce que tu vois | Ce qu’il faut vérifier |
| --- | --- |
| La commande de distribution manque | Fais le clic droit sur la sous-palette personnelle remplie. La racine de Fonctions sert à créer cette sous-palette. Vérifie aussi la version installée. |
| Un appel reste introuvable pendant la préparation | Rétablis le fichier appelé, corrige la référence ou déclare sa dépendance. Pour un voisin, vérifie l’option d’inclusion des auxiliaires. |
| Une tuile manque chez le client | Compare la version installée, l’arbre enregistré, l’aperçu auteur et l’accès effectif du membre. |
| **Essayer ce paquet** signale un chemin trop long pour Run | La construction a réussi. Le message indique le chemin qui bloque dans la copie d’essai. Raccourcis les noms ou les sous-dossiers de la bibliothèque, ou relance Studio avec un dossier temporaire Windows plus court pour cette session, puis réessaie. Le même paquet **Calculs** a été accepté avec un chemin temporaire plus court. |
| Un ancien diagramme ne retrouve plus son appel | Vérifie la version exacte du paquet qu’il utilisait et réinstalle-la avec ses dépendances. |

Captures du parcours avec le gestionnaire intégré, réalisées dans **Studio Windows 0.0.12.390 signé**, avec deux profils sur un même poste et le dossier auteur hors ligne pendant l’installation. Les trois Run ont donné 12 et 2, y compris après réouverture et installation de la 1.1 aux côtés de la 1.0. Les deux paquets à télécharger et le consommateur ont été créés dans **0.0.12.384**.
