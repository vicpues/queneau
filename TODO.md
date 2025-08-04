# POR HACER

## MÉTODOS PÚBLICOS

- Crear palabra:
  - INPUTS:
    - numeroSilabas
    - posicionAcento
    - categoria:
      - sustantivo { raiz ; genero ; numero ; propioComun ; definicion }
      - adjetivo { raiz ; generoValido ; numeroValido ; definicion }
      - verbo { raiz ; conjugacion ; transitivo ; pronominalidad ; idiomaDeOrigen ; coloquial ; definicion }

- Crear raíz
- transcribir fonéticamente
- Silabar
- Crear derivadas (género, número, compuestas...)
- Conjugar

## LISTA

- [_] Rellenar README

## MODELO

- Generación:
  - Posibles variables para generar una palabra:
    - Categoría (sustantivo, adjetivo, determinante, pronombre, verbo, adverbio, preposición, conjunción, interjección)

- Diccionario:
  - Estructura de datos para minimizar y representar la lista de palabras entera (para buscar si una palabra generada ya existe)
  - Búsqueda binaria rápida del diccionario

- Fonética
  - Funciones para transcribir una palabra a transcripcción fonética amplia

- Ortografía
  - Funciones para ortografiar una palabra a lo random o según unas reglas
