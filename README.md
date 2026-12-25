# Futbol JAPS

Web per a aficionats al futbol espanyol, creat amb disseny centrat en l'usuari per a l'assignatura Interacció Persona Ordinador (curs 2025/26). Reuneix classificació, partits, estadístiques, notícies i un fòrum en una eina de consulta ràpida.

**[Obre el web](https://paulaabarnet.github.io/futbol-japs/)**

![Pàgina d'inici de Futbol JAPS](docs/inici.png)

## El procés de disseny

### 1. Recerca

- **Pluja d'idees** amb 16 propostes, agrupades per temes i filtrades fins a definir les funcionalitats.
- **Anàlisi de quatre competidors**: Transfermarkt, FotMob, SofaScore i OneFootball. Cap no integrava una comunitat real, i aquest va ser el tret diferencial del projecte.
- **Enquesta a 50 persones** del públic objectiu:

| Resultat | Decisió de disseny |
| --- | --- |
| El 74% consulta habitualment la classificació | La classificació obre la pàgina d'inici |
| El 74% faria servir un fòrum | La secció Comunidad |
| El 70% s'informa des de l'ordinador | Es prioritza la versió d'escriptori |

![Resposta a la pregunta «Què consultes normalment?»](docs/enquesta.png)

- **Card sorting obert** amb 20 targetes i 4 participants, per organitzar el contingut tal com l'esperen els usuaris. En va sortir una navegació de dos nivells com a màxim.

![Targetes agrupades pels participants en set categories](docs/card-sorting.png)

### 2. Prototip i guia d'estil

Wireframe i prototip navegable amb Figma, i una guia d'estil amb colors, tipografia, criteris de redacció i estructura. El blau corporatiu és `#002D5A` i la lletra, sense serifa.

### 3. Avaluació

El prototip es va revisar amb els 10 heurístics de Nielsen, els principis de Krug i les pautes d'accessibilitat WCAG, i es va provar amb 5 persones:

| Tasca | Èxit |
| --- | --- |
| Consultar la classificació i el pròxim partit | 100% |
| Comparar dos jugadors | 80% |

El punt feble va ser el cercador de jugadors, que no oferia suggeriments. La proposta de millora va ser un cercador predictiu.

### 4. Web

El disseny es va passar a una pàgina en HTML, CSS i JavaScript, sense llibreries. Després de l'entrega s'hi han aplicat millores que surten de la recerca i de l'avaluació:

- **Cercador amb suggeriments** d'equips, jugadors i notícies, la millora que demanava l'avaluació.
- **Fitxa de cada equip** amb la posició, els últims resultats i els pròxims partits.
- **Equip favorit**, un suggeriment de l'enquesta: es destaca a la classificació i els seus partits surten a l'inici.
- **Versió per a mòbil**, el dispositiu que fa servir el 50% dels enquestats.
- **Fòrum** amb cerca, categories, ordre per popularitat i temes nous.
- **Accessibilitat**: contrast de text revisat i navegació amb teclat.

El comparador de jugadors encara no hi és.

![Estadístiques de jugadors](docs/estadistiques.png)

<img src="docs/mobil.png" alt="Pàgina d'inici al mòbil" width="300">

## Sobre el contingut

És una demostració acadèmica. Els resultats, les estadístiques, les notícies i els missatges del fòrum són de mostra i no s'han de prendre com a informació real. El projecte no té cap relació amb LaLiga, els clubs ni els jugadors que hi surten.

## Executar-lo en local

Descarrega el repositori i obre `index.html` amb el navegador. No cal instal·lar res.

## Autoria

Projecte universitari d'un equip de quatre persones. Paula Barnet en va fer tot el disseny i va dirigir el pas a HTML, que va programar un company de l'equip.
