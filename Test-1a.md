
Kravspecifikation Storage 365

Senast uppdaterad: 2017-04-13
Version 1.2


Innehållsförteckning
1.	Introduktion	2
2.	Övergripande krav	2
[Skapa konto](Skapa konto)
3.1.	Krav	2
4.	Min profil	3
5.	Storage	3
5.1.	Lägg tlll storage	4
5.2.	Typ av storage	4
5.3.	Kategorier	4
5.4.	Bekvämligheter	5
5.5.	Virtuella annonser	5
5.6.	Betalningar till hyresvärd	5
6.	Meddelanden	5
7.	Hitta storage	6
7.1.	Lista storage/annonser	6
7.2.	Annons för objekt	7
7.3.	Detaljsida för objekt	7
7.4.	Efterlyses	8
8.	Bokningsförfrågningar och hyresavtal	8
8.1.	Flöde	8
8.2.	Krav	9
8.3.	Bokningsformulär	9
8.4.	Översikt med bokningsförfrågningar	10
8.5.	Översikt med hyresavtal	10
9.	Avtal och dokument	10
9.1.	Hantering av personuppgifter	10
9.2.	GDPR i korthet	11
10.	Förvaltning/superadmin	11
11.	Kundtjänst	12

# 1.0	Introduktion
Dokumentet bygger på workshops och prototyp.
Länk till prototyp https://projects.invisionapp.com/share/X5AD3ZP6Y#/screens/217798988

# 2.0	Övergripande krav
* Det ska vara enkelt att hyra ut storage
* Det ska vara enkelt att hyra storage
* Systemet ska vara säkert för hyresvärd och hyresgäst
* Systemet ska följa GDPR
* Systemet ska följa WCAG AA
* Systemet ska fungera i alla moderna webbläsare

3.	Skapa konto
1.	Användaren klickar på ”Skapa konto” 
2.	Användaren väljer Privat eller Företag
3.	Användaren loggar i med BankID.
4.	Användaren fyller i sina kontouppgifter (vad är obligatoriskt?)
a.	För- och efternamn + personnummer/organisationsnummer hämtas automatiskt. 
b.	E-postadress
c.	Mobilnummer
d.	Postadress
e.	Ladda upp bild/logotyp 
5.	Användaren accepterar användarvillkor och integritetspolicy. Länkar till dessa dokument.
6.	Användaren godkänner och kontot skapas
3.1.	Krav
•	18 år 
•	bankID

MiniUC är inte längre aktuellt eftersom BankID används.

Om användaren inte kan skapa ett konto hänvisas de till supporten. 
4.	Min profil/konto
•	Kontouppgifter 
o	Person
	För- och efternamn
	Personnummer
	E-postadress
	Mobilnummer
	Bild
o	Företag
	Företagsnamn
	Organisationsnummer 
	Kontaktperson (för- och efternamn)
	E-postadress
	Logga
o	Avsluta konto
o	Allmänna villkor och integritetspolicy
•	Kontakta kundtjänst

5.	Storage
•	Lägg till storage
•	Mina storage 
o	Storage jag hyr
	Garageplats X
	Båtplats Y
o	Storage jag hyr ut:
	Storage X
•	Redigera storage
•	Kopiera storage
•	Ta bort storage
•	Tända och släcka annonser? Eller dölj storage?
	Storage Y
o	Bokningsförfrågningar (HV/HG)
	Pågående (hyresvärd ska säga ja eller nej)
	Godkända av hyresvärd med hyresavtal som väntar på betalning
o	Kvitton / Hyresavtal (HV/HG)
	Pågående
	Avslutade 
