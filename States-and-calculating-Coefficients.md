# Heterogeneity

### Immunity difference: 

A = fgender × fage  where the coefficients that depend on the gender and the age are previously defined in tables based on the investigations.
 
### Neighbors  of X(i, j): 

N:  identical for each and corresponds to the infection risk ( influenced by the current local environment, and parallel computing is exerted on every cell simultaneously.)

 
### Possibility of being infected: 

![](https://lh3.googleusercontent.com/-XxC5L_m6gEc5RAGuwDSnbckXS-b9yvlxdCyqOfUCpKAj9oLuInS27HneeMYBAI5GBcruw=s170)

P - probability of X(i, j) be infected by X(m, n).

We divide the neighbors into two categories (by their distance): √2 or 1(higher probability to be infected) away from X(i, j).: 

 P = (r × (1 − A(i, j)))^(½)

r -  infectivity of X(m, n) to X(i, j). 


pa - probability of becoming an asymptomatic - infected individual (from table)


q - people’s compliance with restrictions: qt = 0.7 − 0.1(Ct+1 − Ct)/(Ct 0.025)

 (qt - proportion of people who take effective prevention measures at time t)

(Ct+1 − Ct)/Ct - increase of confirmed numbers at time t + 1, 

related to the self-isolation proportion at time t. (C -  daily confirmed)

# Individual States

![](https://www.mdpi.com/processes/processes-09-00055/article_deploy/html/images/processes-09-00055-g001.png)

## Individualities:

S - susceptible individuals

Si - self-isolated individuals

I - infected people (not confirmed)

Ia - asymptomatic patients

C - confirmed individual

R - isolated

H - hospitalized individual


Hospitalized (H) individuals after treatment could be cured and have antibodies and become recovered (R), 
also, they can just die (D). 



# Coefficients:
P - the possibility to transform from susceptible to infected (depends on  individuals’ immunity and neighbors)

pa - the possibility of becoming an asymptomatic patient.

T1 - incubation period (infected individual may infect others)

T2 - period between confirmation and hospitalization

U - confirmed individuals who get hospitalized.

T3 - period between hospitalization and recovery

k - hospitalized patients that are becoming terminal. 

q - self-isolated among susceptible individuals(just to control the process)
