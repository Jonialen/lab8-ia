
# Laboratorio 8 – CC3045 Inteligencia Artificial

**Universidad del Valle de Guatemala**
Iris Ayala – 23965 | Jonathan Díaz – 23837 | Anggie Quezada – 23643

---

## Descripción

Implementación de tres algoritmos para resolver un problema de **Satisfacción de Restricciones (CSP)**: asignar 8 microservicios (M1–M8) a 3 servidores físicos (S1, S2, S3) respetando restricciones de capacidad y anti-afinidad.

### Restricciones del problema
- **Capacidad**: ningún servidor puede alojar más de 3 microservicios.
- **Anti-afinidad**: los pares (M1,M2), (M3,M4), (M5,M6) y (M1,M5) no pueden estar en el mismo servidor.

---

## Algoritmos implementados

### Task 2.1 – Backtracking Search con Forward Checking
Búsqueda sistemática con poda anticipada. Después de cada asignación se propagan las restricciones hacia adelante eliminando valores incompatibles de los dominios vecinos. Usa la heurística **MRV** para elegir la variable con menor dominio primero. Garantiza encontrar solución si existe.

### Task 2.2 – Beam Search
Búsqueda informada que mantiene los **K mejores candidatos** parciales en cada paso. La función de peso prioriza asignaciones con menor número de violaciones. Permite configurar el parámetro K. No garantiza completitud.

### Task 2.3 – Local Search (ICM)
Búsqueda local mediante **Modos Condicionales Iterados**. Parte de una asignación aleatoria completa y mejora iterativamente un microservicio a la vez, moviéndolo al servidor que minimice violaciones. Incluye límite de iteraciones y reintentos automáticos con distintas semillas.

### Task 2.4 – Benchmarking
| Algoritmo        | Solución  | Tiempo (ms) | Nodos/Iter | Completitud |
|------------------|-----------|-------------|------------|-------------|
| Backtracking     | ✓ Válida  | ~0.056      | 8          | Completo    |
| Beam Search K=3  | ✓ Válida  | ~0.133      | 66         | Incompleto  |
| Local Search ICM | ✓ Válida  | ~0.044      | 4          | Incompleto  |

---

## Archivos

| Archivo | Descripción |
|---|---|
| `lab8.ipynb` | Notebook con implementación completa de los 3 algoritmos |
| `Lab8-ia.pdf` | Respuestas escritas al Task 1 y documentación |

---

## Video de presentación

[![Video Lab 8](https://img.shields.io/badge/YouTube-Ver%20presentación-red?logo=youtube)](https://youtu.be/pq6Yi2g73M0)

🎥 [https://youtu.be/pq6Yi2g73M0](https://youtu.be/pq6Yi2g73M0)

---

## Requisitos

```bash
pip install jupyter
```

Solo se usan librerías de la biblioteca estándar de Python: `random`, `time`, `copy`, `collections`.

## Ejecución

```bash
jupyter notebook lab8.ipynb
```
