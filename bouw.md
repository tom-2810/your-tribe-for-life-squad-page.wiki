# Content Relationship

Eerst hebben we een homepage type aangemaakt, die een title field heeft. Hierop komen alle squads custom types te staan in een lijstje. Deze squad worden opgehaald door middel van `getAllByType`:

```js
const squads = await client.getAllByType('squad')
```

Verder zijn er members (studenten) custom types die te zien zijn op de betreffende squadpage. Eerst haal ik de squad op aan de hand van de squadUID als parameter uit de url. Hiervan gebruik ik dan de id om de Content Relationship te gebruiken die iedere member heeft die verwijst naar een squad.

Hiermee fetch ik dus alleen de members die een content relationship van die squad hebben. Los daarvan sorteert deze fetch ook meteen op zowel voor- als achternaam.

```js
const page = await client.getByUID("squad", squadUID);
  const members = await client.getAllByType("member", {
    filters: [prismic.filter.at("my.member.squad_link", page.id)],
    orderings: {
        field: "my.member.first_name, my.member.last_name",
        direction: "asc",
      },
  });
```