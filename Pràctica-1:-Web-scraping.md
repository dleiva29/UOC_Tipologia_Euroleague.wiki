## Pràctica 1: WEB SCRAPING
### Descripcció
Pràctica realitzada dins de l'assignatura de _Tipologia i cicle de vida de les dades_ dins del _Màster Universitari Ciència de Dades_ impartit a la _Universitat Oberta de Catalunya_ el primer semestre del curs 2020/21. S'hi apliquen tècniques de web scraping mitjançant el llenguatge de programació Python per extreure les estadístiques dels jugadors de l' _Euroleague_ de basket a la web [Euroleague.net](https://www.euroleague.net/). Se generan dos datasets, unos con las estadísticas de cada jugador y temporada jugada y un segundo dataset con las medias de cada jugador en esta competición.
### Miembros del equipo
La actividad ha sido realiza por:
* Álvaro Díaz
* David Leiva
### Ficheros del código fuente
* **main.py**: Punto de entrada al programa. Inicia el proceso de scraping
* **scaper.py**: Contiene la implementación de la clase _Euroleage_ con la que se generan los conjuntos de datos 
### Datasets
* **csv/data_temporada.csv**: Conjunto de datos con las estadística de los jugadores en activo en la temporada 2020/21, con información de todas las temporadas jugadas en la Euroleague.
* **csv/data_averages.csv**: Conjunto de datos con las estadísticas promedio de los jugadores en activo en la temporada 2020/21 de la Euroleague. 
### Recursos:
1. Lawson, R. (2015). _Web Scraping with Python_. Packt Publishing Ltd. Chapter 2. Scraping the Data.
2. Munzert, S. (2015). _Automated Data Collection with R: A Practical Guide to Web Scraping and Text Mining_. Chapter 9. Scraping the Web