# Corrector Ortográfico

Implementación en C/C++ de un módulo corrector ortográfico basado en frecuencia de palabras y variaciones a distancia (eliminación, transposición, sustitución e inserción de caracteres).

## Tecnologías
- C / C++ (`stdio.h`, `string.h`, `ctype.h`, `stdlib.h`)
- Cabecera externa `corrector.h` (define `TAMTOKEN` y `NUMPALABRAS`)

## Estructura del proyecto
```text
├── Corrector.cpp
├── corrector.h
└── README.md
```

## Funcionamiento
- Diccionario: Lee un archivo de texto, separa subpalabras por espacios y signos de puntuación (,.;()[]), normaliza a minúsculas, contabiliza la frecuencia (iEstadisticas) de cada palabra única hasta NUMPALABRAS y ordena el diccionario alfabéticamente.
- Clona palabras: A partir de una palabra de entrada, genera variantes candidatas mediante eliminación, transposición de caracteres adyacentes, sustitución con ALFABETO e inserción de caracteres.
- Lista de candidatas: Filtra las palabras generadas que existen en el diccionario, elimina duplicados y ordena las sugerencias finales por frecuencia/peso (iPeso) de forma descendente.

## Ejecución
- Clona o descarga el repositorio.
- Asegúrate de tener corrector.h en el mismo directorio y un archivo main o arnés de pruebas que invoque las funciones del módulo (Diccionario, ClonaPalabras y ListaCandidatas).

## Autor
Angel Kenneth Sánchez Sandoval
