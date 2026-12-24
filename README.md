# Julegave 🎄⛷️

Et lille skispil til Mia: hun står på ski ned ad Schmittenhöhe mod Zell am See og stopper undervejs ved poster med gåder. Gaven venter nede i byen ved søen og bliver afsløret som et gavekort.

## Ret indholdet
Alt indhold står i `C`-objektet øverst i `<script>` i `index.html`. Tekst i [firkantede klammer] er pladsholdere.

- `stationer`: stoppene i rækkefølge. Hvert stop har et `navn` (står på porten og hytten), en `bygning` (`gondol`, `hytte`, `udsigt`, `bar`, `depot` eller `by`) og en udfordring (`type`: `raekkefolge`, `puslespil`, `omraade`, `dato`, `flygt`, `gaade`, `kort`, `quiz`, `laas` eller `ryst`).
- `gave`: teksten på gavekortet til sidst. Tomme felter bliver ikke vist.
- `stjernekrav`: hun skal have over så mange stjerner ved sidste stop, ellers må hun køre pisten igen fra toppen med 0 stjerner (uden opgaverne). `faldKoster` er hvor mange stjerner et fald koster.
- `skiloeber`: farverne på Mias jakke, hjelm, hår og ski.

Billeder lægges i mappen `Billeder/` og refereres som `billede: "Billeder/sted.jpg"`.

`raekkefolge`-posten viser nogle billeder blandet, og hun skal trykke på dem i den rækkefølge, de er taget. Skriv `billeder` i den rigtige rækkefølge, ældste først. Svarer hun forkert, får hun at vide hvor mange der sitter rigtigt. Har et billede en `tekst`, vises den under billedet, når hun har løst den.

`puslespil`-posten deler et `billede` op i brikker (`brikker: 3` giver 3×3), og hun bytter to brikker ad gangen ved at trykke på dem. Hun kan holde en knap nede for at se hele billedet.

`omraade`-posten viser billederne ét ad gangen, og hun skal trykke på kortet, hvor billedet er taget. Hvert billede har et `navn`, et `sted` (`[breddegrad, længdegrad]`) og en `radius` i km for hvor tæt hun skal ramme. Rammer hun ved siden af, får hun at vide hvor langt væk hun er.

`dato`-posten viser et billede, og hun skal gætte hvornår det er taget. `dato` skrives som `ÅÅÅÅ-MM-DD`, og `margin` er hvor mange dage ved siden af der stadig tæller som rigtigt. Svarer hun forkert, får hun at vide om det var tidligere eller senere, og om år og måned passer.

## Styring
Hold fingeren i venstre eller højre side af skærmen. På computer kan man bruge piletasterne.

## Prøv den
Åbn `index.html` i en browser, helst på en telefon. Kort og skrifttyper kræver internet.

- `?station=3` hopper til stop 3 (tæller fra 0).
- `?card&station=3` åbner udfordringen ved stop 4 med det samme.
- `?station=4&stjerner=160` starter før sidste stop med 160 stjerner.
