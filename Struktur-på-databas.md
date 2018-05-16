### Innehåll:
Blommor.xlsx innehåller 15 stycken exempelväxter, för att visa hur databasen är uppbyggd.\
Blommor.txt är så appen vill ha databasen och finns under assets. (tabbbegränsad, UTF-8)\
### Info:
Utöver denna databas så måste strings.xml innehålla alla tillgängliga regioner, kategorier, underkategorier och familjer. Så koppling mellan databas/lista, meny och aktiviteter kan ske lättare. 

### Kolumner:
•	**Namn**: Växtens vanligaste namn \
•	**Bild_id**: Unikt namn till varje växt\
•	**Färger**: Blommans färger, särskiljs med mellanslag\
•	**Alternativa namn**: Andra namn växten har, särskiljs med kommatecken\
•	**Latinska namn**: Simplifierat latinskt namn, visar bara ett namn (hela strängen) \
•	**Regioner**: Regioner som växten finns. En punkt (”.”) efter en bokstav/region indikerar att växten är sällsynt där. Varje sträng måste sluta med ett tecken, därav strecket (”-”). Se Regionsindelning.PNG för beteckningsinfo\
•	**Höjd**: Växtens höjd i cm  \
•	**Familj**: Växtens tillhörande familj  \
•	**Utbredning**: Var växten finns i beskrivet i text \
•	**Blomstertid**: Vilka månader växten blommar (om alls), särskiljs med mellanslag, skrivs i HEX\
•	**Kategorier**: Liknande växter eller kategorier som finns. Begränsat till max tre stycken  \
•	**Beskrivning**: Annan information om växt, redigerbar för användare, tecknet ”#” kan användas för att köra in ett ”enter” i texten \
•	**Kronblad**: Antal kronblad växten har. 0 = Saknar/syns ej, 1 = Varierar, 3 = tom 3 st, 4 = 4, 5 = 5, 6 = from 6 st, 9 = asymmetrisk/annat, ”no” indikerar att data ej finns --> redigerbar för användare\

![Regionsindelning](https://i.imgur.com/yln9ohP.jpg?1)
