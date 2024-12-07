# Flowchart Detallado de las diferentes partes del proyecto
## Main.m
```mermaid
graph TD
    A[Inicio] --> B[Operaciones iniciales]
    B --> C[Cargar datos CSV]
    C --> D[Buscar salidas]
    D --> E[Procesar datos]
    E --> F[Crear listas de aeronaves]
    F --> G[Calcular coordenadas estereográficas]
    G --> H[Calcular distancias entre salidas]
    H --> I[Analizar violaciones de separación]
    I --> J[Detectar puntos de giro]
    J --> K[Calcular distancias al sonómetro]
    K --> L[Analizar datos sobre el umbral]
    L --> M[Analizar IAS vs altura]
    M --> N[Guardar datos]
    N --> O[Comparar métodos de interpolación]
    O --> P[Fin]


```
