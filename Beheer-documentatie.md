## Opzet

In dit document worden beheertaken beschreven. De installatie procedure voor de R en Python code
is te vinden in de gebruikers documentatie van de R/Python code zelf.

Het Statistisch Handboek bestaat uit 3 onderdelen:
1. uitwerking van toetsen in R-code (.Rmd)
1. uitwerking van toetsen in Python-code (.ipynb)
1. de website met de introductie, verantwoording en de toetsmatrix.

De code is verdeeld over twee repositories: een voor de R code en een voor de Python code. De R-repository bevat - naast de Rmd-bestanden met de toetsen - ook code om de hoofdsite met introductie, verantwoording en de toetsmatrices te genereren.
De Python-repository bevat alleen de Python toetsen.

## Datasets
In de uitwerking van de toetsen worden in R en Python dezelfde datasets gebruikt. Die bestaan uit csv-bestanden die door een [stukje R-code](https://github.com/DAIR-nl/statistisch_handboek_studiedata/blob/master/Index_Datasets_opslaan.R) worden gegenereerd. Het genereren van de datasets gaat alsvolgt:

    Rscript Index_Datasets_opslaan.R

De losse csv-bestanden worden door het script in de map ```05. Datasets geplaatst```, een zip-bestand met daarin alle csv-bestanden (Datasets_zipbestand) wordt in de root van de repository geplaatst.
Omdat het R-script dat de datasets maakt in de R-repository zit moeten vervolgens de bestanden naar de map `data/` van de Python-repository worden gekopieerd. Op die manier gebruiken beide repositories dezelfde voorbeelddata in toets-pagina's.

Het script maakt csv-bestanden met randomdata (het gaat dus niet om reëel gegevens). Mits de 'seed' die aan het R-script wordt gegeven hetzelfde is, wordt steeds identieke data gegenereert (het script is dus deterministisch).

## Github Actions
Github Actions geeft de mogelijkheid om acties uit te laten voeren door Github: https://github.com/features/actions
In de map .github/workflows staat het betand: deploy.yml. Dit bestand wordt bij elke commit op de master branch uitgevoerd.
Het bestand bevat de commando's om het project te installeren, het boek te bouwen en ook te publiceren.

Het publiceren gebeurt in het script door de html output van de build te commiten op de branch gh-pages.
De inhoud is daarna te bekijken op:

    [https://dair-nl.github.io/statistisch_handboek_python/intro.html](https://dair-nl.github.io/statistisch_handboek_python/intro.html)
    [https://dair-nl.github.io/statistisch_handboek_studiedata/](https://dair-nl.github.io/statistisch_handboek_studiedata/)

### Wat te doen bij foutmeldingen 
Tijdens het uitvoeren van de Github Action kan het zijn dat er iets mis gaat. Bijvoorbeeld een R-package dat niet meer beschikbaar is, een verouderde versie, of misschien werkt de nieuwe code werkt niet goed.
Bekijk dan eerst de logs van de run, daarin is meestal een aanleiding te vinden voor het probleem.
Bouw vervolgens de code zelf op je eigen machine. Volg hierbij zo veel mogelijk de stappen zoals beschreven in de deploy.yaml.

Een overzicht van de actions is hier te vinden: 

    [https://github.com/DAIR-nl/statistisch_handboek_studiedata/actions](https://github.com/DAIR-nl/statistisch_handboek_studiedata/actions)
    [https://github.com/DAIR-nl/statistisch_handboek_python/actions](https://github.com/DAIR-nl/statistisch_handboek_python/actions)

