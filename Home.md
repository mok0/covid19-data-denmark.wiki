# Om IHAD scoren

IHAD scoren består af fire status indikatorer som hver fortæller dagens status i forhold til den foregående uge. Det er
- **I** for antal infektioner. De vurderes i forhold til daglige antal tests, så reelt beregnes den efter _Test Positivity Rate_ (TPR).
- **H** for antal hospitalsindlagte
- **A** for aktivt syge, dvs. hvor mange der er syge af COVID-19 lige nu.
- **D** for antal døde denne dag.

Hvis dagens tal er _større_ end gennemsnittet af de foregående 7 dage, får den en rød prik (🔴). Hvis dagens tal er _det samme_ som ugegennemsnittet, et gult hjerte (💛). Og hvis dagens tal er _mindre_ end ugegennemsnittet, et grønt hjerte (💚). Undtagelsen er at hvis dagens antal døde er nul, vil der altid være et grønt hjerte. Før sammenligningen af antal døde foretages der en ned- eller oprunding til et heltal.

Det letteste er måske at illustrere IHAD scoren med et eksempel (fra d. 10. november 2020): 

|                |Today	          | Prev. 7-day mean |	IHAD        |
| :------------- | :------------- | :--------------: | -----------: |
| nday           | 260            | 	             | 💚🔴🔴💛    |
| Test Positivity Rate (I) | 	12.97 ‰ | 16.15 ‰ | 💚 |
| Hospitalized (H) | 211 | 185.3 |🔴|
| Active (A)| 13959 | 13532.7 | 🔴 |
| Dead (D) | 3 | 3.3 | 💛 |

