
### ImageAdapter.java
* **Titel**: Vertyg som publicerar en växts bild och namn i gridview-layouten i Browse
* **Inparametrar**: context, växtens bild-id, namnet på växten
* **Beskrivning**: \
Beroende på skärmupplösning och antal kolumner som ska visas behövs olika textstorlekar och ev. kapning av växtnamn ske. \
Samt behöver bildens storlek och kvalité ändras. Storleken för att layoutens skull och kvalité för att underlätta cpu-prestanda

### Browse.java
* **Titel**: Hanterar bläddrings-/favorit-vyn med presentering, filtrering, sortering och sökning av växter
* **Indata/Intent från MainActivity**: Visa favoriter, Uppdatera växter
* **Beskrivning**: \
•Skapar en lista av flowerobjekt utifrån en lokal txtfil.\
•Uppdaterar därefter flowerlist utifrån onlinefilen, om den nu har kommit något online.\
 •Läser in de olika visningsalternativen från settings och tilllämpar dessa.\
 •Hanterar knapptryckning från navigationdrawer-menyn.\
 •Hanterar toppmenyn som innehåller sökning, sortering och de fyra filteralternativen\
 •RefineList() metoden sköter filtrering och sortering av växter och sparar listan alltid i listan refinedList\
 •Hanterar automatisk filtrering och ikryssning av både nuvarande månad och vald region\
 •Startar floweractivity vid val av växt och skickar med aktuell blomlista för att kunna swipa mellan växterna

### DownloadTask.java
* **Titel**: Laddar ner fil från server
* **Inparameter**: url
* **Beskrivning**: \
Används för att hämta den senaste uppdateringen av onlinefilen som kan innehålla ny information om en eller flera växter

### Flower.java
* **Titel**: Get/Set Class, innehållande all information om en växt
* **Inparametrar**: 13 st, alla kolumner som finns med i databasfilen skickas in här från Browse.java
* **Delar**: Instansvariabler, constructor, Set & Getmetoder, därav metoden getMonth som omvandlar månaders HEXtal till läsbar text

### FlowerActivity.java
* **Titel**: Presenterar en enskild växt med dess egenskaper och text (OBS URL)
* **Indata/Intent från Browse**: lista på aktuella växter som behövs för att kunna swipa till nästa/föregående växt i aktiviteten
* **Beskrivning**: \
•	Hanterar tre menyer, drawmenu, topmeny och floating menu\
•	Visa information om växt\
•	Hantera in- och utzooming av bild\
•	Hantera swipning både i normalvy och i inzoomat läge\
•	Hanterar öppning av map_activity\
•	Låter användaren redigera växtens beskrivning, privat kommentar eller rapportera fel info om växt\
•	Låta användaren redigera ”antal kronblad” och automatisk laddar upp en uppdaterad version av onlinefilen på servern

### QuizMenu.java
* **Titel**: Hanterar val av quiz, samt start av quiz
* **Beskrivning**: \
•	Läser in txt-filen\
•	Skapar fyra spinners med valmöjligheter\
•	En kategori/familj/favoriter måste innehålla minst fyra växter\
•	Beroende på val av quiztyp startar klassen QuizActivty eller QuizPic. In skickas användarens val.

### SettingsActivity.java
* **Titel**: Hanterar Inställningar som kan göras av användare i appen
Alla inställningar lagras med sharedPreferences under settingsData
* **In- och utdata**: \
•	kol_change, Om ändring har skett i "antal kolumner" eller "visa scrollbar" ska detta skickas med när aktiviteten avslutas\
•	fromBrowse, Hanterar om användaren kommer från browseactivity, i så fall begränsas inställningar. Detta gjordes pga att det blev krångel när användaren kommer tillbaka till browse och användaren hade redan filterarat i listan som ska visas

* **Hanterar inställningar**: \
•	hoppa till vald region, lagras i String, "jump_to_region_position" och "jump_to_region" \
•	hoppa till aktuell månad, lagras i boolean, "jump_to_month" \
•	visa scrollbar, lagras i boolean, "scroll" \
•	Antal kolumner, lagras i int, "antalkolumner" \
•	sökalternativ, lagras i booleon, "swe", "lat", "alt" och "fam" \
•	googlekonto inloggning, användarnamnet lagras i "inloggad"\

### TabsPagerAdapter.java & PageFragment.java
* **Titel**: Hanterar antal och titel på flikar under Info/TabLayoutActivity. 
### TabLayoutActivity.java
* **Titel**: Var ursprungligen InfoActivity  
* **Beskrivning**: Skapar nödvändiga flikar med med TabsPagerAdapter och PageFragment. Hanterar design och interaktion på flikarna och alla flikarnas innehåll. Innehåller en utkommenterad flik ”röstning”, där användare kunde rösta på vad de ville se för uppdateringar i framtiden.

