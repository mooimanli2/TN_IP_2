---
jupyter:
  jupytext:
    text_representation:
      extension: .md
      format_name: markdown
      format_version: '1.3'
      jupytext_version: 1.19.6
  kernelspec:
    display_name: .venv (3.15.2)
    language: python
    name: python3
---

```python
#opdracht 2
import numpy as np
import numpy as np
import matplotlib.pyplot as plt

# Beginwaardenhhh
dt = 1                  #s
t_e = 10                   #s
N = int(t_e/dt)+1
t = np.arange(0,t_e+dt,dt) #s

# fietser 1
x_1 = np.zeros(N)          #m     maakt array van lengte N met alleen maar waarde 0.
v_1 = 5                    #m/s

# fietser 2
x_2 = np.zeros(N)          #m     
v_2 = np.zeros(N)          #m/s     
a_2 = .5                   #m/s^2     

# Uitvoeren van de simulatie
for i in range(0,N-1):
    x_1[i+1] = x_1[i] + v_1*dt
    
    x_2[i+1] = x_2[i] + v_2[i]*dt
    v_2[i+1] = v_2[i] + a_2*dt

# Plotten van de gegevens.    
plt.figure()

plt.xlabel('$t$(s)')
plt.ylabel('$x$(m)')

plt.plot(t,x_1,'r.', markersize=1, label='fietser 1')
plt.plot(t,x_2,'b.', markersize=1, label='fietser 2')

plt.show()


```

Opdracht 2:
Hoe groter je de tijdsinterval maakt, hoe minder meetpunten je krijgt binnen de tijds interval.
Bij fietser 1 zou de bij behorende snelheid op een bepaald tijdstip kloppen, want hij heeft een constant snelheid.
Echter, bij fietser 2 is zijn snelheid niet constant; hij versnelt. dus hoe minder meet punten je hebt, hoe groter de afstand tussen meetpunten, hoe kleiner de totale 

```python
# Definieer een class voor een deeltje. 
# Een class beschrijft alleen het type eigenschappen dat een ding heeft, bijvoorbeeld: in de beschrijving van de class zeg je:
# - een deeltje heeft een positie.
# - een deeltje heeft een functie die, wanneer aangeroepen, de positie van dat deeltje bijwerkt.
# Merk op dat de class zelf geen deeltje is! 
# Een object dat tot een bepaalde class behoort, wordt een instant van die class genoemd. 
# Je kunt meerdere instants van een class hebben.

class ParticleClass:
    def __init__(self, m, v, r, R):
        self.m = m                         # massa van het deeltje
        self.v = np.array(v, dtype=float)  # snelheids vector
        self.r = np.array(r, dtype=float)  # positie vector
        self.R = np.array(R, dtype=float)  # radius van het deeltje

    def update_position(self, dt):
        """Werk de positie van het deeltje bij op basis van zijn snelheid en tijdstap dt."""
        self.r += self.v * dt


dit_deeltje = ParticleClass(m=0, v=[1, 0], r=[0, 0], R=0.5)
dit_deeltje.update_position(2)
#dat_deeltje = ParticleClass(m=1.0, v=[2.0, 0], r=[5.0, 0.0],R=1.0)

print(dit_deeltje.r)  




```

Opdracht 3:



Opdracht 4:


```python
#Code Cemile

import numpy as np 
import matplotlib.pyplot as plt

class deeltjesklasse:
    def __init__(self, m, v, r, R):
        self.m = m                         # massa van het deeltje
        self.v = np.array(v, dtype=float)  # snelheids vector
        self.r = np.array(r, dtype=float)  # positie vector
        self.R = np.array(R, dtype=float)  # radius van het deeltje
    def update_position(self, dt):
        self.r = self.r + self.v * dt

particle_array = np.empty(10, dtype=object)

count = 0

for i in range(10):
    m = 1
    v = np.random.randint(-5,5)
    r = np.random.randint(-10,10)
    R = 1 

    new_particle = deeltjesklasse(m,v,r,R)
    new_particle.update_position(0.001)
    print(new_particle)

    particle_array[i] = new_particle
    
    count+= 1


#instellingen voor tijdsimulatie 
dt = 0.001 
stappen = 1000 
x_tijd = np.linspace(0,stappen*dt, len(stappen))


print(particle_array)
```