•	Guider
•	Statistik
5.1.	Lägg tlll storage
Inloggad användare kan lägga till valfritt antal storage. 
1.	Användaren klickar på ”Nytt storage”
2.	Användaren fyller i:
a.	Namn på storage
b.	Beskrivande text 
c.	Storlek (antal kvm)
d.	Plats (stad/område)
e.	Adress (viss först efter betald bokning)
f.	Vad som kan förvaras 
(kryssrutor med alla kategorier). Dessa blir automatiskt annonser.
g.	Bekvämligheter (inomhus, utomhus, tillgång till egna nycklar, larm, kameraövervakning)
h.	Fakta om storage
i.	Takhöjd (meter)
ii.	Portmått (bredd*höjd)
iii.	Temperatur
i.	Tillgängliga datum (från och till markeras via kalender)
j.	Hyrs ut per kvadratmeter eller hela storage 
k.	Pris: m2 per dag (i annonsen visas månadspris)
3.	Laddar upp bilder (bilder bör ej vara utomhus)
4.	Förhandsgranska 
5.	Publicera med kvittens
5.2.	Typ av storage
•	Mark
•	Container
•	Förråd
•	Garage 
•	Lada
5.3.	Kategorier
•	Bil
•	Båt
•	Husbil/husvagn
•	Motorcykel/moped
•	Vatten/snöskoter
•	Kartonger 
•	Möbler
•	Övrigt

5.4.	Bekvämligheter
•	Inomhus
•	Utomhus
•	Varmt
•	Kallt
•	El
•	Nycklar
•	Kamera
•	Vatten
•	Larm

5.5.	Virtuella annonser 
En annons skapas automatiskt för varje kategori som är ikryssad i storage. 

Hyran är baserad på pris per kvadratmeter som omvandlas till kvadratmeterpris/månad i annonsen, t. ex. 50 kr per kvm/månad.

Inställningar i Storage uppdaterar alla annonser.

5.6.	Betalningar till hyresvärd
Måste hyresvärden ange bankuppgifter i Storage365 för att få betalning för storage? Eller måste de skapa konto på Stripe? I så fall bör det vara med som obligatorisk uppgift när ett storage läggs till.


6.	Meddelanden
Under ”Meddelanden” kan hyresvärd och hyresgäst:
•	Läsa meddelanden
•	Svara på meddelanden
•	Filtrera per storage och hyresgäst/hyresvärd
•	Välja SMS och e-postavisering?

Personuppgifter i meddelanden måste hanteras enligt GDPR.
7.	Hitta storage
Sökning av objekt visas publikt och för inloggade. 
Listan visar alla objekt men kan sorteras/filtreras för att göra ett urval.
7.1.	Lista storage/annonser
1.	Fritextsök 
2.	Vad vill du förvara? 
a.	Kryssrutor för kategorier: 
i.	Bil
ii.	Båt
iii.	Husbil/husvagn
iv.	Motorcykel/moped
v.	Vatten/snöskoter
vi.	Kartonger 
vii.	Möbler
3.	Var? Plats
a.	Min nuvarande plats
b.	Områden nära mig
c.	Välj ort
i.	Hela Sverige
ii.	Norrland
iii.	Jämtland
iv.	…
4.	När? 
a.	Från datum
b.	Till datum 
5.	Filtrera på:
a.	Bekvämligheter
i.	Inomhus
ii.	Utomhus
iii.	Varmt
iv.	Kallt
v.	El
vi.	Nycklar
vii.	Kamera
viii.	Vatten
ix.	Larm
b.	Tilläggstjänster
i.	Vaxning
ii.	Motortvätt
iii.	…
c.	Privat
d.	Företag
6.	Sortering 
a.	Nyast  
b.	Pris, billigast först 
c.	Storlek
d.	Rating på hyresvärd 
e.	Portmått, störst först
7.	Resultatlista
a.	Visar alla objekt, nyast först som default
7.2.	Annons för objekt 
Varje storage består av automatskapade annonser som listas i sökresultatet. 

Annonsen innehåller:
1.	Rubrik (storage + kategori)
•	Bild
•	Pris per kvadratmeter/månad
•	Storlek kvm (endast om hela storage hyrs ut)
•	Plats
•	Bekvämligheter 
•	Ledigt/Fullt (anges manuellt av hyresvärden per storage) 
•	Företag/Privat + rating för hyresvärd
•	Länkar till objektets detaljsida med mer information
7.3.	Detaljsida för objekt
Varje objekt har en detaljsida med fördjupad information om objektet och knapp till bokningsförfrågan.

Detaljsidan innehåller:
•	Rubrik
•	Beskrivande text
•	Bilder
•	Pris per kvadratmeter/månad
•	Storlek kvm (endast om hela storage hyrs ut)
•	Plats, se området på karta
•	Bekvämligheter 
•	Ledigt/Fullt (anges manuellt av hyresvärden per storage)
•	Företag/Privat + rating för hyresvärd

