## Analyseren


We zijn begonnen met het maken van de Team canvas: https://miro.com/app/board/uXjVNMqkvNg=/

### De 3 rollen bevestiging keuze
>David

De feedback die ik donderdag 21/12 gekregen heb van de opdrachtgever heb ik hierin verwerkt. De 3 rollen zijn nu gebruiksvriendelijker gemaakt voor de bezoeker;

1. Je krijgt nu in de bevestiging te zien voor welke rol je hebt gekozen
2. De bevestiging verdwijnt na 4 seconde om afleiding te voorkomen
3. Je krijgt een animatie te zien die aangeeft hoelang de bevestiging nog te zien is.

**Inspiratie:**
Wees specifiek en informeer gebruikers over de gevolgen van hun actie. Niet vragen Weet u zeker dat u dit wilt doen? Leg in plaats daarvan uit wat dit is, in op de gebruiker gerichte termen die gemakkelijk te begrijpen zijn en het waarschijnlijk maken dat de gebruiker een fout zou herkennen.

Bron: https://www.nngroup.com/articles/confirmation-dialog/#:~:text=Ultimately%2C%20though%2C%20I%20think%20the,times%2C%20you%20would%20stop%20reading.

- Versie 1

<img width="433" alt="image" src="https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/112856021/d156fda1-827e-4838-a368-2a35486fbc16">

- Versie 2

<img width="446" alt="image" src="https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/112856021/74ceaa28-fd3c-491d-a524-5a7028cea00b">

<img width="438" alt="image" src="https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/112856021/75992d93-3d68-4212-8ccf-14b8aea4b728">

### Feedback status component
>Mokhtar

Na de vorige sprint review heb ik de volgende feedback ontvangen op mijn status component:
* bijlage kunnen toevoegen
* rollen toevoegen / kiesbaar
* 1 antwoord per reactie
* design volgens best-practice

Dit betekent dat ik moest gaan uitvinden wat de beste manier van een reactie component designen is en de beste manier voor bijlage en opties in een form. Om hier inspiratie voor te krijgen ben ik gaan kijken naar bestaande reactie componenten van grote sites.

1. **Instagram**  
![image](https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/45001009/bd5a279b-6ac4-457f-aef7-16060a8d3c8c)  
2. **Facebook**  
![image](https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/45001009/836ae243-def4-4ca3-a01b-4d2e636ef28e)  
3. **Reddit**  
![image](https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/45001009/b0be30f4-b5c2-4164-85b3-6dd2f388deea)  
4. **Youtube**  
![image](https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/45001009/4e6c010b-c217-4563-afcf-1b1219a9391c)  

Na deze sites te inspecteren voor hun design heb ik samen met Rayan ontwerpen gemaakt gebaseerd op deze systemen.

Ik ben vervolgens op zoek gegaan naar best practices rondom bijlage design waarna ik bij de volgende sites/designs uitkwam:

1. **CSS tricks**
https://css-tricks.com/snippets/css/custom-file-input-styling-webkitblink/
2. **Dev.to**
https://dev.to/ibn_abubakre/styling-file-inputs-like-a-boss-mhm
3. **Tympanus**
https://tympanus.net/codrops/2015/09/15/styling-customizing-file-inputs-smart-way/

Ik heb er uiteindelijk voor gekozen om de tutorial van dev.to te gebruiken als basis waarna ik de styling heb aangepast gebaseerd op de huisstijl.
## Ontwerpen

### filter & sorteer functie
>Mohamed & David

Mohamed en David hebben een schets gemaakt voor de filter en sorteer functie. Met overleg met de opdrachtgever hebben we een goedkeurig gekregen om verder te gaan naar bouw fase.

<img width="342" alt="image" src="https://github.com/MokhtarAkle/back-to-static-site-generation/assets/34092733/da9ca56b-6613-4910-84b8-b59df43e7e4e">

<img width="383" alt="image" src="https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/112856021/79d80f13-aa00-43cd-8f75-031deec80e27">

### Reactie component
> Mokhtar & Rayan

Rayan en ik hebben gebaseerd op ons onderzoek designs gemaakt voor het component op papier en in Figma.

