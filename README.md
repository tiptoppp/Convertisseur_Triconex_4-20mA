# **Convertisseur Points Triconex ↔ 4-20 mA**

Outil pour les automates de sécurité **Triconex (CX et HD)**. Il convertit un nombre de points en courant 4-20 mA, et inversement.

Il permet par exemple de vérifier la valeur d'une entrée lue dans TriStation, ou de trouver le nombre de points attendu pour un courant donné.

## Aperçu

![Aperçu de l'interface](https://i.ibb.co/zh5hRgjZ/preview.png)

## Fonctionnement

La conversion est linéaire entre 4 mA et 20 mA :

| Carte | 4 mA | 20 mA |
|-------|-----:|------:|
| Triconex CX | 11397 pts | 56986 pts |
| Triconex HD | 819 pts | 4095 pts |

```
mA = 4 + (points - pts à 4 mA) × 16 / (pts à 20 mA - pts à 4 mA)
```

## Utilisation

1. Ouvrir `Convertisseur Triconex 4-20mA.hta` (double-clic, rien à installer).
2. Choisir **Triconex CX** ou **Triconex HD**.
3. Taper la valeur : le résultat s'affiche tout de suite.
4. Le bouton rond inverse le sens (points → mA ou mA → points).
5. Un clic sur le résultat le copie.
6. Le bouton **?** rappelle les valeurs à 4 mA et 20 mA.

Les points sont arrondis à l'entier, les mA à 2 décimales. Un message apparaît si la valeur est hors de la plage 4-20 mA.