Detaljerad information: 
Plats: 		Bälinge 
Storlek: 		30 m2
Takhöjd: 		3 m
Portmått (b/h): 	4m*2,4m
Temperatur (ca): 	20 C

Se tilläggstjänster:
•	Vaxning
•	Motortvätt

Funktionalitet:
•	Knapp ”Bokningsförfrågan” (kräver att du loggar in)
•	Skicka meddelande till hyresvärd för prisuppgift eller annan fråga (kräver att du loggar in)
•	Tipsa/dela på twitter/FB/e-post/sms…
•	Anmäl annonsen: mejl till info@storage.se. Superadmin kan ta bort/spärra annonsören/storageägaren
7.4.	Efterlyses
Om sökningen inte får någon träff visas text om ”Efterlyses” och kontaktinformation till info@storage365.se


8.	Bokningsförfrågningar och hyresavtal
En besökare kan skicka en prisförfrågan för tilläggstjänster till hyresvärden via Meddelanden. 

Besökaren kan också göra en bokningsförfrågan via detaljsidan för objektet. Hur fort hyresvärden svarar kan komma att påverka hyresvärdens rating (version X).
8.1.	Flöde
1.	En användare söker efter ett förvaringsutrymme och öppnar detaljsidan för objektet.
2.	Användaren klickar på knappen ”Bokningsförfrågan” som finns på objektets detaljsida.
3.	Användaren loggar in / skapar konto på Storage365 via BankID
4.	Efter inloggning visas bokningsformuläret för objektet. Hyresgästen fyller i alla uppgifter, väljer tilläggstjänster och klickar på ”Skicka bokningsförfrågan”. Inskickade bokningsförfrågningar visas i Storage365.
5.	Bokningsförfrågan visas för hyresvärden i Storage365. Hyresvärden får sms och e-postavisering om inkommen bokningsförfrågan med länk till Storage365 och aktuell bokningsförfrågan.
6.	Hyresvärden loggar in i Storage365 och godkänner eller nekar bokningsförfrågan. 
a.	Godkänd bokningsförfrågan: 
i.	Hyresvärden godkänner hyresavtalet när bokningsförfrågan godkänns.
ii.	Hyresgästen får ett e-postmeddelande med länk till Storage365. Länken leder till bokningsförfrågan med hyresavtalet, pris och knapp för att betala. Genom att betala accepterar hyresgästen hyresavtalet.
iii.	Hyresgästen betalar via Stripe. Hela beloppet betalas på en gång.
iv.	När betalningen är genomförd skickas bokningsbekräftelse/kvitto till hyresgäst och hyresvärd. Bokningsbekräftelsen innehåller hyresavtalet och kvitto på betalning samt adressuppgifter till Storage/förvaringsplatsen. Denna information lagras också under ”Hyresavtal/Kvitton” för både hyresgäst och hyresvärd. Samtliga hyresavtal lagras i Storage365 och är tillgängliga för superadmin.
b.	Nekad bokningsförfrågan: 
Hyresvärden anger skäl för att neka. Hyresgästen får ett e-postmeddelande med ett mejl med information om att bokningsförfrågan nekades. Samma information visas under ”Meddelanden” i Storage365.
8.2.	Krav
•	Hyresvärden måste kunna godkänna eller neka och lägga till svarstext för nekad. 
•	Hyresvärden måste kunna se och godkänna avtalet (det måste framgå att hyresvärden ingår ett avtal när hen godkänner)
•	Hyresgästen måste se avtalet när bokningsförfrågan är godkänd, både i storage365 och via e-postmeddelande.
•	Hyresgästen måste se pris och kunna betala (det måste framgå att hyresgästen ingår ett avtal när hen betalar)
•	Hyresvärd och hyresgäst får e-postaviseringar med länk till storage365
8.3.	Bokningsformulär
Bokningsförfrågan innehåller:
•	Information om storage/förvaringsplatsen (annonsens rubrik + id?)
•	Information om objektet som ska förvaras:
o	Typ av objekt (kategori kanske kan hämtas från vald annons) 
o	Längd * bredd 
o	Övrig information
o	Bild på det som ska förvaras
o	Ev. Försäkringsnummer
•	Datum för check in / check out
•	Önskade tilläggstjänster
o	Ange typ av motor och storlek (längd*bredd) på båt. 
Extra fält med 3-4 frågor (obligatoriskt om det gäller båt)
•	Uppgifter om hyresgästen (hämtas automatiskt från konto?)
o	För- och efternamn
o	Personnummer
o	E-postadress
o	… fler personuppgifter?

