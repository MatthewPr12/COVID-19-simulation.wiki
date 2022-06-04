# States Changing
There are 8 states for each person(which is represented as a cell on the grid)
0. S - susceptible
1. N - None (No human on the place)
2. Si - self-isolated
3. I - infected
4. C - confirmed
5. R - recovered
6. H - hospitalised
7. D - dead
8. Ia - asymptomatic infected

The state of an individual are updated as follows:
1) When the individual is susceptible, the possibility of being infected at time t can be calculated as mentioned above, and then, whether the individual transitions to being infected (3 or 8) is determined by both itself and its neighbors. If the individual is changed from 0 to 3, then, T1(i, j, t) will be changed from 0 to 1, and the record of the infected duration of this individual begins. If the individual is changed from 0 to 8, then T4(i, j, t) will be changed from 0 to 1, and the record of the asymptomatic infected duration of this individual begins;
2) When the cell is empty or the individual is self-isolated, respectively, their state will be constant;
3) When the individual is infected and T1(i, j, t) exceeds T1, the individual will be confirmed, and state will become 4; then, 
T2 (i, j, t) will change from 0 to 1 and begin to record the confirmed duration, and T1(i, j, t) will return to 0;
4) When the individual is infected without symptoms, and T4 (i, j, t) exceeds T1 + T2, the individual will recover and the state will become 5; T4 (i, j, t) will return to 0;
5) When the individual's state is confirmed(4), T2 (i, j, t) reaches T2, and the individual will be hospitalized (6). After obtaining hospital care, the patient may recover (5) with the probability of u.
6) When the individual is hospitalised (6), and T3(i, j, t) reaches T3, the infection becomes fatal and the individual becomes dead(7) with the probability of k; otherwise, patients will recover after treatment (5).


