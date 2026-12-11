# Compte rendu — TP 1 : Le Perceptron de Rosenblatt

**Nom :** [saaidi abderrahmane ]  **Filière / groupe :** master itiaip  

## Exercice 1 — Représentation du modèle
Les données forment une matrice X (4 × 3). On ajoute x0 = 1 pour traiter le biais comme un poids w0, ce qui donne une matrice (4 × 4). La prédiction est ŷ = signe(X·w).

Avec les poids du TD1, les prédictions [1, 1, −1, −1] sont égales aux étiquettes. La version vectorisée `predict` traite un exemple ou toute la matrice. La version boucle n'est prévue que pour un seul exemple.

## Exercice 2 — Mesure de l'erreur
| Poids | Erreurs | Accuracy | Coût |
|---|---|---|---|
| TD1 | 0 | 1,0 | 0 |
| Nuls | 2 | 0,5 | 0 |

Avec des poids nuls, z = 0 : tout est prédit +1. Le coût vaut 0 malgré 2 erreurs.

## Exercice 3 — Apprentissage
Règle : w ← w + η (y − ŷ) x. Avec η = 0,2 et des poids nuls, la convergence est atteinte à l'époque 15 avec w = [−2,4 ; −1,2 ; 0 ; 1,6], comme au TD1.

![Convergence et frontière](../figures/01_convergence_frontiere.png)

## Exercice 4 — Taux d'apprentissage et initialisation
![Données 2D](../figures/02_donnees_2d.png)

| η | Initialisation nulle | Initialisation [3, −5, 5] |
|---|---|---|
| 1 | 2 époques | 3 époques |
| 0,1 | 2 époques | 13 époques |
| 0,001 | 2 époques | pas de convergence (1000) |

Depuis w = 0, tous les poids sont proportionnels à η > 0 : les signes, donc les erreurs, ne changent pas. Avec des poids initiaux non nuls, un petit η corrige trop lentement.

## Exercice 5 — Normalisation
| Données | Époques | Erreurs finales | R |
|---|---|---|---|
| Brutes | 5000 | 28 | ≈ 2451 |
| Normalisées | 4 | 0 | ≈ 2,42 |

La surface domine les données brutes. Le théorème de Novikoff borne le nombre de mises à jour par (R/γ)². La normalisation modifie R et la marge γ : c'est le rapport R/γ qui compte, et il devient ici bien plus favorable.

![Effet de la normalisation](../figures/03_normalisation.png)

## Exercice 6 — XOR
- ET et OU sont appris sans erreur.
- XOR : 4 erreurs à la dernière époque, car aucune droite ne sépare les deux classes.
- Avec x1·x2 : convergence à l'époque 8, w = [−0,4 ; 0,4 ; 0,4 ; −1,2].
- Avec un réseau (OU, ET, puis « OU et non ET ») : sorties [0, 1, 1, 0].

## Exercice 7 — scikit-learn
| Modèle | w0 | w1 | w2 | Accuracy |
|---|---|---|---|---|
| Notre perceptron | 0,20 | 0,79 | 0,68 | 1,0 |
| scikit-learn | 0,10 | 0,42 | 0,37 | 1,0 |

L'écart d'échelle vient surtout de la règle de mise à jour (±2 contre ±1).

## Conclusion
Le perceptron est efficace sur des données linéairement séparables. La normalisation accélère fortement l'apprentissage ici. XOR montre la limite d'un seul neurone.


