# Sistema de Detección de Recargas y Cálculo de Consumo Real

**Fecha:** 6 de Noviembre 2025
**Módulo:** Combustible GPS + Estados Operacionales

---

## 🎯 Objetivo

Calcular el consumo real de combustible considerando:
- **Recargas externas** (combustible agregado desde fuera)
- **Trasvasije interno** (movimiento entre tanques del mismo nodo)
- **Ruido por movimiento** del barco (variaciones por oleaje)
- **Consumo durante recarga** (~80 L/h mientras se carga)

---

## 📊 Problema

### Consumo Aparente vs Real

**Ejemplo sin considerar recargas:**
```
Stock Inicial (01/10): 5000L
Stock Final (31/10):  3000L
────────────────────────────
Consumo Aparente:      2000L  ❌ INCORRECTO
```

**Si hubo una recarga de 12000L el 09/10:**
```
Stock Inicial:         5000L
Recarga:              +12000L
Stock Final:           3000L
────────────────────────────
Consumo Real:         14000L  ✅ CORRECTO
```

---

## 🔍 Algoritmo de Detección

### 1. Agrupación por Timestamp

Agrupa todos los sensores de combustible del nodo por timestamp para analizar la suma total:

```javascript
{
  ts: '2025-10-09 12:00:00',
  sensors: {
    123: { value: 5000, name: 'Babor' },
    124: { value: 4500, name: 'Estribor' },
    125: { value: 3000, name: 'Popa' }
  },
  total: 12500  // ← Suma de todos los tanques
}
```

### 2. Umbrales de Detección

```javascript
const THRESHOLDS = {
    NOISE: 200,                    // ±200L variación por movimiento del barco
    EXTERNAL_REFILL_MIN: 5000,     // Recarga externa mínima
    TRANSFER_MIN: 500,             // Trasvasije mínimo detectable
    CONSUMPTION_DURING_REFILL: 80, // L/h mientras se carga
    MAX_REFILL_DURATION: 6         // Máximo 6 horas para una recarga
};
```

### 3. Detección de Eventos

#### A. Recarga Externa
```javascript
if (totalDiff > EXTERNAL_REFILL_MIN) {
    // Suma total del nodo aumentó >5000L
    // Ejemplo: 12500L → 24500L = +12000L recarga
}
```

#### B. Trasvasije Interno
```javascript
if (Math.abs(totalDiff) <= NOISE && tankDiff > TRANSFER_MIN) {
    // Suma total constante PERO un tanque subió
    // Ejemplo:
    // - Total: 12500L → 12500L (sin cambio)
    // - Babor: 5000L → 6000L (+1000L)
    // - Estribor: 4500L → 3500L (-1000L)
    // = Trasvasije de Estribor → Babor
}
```

#### C. Ruido (Filtrado)
```javascript
if (Math.abs(totalDiff) <= NOISE) {
    // Variaciones pequeñas por movimiento
    // Se ignoran en el cálculo de consumo
}
```

### 4. Consumo durante Recarga

Durante una recarga, el barco sigue operando y consumiendo:

```javascript
if (timeDiff > 0 && timeDiff <= MAX_REFILL_DURATION) {
    estimated_consumption = CONSUMPTION_DURING_REFILL * timeDiff;
    // Ej: Recarga de 3 horas = ~240L consumidos durante la carga
}
```

---

## 🏗️ Arquitectura

### Backend

#### 1. **FuelRefillDetectionService.js** (Nuevo)

Servicio especializado en detectar recargas y trasvasije:

```javascript
class FuelRefillDetectionService {
    // Agrupa puntos por timestamp
    static groupByTimestamp(fuelData)

    // Detecta eventos de recarga/trasvasije
    static detectRefillEvents(fuelData)

    // Calcula consumo real
    static calculateRealConsumption(fuelData)
}
```

**Métodos principales:**

```javascript
// Detectar eventos
const events = FuelRefillDetectionService.detectRefillEvents(fuelData);
// Retorna:
{
    external_refills: [
        {
            type: 'EXTERNAL_REFILL',
            timestamp: '2025-10-09 12:00:00',
            amount: 12000,
            duration_hours: 3,
            estimated_consumption_during_refill: 240,
            tanks: { ... }
        }
    ],
    transfers: [
        {
            type: 'TRANSFER',
            timestamp: '2025-10-09 15:00:00',
            from: { id: 124, name: 'Estribor', amount: 1000 },
            to: { id: 123, name: 'Babor', amount: 1000 }
        }
    ],
    noise_filtered: 42  // Puntos ignorados por ruido
}

// Calcular consumo real
const analysis = FuelRefillDetectionService.calculateRealConsumption(fuelData);
// Retorna:
{
    real_consumption: 14000,
    apparent_consumption: 2000,
    total_refills: 12000,
    refill_count: 1,
    transfer_count: 1,
    events: { ... }
}
```

#### 2. **FuelConsumptionByStateService.js** (Modificado)

Integra la detección de recargas en el análisis:

```javascript
static async getFullAnalysis(nodeId, sensorNodeIds, companyId, startDate, endDate) {
    // ... obtener datos GPS y combustible ...

    // Detectar recargas y trasvasije
    const refillAnalysis = FuelRefillDetectionService.calculateRealConsumption(fuelData);

    // Calcular métricas de L/h por estado
    const consumptionRates = {
        navegando: consumptionByState.navegando.total / navigationSummary.navegando.hours,
        fondeado: consumptionByState.fondeado.total / navigationSummary.fondeado.hours,
        detenido: consumptionByState.detenido.total / navigationSummary.detenido.hours
    };

    return {
        tracking: { ... },
        fuel: {
            data: fuelWithStates,
            consumptionByState,
            dailyConsumption,
            refillAnalysis  // ← Nuevo
        },
        ...
    };
}
```

