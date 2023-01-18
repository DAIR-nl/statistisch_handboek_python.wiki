## Statistisch Handboek Python

Bestaat uit jupyter notebooks. Deze notebooks kunnen online gedraaid worden via Binder.
Ga naar een toets, hoover boven op de raket en klik op 'binder'. Je komt op een pagina
waarbij er eerst een installatie plaats vind op binder.

Note:: Soms geeft deze aan dat dit mislukt is. Open dan opnieuw de toets, hoover op de raket en klik op 'binder'.
Het probleem is dan verholpen.

Je kan hier nu zelf aan de slag met de toetsen.

Note::
    Er wordt verondersteld dat de lezer bekend is met R en/of Python

Voor het Statistisch Handboek gebruiken we github.
Github: github.com

Voor het gebruik van de notebooks is het **niet** nodig om een account op Github te hebben. Maar wil je een bijdrage leveren aan het Statistisch Handboek, dan is wél een account nodig (aan te maken op https://github.com/signup). Een account is gratis.

## Git en Github
Git is een versiebeheersysteem. Github is de centrale plek waar het statistisch handboek beheerd wordt.
Met een versie beheersysteem is het mogelijk om te zien wanneer wijzigingen zijn aangebracht. Heel handig om te zien
waarom een statistische toets is aangepast. Of dat de onderliggende data ververst is.
Via Github is het mogelijk om inzicht te krijgen in de wijzingen.

Wil je meer weten over het gebruik van Git lees dan het git handboek: https://git-scm.com/book/nl/v2
Note::
    Hoofdstukken 1 Aan de slag, 2 Git Basics zijn de belangrijkste. Wil je jouw wijzigingen delen
    lees dan ook 3 Branchen in Git en 5.2 Bijdragen aan een project.


## Ik wil de notebooks lokaal draaien

- Installeer Git: https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
- Installeer Github Desktop: https://desktop.github.com/
- Installeer Python: https://www.anaconda.com/products/distribution
- Installeer Poetry: https://python-poetry.org/docs/#installing-with-the-official-installer

Start Github Desktop clone de repository met het handboek.
Note::
    Wil je eigen wijzigingen gaan maken en die delen. Maak dan eerst een fork.
    Ga naar de repo: https://github.com/DAIR-nl/statistisch_handboek_python en klik rechtsboven in op Fork.
    en doe daarna een checkout van je eigen repository.

- Draai: `poetry install`

Draai lokaal een jupyter notebook server:
- Ga naar de directory waar de git checkout is
- `jupyter notebook`

Maak wijzigingen in de notebooks en sla deze op

Bouw het boek:
- jupyter-book --build .

Het boek is nu beschikbaar als html bestanden in de map `_build/html`

## wijzigingen opslaan

Wil je jouw wijzigingen delen. Volg dan eerst de fork stappen hierboven.

Bij het draaien vande notebook wordt ook de output opgeslagen. Omdat deze output opnieuw gegereneerd kan worden
gooien we deze weg.

- `jupyter nbconvert --ClearOutputPreprocessor.enabled=True --inplace toetsen/*.ipynb`
Bekijk de eigen gemaakte wijzigingen:
- `git diff`

- `git add -p`
Dit gaat 1 voor 1 alle wijzigingen die gemaakt zijn toevoegen aan het staging area.
Bekijk per wijziging of je deze wilt of niet.

Sla de wijzigingen op in git door het volgende te draaien:
- `git commit -m -v`

Push de wijzigingen naar github door middel van:
- `git push`


## Pull Request

Een Pull Request is de manier van Github om wijzigingen te delen en in de originele repository te zetten.
Boven jouw repository staat nu: `This branch is .. commits ahead of statistisch_handboek_python:master`. Klik op `contribute -> Open pull request`.
Dit geeft de mogelijkheid om extra commentaar en uitleg bij jouw wijzigingen te geven.
Is dat alles klaar, klik op `Create pull request`. Nu is er een PullRequest gemaakt.
