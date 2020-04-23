Welcome to the storprojekt20 loggbok!
## 2020-04-23
### Vad jag har gjort idag
* Kommenterat och dokumenterat min kod enligt yardoc. Hittills är endast model.rb dokumenterad, men jag hoppas kunna färdigställa app.rb och kolla med Emil hur jag ligger till innan veckan är slut.
### Vad jag ska göra nästa gång
* Dokumentera app.rb och mina routes.
* Kolla med Emil hur jag ligger till, om något behöver kompletteras eller om jag kan anse mig själv färdig med projektet.

## 2020-04-02
### Vad jag har gjort idag
* Färdigställt min kod genom att ta bort redundant eller oanvänd kod.
* Funderat på hur jag, om på något sätt skulle göra projektet om jag gjorde om det. Jag kom fram till att jag antagligen hade haft ett separat TABLE för varje klass, istället för att ha det kopplat i mitt user-TABLE. Det hade gjort det mer lättläst. Jag hade antagligen också varit mer konsekvent bland mina kolumnnamn i olika TABLES för de delar som kan anses vara lika.
### Vad jag ska göra nästa gång
* Kolla med Emil hur jag ligger till, om något behöver kompletteras eller om jag kan anse mig själv färdig med projektet.

## 2020-03-26
### Vad jag har gjort idag
* Patchat upp sätt att komma in på sidan utan en fullständig profil genom att ändra på sökvägen.
* Gjort ett väldigt primitivt sätt att hindra användare att försöka logga in många gånger genom att undersöka senaste loginförsöket med en Time.now
* Utökat antalet sidor som man kan nå utan ett session[:id] då before() do hindrade att man kunde gå vidare med sin profil
### Vad jag ska göra nästa gång
* Jag känner mig relativt färdig med koden, då jag endast behöver flytta en funktion från app.rb till model.rb för att sedan kunna rensa och snygga upp koden.
* Lägga in och ladda upp mitt ER-diagram

## 2020-03-19
### Vad jag har gjort idag
* Fixat en before() do som ser till att du behöver vara inloggad för att kunna nå vissa sidor. Sidorna som du inte behöver vara inloggad för är de sidorna som man ännu inte är inloggad på, exempelvis "/" eller "/sign_up".
* Jag har försökt reorganisera så att man inte kan komma längre än first_login och komplettera sin profil om man inte har gjort det än samt inte är admin.
### Vad jag ska göra nästa gång
* Fixa min first_login så att du inte kan skapa ett konto och komma in utan att färdigställa ditt konto
* Om jag hinner, göra en timer-baserad funktion som ser till att du inte kan logga in hur många gånger som helst under en viss tidsperiod.

## 2020-03-12
### Vad jag har gjort idag
* Fortsatt dela upp min app.rb i app.rb och model.rb
* Haft ett betygssamtal med Emil angående mitt projekt
### Vad jag ska göra nästa gång
* Fixa min first_login så att du inte kan skapa ett konto och komma in utan att färdigställa ditt konto
* Om jag har tid, kontrollera att min sida inte är tillgänglig utan att ha loggat in genom en before().

## 2020-03-05
### Vad jag fick för feedback
* 
### Vad jag har gjort idag
* Hjälp mina klasskamrater då Samuel inte var kunnig nog inom området för att hjälpa till
* Länkat min CSS korrekt
### Vad jag ska göra nästa gång
* Fixa min first_login så att du inte kan skapa ett konto och komma in utan att färdigställa ditt konto
* Förhoppningsvis färdigställa uppdelningen
* Snygga till koden
* Om jag har tid, kontrollera att min sida inte är tillgänglig utan att ha loggat in.

## 2020-02-27
### Vad jag har gjort idag
* Fortsatt dela upp min app.rb till app.rb och model.rb
* Bug-fixat problem som har uppstått vid övergången
* Gjort att admin kan ordna options efter olika parametrar
### Vad jag ska göra nästa gång
* Förhoppningsvis färdigställa uppdelningen
* Snygga till koden


## 2020-02-20
### Vad jag har gjort idag
* Försökt komma igång igen efter lovet
* Börjat med att dela in min app.rb i en model.rb
### Vad jag ska göra nästa gång
* Fortsätta dela upp min kod

## 2020-01-30
### Vad jag har gjort idag
* Gjort att admin kan ta bort alternativ
### Vad jag ska göra nästa gång
* Göra det mer strukturerat för admin att få en överblick över alla alternativ
* Ändra error-flowet genom notiser istället för en separat sida


## 2020-01-28
### Vad jag har gjort idag
* Sett till att man kan räkna rösterna som varje alternativ har
* Sett till att man tar bort gamla röster från att räknas
### Vad jag ska göra nästa gång
* Göra admin-rättigheter att kunna ta bort alternativ från att röstas på


## 2020-01-23
### Vad jag har gjort idag
* Färdigställt systemet för att rösta på olika alternativ för olika användare
### Vad jag ska göra nästa gång
* Göra ett sätt att räkna antalet röster på och visa upp det
* Göra så att man inte kan skapa redan existerande alternativ för enskilda personer
* Ge admin-rättigheter att ta bort alternativ

## 2020-01-22
### Vad jag har gjort idag
* Skapat ett admin-inlogg som ska ha mer rättigheter
* Gjort att man kan skapa nya alternativ att rösta på
* Skapat ett relation-table där jag ska se vem som har röstat på vad för varje person. Också i förebyggande syfte så att jag ska kunna se att man inte röstar på två olika alternativ för samma person.
### Vad jag ska göra nästa gång
* Göra ett sätt att räkna röster på, visa upp vem man har röstat på, o.s.v

## 2020-01-17
### Vad jag har gjort idag
* Bestämt vad jag ska göra för projekt
* Försökt bestämma något sorts flöde för hemsidan
* Skapat databas med tabeller och utökat dem allt-eftersom jag har skrivit mer kod
### Vad jag ska göra nästa gång
* Skapa röst-systemet där man kan rösta på och lägga till alternativ
* Om jag hinner ska jag börja på admin-rättigheter som att ta bort användare eller alternativ