#### 3. **FuelKpiController.js** (Caché agregado)

```javascript
async getConsumptionByState(req, res) {
    // Intentar obtener del caché Redis
    const cached = await this.cache.get('result', { ... });

    if (cached) {
        return res.json({ success: true, ...cached, cached: true });
    }

    // Calcular y guardar en caché
    const analysis = await FuelConsumptionByStateService.getFullAnalysis(...);
    await this.cache.set('result', { ... }, analysis);

    res.json({ success: true, ...analysis });
}
```

**TTL del caché:**
- Datos recientes (<7 días): 5 minutos
- Datos antiguos (>7 días): 30 minutos

### Frontend

#### 1. **Tarjetas de Resumen** (Actualizado)

Ahora muestran **L/h** además de horas y distancia:

```javascript
renderStateSummary() {
    navegandoRate.textContent = `⛽ ${summary.navegando.liters_per_hour.toFixed(1)} L/h`;
    fondeadoRate.textContent = `⛽ ${summary.fondeado.liters_per_hour.toFixed(1)} L/h`;
    detenidoRate.textContent = `⛽ ${summary.detenido.liters_per_hour.toFixed(1)} L/h`;
}
```

#### 2. **Alertas de Eventos** (Nuevo)

```javascript
renderRefillAlerts() {
    // Detectar si hay eventos
    if (hasEvents) {
        // Mostrar alertas de recargas externas
        // Mostrar alertas de trasvasije
        // Mostrar consumo real vs aparente
    }
}
```

**Visualización:**
```
┌─────────────────────────────────────────────────────┐
│ 🛢️ Eventos Detectados                              │
├─────────────────────────────────────────────────────┤
│ 🔋 Recargas Externas:                              │
│   ┌─────────────────────────────────────────┐      │
│   │ 09/10/2025 12:30:00                     │      │
│   │ ⬆️ +12000L (~240L consumidos durante)   │      │
│   └─────────────────────────────────────────┘      │
│                                                     │
│ 🔄 Trasvasije Interno:                             │
│   ┌─────────────────────────────────────────┐      │
│   │ 09/10/2025 15:00:00                     │      │
│   │ Estribor ➡️ Babor                        │      │
│   │ ~1000L trasvasados                      │      │
│   └─────────────────────────────────────────┘      │
├─────────────────────────────────────────────────────┤
│ Consumo Aparente: 2000L                            │
│ Consumo Real: 14000L                               │
└─────────────────────────────────────────────────────┘
```

---

## 📈 Métricas Calculadas

### Por Estado Operacional

```javascript
{
    navegando: {
        hours: 18.8,
        distance: 156.2,
        liters_per_hour: 95.3,  // ← Nuevo
        consumption: 1792
    },
    fondeado: {
        hours: 1.5,
        distance: 0.2,
        liters_per_hour: 12.7,  // ← Nuevo
        consumption: 19
    },
    detenido: {
        hours: 9.8,
        distance: 0.0,
        liters_per_hour: 8.5,   // ← Nuevo
        consumption: 83
    }
}
```

### Análisis de Recargas

```javascript
{
    real_consumption: 14000,
    apparent_consumption: 2000,
    total_refills: 12000,
    refill_count: 1,
    transfer_count: 1,
    events: {
        external_refills: [...],
        transfers: [...],
        noise_filtered: 42
    }
}
```

---

## ✅ Beneficios

1. **Consumo real preciso**: Considera todas las recargas
2. **Detección automática**: No requiere input manual
3. **Distingue trasvasije**: No confunde con recarga externa
4. **Filtra ruido**: Ignora variaciones por movimiento
5. **Métricas por estado**: L/h navegando, fondeado, detenido
6. **Caché inteligente**: Respuestas rápidas con Redis
7. **Alertas visuales**: Usuario ve eventos detectados

---

## 🧪 Casos de Prueba

### Caso 1: Recarga Externa Simple
```
Entrada:
  Punto 1: Total = 5000L
  Punto 2: Total = 17000L (+12000L)

Resultado:
  ✅ Recarga externa detectada: +12000L
  ✅ Consumo real calculado correctamente
```

### Caso 2: Trasvasije Sin Recarga
```
Entrada:
  Punto 1: Babor=5000L, Estribor=4500L, Total=9500L
  Punto 2: Babor=6000L, Estribor=3500L, Total=9500L

Resultado:
  ✅ Trasvasije detectado: Estribor → Babor (1000L)
  ✅ NO detectado como recarga externa
```

### Caso 3: Ruido por Movimiento
```
Entrada:
  Punto 1: Total = 9500L
  Punto 2: Total = 9600L (+100L)

Resultado:
  ✅ Filtrado como ruido (<200L)
  ✅ NO afecta cálculo de consumo
```

---

## 📝 Archivos Modificados

### Backend
- ✅ **services/FuelRefillDetectionService.js** (Nuevo)
- ✅ **services/FuelConsumptionByStateService.js** (Modificado)
- ✅ **controllers/apps/sensorMonitor/api/FuelKpiController.js** (Caché agregado)

### Frontend
- ✅ **public/javascripts/apps/sensorMonitor/kpi/fuel/fuelGpsStates.js**
  - Alertas de recargas
  - Métricas L/h en tarjetas

---

**Implementado:** 6 de Noviembre 2025
**Autor:** Sistema Kalafate IoT
