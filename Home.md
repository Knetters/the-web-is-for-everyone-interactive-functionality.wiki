## Analyse
Aan het begin van het project werd er duidelijk gemaakt dat we deze sprint informatie naar de API gingen posten. Van de drie user stories heb ik er een uitgekozen om uit te werken. Ik heb [deze user story](https://github.com/fdnd-agency/ultitv/issues/5) gekozen. Er moest nog een API voor ultitv gemaakt worden zodat we konden posten en die was nog niet af aan het begin van de sprint. Ik heb er voor gekozen om de feedback die afgelopen vijdag gekregen had van de opdrachtgever uit te werken.

Ik wilde een onderscheid maken tussen mannen en vrouwen omdat de teams gemixt waren.

Een paar dagen later was er nog steeds geen API gemaakt voor de user story die ik gekozen had. Ik heb een [issue](https://github.com/fdnd-agency/ultitv/issues/19)gemaakt voor dit probleem.

### Code en design met Ultimate.TV.

<img width="727" alt="image" src="https://user-images.githubusercontent.com/60781257/229440083-c2a72ef3-24a8-4698-af94-4ccb63ef6ff5.png">

<img width="703" alt="Screenshot 2023-04-03 at 09 27 20" src="https://user-images.githubusercontent.com/60781257/229440520-83b0a1b0-5c22-4d76-b1b2-eae7e2ba9e4b.png">

## Ontwerpen
Ik wilde graag een view maken voor de speler in een scherm. Ik heb de stijl van mijn dashboard redelijk kunnen copieren op deze pagina. Het was wel nodig om een nieuwe speler kaart te maken voor een langere container. Dit heb ik zo getekend:
![image](https://user-images.githubusercontent.com/60781257/229759308-83f7e138-5c39-4968-9d49-435bfea69fb6.png)

Ik heb het dashboard ook een darkmode gegeven en de kleuren van de website aangepast. Ik vind het nu een stuk mooier oogen. Op de view van de teams heb ik wat meer met de nieuwe kleuren gespeeld als headers voor mijn tabellen. In de toekomst wil ik graag ook mijn dashboard aanpassen met header kleuren net als ik hier gedaan heb.

![image](https://user-images.githubusercontent.com/60781257/229836117-b8c6606a-d7a8-4eb5-a249-b10f3428c4b8.png)

Ik heb ook schetsen gemaakt van de control flow en de sitemap van mijn website. https://github.com/Knetters/the-web-is-for-everyone-control-flow/wiki

## Bouwen
Omdat ik een nieuw project gestart heb moest ik extra veel aandacht besteden aan het ontwerpen en aan het bouwen omdat de pagina's waar ik mee te werk ging nog niet bestonden. 

Ik heb een nieuwe view gemaakt voor het team en de teamInfo. In de teamInfo heb ik een formulier gemaakt die de informatie van een speler opslaat in de API. Zo ziet het formulier er uit:

```HTML
<form action="/teamInfo" method="POST" name="newPlayer" class="player-form">
  <div class="inner-form">
    <label for="name">Name</label>
    <input type="text" name="name" placeholder="" value="<%= locals.values?.name ?? '' %>" required>

    <label for="name">gender</label>
    <input type="text" name="gender" placeholder="" value="<%= locals.values?.gender ?? '' %>" required>

    <label for="name">jerseyNumber</label>
    <input type="number" min="1" max="99" name="jerseyNumber" placeholder="" value="<%= locals.values?.jerseyNumber ?? '' %>" required>

    <label for="name">Team</label>
    <input type="text" name="team" placeholder="" value="<%= locals.values?.team ?? '' %>" required>

    <label>Questions</label>
    <select name="question" required>
      <option disabled selected>Select</option>
        <% data5.questions.forEach(question => { %>
          <option value="<%= question.id %>"><%= question.title %></option>
        <% }) %>
    </select>

    <label>Answer</label>
    <input  type="text" name="content" value="<%= locals.values?.content ?? ''%>" required>
    
    <input type="submit" value="Submit" />
  </div>
</form>
```
Ik heb een post route gemaakt die de date verwerkt en naar de server verstuurd. Dan wordt de gebruiker weer naar de teamInfo view gestuurd.
```JS
app.post('/teamInfo', async function (request, response) {
  // Extract the form data from the request body
  const { name, gender, jerseyNumber, team, question, content } = request.body;
  
  // Construct the request body in the desired format
  const requestBody = {
    "name": name,
    "gender": gender,
    "jerseyNumber": jerseyNumber,
    "team": team,
    "answers": [
      {
        "content": content,
        "questionId": question
      }
    ]
  };
  
  // Make a POST request to the API endpoint
  const postResponse = await fetch(postUrl, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(requestBody)
  });

  // Fetch the data again
  const [data1, data2, data3, data4, data5] = await Promise.all(urls.map(fetchJson));
  const data = {data1, data2, data3, data4, data5};
  
  // Render the teamInfo view with the new data
  response.redirect("/teamInfo/?Posted=true")
});
```
Dit ging niet in één keer goed. Ik heb samen met Milan en Tim veel zittem prutsen om het werken te krijgen. Elke keer als we een error opgelost hadden kwamen er twee nieuwe voor in de plaats. Uiteindelijk is het gelukt maar kunnen er nog geen vragen gepost worden. Dit is iets waar wij niets aan kunnen doen omdat er simpelweg geen endpoint voor gemaakt is in de API.

## Testen
Ik heb een hele hoop getest. Alle speler data die verstuurd moest worden in het formulier is testen. Ik heb met errors gezeten tijdens het posten maar er kwamen wel steeds nieuwe dingen bij. Het hielp dat ik niet de enige was met errors en is het dus wel goed gekomen.

## Integreren
Ik heb een oplossing gezocht voor het probleem wat ik met cyclic heb. Als je meer dan drie websites wil hosten moet je geld betalen en ik zit aan mijn limiet. Op het internet heb ik een alternatief gevonden. Het is een gratis optie en hij is heel traag. Soms wordt de CSS niet eens ingeladen. Ik heb dit op discord gedeeld met mijn medestudenten.

<img width="924" alt="Screenshot 2023-03-31 at 10 18 02" src="https://user-images.githubusercontent.com/60781257/229077522-fdee7fc6-b606-4a1e-99f2-61931329ef85.png">