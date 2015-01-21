Here you can select the dataset you want to cluster. 

Input data matrix should be in a plain text and tab-separated file as following: 

```
#NAMES  Cond1    Cond2   Cond3   Cond4   Cond5  Cond6
gen1	-3.06	-2.25	-1.15	-6.64	0.40	1.08
gen2	-1.36	-0.67	-0.17	-0.97	-2.32	-5.06
gen3	-0.17	0.48	1.23	1.52	1.11	
gen4	-2.00	-0.64	-0.29	0.08	-1.00	
gen5	0.93	1.29	-0.23	-0.74	-2.00	-1.25

```

Matrix *rows* correspond to genes and matrix *columns* correspond to conditions (arrays).
All the data items must be separated by *tabulators*. 
There is no special character for missing values, simply leave these places empty. 
All lines beginning with "#" are treated as commentaries. The first one with *#NAMES* is *mandatory*.