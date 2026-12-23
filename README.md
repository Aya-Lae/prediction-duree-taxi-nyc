# Prédire la durée d'une course de taxi à New York

Projet de régression en Python : estimer, au moment du départ, la durée en minutes d'une course de *Yellow Taxi*.

## Démarche

1. **Chargement et fusion** (pandas) : courses de janvier 2024 et table des zones.
2. **Nettoyage** : dates hors période, durées, distances et vitesses impossibles, doublons.
3. **Séparation temporelle** : entraînement du 1er au 24 janvier, test du 25 au 31.
4. **Exploration** : distribution de la durée, effet de l'heure, lien avec la distance.
5. **Test d'hypothèse** : semaine contre week-end, sur les courses de 2 à 3 miles (test de Welch sur les moyennes par jour).
6. **Modèles** : médiane (référence), régression linéaire, Random Forest, comparés avec MAE, RMSE et R².

## Lancer le projet

Python 3.10 ou plus récent.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook prediction_duree_taxi.ipynb
```

Dans Jupyter, exécuter toutes les cellules (*Run All*).

## Données

Le notebook télécharge les deux fichiers dans `data/` s'ils sont absents. Si le téléchargement échoue, les récupérer à la main sur la [page officielle de la TLC](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) et les placer dans `data/` :

- `yellow_tripdata_2024-01.parquet` (*Yellow Taxi Trip Records*, janvier 2024)
- `taxi_zone_lookup.csv` (*Taxi Zone Lookup Table*)

Les données ne sont pas versionnées (voir `.gitignore`).

## Hypothèses et limites

- **La distance est considérée comme estimée au départ.** Dans les données, elle est mesurée par le taximètre à l'arrivée. En production, il faudrait la distance d'un service d'itinéraire, et l'erreur serait sans doute plus élevée.
- La destination est supposée connue au départ.
- Le prix, le pourboire, l'heure d'arrivée et la vitesse ne sont jamais utilisés pour prédire.
- Les scores portent sur des courses plausibles : le nettoyage s'applique aussi au test.
- Un seul mois d'hiver, sans météo ni événements.

## Résultats

Janvier 2024 : 2 861 160 courses gardées sur 2 964 624 (96,5 %). Scores sur les 7 derniers jours du mois, jamais vus à l'entraînement.

| Modèle | MAE test (min) | RMSE test (min) | R² test |
| --- | --- | --- | --- |
| Référence (médiane) | 7,72 | 12,07 | -0,088 |
| Régression linéaire | 4,43 | 6,58 | 0,677 |
| **Random Forest** | **3,38** | **5,43** | **0,779** |

- Le Random Forest se trompe de 3,4 min en moyenne, soit 56 % d'erreur en moins que la référence.
- Le surapprentissage est limité : MAE de 3,20 min sur le train, 3,38 min sur le test.
- La distance est de loin la variable la plus utile. Les courses de plus d'une heure sont souvent sous-estimées.

![Prédictions et importance des variables](resultats.png)

### Semaine ou week-end ?

Entre 2 et 3 miles, une course dure en moyenne **1,55 min de plus en semaine** (IC 95 % : [0,42 ; 2,69], p-value = 0,013). Le test compare 18 jours de semaine et 6 jours de week-end : c'est une association, pas une preuve de cause.

![Analyse exploratoire](exploration.png)
