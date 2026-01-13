.1. Gestion des Coordonnées Géométriques (Point.java & TestPoint.java)
           Démarche de conceptionL'objectif était de modéliser un objet mathématique simple (le point) pour manipuler des données dans un plan 2D.
           Encapsulation : Utilisation de variables double x, y pour la précision des coordonnées.
           Constructeurs multiples : Mise en place de la surcharge pour permettre de créer un point à l'origine $(0,0)$, avec des coordonnées spécifiques, ou par copie d'un point existant.
           Logique métier : Implémentation de la translation (deplacer) et du calcul de distance euclidienne via la classe Math.
           Exécution complèteInstanciation de p1 à $(3,1)$ et p2 à $(0,0)$.Copie de p1 vers p3.
           Calcul de la distance entre p1 et p2 ($\sqrt{3^2 + 1^2} \approx 3.16$).
           Déplacement de p3 et affichage final des coordonnées

  
 .2. Distinction Instance vs Classe (TestDivision.java)
          Démarche de conceptionCe module démontre la gestion de la mémoire et la portée des méthodes en Java.
          Méthode de classe (static) : Utilisée pour des utilitaires ne nécessitant pas d'état interne.
          Méthode d'instance : Utilisée pour des opérations liées à un objet spécifique.
          Exécution complèteAppel de diviser_classe(10, 2) sans créer d'objet : Résultat 5.0.Instanciation de l'objet d, puis appel de diviser_instance(10, 2) : Résultat 5.0.

   
.3. Système de Gestion Automobile (Voiture.java & TestVoiture.java)
          Démarche de conceptionMise en pratique de l'héritage pour spécialiser des comportements.Classe Mère (Voiture) : Centralise les attributs communs (puissance, vitesse, état du moteur).
          Spécialisation : Création de VoitureElectrique (avec chargeur) et VoitureCarburant (avec type d'essence).
          Redéfinition (@Override) : La méthode afficher() est enrichie dans les classes filles pour inclure leurs attributs spécifiques tout en utilisant super.
          afficher() pour conserver la base.Exécution complèteCréation d'une voiture électrique "Type2" et d'une voiture essence.
          Appel de demarrer() et accelerer(20.5) sur l'électrique.Affichage console regroupant les caractéristiques communes et spécifiques.
    
 .4. Hiérarchie Animale et Polymorphisme (Animal.java)
           Démarche de conceptionC'est le projet le plus complexe, illustrant le polymorphisme dynamique.
           Structure : Un arbre d'héritage allant de la classe générale Animal jusqu'à des spécialisations poussées comme PangolinALongueQueue.
           Méthodes polymorphes : La méthode crier() change de comportement selon le type réel de l'objet, même si l'objet est stocké dans un tableau de type Animal[]. 
           Exécution complèteCréation d'une liste comprenant un Pangolin, un Canard, un Prof et un Pangolin à longue queue.
           Boucle sur le tableau : chaque objet exécute son propre cri (ex: "Coin coin !" pour le canard, "Blah blah !" pour le prof).
           Modification dynamique : Changement du nom du canard de "Donald" à "Daffy" via un setter.
