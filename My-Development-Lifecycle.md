### Analyseren

***

Voor het analyseren van deze taak heb ik samen met mijn groepje een briefing gekregen van de opdrachtgever. Het doel van deze briefing was grip krijgen op de taak door kennis te maken met de opdrachtgever en een beeld te krijgen van de opdracht.

**De user story die ik heb gekozen:**
* _Als buurtbewoner van Amsterdam Oost wil ik kunnen zien welke stekjes momenteel in de stekjeskast zitten, zodat ik kan overwegen een stekje om te ruilen._

Hiervoor heb ik inspiratie op het internet gezocht naar verschillende overzicht pagina’s/shop-pagina’s.

Ook heb ik samen met onze groep een debriefing voor de opdrachtgever geschreven. (zie bijlage hieronder)

[debriefing-buurtcampus-squad-b.pdf](https://github.com/rosahoffer/the-client-case/files/9682853/debriefing-buurtcampus-squad-b.pdf)


### Ontwerpen

***

Voor het ontwerpen van het online platform voor de stekjesbieb ben ik begonnen met een aantal idee schetsen te maken. Deze schetsen zijn gebaseerd op het ruil-proces van een stekje. (Zie de bijlage hieronder). Uiteindelijk heb ik gekozen voor ontwerp 3.

![8-idee-schetsen-stekjesbieb](https://user-images.githubusercontent.com/112861375/194283615-8f716600-9164-489a-b3ee-60feb8209d58.png)

### Bouwen

***

Voor het bouwen van ontwerp 3 ben ik begonnen met het opzetten van mijn HTML in desktopformaat. Hier heb ik “Lorem Ipsum” en stock-foto’s voor moeten gebruiken, omdat de opdrachtgever geen content had geleverd. De opdrachtgever wilde graag een duidelijke home-pagina om meteen te weten waar deze website over zal gaan. Dit heb ik gedaan door middel van een duidelijke header met de titel “De Stekjesbieb” en daaronder meteen te vertellen wat het inhoudt door het kopje “Het Ruilproces” te beschrijven. 

Onder het kopje “Het Ruilproces” heb ik een overzicht gebouwd van de aangeboden stekjes. Dit heb ik door middel gedaan met een foto van de stek, de naam van de stek en een button om het stekje te willen ruilen tegen de jouwe. Dit vond de opdrachtgever een leuke toevoeging voor het online platform.

* Deze button heb ik toegepast door de volgende HTML te gebruiken: 

<div class="stek01">
     <img src="assets/voorbeeld-stek.png" style="width:100%">
     <h1>Stek 1</h1>
     <p>Informatie over de stek</p>
</div>

Door op deze button te klikken kom je op een nieuwe pagina om je stekje te reserveren. Hier vul je je contactgegevens in om een bevestiging te krijgen via de mail. 

* Dit contact formulier heb ik gemaakt met de volgende code:

        <form action="https://rosahoffer.github.io/the-client-case/stekje-ophalen">      
            <input name="name" type="text" class="feedback-input" placeholder="Uw naam"/>   
            <input name="email" type="email" class="feedback-input" placeholder="Uw e-mailadres"/>
            <input type="submit" value="RESERVEER"/>
        </form>

Vervolgens kom je op de bedankt pagina en die vertelt je waar je je stekje kunt ruilen.


### Integreren

***

### Testen

***
