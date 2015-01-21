* This data is optional. 
* Input data matrix should be in a plain text and tab-separated file as following: 

```
gen1	-3.06	-2.25	-1.15	-6.64	0.40	1.08
gen2	-1.36	-0.67	-0.17	-0.97	-2.32	-5.06
gen3	-0.17	0.48	1.23	1.52	1.11	
gen4		1.61	-0.27	0.71	-0.62	0.14
gen5	2.09	2.12	2.62	1.95	1.04	2.18
gen6	0.20	-3.06	-0.03	0.64	0.84	
gen7	-2.00	-0.64	-0.29	0.08	-1.00	
gen8	0.93	1.29	-0.23	-0.74	-2.00	-1.25
gen9	0.88	0.31	-0.22	3.25		
gen10	0.71	1.03	-0.25		1.03
```

* Things to take into consideration:
 * Matrix *rows* correspond to genes and matrix *columns* correspond to samples (arrays).
 * All the data items must be separated by *tabulators*. 
 * missing values are not allowed here. You can use  Preprocessing for either get rid of them or imputing the values.
 * This matrix doesn't include information about *#NAMES*. We want to predict this information.
