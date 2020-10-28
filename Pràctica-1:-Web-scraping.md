## Pràctica 1: WEB SCRAPING
### Descripcció
Pràctica realitzada dins de l'assignatura de _Tipologia i cicle de vida de les dades_ dins del _Màster Universitari Ciència de Dades_ impartit a la _Universitat Oberta de Catalunya_ el primer semestre del curs 2020/21. S'hi apliquen tècniques de web scraping mitjançant el llenguatge de programació Python per extreure les estadístiques dels jugadors de l' _Euroleague_ de basket a la web [Euroleague.net](https://www.euroleague.net/). Es generen dos datasets, un amb les estadístiques de cada jugador i temporada jugada i un segon dataset amb les mitjanes de cada jugador a aquesta competició.
### Membres de  l'equip
L'actividad ha estat realitzada per:
* Álvaro Díaz
* David Leiva
### Fiitxers del codi font
* **main.py**: Punt d'entrada al programa. Inicia el procés de scraping
* **scaper.py**: Conté la implementació de la clase _Euroleage_ amb la qual es generen els conjunts de dades 
### Datasets
* **csv/euroleaguePlayer_season.csv**: Conjunt de dades amb les estadístiques dels jugadors en actiu a la temporada 2020/21, amb informació de totes les temporadas jugades a l'Euroleague.
* **csv/euroleaguePlayer_averages.csv**: Conjunt de dades amb les estadístiques mitjanes dels jugadors en actiu a la temporada 2020/21 de l'Euroleague. 
### Recursos:
1. Lawson, R. (2015). _Web Scraping with Python_. Packt Publishing Ltd. Chapter 2. Scraping the Data.
2. Munzert, S. (2015). _Automated Data Collection with R: A Practical Guide to Web Scraping and Text Mining_. Chapter 9. Scraping the Web