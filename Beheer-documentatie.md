## Opzet

Het statistisch handboek bestaat uit een twee repositories. Een voor de R code en een voor de Python code.
De R code is gebouwd door een team aan de VU. Deze bevatte toendertijd ook een gedeelte in Python.
Met de Versnelling is in de zone studiedata een project opgestart om het Python gedeelte om te zetten naar Jupyter book.
Het R gedeelte is opgeschoond zodat het werkt met R versie 4.2.

In dit document worden beheertaken beschreven. De installatie procedure voor de R en Python code
is te vinden in de gebruikers documentatie van de R/Python code zelf.

De R site bevat de hoofdsite met introductie, verantwoording en de toetsmatrices.
De Python site bevat slechts alleen de Python toetsen.

## Executable Notebooks

Via mybinder.org is het mogelijk om de Python toetsen interactief uit te voeren. 
Dit kan door op het raketje te klikken bovenaan op een Python toets pagina.
Het gebruik van mybinder is gratis. Het opstarten van een nieuwe sessie kan even duren.

## Dataset genereren

De csv bestanden worden door de R-code generereerd met:

    Rscript Index_Datasets_opslaan.R

De csv bestanden worden in de map 05. Datasets geplaatst.
Hiernaast maakt het script een zip bestand aan met hierin de databestanden: Datasets_zipbestand.

Hoewel de inhoud van de bestanden random is, is de generatie hiervan deterministisch en genereerd
de R code elke keer dezelfde identieke data.

Kopieer vervolgens de bestanden naar de map `data/` van de python repository.


## Automatische generatie van de site

Github Actions geeft de mogelijkheid om acties uit te laten voeren door Github: https://github.com/features/actions
In de map .github/workflows staat het betand: deploy.yml. Dit bestand wordt bij elke commit op de master branch uitgevoerd.
Het bestand bevat de commando's om het project te installeren, het boek te bouwen en ook te publiceren.

Het publiceren gebeurt in het script door de html output van de build te commiten op de branch gh-pages.
De inhoud is daarna te bekijken op:

    [https://dair-nl.github.io/statistisch_handboek_python/intro.html](https://dair-nl.github.io/statistisch_handboek_python/intro.html)
    [https://dair-nl.github.io/statistisch_handboek_studiedata/](https://dair-nl.github.io/statistisch_handboek_studiedata/)

## fouten tijdens het bouwen van de site

Tijdens het uitvoeren van de github action kan het zijn dat er iets mis gaat.
Bijvoorbeeld een R package dat niet meer beschikbaar is, een verouderde versie, of misschien werkt de nieuwe code werkt niet goed.
Bekijk dan eerst de logs van de run, daarin is meestal een aanleiding te vinden voor het probleem.
Bouw vervolgens de code zelf op je eigen machine. Volg hierbij zo veel mogelijk de stappen zoals beschreven in de deploy.yaml.

Een overzicht van de actions is hier te vinden: 

    [https://github.com/DAIR-nl/statistisch_handboek_studiedata/actions](https://github.com/DAIR-nl/statistisch_handboek_studiedata/actions)
    [https://github.com/DAIR-nl/statistisch_handboek_python/actions](https://github.com/DAIR-nl/statistisch_handboek_python/actions)