![20231220_163615](https://github.com/MokhtarAkle/back-to-static-site-generation/assets/45001009/0dee4fe6-db9c-4fd9-892d-0bc99c7894e7)
![Schermafbeelding 2024-01-07 013104](https://github.com/RayanSp/back-to-static-site-generation/assets/112861069/aba9f9eb-d7c1-4a80-9b9a-aefa35ab7d80)

## Bouwen
> Mokhtar

Om dit design te implementeren ben ik als eerst gaan werken aan het ontwerp van de labels en de weergave van de reacties knop. Door in het server bestand voor de wensen pagina de query aan te passen, heb ik de reacties uit Hygraph gehaald.

```
statusUpdates {
	date
	comment {
		text
		}
	reaction {
		text
		}
	uid
	id
}
```

Vervolgens heb ik deze data opgehaald en gebruikt in het relevante component, inclusief de lengte van de arrays met comments. 

```
    <p class="status-update">{statusupdate.comment.text}</p>
    <div class="comment-viewer">{statusupdate.reaction.length} Reacties...</div>
```

Door de border-radius aan te passen en een box-shadow toe te voegen heb ik de stijl van de status labels aangepast om een meer moderne look te geven aan het component. Vervolgens heb ik gewerkt aan het toevoegen van een component om de reacties te weergeven, gebaseerd op de eerdere analyse van designs.
Ik heb hier dus gebruik gemaakt van een verstopt element dat uitklapt onder de status update om de reacties en het form te weergeven.

```
<div class="comment-hidden comment-style">{#each statusupdate.reaction as reaction}
        <div class="user-container">
        </div>
        <p class="reaction-text">{reaction.text}</p>   
        {/each}       
```

Verder heb ik gebruik gemaakt van een simpele classlist functie om het element te verstoppen tot hier op geklikt wordt.

```
        let commentBar = document.querySelectorAll('.comment-hidden');
        let commentviewer = document.querySelectorAll('.comment-viewer');

        for(let i = 0; i < commentviewer.length; i++){
            commentviewer[i].addEventListener('click', ()=>{
            setTimeout(() =>{commentBar[i].classList.toggle("comment-viewable")}, 1);
            commentBar[i].classList.toggle("comment-hidden")
        });
        }
```

Nadat ik de reacties had toegevoegd, ben ik bezig geweest met het toevoegen van het personen component aan de reacties. Deze data haal ik wederom op via de CMS en weergeef ik vervolgens met de naam en foto van de persoon.

```
			personens {
				beschrijving
				image {
				  url
				}
				name
			  }
```

```
        <div class="user-container">
            {#each data.personens as persoon}
            <div class="img-container"><img src={persoon.image.url}></div>
            <svg xmlns="http://www.w3.org/2000/svg" width="800" height="800" viewBox="-1 0 26 26"><path fill="#000" fill-rule="evenodd" d="placeholder"/></svg>
            <p class="user-name">{persoon.name}</p>
            {/each}
        </div>
```

Ik ben toen gaan werken aan een form waarmee de reacties toegevoegd kunnen worden. De form bestaat uit een textarea, radio input, file input en submit knop. Verder moest ik een rol selectie maken om dit in een reactie te kunnen weergeven, dus heb ik gebruik gemaakt van svg iconen om de verschillende rollen te representeren. 

```
<form>
            <textarea class="comment" placeholder="Jouw reactie hier...."></textarea>
            <p class="role-header">Selecteer je rol:</p>
            <div id="radio-sorter">
            <input type="radio" id="option-trekker">
            <label for="option-trekker"><svg xmlns="http://www.w3.org/2000/svg" xml:space="preserve" width="800" height="800" viewBox="0 0 512 512"><path d="placeholder"/></svg>
            Trekker</label>
            
            <input type="radio" id="option-helper">
            <label for="option-helper"><svg xmlns="http://www.w3.org/2000/svg" xml:space="preserve" width="800" height="800" viewBox="placeholder"/></svg>
            Helper</label>

            <input type="radio" id="option-deler">
            <label for="option-deler"><svg xmlns="http://www.w3.org/2000/svg" width="800" height="800" viewBox="-1 0 26 26"><path fill="#000" fill-rule="evenodd" d="placeholder"/></svg>
            Deler</label>
        </div>

            <div class="file-input">
            <input type="file" id="file" name="myfile">
            <label for="file">Selecteer bestand</label>
        </div>

            <input type="submit" value="Reageer!" id="submit-confirm">

        </form>
```
## Integreren 
### De 3 rollen 
>David

Hierin maak ik een pull request waarin mijn teamgenoten vervolgens op kunnen reageren of dit goedgekeurd kan worden.

<img width="708" alt="image" src="https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/112856021/0425ed1c-6f67-4945-a0c7-4bdc9fc77065">

## Testen

<img width="468" alt="image" src="https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/112856021/c66b2d50-c1a2-40b4-b5f3-4745f4285abd">

<img width="472" alt="image" src="https://github.com/MokhtarAkle/lets-jam-webapplicatie/assets/112856021/5fc46600-74ee-48a7-8ed0-bbdc48aa1dcf">
