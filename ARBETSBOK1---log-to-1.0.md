* 20-maj																									
* *tumnaglar - går ej att implementera. Bilderna som laddas i Gridview går efter id i drawable katalogen. Därför måste tumnaglarna redan finnas i drawable katalogen.																									
* 21-maj																									
* *Sortera arraylistan. kan vara bra att sortera efter längd o blomtid etc. Obs! den som ska vara först kommer sist.																									
* *lägg till en lång text i datafilen --> objektet																									
* *grundläggande presentering av blomma i floweractivity																									
* *lägg till info om blommor(9st)																									
* *Gör bilden klickbar :)																									
* 23-maj																									
* *filter... behöver lyckas med radiobox klickningen. en färg räcker, en höjd räcker																									
* 24-maj																									
* *Gör att utifrån månandens siffror skapa tex "Maj-Augusti"---- Detta sparar arbete med att lägga in blommorna																									
* *gör klart månadsfilter och färgfilter ska ha contains, inte equal																									
* *lägg till en katogeri som heter "alla" i filter, fixa också icons i färg, behövs det vekligen ännra färg?																									
* 27-maj																									
* *Swipa i blomvyn																									
* *större bilder.... kan se olika ut beroende på upplösningen, fokuserade på 1440p o 1080p.																									
* 28-maj																									
* *Lade till kommentarer i koden																									
* 2-jun																									
* *"Navigation drawer" har lades till "brower_activity". 																									
* 5-jun																									
* *fixa collabsable menu i navigation drawer för filter... GE UPP. fixa spinner i actionbar istället i värsta fall, ha det som det va!																									
* ...nej till spinner!!!																									
* *lägg till favoriter  //favoriterna sparas även om appen stängs av :)																									
* *bilderna i gridview kan vara mindre om det hjälper lagget, alltså får det bli två tumnagalar till varje blomma																									
* 7-jun																									
* *skapa huvudmeny... bläddra, om, inställningar, favoriter, med ikoner:)... gör simpel, som allsvenskan appen																									
* 9-jun																									
* *lägg till sortera knappar... blomtid, namn, ,höjd vad mer?																									
* 11-jun																									
* *Bugg,fixa så den blomma som är sista ska alltid vara först //Den första i listan är en dummy(vet ej varför)																									
* *sortera efter höjd, fungerar inte just nu.																									
* *SettingsActivity, "visa antal kolumner" slider. I adapter classen ändras imageviews egenskaper beroende på hur många kolumner som ska vissas. I Browseactivity sköter metoden Displaylist antal kolumner som ska visas.																									
* *länka samman huvudmeny med favoriter...																									
* *Cloud-filen laddas ner varje gång mainactivity körs, cloudfilen skickas vidare till browseractivity och där den updaterar description.element i blomlistan.																									
* 12-jun																									
* *FloatingActionMenu för "redigera", "bild" och "rappotera". Fick göra en fuling för "redigera", att ha två menyer på samma ställe där bara en visas itaget.																									
* *Redigerbar "beskrivning". Textview och Editview i samma vy. textview tilldelas editviews innehåll. Skiljer dem sig åt skapas en txtfil på interndisken på mobilen. med namn "id + randomnumber + .txt", skulle det vara samma namn sparas inte filen. filen skickas sedan upp till webservern. Filen tas sedan bort från mobilen.																									
* 13-jun																									
* *Dubbelpress för att avslut																									
* *kommenterat all kod																									
* *fixat mängder med buggar och många små förbättringar																									
* 17-jun																									
* *lägg till färgen grön och violetta																									
* *Låta användaren lägga till bilder till blomma																									
* *"cannot read" byt till "ingen anslutning"... kolla internetupppkoppling innnan "send to server"																									
* *lägga till en pop-up ruta när man trycker på "redigera text" som beskriver innbörden av verktyget, samt att man kan trycka "ok" och "ok, visa aldrig igen" 																									
* 25-jun																									
* *blommor tillagda  --> lagg i listan. "putextra" till floweractivity är en del av källan																									
* 29-jun																									
* *lägg till Län																									
* *klickar man på zoom, ska floatbar försvinna och/eller om man ska kunna swipa																									
* 30-jun																									
* *bugg, går man i floweractivity och sedan tillbaka, så visas listan högst upp. källa/bakgrund: OnResume, och settingsactivity, då man ändrar visningsvy i setttings så måste listan uppdateras, vilket drabbar floweractivity. Lösning: skicka tillbaka data från settings som säger om vyn har blivit ändard.																									
* *bugg, trycker man på sortera och sedan filtererar listan, så sorterar den efter namn igen. ev lösning --> instansvariabel --> displaylist sorterar enligt instansvarialrn. //Fick bli sharedprefrenses istället																									
* 9-jul																									
* *över 100 växter har lagts till i projektet. Prestandan är detsamma. Saknas bild --> buggig visning på den raden. 																									
* Alla nya bilder är suddiga (förutom den stora bilden)--> är det för att jag använde 75% bildkvalité?																									
* *oncreate --> sätt sharedpref. till AZ-sortering																									
* *ta bort "ifRoom" i meny, orsakar buggar																									
* *Leftpadding på "desciption"																									
* *ta bort "add to gallery", orsakar att tomma bilder läggs till i galleriet																									
* *byt ut favoikonen till stjärnor																									
* *lägg till släkte																									
* *lägg till alternativa namn, höjd, släkte, i floweractivity																									
* 15-jul																									
* *snyggare shadow på popup																									
* *bugg, "visa aldrig igen" --> man kommer aldrig vidare																									
* *lägg till färgen lila																									
* *lade till saknade familjer																									
* *Sökfunktion																									
* *citattecken är fuckedup																									
* 20-jul																									
* *problem att öppna bläddra utan internet!																									
* *resetar vyn, redan när man börjar söka (utan att ens fylla i nåt)																									
* *söka utan submit --> fucked up																									
* *länka familjen																									
* 22-jul																									
* *"redigera text" ska vara en popupruta																									
* *länk till google bilder																									
* *lägg till en tom gridview för flerbilder… Gjorde den sedan osynlig, väntar med dennna funktion efter v1.0																									
* 23-jul																									
* *låta användaren "rapportera fel info om blommma"																									
* 25-jul																									
* *Inställningar, "hoppa direkt till månad/län"																									
* *presentera favoriter																									
* *helt nytt färgschema och många mindre UI förbättringar																									
* 1-aug																									
* *lade till 50 st buskar/ris/snår och träd																									
* *ta bort inom parantes																									
* *skaffa vit bakgrund i zommläget																									
* 2-aug																									
* *lägg till "se även" i flower activity																									
* *mörkare kanter på appiconen																									
* *skapade 4 tabs inuti "info"																									
* 4-aug																									
* *hämta epost från googlekonto samt ID																									
* *Info, färdig!																									
* *fixa lite fäger																									
* 5-aug																									
* *kommentera kod!																									
* *ta bort bakground --> helt laggfri? JA! Väldigt mycke bättre faktiskt. Återgärd: skala ner och drog ner kvalite på backgrund																									
* *beskurit alla bilder för att de ska se fina ut i 3kolumn vy och 4 kolumn vy																									
* 6-aug																									
* *bakgrund inte vit i tabsen																									
* *tabmenyn finns på mainactivity!, togs bort																									
* *göra klart drawer, ljusgrön istället för vit?																									
* *But namn till Sveriges växter																									
* *gör en clean install av appen, för att prova default inställningar																									
* *kolla 720p layouten																									