# Idées : robots basés sur l'accélération du marché (barres en ticks)

## Principe

Mesurer la **vitesse du marché** et la comparer à la normale :

- durée de formation de chaque barre de N ticks, ou
- nombre de ticks par seconde sur une fenêtre glissante.

Une barre de 100 ticks formée en 10 secondes signale une accélération ;
formée en 10 minutes, un marché endormi.

### Mesure

- **Ratio de vitesse** = vitesse actuelle / médiane récente (ex. barre formée 3× plus vite que la normale).
- **Normalisation horaire** : comparer à la vitesse habituelle *du même créneau horaire*
  (l'ouverture de Londres est toujours rapide, ce n'est pas un signal en soi).

## Stratégies envisagées

1. **Cassure confirmée par l'accélération**
   Le prix casse un niveau (haut/bas de range, de session) *et* le marché accélère → on suit.
   Les cassures lentes sont souvent fausses : filtre principal.
2. **Compression → expansion**
   Série de barres lentes (range serré) puis accélération brutale → entrée dans le sens de la première barre rapide.
3. **Continuation**
   Plusieurs barres rapides consécutives dans le même sens → on suit ; sortie quand le rythme ralentit.
4. **Épuisement (contrarien)**
   Accélération extrême + grand mouvement, puis décélération nette → climax probable, on joue le retour. Plus risqué.
5. **Filtre de risque**
   Pas forcément un signal : couper le trading ou réduire la taille quand l'activité explose (news).

Priorité de test : **1** et **2** (les plus robustes et simples).

## Pièges

- **Spread / slippage** : le spread s'élargit justement quand ça accélère. Backtester obligatoirement en
  mode « Chaque tick basé sur des ticks réels ».
- **Pas de HFT** : latence MT5 retail en dizaines de ms → viser des effets de quelques secondes à quelques minutes.
- **Dépendance au broker** : le flux de ticks varie selon le broker → seuils à recalibrer si on change.
- **Paramètre N** (taille des barres) = paramètre de plus à optimiser → risque de sur-optimisation.

## Notes d'implémentation

- Construire les barres de N ticks **dans l'EA** (sur le vrai symbole), pas via un symbole custom
  (évite le temps fictif, les heures restent réelles).
- Dans `OnTick()`, récupérer les ticks avec `CopyTicks()` depuis l'heure du dernier tick traité
  (sinon des ticks sont sautés si le traitement est lent).
- Au démarrage, reconstruire l'historique avec `CopyTicksRange()`.
- Calculer soi-même les indicateurs sur les barres internes (`iMA`, `iRSI`… ne marchent que sur les unités de temps).
- Sur barres en ticks, le volume en ticks est constant → l'info utile est la **durée** de la barre.
- Garder en unités de temps classiques ce qui dépend de l'heure : VWAP journalier, pivots, sessions.
