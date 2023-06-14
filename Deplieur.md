Deplieur est un outil d'édition graphique de gabarit de dépliage d'un fichier 3d.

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

![deplieur-doc-menuFichier1](https://github.com/gilboonet/Deplieur-CPP/assets/22082873/99642dec-270c-45fb-b039-d2e4e8c2a9bd)

# Fichier -> Nouveau
- Pour créer un gabarit il faut ouvrir le menu **Fichier** et choisir l'option **Nouveau**
- Le format de fichier accepté est **.obj**.
- Les dimensions utilisées sont : 1 unité du fichier OBJ = 1 mm.
- Le fichier sera déplié d'une seule traite s'il ne comporte pas d'informations de matériaux, sinon chaque zone comprenant des facettes contiguës d'un même matériau sera déplié séparément.

# Fichier -> Sauver
- Une fois un gabarit créé, il est possible de le sauvegarder (menu **Fichier**, option **Sauver**).
- Le format de fichier à utiliser est **.dat**.

# Fichier -> Ouvrir
- Un fichier .dat peut être ouvert (menu **Fichier**, option **Ouvrir**)
- Le gabarit est alors chargé, prêt à être édité.
- Attention les paramètres ne sont pas tous sauvegardés (pour le moment) donc il faudra les sélectionner à nouveau selon ce que l'on veut obtenir.

# Fichier -> Exporter
- Le gabarit peut être exporté dans un fichier .svg (menu **Fichier**, option **Exporter**).
- Cet export est prévu pour stocker les données d'usinage du gabarit qu'une machine de découpe pourra exploiter.
- Pour chaque pièce il comporte un chemin par type d'action, chacun d'eux ayant sa propre couleur : 
  - rouge pour le chemin de découpe
  - vert pour le chemin de pli vallée
  - marron pour le chemin de pli montagne
  - noir pour les numéros d'arête
  - bleu pour les numéros de pièce
- Lors d'un import dans le logiciel Design Space des machines Cricut, il faudra se servir de la couleur (visible en découpe de base) pour savoir comment paramétrer chaque chemin, et il faudra penser à grouper les chemins par page. Il est malheureusement impossible à l'heure actuelle d'injecter ces informations de telle façon qu'un design Cricut soit pré-paramétré.

![deplieur-doc-menuAffichage1](https://github.com/gilboonet/Deplieur-CPP/assets/22082873/27d1521f-5f16-4b6c-8a65-6dc9bcb97a35)
# Affichage
- Le menu Affichage permet de modifier l'affichage en changeant le niveau de zoom, commandes aussi disponible au clavier : 
  - Zoom Avant : CTRL + 
  - Zoom Normal : CTRL 0
  - Zoom Arrière : CTRL -



