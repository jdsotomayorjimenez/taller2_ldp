# Taller 2 - Introducción a Prolog

## Descripción

Este taller corresponde a una introducción al lenguaje de programación lógica **Prolog**, trabajado en el archivo `prueba.pl`. Se exploraron los principales tipos de datos del lenguaje, la definición de hechos y reglas, y la implementación de predicados tanto simples como recursivos.

---

## Tipos de datos explorados

- **Átomos**: identificadores simbólicos como `juan`, `ana`, `pedro`, `'Juan Lora'`
- **Números**: enteros y reales utilizados en operaciones aritméticas (`is`)
- **Estructuras**: términos compuestos con functor y argumentos, como `libro('Ana Karenina', 'Tolstoi', 'Luna', 2010)`
- **Hechos**: afirmaciones incondicionales que forman la base de conocimiento, como `tiene(juan, bicicleta)`
- **Reglas**: cláusulas condicionales que permiten inferir nueva información, como `densidad/2`

---

## Predicados implementados

| Predicado | Descripción |
|-----------|-------------|
| `tiene/2` | Relaciona personas con objetos o libros (hechos) |
| `cuadrado/2` | Calcula el cuadrado de un número |
| `media/3` | Calcula la media aritmética de dos valores |
| `factorial/2` | Factorial de N de forma recursiva |
| `fibonacci/2` | N-ésimo término de Fibonacci de forma recursiva |
| `mcd/3` | Máximo común divisor mediante el algoritmo de Euclides |
| `poblacion/2` | Hecho: población de un país |
| `area/2` | Hecho: área de un país |
| `densidad/2` | Calcula la densidad poblacional de un país |

---

## Capturas de ejecución

### Captura 1 — Consultas sobre hechos simples (`tiene/2`)
![Captura 1](capturas/1.png)

### Captura 2 — Consultas con estructuras (`libro/4`)
![Captura 2](capturas/2.png)

### Captura 3 — Predicado `cuadrado/2`
![Captura 3](capturas/3.png)

### Captura 4 — Predicado `media/3`
![Captura 4](capturas/4.png)

### Captura 5 — Predicado `factorial/2`
![Captura 5](capturas/5.png)

### Captura 6 — Predicado `fibonacci/2`
![Captura 6](capturas/6.png)

### Captura 7 — Predicado `mcd/3`
![Captura 7](capturas/7.png)

### Captura 8 — Predicados `poblacion/2` y `area/2`
![Captura 8](capturas/8.png)

### Captura 9 — Predicado `densidad/2`
![Captura 9](capturas/9.png)

---

## Archivos del repositorio

| Archivo | Descripción |
|--------|-------------|
| `prueba.pl` | Código fuente con todos los predicados |
| `Capturas - Prolog 1.pdf` | Capturas de ejecución en PDF |
| `capturas/` | Carpeta con las capturas en formato PNG |