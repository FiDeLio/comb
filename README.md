# KPI de Combustible - Documentación Técnica

## Índice
1. [Resumen General](#resumen-general)
2. [Estados Operacionales GPS](#estados-operacionales-gps)
3. [Detección de Recargas y Trasvasije](#detección-de-recargas-y-trasvasije)
4. [Cálculo de Consumo](#cálculo-de-consumo)
5. [Arquitectura del Sistema](#arquitectura-del-sistema)
6. [API y Endpoints](#api-y-endpoints)

---

## Resumen General

El KPI de Combustible es un sistema avanzado de monitoreo y análisis de consumo de combustible para embarcaciones marítimas. Combina datos de sensores de nivel de combustible con información GPS para proporcionar métricas detalladas sobre consumo, recargas y estados operacionales.

### Características Principales
- **Monitoreo en tiempo real** de niveles de combustible por tanque
- **Detección automática** de recargas externas y trasvasije entre tanques
- **Análisis por estado operacional**: Navegando, Fondeado, Detenido
- **Cálculo de consumo real** considerando recargas durante el período
- **Visualización temporal** con gráficos interactivos
- **Tracking GPS** con filtrado por fecha
- **Resumen diario** con distribución de estados y consumos

---

## Estados Operacionales GPS

### Definiciones

El sistema clasifica automáticamente la posición y actividad de la embarcación en tres estados principales:

#### 1. NAVEGANDO 🚢
**Condiciones:**
- Velocidad ≥ 0.2 nudos
- Movimiento sostenido con distancia significativa

**Características:**
- Consumo típico: **80-120 L/h**
- Máquinas principales operando
- Desplazamiento activo

**Criterios de detección:**
```javascript
NAVEGANDO_MIN_SPEED: 0.2 nudos
```

#### 2. FONDEADO ⚓
**Condiciones:**
- Velocidad ≤ 0.1 nudos
- Radio de movimiento: **20-300 metros**
- Deriva natural del ancla permitida

**Características:**
- Consumo típico: **30-40 L/h**
- Anclado en espera (clima, marea, autorización)
- Movimiento por corrientes y viento natural
- Máquinas auxiliares operando

**Criterios de detección:**
```javascript
DETENIDO_MAX_SPEED: 0.1 nudos
FONDEADO_MAX_RADIUS: 300 metros
DETENIDO_MAX_RADIUS: 20 metros
```

**Lógica de decisión:**
- Si `velocidad ≤ 0.1 nudos` Y `radio_movimiento > 20m` Y `radio_movimiento ≤ 300m` → **FONDEADO**
- Permite deriva natural del ancla por corrientes y viento
- Movimiento mayor a 300m pero velocidad baja → Sigue siendo **FONDEADO** (ancla arrastrando o corrientes fuertes)

#### 3. DETENIDO 🔧
**Condiciones:**
- Velocidad ≤ 0.1 nudos
- Radio de movimiento: **< 20 metros**
- GPS muy estable (amarrado en muelle/puerto)

**Características:**
- Consumo típico: **25-30 L/h**
- Atracado en puerto o muelle
- Mantenimiento o descarga
- Solo servicios auxiliares mínimos

**Criterios de detección:**
```javascript
DETENIDO_MAX_SPEED: 0.1 nudos
DETENIDO_MAX_RADIUS: 20 metros
```

**Lógica de decisión:**
- Si `velocidad ≤ 0.1 nudos` Y `radio_movimiento ≤ 20m` → **DETENIDO**
- GPS extremadamente estable indica amarre físico

### Ventana de Contexto

Para determinar el estado, el sistema analiza puntos GPS en una ventana temporal:

```javascript
CONTEXT_WINDOW_MINUTES: 60 minutos (±30min antes y después)
```

Esto permite:
- Evitar cambios de estado por ruido GPS momentáneo
- Calcular radio de movimiento real en el período
- Distinguir entre deriva natural y navegación

### Algoritmo de Detección

```javascript
function determineState(currentPoint, nearbyPoints) {
  const speed = currentPoint.speed || 0;

  // Regla 1: Velocidad alta = navegando
  if (speed >= 0.2) return 'NAVEGANDO';

  // Regla 2: Velocidad muy baja - analizar posición
  if (speed <= 0.1) {
    const maxDistance = calculateMaxDistance(nearbyPoints);

    // GPS muy estable = detenido en puerto
    if (maxDistance <= 20) return 'DETENIDO';

    // Deriva natural = fondeado
    if (maxDistance <= 300) return 'FONDEADO';

    // Deriva excesiva pero sin velocidad = fondeado (corrientes)
    return 'FONDEADO';
  }

  // Regla 3: Velocidad intermedia - analizar distancia
  const maxDistance = calculateMaxDistance(nearbyPoints);
  if (maxDistance <= 300) return 'FONDEADO';

  return 'NAVEGANDO';
}
```

---

## Detección de Recargas y Trasvasije

### Tipos de Eventos

#### 1. Recarga Externa 🔋
Inyección de combustible desde fuente externa (camión cisterna, muelle).

**Criterios de Detección:**
```javascript
NOISE: 500 L                      // Variación normal por movimiento del barco
REFILL_HOUR_MIN: 800 L/h          // Aumento mínimo por hora durante recarga
REFILL_TOTAL_MIN: 3000 L          // Mínimo acumulado para reportar recarga
MAX_REFILL_DURATION: 12 horas     // Duración máxima de una recarga
REFILL_TIMEOUT_HOURS: 3 horas     // Timeout sin aumentos significativos
```

**Algoritmo:**
1. Agrupar datos de combustible por timestamp
2. Calcular suma total de todos los tanques
3. Detectar aumento sostenido > 800 L/h
4. Acumular hasta detectar fin de recarga (timeout o duración máxima)
5. Si total acumulado > 3000 L → Reportar como recarga externa

**Validaciones:**
- ✅ Recarga SOLO si embarcación **NO está navegando**
- ✅ Típicamente ocurre en horario nocturno (22:00 - 07:00)
- ✅ Considera consumo durante recarga (~80 L/h)
- ✅ Suma total de tanques debe aumentar

**Ejemplo de Detección:**
```
Hora    | Babor  | Estribor | Popa   | TOTAL  | Delta   | Acción
--------|--------|----------|--------|--------|---------|------------------
21:00   | 2,000  | 2,500    | 3,000  | 7,500  | -       | -
22:00   | 8,000  | 2,400    | 2,900  | 13,300 | +5,800  | ✅ Inicio recarga
23:00   | 14,000 | 2,300    | 2,800  | 19,100 | +5,800  | Recargando...
00:00   | 14,000 | 8,500    | 2,700  | 25,200 | +6,100  | Recargando...
01:00   | 13,900 | 14,400   | 2,600  | 30,900 | +5,700  | Recargando...
02:00   | 13,800 | 14,300   | 8,700  | 36,800 | +5,900  | Recargando...
03:00   | 13,700 | 14,200   | 8,600  | 36,500 | -300    | ✅ Fin recarga
--------|--------|----------|--------|--------|---------|------------------
TOTAL RECARGADO: 29,000 L
Duración: 5 horas
Horario: Nocturno ✅
```

#### 2. Trasvasije 🔄
Transferencia de combustible entre tanques de la misma embarcación.

**Criterios de Detección:**
```javascript
TRANSFER_MIN: 500 L               // Trasvasije mínimo detectable por tanque
TRANSFER_TOTAL_MIN: 500 L         // Total mínimo trasvasado para reportar
```

**Algoritmo:**
1. Detectar aumentos en un tanque simultáneos con bajadas en otro(s)
2. Validar que suma total permanezca constante (±500L por ruido)
3. Si transferencia > 500 L → Reportar como trasvasije

**Validación de Balance:**
```javascript
suma_aumentos ≈ suma_bajadas (±500L tolerancia)
suma_total_antes ≈ suma_total_después (±500L tolerancia)
```

**Ejemplo de Detección:**
```
Hora  | Babor   | Estribor | Popa    | TOTAL   | Evento
------|---------|----------|---------|---------|------------------
10:00 | 12,000  | 14,000   | 8,000   | 34,000  | -
11:00 | 6,000   | 14,000   | 14,000  | 34,000  | ✅ Trasvasije detectado
                                                    Babor → Popa: 6,000L
```

### Condiciones de Recarga

**Horario Típico:**
- Recargas nocturnas: **22:00 - 07:00 hrs**
- Badge 🌙 Nocturna si está en este rango

**Estado Operacional:**
- **NO navegando** (fondeado o detenido)
- Si no hay datos GPS: Asume **FONDEADO** (en puerto recargando)

**Duración Típica:**
- 2-6 horas para recargas completas
- Timeout de 3 horas sin aumentos → Cierra recarga

---

## Cálculo de Consumo

### Fórmula Base

El sistema calcula el consumo real considerando las recargas:

```javascript
Consumo Real = (Stock Inicial + Recargas del Período) - Stock Final
```

### Cálculo Diario

Para cada día se calcula:

1. **Stock Inicial (00:00)**
   - Busca puntos GPS en ventana de ±10 minutos alrededor de medianoche
   - Suma de todos los tanques en ese momento
   - Usa los MISMOS datos que el gráfico para consistencia

2. **Recargas del Día**
   - Suma de todas las recargas externas detectadas en el día
   - Agrupado por fecha y sensor

3. **Consumo Bruto**
   ```javascript
   consumo_bruto = stock_00:00 - stock_23:59
   ```

4. **Consumo Real**
   ```javascript
   consumo_real = consumo_bruto + total_recargas
   ```

### Distribución por Estado

El consumo total del día se distribuye proporcionalmente entre estados:

```javascript
proporcion_estado = puntos_gps_en_estado / total_puntos_gps
consumo_estado = consumo_real * proporcion_estado
```

**Ejemplo:**
```
Día: 22/10/2025
Stock 00:00: 41,747 L
Recargas: 0 L
Stock 23:59: 38,444 L

Consumo Bruto: 41,747 - 38,444 = 3,303 L
Consumo Real: 3,303 + 0 = 3,303 L

Puntos GPS:
- Navegando: 102 puntos (31%)
- Fondeado: 165 puntos (50%)
- Detenido: 65 puntos (19%)
Total: 332 puntos

Distribución:
- Navegando: 3,303 * 0.31 = 1,024 L (8.5h → 120 L/h) ✅
- Fondeado: 3,303 * 0.50 = 1,652 L (13.8h → 40 L/h) ✅
- Detenido: 3,303 * 0.19 = 627 L (5.5h → 28 L/h) ✅
```

### Métricas de Consumo

#### Consumo por Hora (L/h)
```javascript
consumo_L/h = consumo_total_estado / horas_en_estado
```

**Rangos Esperados:**
- Navegando: 80-120 L/h
- Fondeado: 30-40 L/h
- Detenido: 25-30 L/h

#### Validaciones
- ❌ Consumo negativo → Posible error de sensor o recarga no detectada
- ⚠️ Consumo > capacidad_tanque * 90% → Posible fuga o dato erróneo
- ⚠️ L/h fuera de rango → Revisar clasificación de estado

---

## Arquitectura del Sistema

### Backend Services

#### 1. NavigationStateService.js
**Responsabilidad:** Determinar estado operacional GPS

**Métodos principales:**
- `getTrackingWithStates(nodeId, companyId, startDate, endDate)`
  - Obtiene datos GPS y calcula estado para cada punto
  - Retorna array de puntos con propiedad `state`

- `determineState(currentPoint, nearbyPoints)`
  - Algoritmo de decisión de estado
  - Retorna: 'NAVEGANDO' | 'FONDEADO' | 'DETENIDO'

- `calculateStateSummary(trackingWithStates)`
  - Resumen agregado: horas, distancia, consumo por estado

- `getDailySummary(trackingWithStates)`
  - Resumen diario agrupado por fecha

#### 2. FuelRefillDetectionService.js
**Responsabilidad:** Detectar recargas y trasvasije

**Métodos principales:**
- `calculateRealConsumption(fuelWithStates, trackingWithStates)`
  - Análisis completo de recargas y trasvasije
  - Retorna objeto con eventos detectados

- `detectExternalRefills(groupedPoints, trackingStates)`
  - Algoritmo de detección de recargas externas
  - Valida estado GPS y horario

- `detectTransfers(fuelData)`
  - Detecta trasvasije entre tanques
  - Valida balance total

#### 3. FuelConsumptionByStateService.js
**Responsabilidad:** Calcular consumo por estado operacional

**Métodos principales:**
- `getFullAnalysis(nodeId, sensorNodeIds, companyId, startDate, endDate, useClean)`
  - Método principal que orquesta todo el análisis
  - Retorna objeto completo con tracking, fuel y métricas

- `getDailyConsumptionByState(fuelWithStates, trackingWithStates, fuelDataRaw, refillAnalysis)`
  - Calcula consumo diario considerando recargas
  - Distribuye consumo proporcionalmente por estado

- `matchFuelWithStates(fuelData, trackingWithStates)`
  - Relaciona puntos de combustible con estados GPS
  - Ventana de tolerancia: ±2 horas

### Frontend Modules

#### 1. FuelGpsStates.js
**Responsabilidad:** UI y visualización de estados GPS

**Componentes:**
- Tarjetas de resumen por estado
- Tabla resumen diaria interactiva
- Mapa GPS con filtrado por fecha
- Lista de eventos detectados (recargas/trasvasije)

**Interactividad:**
- Click en fila de tabla → Filtra mapa GPS + Marca líneas en chart
- Auto-expansión al cargar datos
- Layout responsivo (col-6 o col-12 según eventos)

#### 2. FuelCharts.js
**Responsabilidad:** Gráficos de evolución temporal

**Métodos principales:**
- `generateFuelLevelChart(data, containerId, height)`
  - Genera gráfico de líneas con ECharts
  - Soporte para múltiples tanques

- `updateChartDateMarkers(selectedDates)`
  - Agrega líneas verticales punteadas para días seleccionados
  - NO re-renderiza, solo actualiza marcas visuales

### Database Schema

#### Tablas principales:

**trackings**
```sql
id            SERIAL PRIMARY KEY
node_id       INTEGER
company_id    INTEGER
ts            TIMESTAMP
lat           DECIMAL(10, 8)
lng           DECIMAL(11, 8)
speed         DECIMAL(6, 2)  -- nudos
heading       INTEGER         -- grados
```

**sensor_values**
```sql
id            SERIAL PRIMARY KEY
sensor_id     INTEGER
node_id       INTEGER
company_id    INTEGER
register      INTEGER
ts            TIMESTAMP
value         DECIMAL
created_at    TIMESTAMP
```

**sensor_nodes**
```sql
id                    SERIAL PRIMARY KEY
sensor_id             INTEGER
node_id               INTEGER
company_id            INTEGER
register              INTEGER
alias                 VARCHAR
fuel_tank_capacity    DECIMAL
formula               TEXT
```

---

## API y Endpoints

### GET/POST /apps/sensorMonitor/api/fuelKpi/consumptionByState

**Descripción:** Obtiene análisis completo de consumo por estado operacional

**Request Body:**
```json
{
  "nodeId": 123,
  "sensors": [132, 133, 134, 135],
  "start": "2025-10-21T00:00:00",
  "end": "2025-10-22T23:59:59",
  "unit": "liters",
  "enableCleaning": true
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "tracking": {
      "points": [...],           // Array de puntos GPS con estado
      "summary": {
        "navegando": {
          "hours": 8.5,
          "distance": 172.8,     // millas náuticas
          "liters_per_hour": 120.5
        },
        "fondeado": { ... },
        "detenido": { ... }
      },
      "dailySummary": [...]      // Resumen por día
    },
    "fuel": {
      "data": [...],             // Datos de combustible con estado
      "consumptionByState": {
        "navegando": {
          "total": 1024,
          "count": 102,
          "periods": [...]
        },
        ...
      },
      "dailyConsumption": [
        {
          "date": "2025-10-22",
          "initial_stock": 41747,
          "total_consumption": 3303,
          "navegando": {
            "consumption": 1024,
            "hours": 8.5
          },
          "fondeado": { ... },
          "detenido": { ... }
        }
      ],
      "refillAnalysis": {
        "events": {
          "external_refills": [
            {
              "start_timestamp": "2025-10-21T22:00:00",
              "end_timestamp": "2025-10-22T03:00:00",
              "duration_hours": 5,
              "amount": 29000,
              "sensor_node_id": 132,
              "tank_name": "Babor",
              "before_level": 2000,
              "after_level": 31000,
              "night_refill": true,
              "state": "FONDEADO"
            }
          ],
          "transfers": [...]
        }
      }
    },
    "hasGpsData": true,
    "period": {
      "start": "2025-10-21T00:00:00",
      "end": "2025-10-22T23:59:59"
    }
  }
}
```

### Caché Redis

**Estrategia:**
- TTL datos recientes (<7 días): 5 minutos
- TTL datos antiguos (>7 días): 30 minutos
- Clave: `fuel:res:c{companyId}:s{sensorIds}:{start}:{end}:{unit}:{enableCleaning}`

**Limpieza manual:**
```bash
node scripts/clear-fuel-cache.js
```

---

## Casos de Uso

### 1. Análisis de Recarga
**Objetivo:** Verificar que se cargaron los litros facturados

**Proceso:**
1. Filtrar período de recarga (ej: 21/10/2025)
2. Revisar tabla "Eventos Detectados"
3. Validar:
   - ✅ Total recargado
   - ✅ Horario (típicamente nocturno)
   - ✅ Estado (fondeado/detenido)
   - ✅ Duración razonable (2-6 horas)

**Ejemplo:**
```
Recarga: 21/10/2025 22:00-03:00
Total: 29,000 L
Factura: 28,500 L
Diferencia: +500 L (1.7%) ✅ Dentro de margen de error
```

### 2. Optimización de Consumo
**Objetivo:** Reducir consumo en estado fondeado

**Análisis:**
```
Resumen 7 días:
- Fondeado: 156 horas → 6,240 L (40 L/h)
- Meta: 35 L/h
- Ahorro potencial: (40-35) * 156 = 780 L/semana
- Ahorro anual: ~3,250 L
```

**Acciones:**
- Optimizar uso de máquinas auxiliares
- Mejorar aislamiento térmico
- Revisar procedimientos de fondeo

### 3. Auditoría de Consumo
**Objetivo:** Explicar consumo elevado en período

**Proceso:**
1. Ver distribución de estados en tabla diaria
2. Identificar días con mayor consumo L/h
3. Cruzar con eventos:
   - Condiciones climáticas adversas
   - Carga pesada
   - Ruta con corrientes fuertes

---

## Mantenimiento

### Calibración de Umbrales

Los umbrales pueden ajustarse según comportamiento de la flota:

**NavigationStateService.js:**
```javascript
const THRESHOLDS = {
    NAVEGANDO_MIN_SPEED: 0.2,        // Ajustar según características del barco
    FONDEADO_MAX_RADIUS: 300,        // Ajustar según tipo de ancla
    DETENIDO_MAX_RADIUS: 20,
    DETENIDO_MAX_SPEED: 0.1,
};
```

**FuelRefillDetectionService.js:**
```javascript
static THRESHOLDS = {
    NOISE: 500,                      // Ajustar según estabilidad de sensores
    REFILL_HOUR_MIN: 800,            // Ajustar según caudal de bombas
    REFILL_TOTAL_MIN: 3000,          // Ajustar según tamaño mínimo de recargas
    TRANSFER_MIN: 500,
};
```

### Monitoreo de Precisión

**Indicadores de calidad:**
- Tasa de recargas detectadas vs. facturadas: >95%
- Consumo L/h dentro de rangos esperados: >90%
- Puntos GPS con estado asignado: >98%

---

## Glosario

- **Nudo**: Unidad de velocidad marítima (1 nudo = 1.852 km/h)
- **Milla Náutica**: Unidad de distancia marítima (1 mn = 1.852 km)
- **Fondeo**: Anclaje temporal de embarcación
- **Trasvasije**: Transferencia de combustible entre tanques
- **Deriva**: Movimiento involuntario por corrientes/viento
- **L/h**: Litros por hora (unidad de consumo)

---

## Contacto y Soporte

Para consultas técnicas o ajustes de parámetros:
- Documentación código: Ver comentarios inline en servicios
- Issues: https://github.com/anthropics/claude-code/issues
- Logs: Ver consola del navegador (F12) para debugging frontend

---

**Versión:** 1.0
**Última actualización:** Noviembre 2025
**Autor:** Sistema Kalafate - Monitoreo Marítimo

