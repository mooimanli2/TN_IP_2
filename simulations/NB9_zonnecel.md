# NB 9: Fotovoltaïsche Zonnecel
```{warning}
Vergeet niet naar main te gaan, te pullen, een nieuwe branch te maken vanaf main en daarin verder te werken!
```

## Inleiding
De werking van een fotovoltaïsche zonnecel is gebaseerd op de interactie tussen fotonen (met een bepaalde energie $E_p$) en de vrije elektronen in een halfgeleidermateriaal.
De elektronen kunnen door interactie met een invallend foton naar een hoger energieniveau worden gebracht.
Als het elektron vervolgens terugvalt naar zijn oorspronkelijke energieniveau, kan de vrijgekomen energie worden gebruikt om extern elektrische stroom te genereren.
In een beschouwing van een goede keuze voor de bandgap-energie (die afhangt van het gekozen materiaal), moeten we twee 'tegenstrijdige' situaties beschouwen:

1. $E_p > E_g$  
 Wanneer een invallend foton een energie heeft die groter is dan de zogenaamde bandgap-energie $E_g$ van het halfgeleidermateriaal ($E_p > E_g$), dan zal de energie van een elektron in het halfgeleidermateriaal toenemen met een hoeveelheid energie $\Delta E=E_g$. Het “overschot” aan foton-energie ($E_p-E_g$) wordt omgezet in warmte, en gaat "verloren". Het deel van de foton-energie dat in nuttige energie wordt omgezet neemt dus toe als de bandgap-energie groter wordt.

2. $E_p < E_g$  
 Wanneer het invallend foton een energie heeft die kleiner is dan de bandgap-energie $E_g$ van het halfgeleidermateriaal ($E_p < E_g$), dan zal de energie van een elektron niet toenemen. De foton-energie $E_p$ wordt dan omgezet in warmte, en gaat "verloren". Het aantal fotonen dat leidt tot nuttige energie neemt dus af als de bandgap-energie groter wordt.
 
Het resultaat van bovenstaande twee effecten is dat er een optimale bandgap-energie is waarvoor de zonnecel een maximale hoeveelheid foton-energie omzet in nuttige energie.
In deze opgave gaan we uitwerken wat de optimale bandgap-energie is van een fotovoltaïsche zonnecel, voor invallende straling die overeenkomt met het fotonen-spectrum zoals uitgestraald door de zon.
We beschouwen de zon als een zwarte straler met temperatuur $T_z=5800\,\mathrm{K}$.
Daarbij, de bandgap-energie van silicium zonnecellen is $1.10 \; \mathrm{eV} = 1.10 \times 1.602 \times 10^{-19} \; \mathrm{J} = 1.76 \times 10^{-19} \; \mathrm{J}$.

## Stralingswet van Planck – analytisch en numeriek

