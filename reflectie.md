## Git

Het tussentijds opslaan van je werk is handig. Designers en codeurs proberen namelijk constant dingen uit. Soms kan dat nog wel eens fout gaan en dan is het fijn om een back-up te hebben.

[**Git**](https://git-scm.com/) regelt dit door version control. Met Git maak je makkelijk een snapshot van je huidige werk, om later (als dat nodig is) een vorige versie terug te kunnen halen.

## GitHub

Codeurs die hun projecten openbaar willen maken voor andere, zodat andere codeurs daar op verder kunnen bouwen _(open source)_, gebruiken hier vaak [GitHub](https://github.com/) voor. Op dit platform komen al deze projecten samen, elk in een eigen repository.

## Oefening baart git kunst

Om Git & Github beter te begrijpen heb ik wat research en oefeningen gedaan:

- [Git Book](https://git-scm.com/book/en/v2)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Git course by Katacoda](https://www.katacoda.com/courses/git)
- [Git tips](https://github.com/git-tips/tips)

## Git strategie

Na deze theorie en oefeningen ben ik tot de volgende **Git strategie** gekomen:

- Ik gebruik Git binnen de terminal van mijn [gekozen text editor][1]: Visual Studio Code
- Commit omschrijvingen hebben altijd een duidelijk onderwerp en beginnen met een hoofdletter
- Ik maak voor nu geen branches, aangezien ik alleen aan dezelfde feature zal werken.
Zodra ik een extra gecompliceerde functie maak zal dit wellicht wel een branch worden

### Stappenplan van versie opslaan

1. Voeg alle veranderingen toe aan de _commit_

    ```git
    git add .
    ```

1. Bevestig de _commit_ met een duidelijke beschrijving

    ```git
    git commit -m "Duidelijke beschrijving"
    ```

1. Stuur de _commit_ door naar Git

    ```git
    git push
    ```

<!-- Links -->
[1]: https://github.com/jornveltrop/blok-tech/wiki/Text_Editor