```python
import numpy as np
import matplotlib.pyplot as plt

class deeltjesklasse:
    def __init__(self, m, v, r, R):
        self.m = m                         # massa van het deeltje
        self.v = np.array(v, dtype=float)  # snelheids vector
        self.r = np.array(r, dtype=float)  # positie vector
        self.R = np.array(R, dtype=float)  # radius van het deeltje
    def update_position(self, dt):
        self.r = self.r + self.v * dt

deeltje_a = deeltjesklasse(m=1.0, v = np.random.uniform(-5,5,1), r = np.random.uniform(-5,5,1), R = 1.0)
deeltje_a.update_position(0.001) 

deeltje_b = deeltjesklasse(m=1.0, v = np.random.uniform(-5,5,1), r = np.random.uniform(-5,5,1), R = 1.0)
deeltje_b.update_position(0.001)

deeltje_c = deeltjesklasse(m=1.0, v = np.random.uniform(-5,5,1), r = np.random.uniform(-5,5,1), R = 1.0)
deeltje_c.update_position(1)

deeltje_d = deeltjesklasse(m=1.0, v = np.random.uniform(-5,5,1), r = np.random.uniform(-5,5,1), R = 1.0)
deeltje_d.update_position(0.001)

deeltje_e = deeltjesklasse(m=1.0, v = np.random.uniform(-5,5,1), r = np.random.uniform(-5,5,1), R = 1.0)
deeltje_e.update_position(0.001)

deeltje_a_array = np.array([])
deeltje_b_array = np.array([])
deeltje_c_array = np.array([])
deeltje_d_array = np.array([])
deeltje_e_array = np.array([])

dt = 0.01
t = 0
t_eind = 5

for i in range(int(t_eind/dt)):
    t = t + dt
    deeltje_a.update_position(dt)
    deeltje_b.update_position(dt)
    deeltje_c.update_position(dt)
    deeltje_d.update_position(dt)
    deeltje_e.update_position(dt)

    deeltje_a_array = np.append(deeltje_a_array, deeltje_a.r)
    deeltje_b_array = np.append(deeltje_b_array, deeltje_b.r)
    deeltje_c_array = np.append(deeltje_c_array, deeltje_c.r)
    deeltje_d_array = np.append(deeltje_d_array, deeltje_d.r)
    deeltje_e_array = np.append(deeltje_e_array, deeltje_e.r)

x = np.linspace(0, t_eind, len(deeltje_a_array))

plt.figure()
plt.plot(x, deeltje_a_array, '.', label='deeltje a')
plt.plot(x, deeltje_b_array, '.', label='deeltje b')
plt.plot(x, deeltje_c_array, '.', label='deeltje c')
plt.plot(x, deeltje_d_array, '.', label='deeltje d')
plt.plot(x, deeltje_e_array, '.', label='deeltje e')
plt.xlabel('tijd (s)')
plt.ylabel('positie op de x as (m)')
plt.legend()
plt.show()

```

Opdracht 5:
De verschil in runtime tussen twee codes

```python
#code 1
import time
import numpy as np

start = time.time()

array = np.array([])
N = int(1e5)

for i in range(N):
    array = np.append(array,np.random.rand(1))

eind = time.time()
lengte_1 = eind - start

print("Dit kostte ", lengte_1, "seconde!")
```

```python
#code 2
import time

start = time.time()

array = np.random.rand(int(1e5))

eind = time.time()
lengte_2 = eind - start

print("Dit kostte ", lengte_2, "seconde!")
```

```python
verhouding = lengte_1 / lengte_2
print("De runtime van code 1 duurt",verhouding, "keer langer dan code 2:")
```

Opdracht 6, 8, 9, 10: one blue three brown

