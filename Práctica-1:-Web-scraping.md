## Práctica 1: WEB SCRAPING
### Descripción
Práctica realizada dentro de la asignatura de _Tipología y ciclo de vida de los dato_ dentro del _Màster Universitari Ciència de Dades_ impartido en la _Universitat Oberta de Catalunya_ el primer semestre del curso 2020/21. En ella se aplican técnicas de web scraping mediante el lenguaje de programación Python para extraer las estadísticas de los jugadores de la _Euroleague_ de basket de la web [Euroleague.net](https://www.euroleague.net/). Se generan dos datasets, unos con las estadísticas de cada jugador y temporada jugada y un segundo dataset con las medias de cada jugador en esta competición.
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