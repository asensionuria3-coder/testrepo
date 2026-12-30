Fundamentos de programación (04GIAR)

Actividades de la asignatura Fundamentos de programación del Grado en Ciencia de Datos e Inteligencia Artificial de la Universidad Internacional de Valencia (VIU), curso 2026-2027.

Actividades
Archivo	Actividad	Lenguaje y librerías
Reto01_entradas_cine.py	Reto 01. Entradas de cine	Python, Rich
Reto02_pedido_cafeteria.py	Reto 02. El pedido de la cafetería	Python, Rich
Reto03_actividad_talleres.py	Reto 03. Gestión de inscripciones a talleres	Python, Rich, pandas y Faker
Reto04_actividad_dados.c	Reto 04. Juego de dados en C	C
Programas de Python

Las librerías se instalan una sola vez:

python -m pip install rich pandas faker

Cada programa se ejecuta con su nombre, por ejemplo:

python Reto01_entradas_cine.py

El Reto 03 guarda sus datos en datos_csv/talleres.csv, junto al script. Esa carpeta no está en el repositorio: cuando falta, el programa genera cinco inscripciones ficticias al arrancar.

Juego de dados en C

Se compila y se ejecuta así:

gcc -Wall -Wextra -o dados Reto04_actividad_dados.c
./dados

En Windows, el ejecutable se lanza con .\dados.exe.
