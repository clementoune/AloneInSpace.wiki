## Contributions
<h3 id="Inès">Inès</h3>

<details>
  <summary>En savoir plus sur les contributions de Inès</summary>
  
  * **🧠 Apprentissages :**

    * Je connaissais déjà la programmation en C# mais j'ai pu apprendre à m'en servir pour l'adapter à Unity.
    * J'ai appris intégralement à me servir de Unity et j'ai pu me servir de tous les outils à ma disposition.
    * J'ai pu élaborer un système de niveau entre chaque scène pour rendre le jeu de plus en plus compliqué et intéressant.

  * **👥 Contributions au Projet :**

    * J’ai réalisé intégralement plusieurs scènes importantes du jeu : debut , decollage et fin.

    * **Scène de début :**
        * Création d’un portail avec des effets de particules permettant au joueur de se téléporter vers la scène de décollage.

    * **Scène de décollage :**
        * Mise en place du décor et de la fusée, ajout d’un effet de vignette pour fluidifier la transition, création d’effets sonores immersifs (décollage), déclenchement du lancement de la fusée après un compte à rebours, puis téléportation vers le Jour 1.

    * **Jour 1 :**
        * Intégration de toutes les missions, décors, sons et voix-off avec dialogues visibles.
        * Missions 1 et 2 : création d’un système de casque à saisir et reposer via un bouton (disponible a la béta).
        * Mission 3 : ajout d’un levier qui fait bouger le décor pour simuler l’avancée dans l’espace.
        * Ajout d’un lit qui permet de passer à la scène Jour 2.

    * **Jour 2 :**
        * Création d’une alarme avec clignotement rouge en début de scène, désactivable uniquement après la réussite des deux premières missions.
        * Intégration des modèles 3D et des effets spéciaux (fumée, électricité) des missions créées par Alexis Tirant.
        * Modification du code pour permettre la validation de l’alarme et la transition vers Jour 3.
        * Ajout d’un effet de vignette noir pour améliorer les transitions.

    * **Jour 3 :**
        * Création de la mission 1 avec des thermomètres à manipuler dans le cadre d’une énigme.
        * Réalisation des décors extérieurs (Mars) pour une sortie extravéhiculaire.
        * Ajout d’un bouton d’ouverture des portes de la fusée, activable uniquement si le joueur porte son casque, avec animation.

    * **Scène de fin :**
        * Mise en place d’un effet sonore et visuel de réveil avec voix-off.
        * Affichage d’un message "The End", suivi de la fermeture automatique du jeu.

    * **Bonus :**
        * Intégration d’une soundbox permettant aux joueurs les plus curieux de changer la musique dans le jeu.
</details>

---

<h3 id="Alexis">Alexis</h3>

<details>
  <summary>En savoir plus sur les contributions de Alexis</summary>
  
  * **📚 Apprentissages :**

    * Je connaissais déjà la programmation en C# mais j'ai du l'adapter à Unity.
    * J'ai compris comment les **scènes** fonctionnent ensemble et leurs utilités dans un jeu Unity.
    * J'ai découvert comment utiliser des outils spéciaux pour la **réalité virtuelle** (VR), comme le **XR Interaction Toolkit**, pour que les joueurs puissent toucher et utiliser les objets dans le jeu.
    * J'ai découvert Unity et ses fonctionnalités plus en profondeur.
    * Améliorer l'immersion du joueur via les sons, les lumières et les effets.

  * **💡 Contributions au Projet :**

    * J'ai mis en place le système qui dit aux joueurs quelles **missions** ils doivent réaliser à chaque étape du jeu. Ce script est relié à tous les éléments qui sont importants pour chaque mission. Par exemple, une mission demande de trouver un fusible et de le replacer, le script va vérifier si le joueur a bien replacé le fusible dans le boîtier. Et ceci pour chaque mission, j'ai donc interagi avec les éléments de missions qu'Inès avait mis en place pour pouvoir récupérer leurs états.
    * Je me suis occupé de ranger tous les **dossiers** et les **fichiers** du projet pour que tout soit bien organisé, et j'ai aussi organisé les objets directement dans les différentes scènes du jeu.
    * J'ai travaillé pour que le jeu ne fasse pas d'**erreurs** et pour que le joueur ne puisse pas faire des choses qui ne sont pas permises au mauvais moment (par exemple, cliquer sur le casque au premier jour avant d'avoir activé ses missions).

    * J'ai créé des **missions** pour les jours 1 et 2 du jeu.
        * Modifications des boutons d'interactions suite au retour d'utilisateurs qui indiquaient un manque de cohérence.

        * **Jour 1 :**
            * Modification du script d'état du casque pour pouvoir le retirer de sa tête via le "grab" plutôt que par un bouton.

        * **Jour 2 :**
            * Création du script pour la mission où l'utilisateur doit placer les fusibles dans la boîte quand l'utilisateur l'amène dedans. Ce script gère les effets spéciaux et les désactive quand l'utilisateur a placé tous les fusibles.
            * Création du script pour la mission où l'utilisateur doit "grab" le scotch et boucher les fuites de gaz. Ce script vérifie que l'utilisateur "grab" bien le scotch et pas un autre élément, et si c'est bien le scotch, cela rebouche la fuite et diminue la fumée présente.
</details>

---

<h3 id="clementine">Clémentine</h3>

<details>
  <summary>En savoir plus sur les contributions de Clémentine</summary>

  * ** Contributions au Projet :**
Prévu : 
* Création d'un HUD diégétique qui suit la main du joueur
* Permettre au joueur de faire des sorties extra-véhiculaires dans l'espace
</details>

---
<h3 id="Ilyes">Ilyes</h3>

<details>
  <summary>En savoir plus sur les contributions de Ilyes</summary>
  
  * **🧠 Apprentissages :**  
  Ce projet m’a permis de me familiariser avec Unity, un environnement que je ne connaissais pas avant. J’ai appris à utiliser le moteur physique de Unity, à manipuler des objets dans un environnement 3D, et à travailler avec les interactions en réalité virtuelle grâce au XR Interaction Toolkit. J’ai également approfondi mes connaissances en programmation orientée objet avec C#, notamment en structurant des scripts plus complexes et interactifs pour le gameplay.

  * **🚀 Contributions au Projet : (en cours de développement)**  
Pour le **jour 3** du jeu, j’ai développé une mission où le joueur doit défendre le vaisseau contre des astéroïdes.  
  J’ai mis en place un système de génération (spawn) aléatoire d’astéroïdes qui apparaissent à différents moments et dans différentes positions devant le vaisseau.  
  Je vais ensuite créé un pistolet fonctionnel que le joueur peut attraper et utiliser pour tirer sur les astéroïdes afin de les détruire.  
  Le système prend en compte les collisions, la trajectoire des projectiles et la disparition des astéroïdes touchés, tout en ajoutant une dimension dynamique et immersive au gameplay.
</details>