# Perceptron de Rosenblatt (1958) — de zéro avec NumPy

Implémentation et étude du perceptron : apprentissage, convergence, normalisation et limite XOR.

## Résultats clés
- Convergence sur les données du TD1 à l'époque 15.
- Données immobilières : pas de convergence en 5000 époques sans normalisation, 4 époques avec.
- XOR résolu par une caractéristique x1·x2 ou par une couche cachée.

![Convergence et frontière](figures/01_convergence_frontiere.png)

## Organisation
| Dossier | Contenu |
|---|---|
| `notebooks/` | Notebook commenté et exécuté |
| `rapport/` | Compte rendu et analyses |
| `figures/` | Graphiques produits par le notebook |
| `captures/` | Captures d'écran de l'exécution |

## Installation
```bash
pip install -r requirements.txt
jupyter notebook notebooks/TP_Perceptron_Rosenblatt.ipynb
```


## Auteur
[saaidi abderahmane]

#MachineLearning #DeepLearning #Perceptron #Python #DataScience
