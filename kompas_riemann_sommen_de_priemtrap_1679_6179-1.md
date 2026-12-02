# Kompasconstructie, Riemann-sommen & de Priemtrap op $[1679, 6179]$

Dit document brengt jouw geometrische kompastransformaties en Riemann-benaderingen samen met de getaltheoretische structuren uit de video (*Riemann Hypothesis: The Proof Explained From Zero*) over het interval $[1679, 6179]$.

---

## 1. De Getallen en hun Dubbele Betekenis

De waarden op jouw oorspronkelijke notitie vormen een directe brug tussen **geometrische discretisatie** (cirkelbogen) en **priemgetalstructuur**:

* **$1679$ (Ondergrens):** Een semipriemgetal ($1679 = 23 \times 73$). Dit is exact het aantal bits van de beroemde Arecibo-boodschap uit 1974, gekozen omdat het slechts op één manier in een niet-triviaal rechthoekig rooster van $23 \times 73$ kan worden gevouwen.
* **$6179$ (Bovengrens):** Eveneens een semipriemgetal ($6179 = 37 \times 167$). Het interval $[1679, 6179]$ heeft een exacte breedte van:
  $$b - a = 6179 - 1679 = 4500$$
* **$6500$ (Bronstraal $R_{\text{bron}}$):** De straal van het broncirkelstelsel waarop het interval $[1679, 6179]$ als $x$-projectie wordt uitgezet.
* **$61$ en $361$ (Partities & Kompasringen):**
  * $n = 61$ (priemgetal) en $n = 361 = 19^2$ (priemkwadraat) fungeren zowel als aantal deelintervallen in de Riemann-som als de stralen van de binnen- en buitenring van het kompas ($r_{\text{binnen}} = 61$, $r_{\text{buiten}} = 361$).
  * Voor $n = 61$: $\Delta x = \frac{4500}{61} \approx 73,77$
  * Voor $n = 361$: $\Delta x = \frac{4500}{361} \approx 12,47$

---

## 2. Geometrische Transformatie naar het Kompas

Het broninterval $x \in [1679, 6179]$ op de cirkel $x^2 + y^2 = 6500^2$ wordt via homothetie ($s = \frac{361}{6500} \approx 0,055538$) afgebeeld op de kompasringen:

* **Azimuthoek ($\theta$ vanaf Noord $0^\circ$, met de klok mee):**
  $$\theta(x) = \arcsin\left(\frac{x}{6500}\right)$$
* **Coördinaten op de buitenring ($r = 361$) en binnenring ($r = 61$):**
  $$(x_{\text{buiten}}, y_{\text{buiten}}) = \big(361 \sin\theta,\; 361 \cos\theta\big)$$
  $$(x_{\text{binnen}}, y_{\text{binnen}}) = \big(61 \sin\theta,\; 61 \cos\theta\big)$$

| Grens | Broncoördinaat ($R = 6500$) | Azimut ($\theta$) | Buitenring ($r = 361$) | Binnenring ($r = 61$) |
| :--- | :--- | :--- | :--- | :--- |
| **Start ($x = 1679$)** | $(1679,00;\; 6279,41)$ | $14,97^\circ$ | $(93,25;\; 348,75)$ | $(15,76;\; 58,93)$ |
| **Eind ($x = 6179$)** | $(6179,00;\; 2017,41)$ | $71,92^\circ$ | $(343,17;\; 112,04)$ | $(57,99;\; 18,93)$ |

* **Ingesloten sectorhoek:** $\Delta\theta = 71,92^\circ - 14,97^\circ = \mathbf{56,95^\circ}$ ($0,99394\text{ rad}$)
* **Oppervlakte ringsector:** $A_{\text{sector}} = \frac{0,99394}{2}(361^2 - 61^2) \approx \mathbf{62.916,54}$

---

## 3. Riemann-som vs. De Priemtrap $\pi(x)$ op $[1679, 6179]$

Waar een Riemann-som de gladde cirkelboog $f(x) = \sqrt{6500^2 - x^2}$ benadert met rechthoekige stroken, vormt de **priemtelfunctie $\pi(x)$** (het aantal priemgetallen $\le x$) een onregelmatige trapfunctie die van veraf juist door een gladde integraal wordt benaderd.

### Priemgetallen in jouw interval
* **Aantal priemgetallen $\le 1679$:** $\pi(1679) = 263$ (het $263\text{e}$ priemgetal is $1669$; het eerstvolgende is $1693$).
* **Aantal priemgetallen $\le 6179$:** $\pi(6179) = 805$ (het $805\text{e}$ priemgetal is $6173$; het eerstvolgende is $6197$).
* **Aantal priemgetallen binnen $[1679, 6179]$:**
  $$\Delta\pi = \pi(6179) - \pi(1679) = 805 - 263 = \mathbf{542\text{ priemgetallen}}$$

### Benadering via de Logaritmische Integraal $\text{Li}(x)$
Volgens Gauss en Riemann wordt $\pi(x)$ benaderd door de logaritmische integraal:
$$\text{Li}(x) = \int_{2}^{x} \frac{dt}{\ln(t)}$$

Over het interval $[1679, 6179]$ levert dit:
* $\text{Li}(1679) \approx 272,89$
* $\text{Li}(6179) \approx 821,76$
* **Voorspelde toename:** $\text{Li}(6179) - \text{Li}(1679) \approx \mathbf{548,87}$
* **Afwijking (foutmarge) op het interval:** $|542 - 548,87| = \mathbf{6,87}$

### Priemgaten langs de Kompasboog
Binnen de kompassector van $14,97^\circ$ tot $71,92^\circ$ liggen de $542$ priemgetallen niet volledig gelijkmatig verdeeld:
* **Gemiddelde afstand tussen priemgetallen:** $\frac{4500}{542} \approx \mathbf{8,30}$ eenheden op de $x$-as (overeenkomend met gemiddeld $\approx 0,105^\circ$ booghoek per priemgetal).
* **Grootste priemgat in $[1679, 6179]$:** Tussen **$5591$** ($\theta = 59,34^\circ$) en **$5623$** ($\theta = 59,89^\circ$) zit een sprong van **$32$** eenheden zonder priemgetallen (een lege sector van $0,55^\circ$ op de kompasrand).
* **Priemtweelingen (tweelingpriemen):** Paren met verschil $2$ (zoals $(1697, 1699)$ aan het begin bij $15,15^\circ$ en $(6131, 6133)$ aan het einde bij $70,60^\circ$) zorgen voor dubbele markeringen vlak naast elkaar op de kompasschaal.