```python
# Importeren van libraries
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation

# Maken van de class
class ParticleClass:
    def __init__(self, m, v, a, r, R):
        self.m = m                         
        self.v = np.array(v, dtype=float)
        self.a = a  
        self.r = np.array(r, dtype=float)  
        self.R = R

    def update_position(self):
        self.r += self.v * dt
    def update_velocity(self):
        self.v[1] += self.a * dt

# Simulation parameters
dt = 0.1                                                            # tijd stap
num_steps = 500                                                     # aantal te nemen stappen
particle = ParticleClass(m=1.0, v=[0, 0], a=-9.81, r=[0.0, 0.0], R=1.0)    # het maken van ons deeltje
particlE = ParticleClass(m=1.0, v=[0, 3], a=-9.81, r=[0.0, 0.0], R=1.0)


# Creeer een figuur en de assen
fig, ax = plt.subplots()
ax.set_xlim(-10, 10)
ax.set_ylim(-10, 10)
ax.set_aspect('equal')
ax.set_title("Animatie")
ax.set_xlabel("x")
ax.set_ylabel("y")

# Toon het deeltje als een rode stip
dot, = ax.plot([], [], 'ro', markersize=10); # semicolon to suppress output

# Initialisieren van de functie voor de animatie
def init():
    dot.set_data([], [])
    return dot,

# Updaten van de functie voor elk frame
def update(frame):
    particle.update_velocity()
    particle.update_position()
    particlE.update_velocity()
    particlE.update_position()

    if particlE.r[0] >= 10 and particle.v[0] > 0:
            particlE.v[0] *= -1
    if particlE.r[0] <= -10 and particle.v[0] < 0:
            particlE.v[0] *= -1
    
    if particlE.r[1] >= 10 and particle.v[1] > 0:
            particlE.v[1] *= -1
    if particlE.r[1] <= -10 and particle.v[1] < 0:
            particlE.v[1] *= -1

    if particle.r[0] >= 10 and particle.v[0] > 0:
        particle.v[0] *= -1
    if particle.r[0] <= -10 and particle.v[0] < 0:
        particle.v[0] *= -1

    if particle.r[1] >= 10 and particle.v[1] > 0:
        particle.v[1] *= -1
    if particle.r[1] <= -10 and particle.v[1] < 0:
        particle.v[1] *= -1

    dot.set_data([particle.r[0]], [particle.r[1]])
    dot.set_data([ParticlE.r[0]], [particlE.r[1]])
    return dot,


# Creeer de animatie
ani = FuncAnimation(fig, update, frames=range(200), init_func=init, blit=True, interval=50)

# Omdat we werken met Jup. Notebooks (en niet een .py file)
from IPython.display import HTML
HTML(ani.to_jshtml())


```

Opdracht 11:
Ik heb verwacht dat het balletje weer evenhoog moet komen na het stuiteren, want E_k = E_p. Als hij van een hoogte valt, dan heeft hij een energie van E_p dat omgezet wordt tot E_k, en dan zou die even hoog terug moeten stuiteren. Maar dat gebeurt niet, hij gaat bereikt steeds een lager max hoogte na elke stuiter. 

```python

```

## Botsingen in 1D
```{exercise}
:label: ex-deeltjes_10

1. Gegeven twee particles elk met straal $R$ en posities $r_1$ en $r_2$. Wat is de (wiskundige) voorwaarde voor een botsing?

2. Kijk naar de onderstaande code en schrijf de voorwaarde voor een botsing op (m.a.w. maak de functie `collide_detection(self, other)` werkend).

3. Vul onderstaande code aan waarbij de twee deeltjes van richting veranderen wanneer ze botsen.

4. Automatiseer en maak de code eleganter waar mogelijk. Kijk daarvoor ook terug naar het aanmaken van een particlearray.
```

```{solution} ex-deeltjes_10
1. Voor een botsing geldt dat de onderlinge afstand tussen de twee deeltjes kleiner of gelijk is aan de som van hun stralen:
$| \vec{r_1} - \vec{r_2} |$ <= $R_1 + R_2$ 

2 & 3 uitgevoerd 
4. De botsingen worden bij een hogere aantal num steps soms dubbel opgeteld (in de volgende vragen). Om dit te voorkomen heb ik hier collide detection aangepast zodat een botsing alleen opgemerkt wordt als de ballen naar elkaar toe naderen. Probleem: deeltje tunnelt door ander deeltje heen op een gegeven moment. 
```


