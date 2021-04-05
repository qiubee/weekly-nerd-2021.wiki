# De kracht van CSS Selectors

![Structure of CSS ](https://hackernoon.com/drafts/2z4a3yh4.png)

CSS is tegenwoordig heel veelzijdig en neemt kenmerken van JavaScript aan. Van animaties en transities tot CSS variabelen. Daarbij maak je veel gebruik van selectors om de juiste elementen te selecteren. Veel wordt daarbij niet verder gekeken dan id's of classes. Maar CSS is veel krachtiger dan je denkt. Daarom hier een beschrijving van niet vaak gebruikte selectors en hoe ze werken.

## Specificiteit

CSS heeft als concept *cascading* of in Nederlands: overerving. Dit betekent dat de stijl van een element kan worden overgeerfd dat bepaald wordt door hoe precies een element wordt geselecteerd. Daarmee is hoe preciezer, hoe hoger de specificiteit. Dat betekent dat selectors met de hoogste specificiteit wordt gebruikt voor het stijlen van het element. Voor elke selector is er een bepaalde specificiteit. De hoogste specificiteit zijn met id's. Die zijn uniek en wijzen daarom direct naar een element. Daarna komen classes. Die kunnen worden gebruikt voor meerdere elementen en daarom een mindere specificiteit hebben. Als laatst heb je de element selecotr, die een element selecteerd en de stijl toepassen. Maar er zijn er veel meer dan alleen deze drie.

## Universal selector

```css
* {
	margin: 0;
	padding: 0;
}
```

De meest generieke selector is de *Universal selector*. Dit wordt aangeduid met het sterretje: **\***. Deze selector wordt toegepast op alle elementen. Een reden om het te gebruiken is om een generieke stijl toe te passen bedoeld voor alle elementen. Een reden om het niet te veel te gebruiken is omdat het snel wordt overgeerfd door id's, classes en de element selector. In het voorbeeld krijgt alles een marge en padding van 0.


## Attribute selector

```css
a[href*="wiki"]
```

De *attribuut selector* is een krachtige maar niet veel gebruikte selector. Het kijkt naar een attribuut van een element en past de stijl toe als die attribuut bestaat of een bepaalde tekst heeft. Dit wordt gedaan met vierkante haakjes: **[]**. Een reden om het te gebruiken is om elementen te selecteren die dezelfde tekst bevat, bijvoorbeeld in een afbeelding of een link naar een bepaalde website. In het voorbeeld worden alle link-elementen geselecteerd met ergens in de url het woord *wiki*.

```css
img[alt^="Small hill"]
```

Je kunt in de attribuut selector bepalen met **\***, **^** of **$**, net zoals met *regex*, bepalen hoe je iets in de tekst wilt selecteren. Met *\** selecteer je een woord dat ergens in de tekst voorkomt. Met *^* betekent het dat je selecteert vanaf het begin, en met *$* betekent het aan het eind van de tekst. In het voorbeeld betekent dit dat een afbeelding wordt geselecteerd met een alt-tekst die begint met *Small hill*.

```css
p[class]
```

Daarnaast kunt ook kijken of een attribuut bestaat. Je zet de naam van het attribuut tussen de vierkante haakjes en als het attribuut bestaat, wordt de stijl toegepast. In het voorbeeld worden alle `<p>` elementen geselecteerd die een class-attribuut hebben.

## Child Combinator selector

```css
article > h2
```

De *Child combinator selector* is een selector dat alleen het eerste directe geneste element selecteerd. Dit wordt gedaan met het groter-dan-teken: **>**. Als er een ander element voor het geselecteerde element zit, wordt het niet geselecteerd.

Een voorbeeld waar het **niet** werkt als je `article > h2` doet, is het volgende:

```html
<article>
    <header>
        <h2></h2>
    </header>
</article>
```

Hier is er een `<header>` die direct genest is na de `<article>`. Het `<h2>` element is dus niet direct genest van de `<article>` en zal dus niet werken.

Het zal **wel** werken als de HTML er alsvolgt uit ziet:

```html
<article>
    <h2></h2>
</article>
```

## General Sibling selector

```css
header ~ section
```

De *General sibling selector* is een selector die *na* het element kijkt maar *binnen* hetzelfde hoofdelement.  Dit wordt gedaan met het tilde-teken: **~**. Een voorbeeld is met de volgende HTML:

```html
<article>
    <header>
        <h2></h2>
    </header>
    <section>
        <h3></h3>
    </section>
    <section>
        <h3></h3>
    </section>
    <footer></footer>
</article>
```

Als ik alle `<section>` elementen wil selecteren kan ik de volgende selector gebruiken: `header ~ section`. Dan worden alle section-elementen geselecteerd, omdat ze na de `<header>` komen, maar binnen hetzelfde hoofdelement `<article>` zitten.

## Adjacent Sibling Combinator selector

```css
h2 + p
```

De *Adjacent Sibling Combinator selector* selecteert het element dat direct na het geselecteerde element komt. Dit doe je met het plus-teken: **+**. Dit lijkt bijna op de *General Sibling selector*, maar kijkt nu niet of het in hetzelfde hoofdelement zit. In het voorbeeld wordt er een `<p>` element geselecteerd die direct na een `<h2>` element komt. In HTML ziet het er zo uit:

```html
<section>
    <h2>Een nieuw onderwerp</h2>
    <p>Ik wordt geselecteerd!</p>
</section>

<section>
    <h2>Een nieuw onderwerp</h2>
    <a href="link">Een link ergens naartoe</a>
    <p>Ik wordt niet geselecteerd!</p>
</section>
```

## Conclusie

Het gebruik van deze niet al bekende selectors kan heel krachtig zijn en je helpen met het selecteren van elementen zonder het gebruik van id's of classes. CSS heeft meer kracht dan je denkt en dat zou meer benut kunnen worden.

### Bronnen

* [Taming Advanced CSS Selectors - Smashing Magazine](https://www.smashingmagazine.com/2009/08/taming-advanced-css-selectors/)
* [CSS Selectors Cheat Sheet - Freecodecamp](https://www.freecodecamp.org/news/css-selectors-cheat-sheet/)
* [Guide to Advanced CSS Selectors](https://moderncss.dev/guide-to-advanced-css-selectors-part-one/)
* [Helpful CSS Selectors](https://hackernoon.com/helpful-css-selectors-j7uo248c)