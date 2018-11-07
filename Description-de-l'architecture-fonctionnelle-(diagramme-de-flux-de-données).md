# 2.Description de l'architecture fonctionnelle

## diagramme de flux de données:

![diagrammeflux](https://user-images.githubusercontent.com/33619296/46728285-c227c080-cc82-11e8-8d55-90807ac9839e.png)

### Collecte de données:

Le code barre sera récupéré via la camera du smartphone de l'utilisateur à l'aide de l'API zxing de google proposant un lecteur de code barre.

### Stockage des données:

Nous utiliserons la base de donnée fournie par OpenFoodFact , une grosse base de données concernant les produits d'alimentation mis en vente dans le commerce , pour recupérer les informations sur les produits à partir du code scanner.
 
### Traitements des données:

Les données seront classifiées à l'aide de l'algorithme decision forest proposé par Alglib qui prendra en entrée les différentes composantes nutritionnelles du produit pour reconnaître et donner en sortie la classification du produit c'est à dire s'il est plus ou moins bon ou mauvais. 

### Interface Utilisateur:

Une application Native Android qui affichera au résultat du scan les informations nutritionnelles du produit ainsi qu'une pastille de couleur indiquant la classification du produit (vert:bon/orange:moyen/rouge:mauvais).