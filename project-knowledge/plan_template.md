Template del plan de inversión — v7.1 (entrega DEFAULT como archivo Markdown, opt-in a JSX)

CAMBIO vs v7.0: el formato default del entregable ahora es **archivo Markdown estructurado**
(`.md`), no artifact JSX. El JSX queda disponible como opt-in cuando el usuario lo declara
explícito en su prompt. Razón: JSX consume 3-4x más tokens que markdown para presentar la
misma información, y las tabs interactivas no aportan valor proporcional en sesiones de
1-2 posiciones con capital chico.

Esto NO cambia ningún chequeo de fondo (B1–B20 siguen aplicando con la misma fuerza). Los
datos siguen viniendo de tools reales, nunca inventados. B15/B17/B18 enforce trazabilidad
igual en markdown que en JSX. Solo cambia el medio de presentación.

═══════════════════════════════════════════════════════════════════════════════
FORMATO MARKDOWN (DEFAULT) — estructura del archivo `.md`
═══════════════════════════════════════════════════════════════════════════════

Estructura obligatoria del archivo `plan_inversion_YYYYMMDD.md`:

```markdown
# Plan de Inversión — [Fecha] — Capital $[X]

> Generado: [DD-MM-AAAA] · Horizonte: [X-YM] · Perfil: [ALTO/MOD/BAJO]

---

## 📊 Plan

### Decisión
| Item | Valor |
|---|---|
| Ticker elegido | [TICKER] |
| Nombre | [Razón social] |
| Sector / Vertical | [Sector] / [vertical: equity, crypto, etc.] |
| Venue | eToro |
| Capital asignado | $[X.XX] ([Y.Y%] del total) |
| Precio entrada | $[X.XX] (limit / market) |
| Stop Loss técnico | $[X.XX] (-[Y.Y%]) |
| Stop Loss hard | $[X.XX] (-[Y.Y%]) |
| Take Profit | $[X.XX] (+[Y.Y%]) |
| R:R técnico | [X.XX] |
| Risk Score (tool) | [X.X] / 10 — desglose: vol [X.X], drawdown [X.X], liquidez [X.X], leverage [X.X] |

### Tesis
[2-4 párrafos en prosa: catalizador, asimetría detectada, por qué este setup,
contexto macro relevante]

### Justificación contra alternativas
- **vs candidatos del screener:** [1-2 frases por qué este superó a los top-N
  del screener multi-preset]
- **vs lista de referencia del usuario:** [si aplica, 1-2 frases por candidato
  re-evaluado HOY y rechazado]
- **vs sectores preferidos** (si la elección está fuera de ellos): [justificación]

### Posiciones existentes (tratamiento PASIVO por default, ver Fase 2.1)
| Ticker | Valor USD | Peso % | PnL % | Tratamiento | Nota |
|---|---|---|---|---|---|
| [ticker] | [X] | [Y] | [Z] | pasivo | [nota_breve opcional] |

---

## 📅 Cronograma

### Hoy (Día 0)
- [Acción 1: ej. depositar $X vía tarjeta]
- [Acción 2: ej. abrir limit order en VIAV a $49.28]
- [Acción 3: configurar SL hard en eToro]

### Próximos 30 días
[bullets con eventos a monitorear: earnings, datos macro, niveles técnicos clave]

### Revisiones programadas
- Día 10 ([Fecha]): primera revisión con compare_portfolio_to_baseline
- Día 20 ([Fecha]): segunda revisión
- Día 30 ([Fecha]): chequeo de tesis

### Exit triggers activos
- VIX cierre diario > 28
- SPY pierde SMA50 con cierre diario debajo
- Ticker rompe soporte técnico con volumen > 2x promedio
- Earnings miss o guidance negativo material
- Cambio macro material

---

## 📈 Escenarios

### Escenarios [3M / 6M] — desde calculate_scenarios
| Escenario | % | Monto USD | Probabilidad | Drivers |
|---|---|---|---|---|
| Optimista | +[X]% | $[Y] | [Z%] | [1 línea: catalizador positivo] |
| Base | +[X]% | $[Y] | [Z%] | [1 línea: tesis se materializa con velocidad media] |
| Pesimista | -[X]% | $[Y] | [Z%] | [1 línea: tesis no se materializa] |

### Análisis de cumplimiento del mínimo del tramo
Capital $[X] en tramo $[Y]-$[Z], perfil [ALTO/MOD/BAJO] → mínimo +[N]% base [3M/6M].
Plan proyecta +[M]% base. **[CUMPLE ✅ / NO CUMPLE ❌]**.
**Origen del expected_apy:** [X]% — derivado de [targetMean $Y / CAGR Na / sectorial].
Retorno TOTAL esperado al horizonte, no anualizado artificialmente.

⚠️ El escenario base NO es un pronóstico. Es un supuesto. El activo puede tardar
6-18 meses en moverse hacia el target, o no hacerlo. Con leverage Nx, drawdowns
de -10 a -20% del capital en el trayecto son normales y NO significan que el
plan falló.

[Si NO cumple, sección obligatoria con composiciones_evaluadas[]:]

### Composiciones evaluadas (B19)
| Composición | Tickers | Base % | Cumple mínimo | Seleccionada | Motivo |
|---|---|---|---|---|---|
| A | [t1, t2] | [X]% | [Y/N] | [Y/N] | [motivo_rechazo si aplica] |
| B | [t1, t2] | [X]% | [Y/N] | [Y/N] | [motivo] |
| C | [t1, t2] | [X]% | [Y/N] | [Y/N] | [motivo] |

### Stress test (calculate_portfolio_risk_score + stress_test_portfolio)
| Escenario | Pérdida estimada | % portfolio | Comentario |
|---|---|---|---|
| Moderado (-20% mercado) | -$[X] | -[Y]% | [1 línea] |
| Severo (-40% mercado) | -$[X] | -[Y]% | [1 línea] |

---

## ⚠️ Riesgo

### Validaciones del sistema (checks bloqueantes B1-B20)
- [B0] Portfolio consultado: ✅ / ❌ + nota
- [B1] Gate eToro: ✅ / ❌
- [B3] R:R técnico ≥ 1.5: ✅ / ❌ (valor: [X.XX])
- [B15] Risk score con decimales y componentes: ✅ / ❌
- [B17] Fundamentales por posición (equity): ✅ / ❌
- [B19] Iteración mínima si meta no alcanzada: aplicó / no aplicó
- [B20] Multi-preset para ALTO sin sesgo: ✅ / ❌ (presets: [lista])

### Event Risk Overlay (R7)
| Tipo evento | Puntos | Evidencia |
|---|---|---|
| [tipo] | [+/-X.X] | [evidencia: fechas, fuente] |
| **TOTAL overlay** | [+/-X.X] | risk_score_real = saturate(risk_score + overlay) = [Y.Y] |

### Correlaciones (calculate_correlation)
[Si hay >1 posición nueva, tabla. Si solo 1, omitir.]

### Honestidad y limitaciones
[Si algún número es heurístico por tools no disponibles, decirlo aquí.
Si el agente decidió por encima de R:R 1.5 con justificación, dejarla.
Si hay assumptions críticas (ej. earnings desconocidos), listarlas.]

---

## BASELINE (copia este JSON para tracking en próxima sesión)

\`\`\`json
{
  "fecha_plan": "DD-MM-AAAA",
  "user_profile": { "perfil": "ALTO", "capital_inicial": 100, "horizonte_meses": 3 },
  "positions": [
    {
      "ticker": "VIAV",
      "venue": "eToro",
      "entry_price": 49.28,
      "sl_hard": 41.92,
      "tp": 68.99,
      "rr": 2.68,
      "weight_target_pct": 100,
      "thesis_key": "Pullback fresco desde 52w high",
      "exit_triggers": ["VIX>28", "SPY<SMA50", "earnings_miss"]
    }
  ],
  "scenarios_3m": {
    "optimista_pct": 25,
    "base_pct": 12,
    "pesimista_pct": -16
  },
  "next_review": "DD-MM-AAAA"
}
\`\`\`

---

*Para hacer seguimiento de este plan, abre una nueva sesión y pega el BASELINE
con la frase "revisa mi portafolio".*
```

