## Nästa gång:																									
* Kommentera/rensa projekt																									
* Länka varje växt till artdatabasen
* byt ut bakgrund...																									
																									
## Framöver:																									
* *vad händer om man filterar, för ett filter i taget? Kan man ha fler filter då?							svar: ja, fungerande kod finns i browse																		
* *inställningar --> högupplösta bilder?																									
* *Ormbunkar --> ersätt "blominig" med nåt annat?																									
* *Filter & sortera ska visas i mitten av skärmen																					
* *Formulär för att lägga till växt																									
																									
## Framtiden:																									
* *I filter listan, ha antal blommor i parantes, på så sätt kan man sortera bätttre, tex om det bara finns en blomma som tillhör ett släkte																									
* *fråga efter fotografens namn, ej obligatorisk fält att fylla i. Och "info" om bild......confirmUploadPhoto																									
* *pausea kamera, vid avbrott //skulle vara bra och få gjort denna, men är inte helt nödvändig. problem med att kameran är i en ny activity och inte i FlowerActivity.																									
* *settings-->WIFI för ned tank, utökade bilder ligger online och låter valbart ladda ner dessa.																									

## Problem/Lösningar:
* *sök && filter/sort --> fungerar ej eftersom detta kräver ett till parameter till Refinedlist metoden																									
* *fixa så man kan zooma in på blomman				*nja, för att zooma krävs bitmap och inte imageview… bättre att ta en färdig från github																					
 																									
## Viktiga anmärkningar:																									
* *lokala databas filen som läses in är inte dynamisk... saknas sista fältat-->krash!																									
* *moln databas filen som läses in får max ha 10k tecken, går att ändra till vad man vill																									
* *backgrundsbilden upplösning/kvalite har betydelse om det laggar i browseactivitry																									
* *sökfunktionen söker alltid i hela flowerlist. Jag besluta att detta är bra, eftersom sökerman efter något så vet man vad man är ute efter. Det går lätt att lägga till så den väljer vilken lista den ska söka i. onQueryTextSubmit och den andra genom kolla om isFlowerListACtive först.																									
* *Det måste alltid finnas en blommor.txt på servern och observera att att man måste alltid sudda den sista entertecknet som uppstår																									
* *En växt får max ha 3 tillhörande kategorier. Går att fixa fler, men unvik 3+.																									