8.4.	Översikt med bokningsförfrågningar
Ska bokningsförfrågningar bli en egen funktion och hamna under ”Storage > Bokningsförfrågningar” eller samlas under Meddelanden? 

Bokningsförfrågningar (HV/HG):
•	Pågående (hyresvärd ska säga ja eller nej)
•	Godkända av hyresvärd med hyresavtal som väntar på betalning


8.5.	Översikt med hyresavtal
Ska tecknade hyresavtal bli en egen funktion och hamna under ”Storage > Hyreavtal” eller samlas under Meddelanden? 

Hyresavtal (HV/HG/Superadmin):
•	Pågående
•	Avslutade 

Önskemål
•	Påminnelser till HV och HG när avtalen snart går ut.

9.	Avtal och dokument
•	Allmänna villkor för hyresgäst och hyresvärd och användarvillkor för konto
•	Integritetspolicy: Storage365 hantering av personuppgifter
•	Hyresavtal mellan hyresvärd och hyresgäst (kombination av allmänna villkor och hyresavtal)
•	Information om cookies

9.1.	Hantering av personuppgifter
•	Användaren godkänner allmänna villkor och integritetspolicy innan kontot skapas.
•	Allmänna villkor och integritetspolicy finns tillgängligt på Storage365.
•	Det ska tydligt framgå hur personuppgifter samlas in och används
•	Personuppgiftsavtal mellan Rackfish och Storage365
•	Krav på dataportabilitet (användare ska kunna exportera sina uppgifter)
•	Krav på intern dokumentation som kan ges till Datainspektionen
•	Rutiner för att sammanställa och lämna ut uppgifter till användare måste finnas.
•	Rutiner för incidentrapportering 

Om allmänna villkor och integritetspolicy ändras måste användarna notifieras.
•	E-post till kontoinnehavare 
•	Promt när de loggar in: Jag accepterar villkoren…
9.2.	GDPR i korthet

Personuppgift
•	”All slags information som direkt eller indirekt kan hänföras till en fysisk person som är i livet räknas som personuppgifter. Även bilder (foton) och ljudupptagningar på individer som behandlas i dator kan vara personuppgifter även om inga namn nämns. Krypterade uppgifter och olika slags elektroniska identiteter, som exempelvis IP-nummer, räknas som personuppgifter om de kan kopplas till fysiska personer.”
•	Notera att personuppgifter kan vara både strukturerad i olika IT-system, men även ostrukturerade som i medarbetares datorer i Word, Excel, e-mail och chattar.

Principer
•	Laglighet, korrekthet och öppenhet
•	Ändamålsbegränsning
•	Uppgiftsminimering
•	Korrekthet
•	Lagringsminimering
•	Integritet och konfidentialitet
•	Ansvarsskyldighet

Registrerades rättigheter
•	Information och registerutdrag
•	Rättelse och radering
•	Begränsning av behandling
•	Dataportabilitet
•	Invändning mot behandling
•	Motsätta sig automatiserad behandling

10.	Förvaltning/superadmin 
Superadmin kan:
•	Se samtliga hyresavtal lagras i Storage365 
•	Se användarhistorik, inloggningar etc.
•	Administrera GTM
•	Hantera användarkonton/profiler
o	Ange arvode % per profil 
o	Provision, högre placering i sökmotorn 
•	Stänga användarkonton
•	Stänga ner storage/annonser
•	Skapa bokningsförfrågan för användare
•	Lägga till nya kategorier i systemet?

Övrigt
•	Hemsida
•	Ladda ner app (version X)


11.	Kundtjänst
•	Support
•	Guider
•	Avtal
•	Policys 
•	Beskrivning av tjänster
•	Information om säkerhet
•	Kontaktinformation