Volgens de [stralingswet van Planck](https://nl.wikipedia.org/wiki/Wet_van_Planck) wordt de energie (in $\mathrm{W/m^2}$) uitgestraald door een zwart oppervlak met temperatuur $T$ binnen een golflengte-interval tussen $\lambda$ en $\lambda+\Delta \lambda$ gegeven door de Planck-kromme:

$$
E_{\lambda,T} = \frac{2 \pi h c^2}{\lambda^5} \cdot 
\frac{1}{e^{\frac{hc}{\lambda k T}} - 1} \, \Delta \lambda 
$$ (eq:plank)

met:

* $h$ = constante van Planck = $6.626 \cdot 10^{-34} \; \mathrm{J s}$
* $c$ = lichtsnelheid = $2.998 \cdot 10^8 \; \mathrm{m/s}$
* $\lambda$ = golflengte in $\mathrm{m}$
* $T$ = absolute temperatuur in $\mathrm{K}$
* $k$ = constante van Boltzmann = $1.381 \cdot 10^{-23} \; \mathrm{J/K}$

Onderstaande figuur laat zien hoe de verdeling van de stralingsenergie over de golflengtes afhangt van de temperatuur van de straler.
We zien dat de zon (in goede benadering een zwarte straler met een temperatuur van $6000 \; \mathrm{K}$) de meeste stralingsenergie uitzendt bij zichtbaar licht golflengtes ($400-800 \; \mathrm{nm}$).

```{figure} ../figures/BlackbodySpectrum.png
:width: 50%
:label: fig_planckkromme

De intensiteit van de uitgezonden straling als functie van de golflengte voor verschillende temperaturen van zwarte stralers. Figuur van [wiki](https://nl.wikipedia.org/wiki/Wet_van_Planck#/media/Bestand:BlackbodySpectrum_loglog_150dpi_en.png)
```

In deze opgave gaan we analyseren welke implicaties de Planck kromme van de zon heeft voor het rendement van een fotovoltaïsche zonnecel. 

Tijdens de analyse colleges hebben we afgeleid dat de totale energie die door een zwart oppervlak met temperatuur $T$ wordt gegeven door 

$$
E_T = \int_{0}^{\infty} E_{\lambda,T}\, d\lambda 
    = 2\pi h c^{2} \int_{0}^{\infty} 
      \frac{1}{\lambda^{5}\left( e^{\frac{hc}{\lambda k T}} - 1 \right)} 
      \, d\lambda
    = \frac{2\pi^{5} k^{4}}{15 h^{3} c^{2}} T^{4}
    = \sigma T^{4}
$$ (eq:Et)

met $\sigma = \text{constante van Stefan–Boltzmann} = 5.670 \cdot 10^{-8}\ \mathrm{W/(m^2K^4)}$

Integralen kunnen we benaderen met een zogenaamde Riemann som.
Dit is geïllustreerd in onderstaande figuur (voor een andere functie dan de Planck-kromme).

```{figure} ../figures/Riemann_sum.gif
:width: 50%
:label: fig_Riemann

De integraal, of oppervlak onder een grafiek, kan benaderd worden met de Riemann som. Figuur van [wiki](https://upload.wikimedia.org/wikipedia/commons/1/19/Riemann_sum_%28leftbox%29.gif)

```

$$
E_T = 2\pi h c^2 \int_{0}^{\infty} 
\frac{1}{\lambda^{5}\left( e^{\frac{hc}{\lambda k T}} - 1 \right)} 
\, d\lambda
\approx
2\pi h c^2 
\lim_{\Delta \lambda \to 0}
\sum_{i=1}^{\infty}
\frac{1}{\lambda_i^{5}\left( e^{\frac{hc}{\lambda_i k T}} - 1 \right)} 
\, \Delta \lambda
$$ (eq:riemannnn)


met $\lambda_i = i \cdot \Delta \lambda$

Deze Riemann-som kunnen we oplossen met een Python-script. 
Uiteraard kunnen we niet een oneindig aantal stapjes berekenen in een computer. 
Daarom benaderen we in het Python-programma de Riemann-som voor een eindig aantal stapjes. Dat kan omdat de functie exponentieel afneemt voor grote golflengtes:

$$
E_T \approx 2\pi h c^2
\lim_{\Delta \lambda_0 \to 0}
\sum_{i=1}^{\infty}
\frac{1}{\lambda_i^{5}\left( e^{\frac{hc}{\lambda_i k T}} - 1 \right)}
\, \Delta \lambda_0
\approx 2\pi h c^2
\sum_{i=1}^{N}
\frac{1}{\lambda_i^{5}\left( e^{\frac{hc}{\lambda_i k T}} - 1 \right)}
\, \Delta \lambda_0
$$ (eq:benadering)


waarbij we 'slechts' $N$ stappen nemen met $\lambda_i = i \cdot \Delta \lambda_0$. 
```{note} Links, midden, rechts
De Riemann-som kun je links, midden (centered) en rechts nemen. Voor de Planck kromme kiezen we deze rechts (door te beginnen bij $i=1$). Zouden we $i=0$ kiezen, dan krijgen we $\frac{1}{0}=\infty$... dat is niet gewenst.
```

```{exercise} Riemannsom
:label: ex_Riemann
Schrijf een Python programma dat de benaderde Riemann som, vergelijking [](#eq:benadering), uitrekent voor 
-	$\Delta \lambda_0= 10 \; \mathrm{nm}$
-	$N=300$ 
-	$T=5800 \; \mathrm{K}$

Herhaal, om te controleren of we $N$ groot genoeg hebben gekozen en of we $\Delta \lambda_0$ klein genoeg hebben gekozen, je berekening voor 
-	$\Delta \lambda_0=3 \; \mathrm{nm}$
-	$N=...$
-	$T=5800 \; \mathrm{K}$

Bedenk welke waarde van N je moet nemen voor een eerlijk vergelijk.

Vergelijk beide resultaten met de verwachte uitkomst gegeven als vergelijking [](#eq:Et).
```

```{solution} ex_Riemann
**Klad**: voor de benadering van de bins aan de rechterkant geldt: $x_i = a+i\Delta x$

$\Delta \lambda_0 = 10 \mathrm{ nm}$
Aantal stappen: $N= 300$

$\Delta \lambda_0 = \frac{b-a}{N}$ waarbij $a = 0 \Rightarrow 10 \mathrm{ nm} = \frac{b}{300} \Rightarrow b = 3000 \mathrm{ nm}$ 

$x_i^{*} = \lambda_i = i \cdot 10 \mathrm{ nm}$

$S_{n} = \sum_{i=1}^{n} f(x_{i}^{*}) \cdot \Delta x $

$E_T \approx 2\pi h c^2 \sum_{i=1}^{300} \frac{1}{\lambda_i^5 \left( e^{\frac{hc}{\lambda_i k T}} - 1 \right)} \Delta\lambda_0$

Voor het bepalen van de juiste $N$ bij de tweede benadering geldt: 

$$\Delta \lambda_0 = 3 \mathrm{ nm} = \frac{3000}{N} \Rightarrow N = \frac{3000 \mathrm{nm}}{3 \mathrm{nm}} = 1000 $$

**Vergelijking met de theoretische waarde**

Vergeleken met de theoretische verwachting uit vergelijking (2) ($E_T = \sigma T^4 \approx 6,42 \cdot 10^7\text{ W/m}^2$) ligt de benadering ongeveer $1,27 \cdot 10^6\text{ W/m}^2$ lager. Dit is een afwijking van slechts $\approx 2\%$. Dit kleine verschil wordt veroorzaakt doordat de theoretische formule de straling over alle golflengtes tot oneindig ($\infty$) meeneemt, terwijl onze Riemannsom wordt afgekapt bij $3000\text{ nm}$ en de langgolvige infraroodstraling daarboven dus mist.
```

```python tags=["NB9_E_T"]
import numpy as np
import matplotlib.pyplot as plt

#constanten:
h = 6.626e-34 # Planck's constant (J·s)
c = 2.998e8 # speed of light (m/s)
k = 1.381e-23 # Boltzmann constant (J/K)
T = 5800
a = h * c / (k * T) # vereenvoudiging van de som
pi = np.pi
delta_l0 = 10e-9 #in meters
sigma = 5.670e-8 #W/(m**2K**4)
N = 300

E_theoretisch = sigma * T**4
# Functie

def E_T(l0, N):
    E = 0 
    for i in range(1,N+1):
        l_i = i * l0
        E += l0/((l_i)**5 * (np.exp(a/(l_i)) -1))
    E = E*2*pi*h*c**2
    return E

E_T_1 = E_T(delta_l0,N)
print(f"De benadering van de energie met N = {N}, l0 = {delta_l0} m en T = {T} K geeft: E_T = {E_T_1:.2e} W/m^2")
print(f"Het verschil met de totale energie (theoretisch) is {E_theoretisch -E_T_1:.2e} W/m^2 ")

delta_l0_2 = 3e-9 # in meters
N_2 = 1000
E_T_02 = E_T(delta_l0_2,N_2)

print(f"De benadering van de energie met N = {N_2}, l0 = {delta_l0_2} m en T = {T} K geeft: E_T = {E_T_02:.2e} W/m^2")
print(f"Het verschil met de totale energie (theoretisch) is {E_theoretisch -E_T_02:.2e} W/m^2 ")


```

## Bepaling optimale bandgap-energie van een fotovoltaïsche zonnecel
Een foton met golflengte $\lambda$ heeft een energie $E_p=\frac{hc}{\lambda}$. 
Met vergelijking {numref}`eq:plank` vinden we nu dat het aantal fotonen dat wordt uitgestraald door een zwart oppervlak met temperatuur $T$ binnen een golflengte-interval tussen $\lambda$ en $\lambda+\Delta \lambda$ wordt gegeven door 

$$
N_{\lambda, T} = \frac{E_{\lambda,T}}{E_p} =
\frac{2\pi h c^{2}}{\lambda^{5}} \cdot \frac{1}{e^{\frac{hc}{\lambda k T}} - 1} \cdot \frac{\lambda}{hc}\, \Delta \lambda =
\frac{2\pi c}{\lambda^{4}} \cdot \frac{1}{e^{\frac{hc}{\lambda k T}} - 1}\, \Delta \lambda
\quad
\left[ \frac{\text{aantal fotonen}}{m^{2}\, s} \right]
$$

Fotonen met een energie $E_p$  groter dan de bandgap-energie $E_g$  leveren een nuttige energie $E_g$. Dit is het geval voor fotonen met een golflengte $\lambda < hc/E_g$.
Fotonen met een energie $E_p$  kleiner dan de bandgap-energie $E_g$  leveren een nuttige energie 0. Dit is het geval voor fotonen met een golflengte $\lambda > hc/E_g$.
De totale energie geleverd door de zonnecel bedraagt dus

$$
E_{zc, E_g, T} = 
2\pi c E_g 
\int_{0}^{hc/E_g}
\frac{1}{\lambda^{4}
\left( e^{\frac{hc}{\lambda k T}} - 1 \right)}
\, d\lambda
\approx
2\pi c E_g 
\sum_{i=1}^{hc/(E_g \Delta\lambda_0)}
\frac{1}{\lambda_i^{4}
\left( e^{ \frac{hc}{\lambda_i k T} } - 1 \right)}
\, \Delta\lambda_0
$$

met $\lambda_i = i \cdot \Delta \lambda_0$.

```{exercise}
1.	Schrijf een Python programma dat bovenstaande Riemann som (4) uitrekent voor een gegeven $E_g$ en 
-	$\Delta \lambda_0=10\mathrm{nm}$
-	$T=5800\mathrm{K}$
1.	Bereken en plot  als functie van $E_g$ voor $0.5 \mathrm{eV} \leq E_g \leq 2 \mathrm{eV}$.
1.	Wat is, volgens deze modelberekeningen, de optimale bandgap-energie (in eV) voor een zonnecel?

```

```python tags=["NB9_E_T_2"]
#constanten:
h = 6.626e-34 # Planck's constant (J·s)
c = 2.998e8 # speed of light (m/s)
k = 1.381e-23 # Boltzmann constant (J/K)
T = 5800 #Kelvin
a = h * c / (k * T) # vereenvoudiging van de som
delta_l0 = 10e-9 #meters 

iteraties = 1000

Eg_range = np.linspace(0.5,2,iteraties)*1.602e-19
E_range = np.zeros(iteraties)


def E_T_2(l0,  Eg):
    E = 0 
    N_max = int(h*c / (Eg * l0))
    for i in range(1,N_max+1):
        l_i = i * l0
        E += l0/((l_i)**4 * (np.exp(a/(l_i)) -1))
    E = E*2*pi*c*Eg

    return E

for i in range(iteraties):
    Eg = Eg_range[i]
    E_range[i] = E_T_2(delta_l0,Eg)
    
    
    

    
#Eg = 1.1eV
Eg = 1.1*1.602*10**(-19)

b_1 = E_T_2(10e-9, Eg)
print(b_1)

plt.figure()
plt.plot(Eg_range/1.602e-19,E_range, ".")
plt.xlabel("Bandgap energie (eV)")
plt.ylabel(r"Energie zonnecel (W/m$^2$)")
plt.title("Bandgap energie uitgezet tegen de energie van de zonnecel")
plt.show()

```

```python tags=["NB9_optimum"]
E_g = 1.602E-19 * np.linspace(0.5, 2, 1000)
E_g_T = np.zeros(1000)

delta_l0 = 10e-9 #meters 


def E_T_2(l0,  Eg):
    E = 0 
    N_max = int(h*c / (Eg * l0))
    for i in range(1,N_max+1):
        l_i = i * l0
        E += l0/((l_i)**4 * (np.exp(a/(l_i)) -1))
    E = E*2*pi*c*Eg

    return E

for i in range(1000):
    Eg = E_g[i]
    E_g_T[i] = E_T_2(delta_l0,Eg)
    
optimum_index = np.argmax(E_g_T)
optimum = E_g[optimum_index]/1.602E-19
print(f'Optimum bij {optimum:.2f} eV')
```
