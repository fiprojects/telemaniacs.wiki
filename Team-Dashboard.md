Rozdělení podúkolů: https://github.com/cyanteam/telemaniacs/issues

# Milestone 2

| *Podúloha* | *Interní deadline* | *Poznámka* |
|---|---|---|
| [Kontrola návrhu služeb](https://github.com/cyanteam/telemaniacs/wiki/Services) | 20. 11. 2017 | |
| [Basic services](https://github.com/cyanteam/telemaniacs/milestone/8) | 22. 11. 2017 | |
| [Additional business logic in services](https://github.com/cyanteam/telemaniacs/milestone/7) | 24. 11. 2017 | |
| [DTOs and façades](https://github.com/cyanteam/telemaniacs/milestone/9) | 24. 11. 2017 | |
| [Unit tests](https://github.com/cyanteam/telemaniacs/milestone/10) | 25. 11. 2017 | |
| [Internal review](https://github.com/cyanteam/telemaniacs/milestone/11) | 27. 11. 2017 | |

## Sobota 18. 11. 2017
* Na stránce [Services](https://github.com/cyanteam/telemaniacs/wiki/Services) je předběžný návrh služeb, je nutné zkontrolovat
* **Basic services** - implementujte rozhraní služeb, základní CRUD operace ve službách (s využitím DAO); případně doplňte potřebné DAO metody
  * Transmission service je rozdělena na část pokrývající 1) Transmission a 2) TransmissionOccurrence
* **Additional business logic in services** - implementace metod s business logikou
* **DTOs and façades** - standardně budou fasády pro user, channel a transmission service; pro voting, favorite channels/transmissions vznikne společná fasáda user profile, zapouzdřující interakci uživatele s kanálem/přenosem

## Pátek 17. 11. 2017
* Projekt byl rozčleněn na moduly:
   * `persistence` - obsahuje entity a DAO, vznikl přejmenováním původního modulu `core`
   * `service` - implementace služeb a fasád
   * `api` - rozhraní fasád a DTO

***

# Milestone 1

| *Podúloha* | *Interní deadline* | *Poznámka* |
|---|---|---|
| Návrh a analýza | 23. 10. 2017 | Vytvoření Use Case a Class diagramu |
| [Entity+DAO](https://github.com/cyanteam/telemaniacs/milestone/2) | 27. 10. 2017 | |
| [Unit tests](https://github.com/cyanteam/telemaniacs/milestone/6) | 29. 10. 2017 | |
| [Internal review](https://github.com/cyanteam/telemaniacs/milestone/5) | 30. 10. 2017 | |

## Sobota 28. 10. 2017
* Na GitHubu jsem do Issues sepsal review/doporučení. Nemusím mít ve všem pravdu, není vše nutné udělat a je možné, že jsem něco přehlídl. Komentáře ke Code Review pište přímo pod dané Issue, ať se neztrácíme v konverzaci.
* Namátkově kontrolujte kód ostatním. Pokud narazíte na nesrovnalost/chybu, upozorněte na to založením nového Issue.
* Entitu Episode jsem přejmenoval na TransmissionOccurrence, aby to víc vystihovalo podstatu entity.
* Je potřeba ještě vytvořit entitu Voting pro hodnocení a komentáře. Každý uživatel smí pořad hodnotit nejvýše jednou, přičemž ke svému hodnocení může připojit textový komentář.
  * V Issues jsou zadány 4 úlohy k entitě Voting. Pro každého přesně jedna :-)
  * Podle svého vytížení si vyberte jednu z Issues a přiřaďte se k ní. Kdo dřív příjde, ten dřív mele.