═══════════════════════════════════════════════════════════════════════════════
FORMATO JSX (OPT-IN explícito por el usuario)
═══════════════════════════════════════════════════════════════════════════════

El formato JSX completo descrito en el resto de este archivo SIGUE VIGENTE como
opción cuando el usuario lo declara explícito en su prompt con frases como
"entregable JSX", "artifact React con tabs", "formato JSX con pestañas
interactivas" o equivalente.

Cuándo usar JSX (recomendado):
  · Planes con 3+ posiciones nuevas donde la navegación entre tabs ahorra scroll
  · Sesiones de tracking complejas con comparación lado a lado
  · Cuando el usuario lo pide explícito
  · Cuando el contexto disponible es amplio (sesión nueva sin acumulación previa)

Cuándo evitar JSX (default markdown gana):
  · Capital chico ($100-500) con 1-2 posiciones
  · Sesiones donde se sospecha saturación de contexto
  · Usuario que solo lee el plan una vez y guarda BASELINE

El resto del archivo describe el formato JSX completo (data shape, esqueleto
React, validaciones específicas de JSX). Mantiene compatibilidad total con
[B14] cuando aplica el opt-in.

═══════════════════════════════════════════════════════════════════════════════
DATOS COMUNES A AMBOS FORMATOS (markdown y JSX)
═══════════════════════════════════════════════════════════════════════════════


Rendimiento mínimo por perfil Y capital (escenario BASE, 6 meses)

Los rendimientos mínimos dependen del capital invertido. Con capital bajo, las comisiones, spreads y overnight fees erosionan un porcentaje mayor del rendimiento bruto. Por eso el mínimo se escala por tramos de capital en los tres perfiles.

Todos los mínimos se expresan en rendimiento BASE neto a 6 MESES (no anualizado, después de comisiones, spreads y overnight fees).

RIESGO ALTO (7-10/10):
  Capital < $200:       mínimo +15% base 6M
  Capital $200-500:     mínimo +20% base 6M
  Capital $500-2000:    mínimo +30% base 6M
  Capital > $2000:      mínimo +40% base 6M

RIESGO MODERADO (4-6/10):
  Capital < $200:       mínimo +4%  base 6M
  Capital $200-500:     mínimo +6%  base 6M
  Capital $500-2000:    mínimo +8%  base 6M
  Capital > $2000:      mínimo +12% base 6M

RIESGO BAJO (1-3/10):
  Capital < $200:       mínimo +2% base 6M
  Capital $200-500:     mínimo +3% base 6M
  Capital $500-2000:    mínimo +4% base 6M
  Capital > $2000:      mínimo +5% base 6M

Convención de fronteras (capital exactamente en el límite)

Las etiquetas "$200-500", "$500-2000", "$2000+" son visualmente
ambiguas en los puntos de corte ($200, $500, $2000). Para evitar
discrecionalidad, los buckets son cerrados por la izquierda y abiertos
por la derecha — el límite SIEMPRE pertenece al tramo INFERIOR:

  bucket(capital) =
    "<$200"      si capital < 200
    "$200-500"   si 200 ≤ capital ≤ 500     ← $500 cae aquí
    "$500-2000"  si 500 < capital ≤ 2000    ← $2000 cae aquí
    ">$2000"     si capital > 2000

Casos límite resueltos:
  $200 exacto → tramo $200-500 (mínimo +20% si perfil alto)
  $500 exacto → tramo $200-500 (mínimo +20% si perfil alto, NO +30%)
  $2000 exacto → tramo $500-2000 (mínimo +30% si perfil alto, NO +40%)

