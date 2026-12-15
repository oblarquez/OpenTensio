# Comment OpenTensio mesure la tension de l'eau dans le sol

Cette page décrit toute la chaîne de calcul, de la sonde jusqu'à la valeur en centibars affichée par le Display. Le code est ouvert : chaque étape peut être lue, vérifiée et modifiée. Les valeurs brutes sont conservées dans les fichiers CSV : on peut donc recalculer tout l'historique avec une autre équation, sans toucher au matériel.

## 1. La sonde

Une sonde Watermark est un bloc de matrice granulaire, entre deux électrodes, enterré au contact du sol. Elle s'équilibre avec l'eau du sol : plus le sol est sec, plus la sonde sèche et plus sa **résistance électrique** augmente, d'environ 500 Ω en sol très humide à plus de 30 kΩ en sol sec.

Le Node ne mesure donc pas directement une tension d'eau : il mesure une **résistance**, puis la convertit en centibars.

## 2. La mesure de la résistance

La sonde est placée en série avec une **résistance de référence** connue. Le Node applique une tension d'excitation et lit, avec un convertisseur analogique-numérique 16 bits (ADS1115), la tension aux bornes de la sonde. La résistance de la sonde s'en déduit :

```
R_sonde = R_ref × V_sonde / (V_excitation − V_sonde)
```

- **Excitation alternée** (Node 3.x) : le sens du courant est inversé d'une lecture à l'autre. Un courant continu polariserait la sonde et l'abîmerait avec le temps.
- **Mesure ratiométrique** (Node 3.x) : la résistance est calculée à partir d'un rapport de tensions. La tension de la batterie n'influe donc pas sur le résultat.
- **Auto-test** (Node 3.x) : une voie interne porte une résistance fixe de 4,7 kΩ, mesurée à chaque cycle. Si sa lecture sort de la tolérance, la trame porte le marqueur `E=REF` : les mesures de ce cycle sont à vérifier.
- Node 2.x : résistance de référence de 10 kΩ, excitation supposée à 3,30 V.

## 3. La conversion en centibars

La résistance est convertie en tension du sol (en centibars, 1 cbar = 1 kPa) par l'**équation d'Irrometer en trois segments** (Shock et al., 1998), corrigée par la température du sol.

Avec `R` en kΩ et `T` la température du sol en °C, et `d = 1 + 0,018 × (T − 24)` :

| Résistance | Tension du sol (cbar) |
|---|---|
| R < 1 kΩ | `CB = 20 × (0,55 − R × d)`, ramenée à 0 si négative |
| 1 ≤ R ≤ 8 kΩ | `CB = (4,093 + 3,213 × R) / (1 − 0,009733 × R − 0,01205 × T)` |
| R > 8 kΩ | `CB = 2,246 + 5,239 × R × d + 0,06756 × (R × d)²` |

- **Température du sol** : elle vient de la sonde DS18B20 enterrée près des sondes. Si elle manque (`TS=NA`), le calcul se fait à **24 °C**. L'effet est d'environ 2 % par °C : c'est la première cause d'écart entre deux lecteurs.
- **Plafond** : les valeurs sont limitées à **200 cbar**. Au-delà, la sonde n'est plus fiable.
- **Court-circuit** : une résistance inférieure à 300 Ω donne la valeur `NA` en centibars. Ce n'est pas un sol saturé, mais un défaut de câble ou de sonde.
- **Sonde absente ou câble coupé** : `NA` pour toute la sonde.

Quelques valeurs de contrôle, à 24 °C :

| Résistance | 1 kΩ | 4,7 kΩ | 10 kΩ | 22 kΩ |
|---|---|---|---|---|
| Tension du sol | 10,4 cbar | 28,9 cbar | 61,4 cbar | 150,2 cbar |

## 4. Ce qui est enregistré

Pour chaque sonde, le Node transmet trois valeurs, et le Display les écrit telles quelles dans `/nodes/<ID>.csv` :

| Colonne | Contenu |
|---|---|
| `sN_v` | tension mesurée aux bornes de la sonde (V) |
| `sN_kohm` | résistance calculée (kΩ) |
| `sN_cbar` | tension du sol (cbar) |
| `ts_c` | température du sol utilisée pour la correction (°C) |

La valeur en centibars est un résultat de calcul. La résistance et la température sont les mesures. C'est elles qu'il faut garder pour refaire le calcul.

## 5. Recalculer avec une autre méthode

Si vous préférez une autre équation (une calibration propre à votre sol, une autre référence publiée), vous pouvez recalculer tout l'historique à partir du CSV téléchargé depuis le Display, par exemple en Python :

```python
import pandas as pd

def cbar(r, t):
    """Équation d'Irrometer en trois segments (Shock et al., 1998). r en kΩ, t en °C."""
    if pd.isna(r):
        return float("nan")
    t = 24.0 if pd.isna(t) else t
    d = 1 + 0.018 * (t - 24)
    if r < 0.3:
        return float("nan")                     # court-circuit
    if r < 1:
        v = 20 * (0.55 - r * d)
    elif r <= 8:
        v = (4.093 + 3.213 * r) / (1 - 0.009733 * r - 0.01205 * t)
    else:
        v = 2.246 + 5.239 * r * d + 0.06756 * (r * d) ** 2
    return min(max(v, 0.0), 200.0)

df = pd.read_csv("OpenTensio_JFYA_mesures.csv", na_values="NA")
df["s1_cbar_recalcule"] = [cbar(r, t) for r, t in zip(df["s1_kohm"], df["ts_c"])]
```

Il suffit de remplacer la fonction `cbar` par la vôtre. Dans le firmware du Node, la conversion se trouve au même endroit : on peut la modifier et reflasher, mais ce n'est pas nécessaire pour retravailler les données passées.

## Référence

Shock, C. C., Barnum, J. M. et Seddigh, M. (1998). Calibration of Watermark soil moisture sensors for irrigation management. *Proceedings of the International Irrigation Show*, Irrigation Association, p. 139-146.
