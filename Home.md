Welcome to the COVID-19-simulation wiki!


# Modeling the Spread of Covid-19 Epidemy 
Among various mathematical methods for describing the spread of infectious diseases, the cellular automaton makes it possible to explicitly simulate both the spatial and temporal evolution of epidemics with intuitive local rules. 

Our simplified society is considered with varying parameters (sex ratio, age structure, population movement, incubation and treatment period, immunity…) 
Changing the arguments and coefficients we can simulate scenarios under different control strategies in, for example, 365 days.


## Introduction

There are a variety of factors that can make infectious diseases spread at an incredible rate (rapid globalization, frequent travel, and contacts between people, incubation period, people movements, hospital capacity, quarantine, the availability of vaccination). 

Our program provides an alternative to investigate virus spread mechanisms through theoretical modeling and  analysis.
That model can be used to show people how serious an infectious disease could be and provides helpful information for making decisions.


Heterogeneity
Immunity difference: A = fgender × fage  where the coefficients that depend on the gender and the age are previously defined in tables based on the investigations.
 
Neighbors  of X(i, j): N:  identical for each and corresponds to the infection risk ( influenced by the current local environment, and parallel computing is exerted on every cell simultaneously.)
 
Possibility of being infected: 



P - probability of X(i, j) be infected by X(m, n).
We divide the neighbors into two categories (by their distance): √2 or 1(higher probability to be infected) away from X(i, j).: 
 P = (r × (1 − A(i, j)))^(½) 

r -  infectivity of X(m, n) to X(i, j). 

pa - probability of becoming an asymptomatic - infected individual (from table)

q - people’s compliance with restrictions: qt = 0.7 − 0.1(Ct+1 − Ct)/(Ct 0.025)
 (qt - proportion of people who take effective prevention measures at time t)
(Ct+1 − Ct)/Ct - increase of confirmed numbers at time t + 1, 
related to the self-isolation proportion at time t. (C -  daily confirmed)

Individual States


Individualities:

S - susceptible individuals
Si - self-isolated individuals
I - infected people (not confirmed)
Ia - asymptomatic patients
C - confirmed individual
R - isolated
H - hospitalized individual

Hospitalized (H) individuals after treatment could be cured and have antibodies and become recovered (R), 
also, they can just die (D). 



Coefficients:
P - the possibility to transform from susceptible to infected (depends on  individuals’ immunity and neighbors)
pa - the possibility of becoming an asymptomatic patient.
T1 - incubation period (infected individual may infect others)
T2 - period between confirmation and hospitalization
U - confirmed individuals who get hospitalized.
T3 - period between hospitalization and recovery
k - hospitalized patients that are becoming terminal. 
q - self-isolated among susceptible individuals(just to control the process)

We create the society with n2 cells ( each may contain one individual or be empty), the state of the each person is represented in the different colors:

White - uninfected (S)
Gray - empty positions (N)
Blue - self-isolated (Si)
Yellow  - infected (I)
Red - confirmed(C)
Broun - recovered(R)
Orange - hospitalized (H)
Black - dead (D)
Yellow -  asymptomatic (Ia)
Green - recovered (R)

States changing

Interface


