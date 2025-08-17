

**Descripción del problema y Algoritmo Genético**

## 1) Problema 

En comunidades rurales y de bajos ingresos, muchas personas con capacidad de pago no acceden a crédito formal por falta de historial, verificaciones presenciales y procesos lentos. Buscamos **ajustar automáticamente** los parámetros del motor de decisiones (umbrales de KYC/biometría, reglas de geolocalización, cortes de score alternativo y topes de oferta por segmento) para **maximizar la inclusión** y el valor esperado del portafolio, cumpliendo límites de **riesgo, fraude y fairness**.

## 2) Tipo de problema

Es un problema de **planificación/optimización de políticas** (qué decidir y con qué parámetros para cada solicitante), **no** de programación de recursos (scheduling de tareas u operaciones).

## 3) ¿Por qué usar un Algoritmo Genético (GA)?

* Espacio de búsqueda **grande, mixto y no convexo** (reales, enteros y binarios; reglas discretas).
* **Múltiples objetivos en conflicto** (inclusión vs. mora vs. fraude vs. fairness) con restricciones reglamentarias.
* Evaluación **por simulación offline** sobre histórico; función objetivo **no derivable**.
* GA explora combinaciones y **evita óptimos locales** mejor que métodos basados en gradiente.

## 4) Representación de la solución (cromosoma) y fitness

**Cromosoma (vector híbrido mínimo):**

* `g1`: umbral de liveness (0.80–0.95)
* `g2`: umbral de match facial (0.80–0.95)
* `g3`: α de capacidad (1.0–1.6)
* `g4`: corte `score_alt` para tasa preferente (500–750)
* `g5`: monto\_max Sisbén A (200k–800k)
* `g6`: tasa\_min Sisbén A (1.5%–3.0%/mes)
* `g7`: geofence\_estricto (0/1)
* `g8`: penalización por `device_risk` (0–1)

**Validez:** si un gen viola límites/regulación, se **repara** al borde permitido y se aplica **penalización suave**.

**Fitness (a maximizar):**
$\text{fitness}= w_1\,\text{Inclusión} + w_2\,\text{Profit} - \lambda_1\,\text{Default90} - \lambda_2\,\text{Fraude} - \lambda_3\,\text{Disparidad}$
Donde: Inclusión = % aprobadas; Profit = interés esperado − costo − pérdida esperada; Default90/Fraude = tasas esperadas; Disparidad = diferencia de aprobación entre segmentos (p. ej., Sisbén A/B o rural/urbano). Se fijan **penalizaciones altas** si se superan umbrales (p. ej., Default90>8% o Fraude>0.5%).

## 5) Elementos del GA en este problema

* **Población inicial:** 100–150 políticas (50% aleatorias factibles, 50% alrededor de la política actual).
* **Selección:** **torneo k=3–5** (o ranking) para balancear explotación y diversidad.
* **Cruce (crossover):**

  * Reales: **SBX** (simulated binary crossover).
  * Enteros/binarios: **uniforme** (prob. intercambio 0.6–0.8).
* **Mutación:**

  * Reales: **gaussiana/polynomial** con σ adaptativa.
  * Enteros/binarios: **flip** por gen (p=0.02–0.06).
* **Elitismo:** conservar el **mejor 2–5%** por generación.
* **Criterio de parada:** máximo **150–200 generaciones**, **o** **early stopping** tras **15–20** generaciones sin mejora, **o** cumplimiento de metas: Inclusión ≥35%, Default90 ≤8%, Fraude ≤0.5%, Disparidad ≤5 p.p.

> Carpeta sugerida: `/img/` para diagrama de flujo del GA y curva de convergencia.

![WhatsApp Image 2025-08-17 at 13 40 42_574f7d3c](https://github.com/user-attachments/assets/8e570dfe-c935-4a36-bd06-42ad6883681e)


flowchart TD
  A([Inicio]) --> B[Onboarding<br/>Datos mínimos + consentimientos + OTP]
  B --> C[KYC: documento + selfie<br/>(liveness & match)]
  C --> D{KYC ≥ umbrales?<br/>E1}
  D -- No --> Z1[[DECLINE<br/>Razón: identidad inválida]]
  D -- Sí --> E[Geolocalización<br/>geohash(6), device risk]
  E --> F{¿Zona restringida?<br/>E2}
  F -- Sí --> Z2[[DECLINE<br/>Razón: zona restringida]]
  F -- No --> G[Datos ampliados<br/>ingresos/egresos + (Sisbén/RUNT/DIAN)*]
  G --> H[Motor de decisión<br/>Reglas + capacidad + score_alt]
  H --> I{¿Capacidad suficiente?<br/>C1}
  I -- No --> Z3[[DECLINE<br/>Razón: capacidad insuficiente]]
  I -- Sí --> J{¿Score_alt ≥ corte?<br/>R1}
  J -- Sí --> K[[APPROVE<br/>Oferta preferente]]
  J -- No --> L[[REFER<br/>Revisión ligera]]
  L --> M{Resultado revisión}
  M -- Aprueba --> K
  M -- Rechaza --> Z4[[DECLINE]]

  K --> N[Oferta detallada<br/>monto, plazo, tasa, cuota]
  N --> O{¿Aceptar oferta?}
  O -- No --> Z5[[Fin: usuario no acepta]]
  O -- Sí --> P[Firma electrónica/OTP<br/>Contrato + pagaré]
  P --> Q[Desembolso<br/>cuenta o wallet]
  Q --> R[Notificaciones<br/>plan de pagos, recordatorios]
  R --> S([Fin])

  classDef decl fill:#ffe6e6,stroke:#ff6b6b,color:#000;
  class Z1,Z2,Z3,Z4,Z5 decl;
  %% Notas: E1/E2/C1/R1 referencian la tabla DMN mínima.