```python
# Define a class for a particle

# Maken van de class met botsing
class ParticleClass:
    def __init__(self, m, v, r, R):
        self.m = m                  
        self.v = np.array(v, dtype=float)  
        self.r = np.array(r, dtype=float)  
        self.R = R 

    def update_position(self):
        self.r += self.v * dt  

    def collide_detection(self, other):
        dx = self.r[0] - other.r[0]
        dy = self.r[1] - other.r[1]
        som_stralen = self.R + other.R
        return  dx**2+dy**2 < som_stralen**2 

# Simulation parameters
dt = 1         # time step
num_steps = 200  # number of time steps

particleA = ParticleClass(m=1.0, v=[2.5, 0], r=[-2.0, 0.0],R=0.45)  
particleB = ParticleClass(m=1.0, v=[-1, 0], r=[0.0, 0.0],R=0.45)  

track_x = []
track_y = []


# Creer de plot

fig, ax = plt.subplots()

ax.set_xlim(-10, 10)
ax.set_ylim(-10, 10)
ax.set_aspect('equal')
ax.set_title("Particle Animation")
ax.set_xlabel("x")
ax.set_ylabel("y")
track_line, = ax.plot([], [], 'r--', linewidth=1)  

# Toon het deeltje als een rode stip
dot, = ax.plot([], [], 'ro', markersize=10); # semicolon to suppress output
dotA, = ax.plot([], [], 'ro', markersize=10)
dotB, = ax.plot([], [], 'bo', markersize=10)

# Initaliseren voor de animatie
def init():
    dot.set_data([], [])
    return dot,
naderen = 0 

# Updaten van de functie per frame
def update(frame):
    particleA.update_position()
    particleB.update_position()

    track_x.append(particleA.r[0])
    track_y.append(particleA.r[1])
    track_line.set_data(track_x, track_y)
    
    dotA.set_data([particleA.r[0]], [particleA.r[1]])
    dotB.set_data([particleB.r[0]], [particleB.r[1]])


    vA, vB = particleA.v, particleB.v
    rA, rB = particleA.r, particleB.r 
    naderen = np.dot(vA - vB, rA - rB) # <0 betekent: ze bewegen naar elkaar toe 

    # botsing tussen de deeltjes onderling
    if particleA.collide_detection(particleB) and naderen < 0:
        particleA.v = - particleA.v
        particleB.v = - particleB.v



    # botsing met de wand
    if particleA.r[0]**2 > 100:
        particleA.v[0] = -particleA.v[0]
    if particleA.r[1]**2>100: 
        particleA.v[1] = -particleA.v[1]

    dot.set_data([particleB.r[0]], [particleB.r[1]])
    if particleB.r[0]**2>100: 
        particleB.v[0] = -particleB.v[0]
    if particleB.r[1]**2>100: 
        particleB.v[1] = -particleB.v[1]

    return dot, track_line

# Creeer animatie
ani = FuncAnimation(fig, update, frames=range(num_steps), init_func=init, blit=True, interval=50)

# Voor Jupyter notebook:
from IPython.display import HTML
HTML(ani.to_jshtml())

```

<!-- #region -->
# Exercise 14: 

De gegeven analytische oplossing is te vinden in dit stukje code: 
```python 

    if particleA.collide_detection(particleB):
        vA, vB, mA, mB, rA, rB = particleA.v, particleB.v, particleA.m, particleB.m, particleA.r, particleB.r
        vA_new = vA - 2 * mB / (mA + mB) * np.dot(vA - vB, rA - rB) / (1e-12+np.linalg.norm(rA - rB))**2 * (rA - rB)
        vB_new = vB - 2 * mA / (mA + mB) * np.dot(vB - vA, rB - rA) / (1e-12+np.linalg.norm(rB - rA))**2 * (rB - rA)
        particleA.v = vA_new
        particleB.v = vB_new

```

Hierin is doet het stukje np.linalgnorm het volgende: het berekenen van de magnitude (lengte) van de vectoren volgens de stelling van pythagoras. 
<!-- #endregion -->

# Exercise 15

counter += 1 is hieronder toegevoegd



# Exercise 16
De beperkende factor is de tijdstap dt en rekenkracht. Deeltjes lopen door elkaar heen na een bepaald aantal botsingen, wanneer de snelheid toeneemt. Counter is daardoor niet betrouwbaar. Bij het verkleinen van dt gebeurt dit minder snel, maar dan moet het aantal steps opgehoogd worden. Je hebt op een gegeven moment , naarmate je meer digits van pi wilt berekenen, meer tijd en meer rekenkracht nodig. 

