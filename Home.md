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

Conclusion
Our model for simulating and analyzing epidemic evolution represents the simplified society.
That is a two-dimensional array for the plane with people inside it (with the probability that we need)

Heterogeneity for each human is calculated depending on his  parameters (sex ratio, age structure, individual immunity, incubation and treatment period…). 

Using that model we can show how important could be self-isolation and 
diagnostic testing for preventing the spread of infections.

The improved version of that model can also help in reaching the decisions for the pandemic cases in the future.


References 
1. The World Health Report 2013. Available online: https://www.who.int/publications/i/item/9789240690837 (accessed on 20 October 2020). 
2. Andrews, J.R.; Basu, S. Transmission dynamics and control of cholera in Haiti: An epidemic model. Lancet 2011, 377, 1248–1255. [CrossRef] 
3. Cooper, B.S.; Lipsitch, M. The analysis of hospital infection data using hidden Markov models. Biostatistics 2004, 5, 223–237. [CrossRef] [PubMed] 
4. Brossette, S.E.; Sprague, A.P.; Hardin, J.M.; Waites, K.B.; Jones, W.T.; Moser, S.A. Association Rules and Data Mining in Hospital Infection Control and Public Health Surveillance. J. Am. Med. Inform. Assoc. 1998, 5, 373–381. [CrossRef] [PubMed] 5. Anderson, S.; Harper, L.M.; Dionne-Odom, J.; Halle-Ekane, G.; Tita, A.T.N. A decision analytic model for prevention of hepatitis B virus infection in Sub-Saharan Africa using birth-dose vaccination. Int. J. Gynecol. Obstet. 2018, 141, 126–132. [CrossRef] [PubMed] 
6. Kermack, W.O.; McKendrick, A.G. A contribution to the mathematical theory of epidemics. Proc. R. Soc. Lond. Ser. A Math. Phys. Sci. 1927, 115, 700–721. 
7. Duque, D.; Morton, D.; Singh, B.; Du, Z.; Pasco, R.; Meyers, L.A. Timing social distancing to avert unmanageable COVID-19 hospital surges. Proc. Natl. Acad. Sci. USA 2020, 117, 19873–19878. [CrossRef] 
8. Biswas, H.A.; Paiva, L.T.; De Pinho, M.D.R. A SEIR model for control of infectious diseases with constraints. Math. Biosci. Eng. 2014, 11, 761–784. [CrossRef] 
9. Liu, J.; Zhang, T. Epidemic spreading of an SEIRS model in scale-free networks. Commun. Nonlinear Sci. Numer. Simul. 2011, 16, 3375–3384. [CrossRef] 
10. Naresh, R.; Sharma, D.; Tripathi, A. Modelling the effect of tuberculosis on the spread of HIV infection in a population with density-dependent birth and death rate. Math. Comput. Model. 2009, 50, 1154–1166. [CrossRef] 

