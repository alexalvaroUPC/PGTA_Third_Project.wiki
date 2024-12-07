# Flowchart Detallado de las diferentes partes del proyecto
## Main.m
```mermaid
graph TD
    A[Inicio] --> B
    subgraph Operaciones_Iniciales
        B[Limpiar workspace y cerrar figuras]
        B --> C[Establecer formato]
        C --> D[Cargar archivo CSV]
        D --> E[Llamar a asterixCSVtoMatrix]
    end

    subgraph asterixCSVtoMatrix
        E --> F[Abrir archivo CSV]
        F --> G[Leer todo el archivo como texto]
        G --> H[Extraer líneas del archivo]
        H --> I[Dividir primera línea para obtener encabezados]
        I --> J[Inicializar celda de datos]
        J --> K[Procesar filas restantes]
        K --> L[Dividir cada línea por punto y coma]
        L --> M[Ajustar número de columnas]
        M --> N[Guardar fila en matriz de datos]
        N --> O[Convertir celda de datos a matriz incluyendo encabezados]
        O --> P[Retornar dataMatrix]
    end

    subgraph Buscar_Salidas
        P --> Q[Cargar archivos de entrada]
        Q --> R[Encontrar salidas con findDepartures]
    end

    subgraph findDepartures
        R --> S[Leer archivos de entrada]
        S --> T[Identificar columnas relevantes]
        T --> U[Preparar matrices de salida]
        U --> V[Procesar cada fila de datos]
        V --> W[Determinar tipo de aeronave y estela]
        W --> X[Asignar SID y grupo SID]
        X --> Y[Clasificar salidas por pista]
        Y --> Z[Retornar departures24L y departures06R]
    end

    subgraph Procesamiento_Datos
        Z --> AA[Procesar datos 24L y 06R]
        AA --> AB[Llamar a asterixDataProcessing]
    end

    subgraph asterixDataProcessing
        AB --> AC[Identificar columnas en dataMatrix]
        AC --> AD[Convertir strings a números]
        AD --> AE[Convertir coordenadas geodésicas a estereográficas]
        AE --> AF[Corregir altitud]
        AF --> AG[Construir matriz de salida]
        AG --> AH[Ordenar por tiempo de despegue]
        AH --> AI[Retornar sortedByTOtime]
    end

    subgraph Crear_Listas_Aeronaves
        AI --> AJ[Crear vector de aeronaves 24L y 06R]
        AJ --> AK[Llamar a createAircraftVector]
    end

    subgraph createAircraftVector
        AK --> AL[Inicializar variables]
        AL --> AM[Procesar cada fila de datos]
        AM --> AN[Crear estructura AC para cada aeronave]
        AN --> AO[Calcular puntos de interpolación]
        AO --> AP[Retornar runwayAircrafts y tVector]
    end

    subgraph Calculos_Geograficos
        AP --> AQ[Calcular coordenadas estereográficas]
        AQ --> AR[Llamar a la funcion geodesica a estereografica]
    end

    subgraph singlePointGeodesic2Sterographic
        AR --> AS[Convertir coordenadas geodésicas a geocéntricas]
        AS --> AT[Convertir coordenadas geocéntricas a cartesianas]
        AT --> AU[Convertir coordenadas cartesianas a estereográficas]
        AU --> AV[Convertir unidades a millas náuticas]  
        AV --> AW[Retornar U, V, Hs]
    end

    subgraph Analisis_Distancias
        AW --> AX[Calcular distancias entre salidas]
        AW --> AY[Analizar separaciones]
    end

    subgraph distanceCalculation
        AX --> CA[Inicializar variables]
        CA --> CB[Procesar cada par de aeronaves]
        CB --> CC[Calcular separaciones]
        CC --> CD[Determinar aplicabilidad]
        CD --> CE[Retornar distances]
    end

    subgraph separationAnalysis
        AY --> DA
        CE --> DA[Analizar separaciones LoA]
        DA --> DB[Analizar separaciones RADAR]
        DB --> DC[Analizar separaciones Wake]
        DC --> DD[Retornar infringementsLoA, infringementsRADAR, infringementsWake]
    end
       

    subgraph Analisis_Adicional
        DD --> AZ
        CE --> AZ[Detectar puntos de giro para 24L]
        AZ --> BA[Calcular distancias al sonómetro]
        BA --> BB[Calcular datos sobre el umbral]
        BB --> BC[Análisis de IAS vs Altura]
    end

    subgraph turningPointDetection
        AZ --> EA[Definir coordenadas DVOR]
        EA --> EB[Procesar cada aeronave]
        EB --> EC[Interpolar datos de vuelo]
        EC --> ED[Calcular radiales]
        ED --> EF[Detectar punto de giro]
        EF --> EG[Almacenar datos del punto de giro]
        EG --> EH[Retornar aircraft actualizado]
    end

    subgraph distanceSonometer
        BA --> FA[Inicializar variables]
        FA --> FB[Procesar cada aeronave]
        FB --> FC[Calcular distancias a sonómetros]
        FC --> FD[Almacenar distancias mínimas]
        FD --> FE[Retornar aircraft actualizado]
    end

    subgraph aboveThresholdData
        BB --> GA[Determinar forma del área de estudio]
        GA --> GB[Procesar cada aeronave]
        GB --> GC[Interpolar datos de vuelo]
        GC --> GD[Calcular distancias al umbral]
        GD --> GE[Almacenar datos sobre el umbral]
        GE --> GF[Retornar aircraft actualizado]
    end

    subgraph heightIASdata
        BC --> HA[Procesar cada aeronave]
        HA --> HB[Interpolar IAS y altitud]
        HB --> HC[Calcular IAS a 850, 1500 y 3000 pies]
        HC --> HD[Almacenar valores de IAS]
        HD --> HE[Retornar aircraft actualizado]
    end

    subgraph Guardado_y_Comparacion
        HE --> BD[Guardar datos]
        GF --> BD
        FE --> BD
        EH --> BD
        BD --> BE[Comparar métodos de interpolación]
    end

    subgraph Comparacion_Interpolacion
        BE --> BF[Interpolación usando IVV]
        BF --> BG[Interpolación usando smartInterpolation]
        BG --> BH[Graficar resultados]
        BH --> BI[Comparar y decidir método]
    end

    BI --> BJ[Fin]

```
