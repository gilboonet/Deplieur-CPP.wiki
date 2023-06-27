Deplieur est un outil d'édition graphique de gabarit de dépliage d'un fichier 3d.

- Il est disponible en version à installer pour Linux ou Windows (voir [releases](https://github.com/gilboonet/Deplieur-CPP/releases))
- et aussi directement sur navigateur avec la [Version Web Assembly](https://gilboonet.github.io/deplieur/UI1.html)
- quelques exemples de volumes sont disponibles [ici](https://github.com/gilboonet/Deplieur-CPP/tree/main/volumes).

# Fonctions
- le **dépliage automatique** d'un modèle
- l'**édition graphique** du dépliage
- l'**export au format SVG** du gabarit de dépliage (chemins adaptés aux machines de découpe).

# Détail de l'édition graphique
- répartition logique du gabarit en **pages**
- **déplacement**/**rotation** des pièces
- **scission**/**collage** de pièces entre elles par sélection d'une arête commune
- **basculement** d'une **languette** en cliquant sur le n° d'arête lié.
- **zoom** pour visionner l'ensemble du gabarit ou le détail d'une pièce

# Menu Fichier
![deplieur-doc-menuFichier1](https://github.com/gilboonet/Deplieur-CPP/assets/22082873/99642dec-270c-45fb-b039-d2e4e8c2a9bd)

## Fichier / Nouveau
- Permet de créer un gabarit à partir d'un fichier 3d.
- Le format de fichier accepté est **.obj**.
- Le volume doit avoir été triangulé (lors de l'export en .obj depuis Wings3d, choisir **Mosaïque : triangulation**)
- Les dimensions utilisées sont : 1 unité du fichier OBJ = 1 mm.
- Le fichier sera déplié d'une seule traite s'il ne comporte pas d'informations de matériaux, sinon chaque zone comprenant des facettes contiguës d'un même matériau sera déplié séparément.

## Fichier / Sauver
- Une fois un gabarit créé, il est possible de le sauvegarder (menu **Fichier**, option **Sauver**).
- Le format de fichier à utiliser est **.dat**.

## Fichier / Ouvrir
- Un fichier .dat peut être ouvert (menu **Fichier**, option **Ouvrir**)
- Le gabarit est alors chargé, prêt à être édité.
- :warning: les paramètres ne sont pas tous sauvegardés (pour le moment) donc il faudra les sélectionner à nouveau selon ce que l'on veut obtenir.

## Fichier / Exporter
- Le gabarit peut être exporté dans un fichier .svg (menu **Fichier**, option **Exporter**).
- Cet export est prévu pour stocker les données d'usinage du gabarit qu'une machine de découpe pourra exploiter.
- Pour chaque pièce il comporte un chemin par type d'action, chacun d'eux ayant sa propre couleur : 
  - rouge pour le chemin de découpe
  - vert pour le chemin de pli vallée
  - marron pour le chemin de pli montagne
  - noir pour les numéros d'arête
  - bleu pour les numéros de pièce
- Lors d'un import dans le logiciel Design Space des machines Cricut, il faudra se servir de la couleur (visible en découpe de base) pour savoir comment paramétrer chaque chemin, et il faudra penser à grouper les chemins par page. Il est malheureusement impossible à l'heure actuelle d'injecter ces informations de telle façon qu'un design Cricut soit pré-paramétré.

## Fichier / Quitter
- L'option **Quitter** du menu **Fichier** ferme le Deplieur.

# Affichage
![deplieur-doc-menuAffichage1](https://github.com/gilboonet/Deplieur-CPP/assets/22082873/27d1521f-5f16-4b6c-8a65-6dc9bcb97a35)
- Le menu **Affichage** permet de modifier l'affichage en changeant le niveau de zoom, commandes aussi disponible au clavier : 
  - Zoom Avant : + 
  - Zoom Normal : 0
  - Zoom Arrière : -

# Gabarit
![deplieur-doc-menuGabarit1](https://github.com/gilboonet/Deplieur-CPP/assets/22082873/ca412031-5644-4595-8b24-48648651d19d)
- Le menu Gabarit permet de paramétrer le gabarit : changer son format de page, sa numérotation et le format des languettes.

## Gabarit / Format de page
![deplieur-doc-menuGabaritFormatPage1](https://github.com/gilboonet/Deplieur-CPP/assets/22082873/3f0155ba-ed86-4d6c-bc56-ec49e0054d9c)
- Permet de modifier le découpage logique du gabarit.
- :warning: C'est uniquement un guide, cependant il influe sur l'export qui suit son découpage, et regroupera dans le même chemin les pièces placées sur une même page.

## Gabarit / Optimiser numéros
Cette option recalcule la numérotation des arêtes qui a pu être perturbée par de nombreuses manipulations.

## Gabarit / Mode Languettes
![deplieur-doc-menuGabaritFormatLanguettes1](https://github.com/gilboonet/Deplieur-CPP/assets/22082873/eeb51757-8d62-4677-bcd4-0ab64a70edef)
- Les trois modes de languettes sont : 
  - Aucune (mode par défaut, utile pour le cartonnage, les matériaux épais)
  - 1 languette / paire d'arêtes (utile pour la papercraft, bascule la languette en cliquant sur le n° d'arête)
  - Toutes (utile pour le tissu)

 ## Gabarit / Hauteur Languettes
![deplieur-doc-menuGabaritHauteurLanguette1](https://github.com/gilboonet/Deplieur-CPP/assets/22082873/96c384f8-141f-4007-b59c-c62dfcfbba6b)
Cette option permet de modifier la hauteur des languettes.

# Pièce
![deplieur-doc-menuPiece1](https://github.com/gilboonet/Deplieur-CPP/assets/22082873/50675b4a-3f1a-4bfa-9cf4-15ef9d020cb9)
- Le menu Pièce permet de déplacer et tourner la pièce courante, chacune de ses options possède un raccourci clavier : 
  - Monter : CTRL + :arrow_up: 
  - Droite : CTRL + :arrow_right:
  - Gauche : CTRL + :arrow_left: 
  - Bas    : CTRL + :arrow_down: 

  - Tourner  5° Droite : '*'
  - Tourner 15° Droite : ALT + '*'
  - Tourner  1° Droite : CTRL + '*'

  - Tourner  5° Gauche : '/'
  - Tourner  1° Gauche : CTRL + '/'
  - Tourner  1° Gauche : ALT + '/'

# Aide
- Le Wiki du Deplieur (ce document) est ouvert dans le navigateur par défaut en cliquant sur "Wiki".
- "Videos" ouvre une liste de lecture YouTube dans laquelle je mets les vidéos sur du Deplieur.

# Edition Graphique
- L'édition graphique se fait à la souris et/ou au clavier

## Déplacer ou Tourner une pièce
![deplieur-doc-editSelectionDeplacer](https://github.com/gilboonet/Deplieur-CPP/assets/22082873/66445cc0-6d92-4046-8bae-eca730d55acd)
- Pour déplacer ou tourner une pièce il faut d'abord la sélectionner en cliquant sur son n° (qui est au centre de la pièce et en bleu).
- Pour être certain de ne sélectionner qu'une pièce il faut relâcher le bouton de la souris puis appuyer à nouveau.
- Pour déplacer la pièce sélectionnée, il suffit de faire glisser la souris en maintenant le clic, puis le relâcher.
- Il est aussi possible de déplacer la pièce sélectionnée au clavier (CTRL + :arrow_left: ou :arrow_down: ou :arrow_up: ou :arrow_right: ).
- Pour tourner la pièce sélectionnée il faut utiliser le raccourci clavier correspondant : 
  - / pour tourner vers la gauche ou * pour tourner vers la droite
  - par défaut la rotation est de 5°
  - combiner avec ALT pour une rotation à 15°
  - combiner avec CTRL pour une rotation à 1°

## Déplacer deux pièces
- Il est possible de sélectionner 2 pièces qui seront déplacées ensemble. Il faut d'abord sélectionner la première pièce, puis cliquer sur la deuxième et déplacer la souris en maintenant le bouton appuyé.

## Déplacer plus de deux pièces
- il est possible de sélectionner plusieurs pièces en sélectionnant les pièces une par une tout en gardant la touche CTRL appuyée, puis déplacer la souris en maintenant le bouton appuyé.

## Manipuler une pièce à partir d'une arête
![deplieur-doc-editHoverArete](https://github.com/gilboonet/Deplieur-CPP/assets/22082873/0e9e07b3-a1b4-43c9-b961-cd912d3c1594)
- En plaçant le curseur de la souris sur une arête, celle-ci est mise en évidence (jaune).
- Si l'arête est extérieure, une ligne (verte) est tracée jusqu'à son arête liée.
- Un clic sur une arête extérieure va tenter de joindre les pièces correspondantes.
- Cependant il ne se passera rien si les deux arêtes font déjà partie de la même pièce, il faudra avant les scinder.
- Un clic sur une arête intérieure va scinder la pièce à partir de cette arête.

# Wings 3d pour préparer le modèle 3d à son dépliage
- J'utilise Wings3d qui est un logiciel de modélisation 3d simple d'utilisation.
- Il est utile d'abord pour mettre le modèle 3d à l'échelle dont j'ai besoin, puis pour répartir le modèle en pièces par coloriage de facettes.

## Détermination des dimensions du modèle 3d
- Créer une boite englobante (menu Tools/Boite englobante/Boite englobante, OK)
- Passer en mode de sélection par corps
- Sélectionner le volume
- Mettre à l'échelle la boite englobante à la sélection (menu Tools/Boite englobante/menu éponyme)
- Visualiser les dimensions (menu Tools, Boite englobante, Boite englobante)

## Changement d'échelle du modèle 3d
- Sélectionner le volume
- Accéder à la boite englobante et changer une valeur (par exemple Y = 200 pour hauteur 20 cm)
- Répercuter le changement (menu Tools, Boite englobante, mettre à l'échelle... proportionnellement, choisir Y)


## Répartition du modèle en pièces
- Une pièce est un ensemble de facettes contiguës de la même couleur
- Passer en mode de sélection par facette
- Ouvrir la fenêtre Palette
- Sélectionner des facettes, cliquer sur une couleur
- Continuer jusqu'à avoir autant de pièces que nécessaire.

- Malheureusement le format .obj ne prend pas en compte les couleurs de facette, mais uniquement leurs matériaux, il faut donc convertir ces couleurs en matériaux, ce qui se fait ainsi : 
  - Passer en mode de sélection par corps
  - Sélectionner le volume
  - Faire clic droit, propriétés de sommet, couleurs en matériaux
  - exporter au format .obj en cochant l'option pour avoir 1 groupe par matériau.