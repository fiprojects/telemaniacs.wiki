Rozdělení podúkolů: https://github.com/cyanteam/telemaniacs/issues

# Milestone 3

| *Podúloha* | *Interní deadline* | *Poznámka* |
|---|---|---|
| [REST API](https://github.com/cyanteam/telemaniacs/milestone/11) | 3. 12. 2017 | |
| [User Interface](https://github.com/cyanteam/telemaniacs/milestone/12) | 10. 12. 2017 | |
| [Administration](https://github.com/cyanteam/telemaniacs/milestone/13) | 14. 12. 2017 | |
| Testování a doplnění chybějících náležitostí | **16. 12. 2017** | |

## Středa 29. 11. 2017
Informace o struktuře projektu pro AngularJS viz [odpovídající stránka](https://github.com/cyanteam/telemaniacs/wiki/AngularJS-Workflow).

## Pondělí 27. 11. 2017
* Podrobné popisy REST API a uživatelského rozhraní jsou k dispozici ve Wiki, v sekci User Interface.
* **Rozdělení úloh** - každý udělá:
  * 1x controller + view + odpovídající část REST API
  * 1x administrace (add & update) + odpovídající část REST API
  * Jedno z:
     * Autentizace
     * Notifikace
     * Zbytek administrace (list & delete)
     * Zbytek view a REST API

# Milestone 2

| *Podúloha* | *Interní deadline* | *Poznámka* |
|---|---|---|
| [Kontrola návrhu služeb](https://github.com/cyanteam/telemaniacs/wiki/Services) | 20. 11. 2017 | |
| [Basic services](https://github.com/cyanteam/telemaniacs/milestone/8) | 22. 11. 2017 | |
| [Additional business logic in services](https://github.com/cyanteam/telemaniacs/milestone/7) | 24. 11. 2017 | |
| [DTOs and façades](https://github.com/cyanteam/telemaniacs/milestone/9) | 24. 11. 2017 | |
| [Unit tests](https://github.com/cyanteam/telemaniacs/milestone/10) | 25. 11. 2017 | |
| Internal review | Průběžně | |

## Pondělí 27. 11. 2017
* Výjimky při persistenci na DAO vrstvě jsou ošetřeny postprocessorem
* ConstraintViolationException není vyhazován na DAO vrstvě (Hibernate Validator toto provádí před persistencí)

## Sobota 25. 11. 2017
* Bude dobré ještě vytvořit ScheduleService (služba pro získávání TV programu pro určitý seznam kanálů a časový rozsah)
* ScheduleFacade bude obsahovat metodu, jako ScheduleService + getUserSchedule pro daného uživatele
* Přidal jsem popis některých minislužeb

## Pátek 24. 11. 2017
* Rozhodil jsem zbytek úloh
* Výjimky při persistenci na DAO vrstvě jsou odchytávány filtrem a automaticky baleny do `DataAccessException`, není nutné tyto výjimky explicitně zpracovávat

## Sobota 18. 11. 2017
* Na stránce [Services](https://github.com/cyanteam/telemaniacs/wiki/Services) je předběžný návrh služeb, je nutné zkontrolovat
* **Basic services** - implementujte rozhraní služeb, základní CRUD operace ve službách (s využitím DAO); případně doplňte potřebné DAO metody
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
| Internal review | Průběžně | |

## Sobota 28. 10. 2017
* Na GitHubu jsem do Issues sepsal review/doporučení. Nemusím mít ve všem pravdu, není vše nutné udělat a je možné, že jsem něco přehlídl. Komentáře ke Code Review pište přímo pod dané Issue, ať se neztrácíme v konverzaci.
* Namátkově kontrolujte kód ostatním. Pokud narazíte na nesrovnalost/chybu, upozorněte na to založením nového Issue.
* Entitu Episode jsem přejmenoval na TransmissionOccurrence, aby to víc vystihovalo podstatu entity.
* Je potřeba ještě vytvořit entitu Voting pro hodnocení a komentáře. Každý uživatel smí pořad hodnotit nejvýše jednou, přičemž ke svému hodnocení může připojit textový komentář.
  * V Issues jsou zadány 4 úlohy k entitě Voting. Pro každého přesně jedna :-)
  * Podle svého vytížení si vyberte jednu z Issues a přiřaďte se k ní. Kdo dřív příjde, ten dřív mele.