Het aantal botsingen neemt toe met de massaverhouding: bij m₂/m₁ = 100ᴺ krijg je de eerste N+1 cijfers van π (3, 31, 314, ...). Voor elk extra cijfer is dus 100 keer zoveel massa en ongeveer 10 keer zoveel botsingen nodig. Het lichte deeltje wordt bovendien sneller, dus dt moet kleiner. De rekentijd groeit daardoor sterk met het aantal gewenste cijfers, en bij gelijke massa’s krijg je maar 3 botsingen (één cijfer).

```python

```

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation

class ParticleClass:
    def __init__(self, m, v, r, R):
        self.m = m                  # mass of the particle
        self.v = np.array(v, dtype=float)  # velocity vector
        self.r = np.array(r, dtype=float)  # position vector
        self.R = R                         # radius of the particle

    def update_position(self):
        self.r += self.v * dt 

    def collide_detection(self, other):
        return np.linalg.norm(self.r - other.r) <= (self.R + other.R)

# Simulation parameters
dt = 0.1         # time step
num_steps = 20000  # number of time steps
m1 = 1
m2 = 50

particleA = ParticleClass(m=m1, v=[0, 0], r=[-4.0, 0.0],R=0.45)  
particleB = ParticleClass(m=m2, v=[-1, 0], r=[-2.0, 0.0],R=0.45)  


# Create the figure and axis

fig, ax = plt.subplots()

ax.set_xlim(-10, 10)
ax.set_ylim(-10, 10)
ax.set_aspect('equal')
ax.set_title("Particle Animation")
ax.set_xlabel("x")
ax.set_ylabel("y")
dot, = ax.plot([], [], 'ro', markersize=10); # semicolon to suppress output

counter = 0

# Create the particle as a red dot
dotA, = ax.plot([], [], 'ro', markersize=10)
dotB, = ax.plot([], [], 'bo', markersize=10)

counter_text = ax.text(-9.5, 9, "")

# Initialization function for animation
def init():
    dot.set_data([], [])
    return dot,

# Update function for each frame
def update(frame):
    global counter
    particleA.update_position()
    particleB.update_position()

    dotA.set_data([particleA.r[0]], [particleA.r[1]])
    dotB.set_data([particleB.r[0]], [particleB.r[1]])

    counter_text.set_text(f"Collisions: {counter}")

    #collision detection and response
    global naderen 

    vA, vB = particleA.v, particleB.v
    rA, rB = particleA.r, particleB.r
    naderen = np.dot(vA - vB, rA - rB)   # < 0 betekent: ze bewegen naar elkaar toe

    if particleA.collide_detection(particleB) and naderen < 0:
        vA, vB, mA, mB, rA, rB = particleA.v, particleB.v, particleA.m, particleB.m, particleA.r, particleB.r
        vA_new = vA - 2 * mB / (mA + mB) * np.dot(vA - vB, rA - rB) / (1e-12+np.linalg.norm(rA - rB))**2 * (rA - rB)
        vB_new = vB - 2 * mA / (mA + mB) * np.dot(vB - vA, rB - rA) / (1e-12+np.linalg.norm(rB - rA))**2 * (rB - rA)
        particleA.v = vA_new
        particleB.v = vB_new
        counter += 1


    # wall collision detection and response
    if particleA.r[0]**2>100: # Check if particle is outside the bounds, np.abs could be used but is slower
        particleA.v[0] = -particleA.v[0]

    if particleA.r[1]**2>100: 
        particleA.v[1] = -particleA.v[1]
        ### YOUR CODE HERE ###

    dot.set_data([particleB.r[0]], [particleB.r[1]])
    if particleB.r[0]**2>100: 
        particleB.v[0] = -particleB.v[0]

    if particleB.r[1]**2>100: 
        particleB.v[1] = -particleB.v[1]

    return dot, counter_text

# Create animation
ani = FuncAnimation(fig, update, frames=range(200), init_func=init, blit=True, interval=50)

# For Jupyter notebook:
from IPython.display import HTML
HTML(ani.to_jshtml())
```

# Exercise 17 




```python
print(f"Het aantal botsingen tussen de deeltjes is gelijk aan {counter}")
```