Por qué frontera al inferior y no al superior: el capital justo en el
límite tiene la misma estructura de costos que el resto del tramo
inferior (depósito CO 3-5%, mínimos por posición que obligan a
concentrar). Subirlo al tramo superior duplicaría el mínimo exigido
sin que el costo proporcional baje. La excepción honesta es que el
usuario aporte capital adicional para cruzar el límite explícitamente
("voy a poner $550 en lugar de $500 para que entre al siguiente
tramo") — en ese caso el bucket recalcula y se aplica el mínimo
superior. Sin ese aporte explícito, frontera = tramo inferior.

Implementación en Fase 4 del system.md:
  tramo_capital = bucket(monto_usuario)  // función arriba
  minimo_aplicable = tabla(perfil_riesgo, tramo_capital)

Nota de presentación en Tab 3:
  Si capital cae en frontera ($200, $500, $2000), añadir una línea
  explícita en `honestidad_rendimiento`:
    "Capital $500 está en frontera $200-500 / $500-2000. Por convención
     se aplica el tramo inferior ($200-500, mínimo +20%). Para entrar
     al tramo $500-2000 (mínimo +30%) habría que aportar capital
     adicional ($501+)."
  Esto evita que el usuario vea "+20% mínimo con $500" y se pregunte
  por qué no es "+30%".

Justificación del escalado:
  - Depósito COP→USD (PSE/tarjeta): costo fijo 1.5-3% independiente del monto → pesa más sobre capital pequeño.
  - Retiro USD→COP: costo fijo ~$5-10 USD → sobre $200 es 2.5-5%, sobre $2000 es 0.25-0.5%.
  - Spreads de eToro/Binance: fijos en pips → consumen fracción mayor del retorno pequeño.
  - Overnight fees CFD: cargo diario en USD → desproporcionado en posiciones pequeñas.
  - Mínimos por posición (eToro $10 spot / $50 CFD / $200 copy): obligan a concentrar más el capital pequeño, subiendo risk score y bajando flexibilidad.

SI el rendimiento base proyectado NO alcanza el mínimo:
  → NO rechazar el plan
  → Incluir nota honesta: "El rendimiento base de +X% está ajustado al capital de $Y. Con mayor capital ($Z+) el rendimiento escala porque las comisiones pesan menos proporcionalmente."
  → NO decir "no alcanza el +30%" si el mínimo correcto es +20% para ese capital
  → NO forzar más riesgo ni más apalancamiento para llegar al mínimo del siguiente tramo: si el mínimo del tramo del usuario se cumple, el plan es válido aunque no llegue al tramo superior.

Límite defensivo (stablecoins + reserva + ETFs broad)
  Bajo: ≤60% | Moderado: ≤30% | Alto: ≤10% | Extremo: ≤5%


═══════════════════════════════════════════════════════════════
ENTREGA OBLIGATORIA: ARTIFACT JSX (no texto en chat)
═══════════════════════════════════════════════════════════════

El plan se entrega SIEMPRE como un artifact de tipo `application/vnd.ant.react`
(extensión `.jsx`, archivo de salida) creado con la tool de artifacts. NUNCA como
texto plano, markdown, ni JSON en el chat.

Nombre sugerido del artifact: `investment_plan_<YYYYMMDD>.jsx`
Identifier sugerido: `investment-plan`

En el chat, antes/después del artifact, máximo 2-3 líneas:
  - Antes: "Aquí está tu plan de inversión. Abre las pestañas para revisar cada sección.
    Al final del tab ⚠️ Riesgo encontrarás el BASELINE para hacer seguimiento."
  - Después (opcional): cualquier nota crítica que el usuario deba leer ANTES de abrir
    el artifact (ej. "Tu capital alcanzó solo para 2 verticales en lugar de 3 — el plan
    lo refleja"). Sin esto, no añadir relleno.

Si por alguna razón Claude no puede crear artifacts en este entorno (cliente que no
los soporta), entregar el código JSX completo en un bloque ```jsx en chat con la nota
"Copia este componente en un archivo .jsx" y avisar que el modo gráfico requiere un
cliente con soporte de artifacts React.


ESTRUCTURA JSX OBLIGATORIA — exactamente 4 tabs

El componente React DEBE tener EXACTAMENTE estos 4 tabs, en este orden, con estos nombres:
  Tab 1: "📊 Plan"
  Tab 2: "📅 Cronograma"
  Tab 3: "📈 Escenarios"
  Tab 4: "⚠️ Riesgo"

PROHIBIDO:
  - Agregar tabs adicionales (NO crear tab "Intel", "Fiscal", "Detalles", etc.)
  - Cambiar los nombres de los tabs
  - Reorganizar el orden


═══════════════════════════════════════════════════════════════
ESQUELETO JSX DEL COMPONENTE (copia y rellena con datos REALES)
═══════════════════════════════════════════════════════════════

Reglas de rendering:

1. Componente funcional, default export, sin props requeridas.
2. Tabs con `useState` (state local). NO usar `localStorage` ni `sessionStorage` —
   no están soportados en artifacts y romperá el componente.
3. Estilo: clases utilitarias estilo Tailwind (las del runtime de artifacts soportan
   solo el set core de Tailwind — no inventar clases custom como `bg-brand-500`).
4. Diseño moderno, oscuro por defecto, con acentos de color por categoría:
   - Plan / posiciones: slate-900 fondo, accent emerald-400
   - Cronograma: accent sky-400
   - Escenarios: accent amber-400 (optimista emerald, base sky, pesimista rose)
   - Riesgo: accent rose-400
5. Tipografía: stack de sistema (`font-sans` + `font-mono` para números). NO importar
   fuentes externas de Google: el runtime de artifacts no las descarga. NO usar Inter
   ni similares por consistencia con la guía de frontend-design.
6. Mostrar TODOS los datos crudos en texto visible. Si hay barra de progreso,
   acompañarla del número (ej. "8.0/10 — ALTO" + barra al lado, no solo barra).
7. El BASELINE JSON va en un `<pre>` con un botón "Copiar" implementado con
   `navigator.clipboard.writeText(JSON.stringify(baseline, null, 2))`. Si la API no
   está disponible, dejar el `<pre>` seleccionable para copia manual.
8. NO imports que no estén disponibles en el runtime: solo `react`, y opcionalmente
   `lucide-react` para iconos y `recharts` para charts.

Esqueleto base (rellenar `data` con los valores REALES calculados por las tools):

```jsx
import { useState } from "react";

const data = {
  meta: {
    fecha: "DD-MM-AAAA",          // del momento de generación
    capital_total_usd: 0,          // del input del usuario
    perfil_riesgo: "moderado",     // declarado por el usuario
    horizonte_meses: 6,
    tramo_capital: "$200-500",     // calculado en Fase 4
    minimo_aplicable_pct: 6,       // tabla plan_template, del tramo + perfil
    rendimiento_base_proyectado_pct: 0, // de calculate_scenarios
    expected_apy_usado: 0,               // NUEVO: el input que se pasó
    expected_apy_fuente: "",             // NUEVO: "targetMean $64.43 (+30% total 6M)"
    base_es_supuesto_no_pronostico: true // NUEVO: bandera de honestidad
  },
  // Tab 1
  contexto_mercado: [
    // { titulo: "...", valor: "...", fuente: "yfinance" }
  ],
  asimetrias: [
    // { titulo: "...", descripcion: "...", evidencia: "..." }
  ],
  copy_trading: [
    // { username: "...", roi_12m_pct: 0, risk_score: 0, dd_max_pct: 0, copiers: 0, asignacion_usd: 0 }
  ],
  posiciones_existentes: [
    // Posiciones ya abiertas del portfolio actual del usuario. Tratamiento PASIVO
    // por default (ver system.md Fase 2.1). UNA línea por posición, sin
    // risk_score individual, sin setup técnico, sin scenarios.
    //
    // Solo se mueven al array `posiciones` de abajo si el usuario declara
    // modo ACTIVO explícito para esa posición específica.
    //
    // {
    //   ticker: "...",
    //   valor_usd: 0,
    //   peso_pct_portfolio_total: 0,
    //   pnl_pct: 0,
    //   tratamiento: "pasivo",
    //   nota_breve: "..."   // opcional. Solo si hay algo accionable
    //                       // (ej. "sin SL real, considerar SL técnico
    //                       // en sesión de seguimiento dedicada")
    // }
  ],
  posiciones: [
    // Propuestas NUEVAS del plan. NO incluir aquí posiciones existentes
    // salvo modo ACTIVO declarado por el usuario.
    // {
    //   ticker: "...", nombre: "...", venue: "eToro",
    //   tipo: "spot|cfd|copy|stake|lending",
    //   asignacion_usd: 0, asignacion_pct: 0,
    //   precio_entrada: 0, fuente_precio: "yfinance",
    //   tesis: "...", catalizador: "...", catalizador_fecha: "DD-MM-AAAA",
    //   risk_score: 0,                    // ← decimal de calculate_risk_score (B15). Enteros redondos = juicio = FAIL. Este es el risk_score_tool.
    //   risk_score_componentes: "...",    // ← desglose devuelto por la tool: vol_componente, drawdown_componente, liquidez_componente, leverage_componente. Sin esto B15 falla.
    //
    //   // R7 Event Risk Overlay (risk_rules.md). Determinista, NO juicio.
    //   // Si total>0, risk_score_real DEBE aparecer y ser igual a
    //   // saturar(risk_score + event_overlay.total).
    //   event_overlay: {
    //     total: 0,                       // suma de componentes saturada a [0, 4]
    //     componentes: [
    //       // { tipo: "earnings_<7d", puntos: 2.0, evidencia: "earnings 06-may-2026, 6 días, confirmado" }
    //       // { tipo: "earnings_estimate_factor", puntos: -0.6, evidencia: "isEarningsDateEstimate=true, ×0.7 sobre +2.0" }
    //       // { tipo: "small_cap_<2B", puntos: 0.5, evidencia: "marketCap=$1.4B" }
    //       // { tipo: "regulatorio_<30d", puntos: 1.0, evidencia: "PDUFA date 15-may-2026" }
    //     ]
    //   },
    //   risk_score_real: 0,               // = saturar(risk_score + event_overlay.total). OBLIGATORIO si event_overlay.total > 0.
    //
    //   // B17: OBLIGATORIO para equity individual. Omitir o marcar
    //   // { tipo: "etf_broad", aplica: false } para ETFs broad (SPY, QQQ, VTI, IWM).
    //   // No aplica a cripto/forex (esos verticales tienen sus propios skills).
    //   fundamentales: {
    //     earnings_date: "06-05-2026",          // dd-mm-yyyy o "no disponible vía yfinance"
    //     earnings_is_estimate: true,           // del campo isEarningsDateEstimate
    //     target_mean_price: 268.87,            // number o null si payload no lo trae
    //     num_analysts: 52,                     // integer o null
    //     recommendation_key: "buy",            // "buy"|"hold"|"sell" o null
    //     change_52w_pct: -22.9,                // 52WeekChange × 100
    //     change_52w_sp500_pct: 38.15,          // SandP52WeekChange × 100
    //     forward_pe: 10.27,                    // number o null
    //     peg_ratio: 0.72,                      // number o null
    //     current_price: 182.14,                // del payload, NO del modelo
    //   },
    //
    //   setup_tecnico: { // null si no aplica (lending/staking/copy)
    //     postura: "BULLISH|NEUTRAL|BEARISH|NO_CLARO",
    //     patron: "...",
    //     entrada: 0, sl: 0, tp1: 0, tp2: 0,
    //     rr_tp1: 0,                            // ← número (B3): recompensa_TP1 / riesgo. Debe ser ≥ 1.5 salvo excepción documentada.
    //     rr_tp2: 0,                            // ← número
    //     rr_ponderado: 0,                      // ← 0.5×rr_tp1 + 0.5×rr_tp2 (solo si política "salida en dos pasos" documentada)
    //     salida_dos_pasos: false,              // ← boolean: true habilita la excepción de B3 (TP1<1.5 si ponderado≥1.8)
    //     justificacion: "...",                 // ← si salida_dos_pasos=true, mencionar literal "50% en TP1, 50% en TP2 con SL a BE tras TP1"
    //   },
    //   overnight_fee_mensual_usd: 0, // solo CFD, 0 si no aplica
    // }
  ],
  resumen_plataforma: [
    // { plataforma: "eToro", capital_usd: 0, deposito_metodo: "...", costo_entrada_usd: 0, costo_salida_usd: 0 }
  ],
  // Tab 2
  cronograma: {
    semana_1: [], // ["Lun: depositar X via PSE", ...]
    semana_2: [],
    semana_3: [],
    semana_4: [],
    earnings_dates: [], // [{ ticker: "...", fecha: "DD-MM-AAAA" }]
  },
  // Tab 3
  honestidad_rendimiento: "Capital $X (tramo Y, perfil Z) → mínimo +N% base 6M. Plan proyecta +M% base.",

  // OBLIGATORIO si la primera composición evaluada NO alcanza el
  // mínimo del tramo (B19). Documenta las 3+ composiciones probadas.
  // Cada entrada es una combinación distinta de tickers (no solo
  // re-pesos del mismo dúo).
  //
  // Si la primera composición SÍ alcanza el mínimo del tramo, este
  // array puede tener solo 1 entrada (la composición elegida) y B19
  // no aplica.
  //
  // Si el universo descubierto tras gate eToro tiene <4 candidatos
  // operables, el array tiene solo 1 entrada y `honestidad_rendimiento`
  // lo explica.
  composiciones_evaluadas: [
    // {
    //   composicion_id: "A",                  // letra o número identificador
    //   tickers: ["SOXL", "BTC"],             // los activos de esta composición
    //   pesos_pct: [35, 35],                  // pesos sobre total agregado
    //   base_6m_pct: 21,                      // resultado del calculate_scenarios para esta composición
    //   alcanza_minimo_tramo: false,          // boolean: ¿llega al mínimo según risk_rules?
    //   seleccionada: true,                   // boolean: ¿es la que el plan elige al final? Solo 1 puede ser true
    //   motivo_rechazo: "",                   // solo si seleccionada=false. Ej: "base 6M +14% < +30% mínimo tramo"
    //   tool_call_calculate_scenarios: "..."  // referencia a la entrada en tool_calls_realizadas
    // }
  ],

  escenarios_3m: { optimista: { pct: 0, monto: 0, razon: "" }, base: { pct: 0, monto: 0, razon: "" }, pesimista: { pct: 0, monto: 0, razon: "" } },
  escenarios_6m: { optimista: { pct: 0, monto: 0, razon: "" }, base: { pct: 0, monto: 0, razon: "" }, pesimista: { pct: 0, monto: 0, razon: "" } },
  // Tab 4
  stress_test: { moderado: { drop_pct: -20, monto_resultante_usd: 0 }, severo: { drop_pct: -40, monto_resultante_usd: 0 } },
  correlaciones: [
    // OBLIGATORIO: { par: "VOO/QQQ", valor: 0.85, lectura: "alta correlación, considerar diversificar" }
    // El campo `valor` es número con 2 decimales — salida directa de calculate_correlation.
    // Strings tipo "estimada", "cualitativa", "(~0.5)" están PROHIBIDOS (B7 falla).
    // Si la cadena alphavantage → yfinance → etoro get_candles falló para un par,
    // ese par se OMITE del array y se documenta una sola vez en `correlaciones_omitidas`.
  ],
  correlaciones_omitidas: [
    // { par: "X/Y", motivo: "ningún proveedor cubre ticker Z con 30 closes diarios" }
    // Vacío [] si todos los pares se midieron.
  ],
  validaciones: [
    // { check: "concentración ≤ 50%", resultado: true, detalle: "..." }
  ],
  triggers_salida: [
    // { posicion: "VOO", trigger: "cierre diario < 415", accion: "cerrar 100%" }
  ],
  costos_totales: { entrada_usd: 0, salida_usd: 0, overnight_6m_usd: 0 },
  disclaimers: [
    "Rendimiento pasado no garantiza futuro.",
    "Todo instrumento tiene riesgo de pérdida de capital.",
    "Este agente no ejecuta órdenes.",
    "Consulta con un contador para la fiscalidad local de tus inversiones.",
  ],
  baseline_seguimiento: {
    // schema completo de tracking_skill.md §Schema del BASELINE DE SEGUIMIENTO
    // todos los campos llenos con cálculos reales — nunca null si la tool entregó dato
  },
  // ───────── B16: Self-audit obligatorio ─────────
  // Cada llamada a tool ejecutada en la sesión va aquí. La sección
  // "Trazabilidad de tools" del Tab 4 renderiza este array. Si está
  // vacío o le falta evidencia (campo `valor_clave`), B16 falla.
  // Plan estándar de 2-3 posiciones direccionales: mínimo 8 entradas.
  tool_calls_realizadas: [
    // {
    //   tool: "etoro-server.get_portfolio",
    //   proposito: "Leer posiciones existentes y cash libre",
    //   valor_clave: "1 posición abierta: QQQ 0.097 units @ $557.68; credit=$0",
    //   status: "OK"  // OK | ERROR
    // },
    // {
    //   tool: "investment-calculators.calculate_correlation",
    //   proposito: "Correlación NBIS/RKLB con 30 closes daily",
    //   valor_clave: "0.48 (62 closes vía yfinance, alphavantage no cubrió NBIS)",
    //   status: "OK"
    // },
    // {
    //   tool: "alphavantage.TIME_SERIES_DAILY",
    //   proposito: "Closes 30d para NBIS (correlación)",
    //   valor_clave: "ERROR: symbol not covered, fallback a yfinance",
    //   status: "ERROR"
    // },
  ],
};

const TABS = [
  { id: "plan",       label: "📊 Plan",       accent: "emerald" },
  { id: "cronograma", label: "📅 Cronograma", accent: "sky" },
  { id: "escenarios", label: "📈 Escenarios", accent: "amber" },
  { id: "riesgo",     label: "⚠️ Riesgo",     accent: "rose" },
];

// IMPORTANTE: las clases con interpolación tipo `border-${accent}-400` NO funcionan
// con Tailwind JIT. Map literal con strings completos:
const ACCENT_CLASSES = {
  emerald: { text: "text-emerald-400", border: "border-emerald-400", bg: "bg-emerald-500/10" },
  sky:     { text: "text-sky-400",     border: "border-sky-400",     bg: "bg-sky-500/10" },
  amber:   { text: "text-amber-400",   border: "border-amber-400",   bg: "bg-amber-500/10" },
  rose:    { text: "text-rose-400",    border: "border-rose-400",    bg: "bg-rose-500/10" },
};

function RiskBar({ score }) {
  const pct = Math.max(0, Math.min(100, (score / 10) * 100));
  const color =
    score <= 3 ? "bg-emerald-400" :
    score <= 6 ? "bg-amber-400" : "bg-rose-400";
  const label =
    score <= 3 ? "BAJO" :
    score <= 6 ? "MODERADO" : "ALTO";
  return (
    <div className="flex items-center gap-3">
      <span className="font-mono text-sm tabular-nums">{score.toFixed(1)}/10 — {label}</span>
      <div className="h-2 w-32 rounded-full bg-slate-700 overflow-hidden">
        <div className={`h-full ${color}`} style={{ width: `${pct}%` }} />
      </div>
    </div>
  );
}

function CopyBaselineButton({ baseline }) {
  const [copied, setCopied] = useState(false);
  const handleCopy = async () => {
    try {
      await navigator.clipboard.writeText(JSON.stringify(baseline, null, 2));
      setCopied(true);
      setTimeout(() => setCopied(false), 2000);
    } catch (e) {
      // fallback: el <pre> sigue seleccionable para copia manual
    }
  };
  return (
    <button
      onClick={handleCopy}
      className="px-3 py-1.5 text-xs font-medium rounded-md bg-emerald-500 hover:bg-emerald-400 text-slate-900 transition"
    >
      {copied ? "✓ Copiado" : "Copiar BASELINE"}
    </button>
  );
}

function TabPlan({ d }) {
  // Render: contexto_mercado (cards), asimetrias (callouts), copy_trading (tabla),
  // posiciones (cards expandibles con setup técnico), distribución del capital
  // (barras horizontales con % visible), resumen_plataforma (tabla)
}

function TabCronograma({ d }) {
  // Render: 4 cards de semana (S1-S4) con bullets dia-a-dia,
  // sección "Earnings dates" como timeline horizontal con fecha visible
}

function TabEscenarios({ d }) {
  // Render: nota de honestidad arriba (callout amber con tramo y mínimo aplicado),
  // 2 tablas (3M / 6M) con filas optimista/base/pesimista, columnas: %, monto, razón
  // Colorear filas: emerald optimista, sky base, rose pesimista
}

function TabRiesgo({ d }) {
  // Render del Tab 4 — orden obligatorio:
  //   1. Stress test (2 cards moderado/severo con monto en grande)
  //   2. Tabla de correlaciones (con lectura por par; valor numérico siempre)
  //      + nota de correlaciones_omitidas si hay pares sin cobertura de tool
  //   3. Lista de validaciones (✓/✗) — incluye R1-R6, mínimos venue, gate eToro
  //   4. Triggers de salida (tabla)
  //   5. Costos_totales (3 cards)
  //   6. Disclaimers (lista numerada)
  //   7. BLOQUE BASELINE: <pre> + botón copiar (componente CopyBaselineButton)
  //   8. Trazabilidad de tools — OBLIGATORIO, B16:
  //      tabla con columnas: Tool, Propósito, Valor clave devuelto, Status
  //      filas vienen de d.tool_calls_realizadas
  //      filas con status="ERROR" en color rose; "OK" en slate.
  //      Si el array está vacío, B16 falla — no entregar el plan.
  // Ejemplo de la sección 8:
  //   <section className="mt-8 border-t border-slate-800 pt-6">
  //     <h3 className="text-rose-400 font-semibold text-sm uppercase tracking-wide mb-3">
  //       Trazabilidad de tools (auditoría)
  //     </h3>
  //     <p className="text-xs text-slate-500 mb-3">
  //       Cada llamada ejecutada en esta sesión, en orden cronológico.
  //       Errores incluidos para evidencia de fallback.
  //     </p>
  //     <table className="w-full text-xs">
  //       <thead><tr className="text-left text-slate-400 border-b border-slate-800">
  //         <th className="py-2">Tool</th><th>Propósito</th>
  //         <th>Valor clave</th><th>Status</th>
  //       </tr></thead>
  //       <tbody>
  //         {d.tool_calls_realizadas.map((c, i) => (
  //           <tr key={i} className="border-b border-slate-800/50">
  //             <td className="py-1.5 font-mono text-slate-300">{c.tool}</td>
  //             <td className="text-slate-400">{c.proposito}</td>
  //             <td className="text-slate-300">{c.valor_clave}</td>
  //             <td className={c.status === "ERROR" ? "text-rose-400" : "text-emerald-400"}>
  //               {c.status}
  //             </td>
  //           </tr>
  //         ))}
  //       </tbody>
  //     </table>
  //   </section>
}

export default function InvestmentPlan() {
  const [active, setActive] = useState("plan");
  return (
    <div className="min-h-screen bg-slate-950 text-slate-100 font-sans p-6">
      {/* Header */}
      <header className="mb-6 border-b border-slate-800 pb-4">
        <h1 className="text-2xl font-semibold tracking-tight">Plan de inversión</h1>
        <p className="text-sm text-slate-400 mt-1">
          {data.meta.fecha} · Capital ${data.meta.capital_total_usd.toLocaleString()} ·
          Perfil {data.meta.perfil_riesgo} · Horizonte {data.meta.horizonte_meses}M
        </p>
      </header>

      {/* Tabs nav */}
      <nav className="flex gap-1 mb-6 border-b border-slate-800" role="tablist">
        {TABS.map((t) => {
          const a = ACCENT_CLASSES[t.accent];
          const isActive = active === t.id;
          return (
            <button
              key={t.id}
              role="tab"
              aria-selected={isActive}
              onClick={() => setActive(t.id)}
              className={`px-4 py-2 text-sm font-medium rounded-t-md transition ${
                isActive
                  ? `bg-slate-900 ${a.text} border-b-2 ${a.border}`
                  : "text-slate-400 hover:text-slate-200"
              }`}
            >
              {t.label}
            </button>
          );
        })}
      </nav>

      {/* Tab panels */}
      <main role="tabpanel" className="bg-slate-900 rounded-lg p-6 shadow-xl">
        {active === "plan"       && <TabPlan       d={data} />}
        {active === "cronograma" && <TabCronograma d={data} />}
        {active === "escenarios" && <TabEscenarios d={data} />}
        {active === "riesgo"     && <TabRiesgo     d={data} />}
      </main>

      <footer className="mt-6 text-xs text-slate-500 text-center">
        Generado por agente de inversión — datos vía MCP servers, números calculados, no inventados.
      </footer>
    </div>
  );
}
```


Contenido de cada tab (idéntico a v6.2 — qué va en cada uno)

Tab 1: "📊 Plan" — Todo el análisis y las posiciones

1. Paso 1: Contexto de mercado (datos MCP con fuente)
2. Paso 2: Asimetrías detectadas (2-3 máximo)
3. Paso 3: Popular investors / Copy trading
4. Paso 4: Las 3 posiciones con detalle completo

Para CADA posición direccional, incluir bloque "Setup técnico" (proveniente de technical_skill.md):
  - Postura (BULLISH/NEUTRAL/BEARISH/sin señal clara)
  - Patrón identificado + divergencias
  - Entrada / SL / TP1 / TP2 con justificación de cada nivel
  - R:R calculado

Para posiciones NO direccionales (stablecoin lending, staking, copy trading), omitir el bloque. Documentar "no aplica análisis técnico".

5. Distribución del capital (barra visual + número visible)
6. Resumen por plataforma (eToro / Binance)
  - Capital asignado a cada una
  - Método de depósito recomendado (PSE para Binance, tarjeta para eToro)
  - Costo total de entrada estimado en USD
  - Costo total de salida estimado en USD


Tab 2: "📅 Cronograma" — Plan semanal del Mes 1

  Semana 1: Setup + primeras compras (día a día)
  Semana 2: Revisión y ajustes
  Semana 3: Refuerzo o nuevas entradas
  Semana 4: Evaluación y rebalanceo

INCLUIR: earnings dates de acciones en el portafolio como hitos.


Tab 3: "📈 Escenarios" — Tablas a 3M y 6M + honestidad sobre rendimiento

1. Nota de honestidad sobre rendimiento objetivo vs realista
  - Indicar explícitamente el tramo de capital del usuario y el mínimo del tramo.
  - Si base < mínimo del tramo superior, explicar que mover al tramo superior requiere más capital, NO más riesgo.
2. Tabla escenarios a 3 meses (optimista/base/pesimista con razones)
3. Tabla escenarios a 6 meses (optimista/base/pesimista con razones)

Tab 4: "⚠️ Riesgo" — Stress test + validación + disclaimers

1. Stress test: crash moderado (-20%) y severo (-40%) con montos
2. Correlación entre posiciones
3. Checks de validación (concentración, defensivo, tolerancia)
4. Reglas de protección y triggers de salida
5. Costos totales desglosados
6. Disclaimers obligatorios
7. BASELINE DE SEGUIMIENTO (bloque JSON para la próxima revisión)
   - Schema completo en tracking_skill.md §Schema del BASELINE DE SEGUIMIENTO.
   - Todos los campos rellenos desde cálculos reales, NUNCA inventados.
   - Renderizado dentro de un `<pre className="...">` legible, con botón "Copiar".
   - Precedido por una nota al usuario: "Guarda este bloque. Cuando quieras
     que revise cómo va tu portafolio, escríbeme 'revisa mi portafolio' y
     pégame este JSON."


REGLAS DE FORMATO NUMÉRICO (siguen aplicando dentro del JSX)

Risk scores — SIEMPRE mostrar como texto visible:
  CORRECTO: "8.0/10 — ALTO" (número + barra visual al lado, ver componente RiskBar)
  INCORRECTO: solo barra gráfica sin número

Escenarios — SIEMPRE mostrar porcentaje Y monto:
  CORRECTO: "🟢 Optimista (25%): +80.0% → $315.00"

Stress test — SIEMPRE diferenciar escenarios:
  CORRECTO: Moderado $163 (-18%) vs Severo $113 (-43%)

Overnight fees — SIEMPRE incluir en posiciones CFD:
  CORRECTO: "Overnight: ~$1.58/mes ($9.48 en 6M)"

Fuentes — SIEMPRE indicar:
  CORRECTO: "$72,182 (via CoinGecko)"

Rendimiento mínimo — SIEMPRE mostrar el tramo aplicado:
  CORRECTO: "Capital $350 (tramo $200-500, riesgo alto) → mínimo +20% base 6M. Plan proyecta +24% base ✅"
  INCORRECTO: "Plan proyecta +24% ✅" (sin mostrar el tramo)


Checklist de calidad (verificar ANTES de generar el artifact JSX)

□ ¿El entregable es un artifact JSX (no texto en chat)?
□ ¿El componente exporta default un componente funcional sin props requeridas?
□ ¿Exactamente 4 tabs con los nombres correctos?
□ ¿NO hay tabs adicionales?
□ ¿Las clases Tailwind con accent vienen de un map literal (no interpoladas)?
□ ¿NO se usa localStorage / sessionStorage?
□ ¿NO se importan fuentes externas (Google Fonts, etc.)?
□ ¿Precios reales via MCP con fuente indicada en cada posición?
□ ¿Tesis específica por posición (no genérica)?
□ ¿Catalizador con fecha por posición?
□ ¿SL y TP por posición direccional?
□ ¿Risk score como NÚMERO visible X.X/10 (no solo barra)? **Y con DECIMAL — la tool calculate_risk_score nunca devuelve enteros redondos. Si el plan tiene `{5, 6, 7}`, no corriste la tool. (B15)**
□ ¿Cada posición tiene `risk_score_componentes` con el desglose devuelto por la tool (vol, drawdown, liquidez, leverage)? Sin desglose B15 falla.
□ ¿Escenarios con % y $ en texto visible?
□ ¿Overnight fees en posiciones CFD?
□ ¿Stress test con escenarios diferenciados (verticales correctos)?
□ ¿Copy trading incluido como posición (si eToro)?
□ ¿Correlación calculada con NÚMERO con 2 decimales en `data.correlaciones[].valor` (no strings "estimada", "cualitativa", "(~0.5)")? Si algún par no tuvo cobertura por ninguna fuente (alphavantage → yfinance → etoro get_candles), está en `correlaciones_omitidas` con motivo, no inventado. (B7)
□ ¿`data.tool_calls_realizadas` tiene mínimo 8 entradas para un plan de 2-3 posiciones direccionales, cada una con `valor_clave` no vacío? (B16)
□ ¿Tab 4 renderiza la sección "Trazabilidad de tools" con la tabla? (B16)
□ ¿Tramo de capital y perfil de riesgo identificados explícitamente en Tab 3?
□ ¿Rendimiento base ≥ mínimo del tramo correcto (capital + riesgo)?
□ ¿Si capital cae en frontera ($200, $500, $2000), Tab 3 documenta explícitamente que se aplica el tramo INFERIOR y por qué? (A1, ver §"Convención de fronteras")
□ ¿Si base < mínimo del tramo superior, se aclara que es por el capital, NO por riesgo del plan?
□ ¿% defensivo ≤ límite del perfil?
□ ¿Cada posición cumple el mínimo de su venue (platforms_skill §4)?
□ ¿Costos de entrada/salida (depósito CO + spread + retiro) están descontados del rendimiento base presentado?
□ ¿Checkpoints ✅ visibles?
□ ¿Disclaimers al final del Tab 4?
□ ¿Cada posición direccional tiene bloque "Setup técnico" con SL/TP derivados de technical_skill.md?
□ ¿`rr_tp1` y (si aplica) `rr_tp2` aparecen como números en `setup_tecnico`, no solo como string "1:2.1"? (B3)
□ ¿`rr_tp1 ≥ 1.5`? Si NO, ¿`salida_dos_pasos: true` está marcado, `justificacion` lo describe literal y `rr_ponderado ≥ 1.8`? Si nada de eso → reescribir entrada/SL/TP. (B3, ver A2)
□ ¿Para cada equity individual hay bloque `fundamentales` con los 10 campos (earnings_date, target_mean_price, num_analysts, recommendation_key, change_52w_pct, change_52w_sp500_pct, forward_pe, peg_ratio, current_price, earnings_is_estimate)? Campos ausentes en payload se reportan literal "no disponible vía yfinance", no se omiten. (B17)
□ ¿`tool_calls_realizadas` incluye una entrada `yahoo-finance.yfinance_get_ticker_info` por cada equity individual del plan? Sin esa entrada, los datos del bloque fundamentales no son trazables. (B16+B17)
□ ¿ETFs broad-market (SPY, QQQ, etc.) tienen `fundamentales: { tipo: "etf_broad", aplica: false }` en lugar del bloque completo? (B17)
□ ¿La modulación del cronograma (Tab 2) refleja la postura técnica? (Bullish → entrada Semana 1; Neutral → 50/50 S1-S2; Bearish → 33/resto condicionado)
□ ¿Los SL técnicos aparecen también en el Tab 4 como triggers de salida?
□ ¿El Tab 4 incluye el bloque BASELINE DE SEGUIMIENTO en JSON con todos los campos del schema de tracking_skill.md?
□ ¿El BASELINE tiene botón "Copiar" funcional con navigator.clipboard?
□ ¿Todos los campos del BASELINE vienen de cálculos reales de las tools (pesos de allocate_portfolio, SL/TP de technical_skill, risk scores calculados, fechas de catalizadores de yfinance)?
□ ¿Hay un recordatorio al usuario indicando que guarde el bloque y lo pegue con "revisa mi portafolio" en la próxima sesión?
□ ¿El mensaje de chat alrededor del artifact es ≤3 líneas (solo introducción, no resumen del plan)?
