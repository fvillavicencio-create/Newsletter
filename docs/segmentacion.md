# Segmentación · ¿a quién se le envía Regcheq al Día?

Criterios para decidir quién recibe el newsletter general, construidos sobre los datos reales de HubSpot (consulta del 27 de noviembre de 2026). Los comunicados a clientes siguen su propia regla: van solo a clientes activos.

## 1. Punto de partida: cómo está la base hoy

| Dato | Contactos |
|---|---|
| Contactos en HubSpot | 30,692 |
| **Contactos de marketing** (los únicos a los que HubSpot deja enviar correos de marketing) | **5,828** |
| De esos, con apertura de algún correo de marketing en los últimos 6 meses | 1,198 |
| De esos, con 8 o más envíos seguidos sin abrir ni hacer clic | 1,576 |
| Dados de baja de todos los correos | 173 |
| Contactos de marketing **sin país** registrado | 5,200 (el 89 %) |
| Contactos de marketing **sin tipo de cliente** registrado | 3,870 (el 66 %) |

**Contactos de marketing por etapa del ciclo de vida**

| Etapa | Contactos de marketing | Sin interacción (8+ envíos) |
|---|---|---|
| Cliente + Evangelizador | 954 | 271 |
| Oportunidad calificada | 1,223 | 184 |
| Lead calificado por ventas (SQL) | 125 | 67 |
| Lead calificado por marketing (MQL) | 38 | 15 |
| Lead | 3,137 | 959 |
| Suscriptor | 34 | 21 |
| Churn + Churn no facturado | 134 | 25 |
| Lead de Alianzas + Alianza cerrada | 27 | 3 |
| Descartado + Lead de Alianzas descartado | 143 | 29 |
| Otra | 13 | 2 |

## 2. Los criterios, en tres filtros

Un contacto recibe el newsletter solo si pasa los tres filtros, en este orden.

### Filtro 1 · ¿Se le **puede** enviar? (obligatorio, no se negocia)

- Es **contacto de marketing** en HubSpot.
- **No** se dio de baja de todos los correos ni del tipo de suscripción del newsletter.
- Su correo **no** tiene rebote permanente ni está en cuarentena.
- Su correo llegó por una vía con base legítima (formulario, relación comercial, evento) y no por una lista comprada. El pie del correo incluye el aviso y la baja; conviene que Legal confirme que el aviso de privacidad cubre el envío de contenido informativo y comercial.

### Filtro 2 · ¿Le **sirve**? (relevancia)

El contenido trata la Ley Antilavado mexicana (LFPIORPI) para Actividades Vulnerables. Por eso:

| Entra | No entra |
|---|---|
| Clientes y evangelizadores | Descartados (no son sujetos obligados o no tienen interés) |
| Oportunidades, SQL y MQL | Leads de Alianzas descartados |
| Leads y suscriptores | Contactos con país distinto de México registrado |
| Aliados (Lead de Alianzas y Alianza cerrada) | Empresas Reguladas (CNBV) mientras no haya contenido para ellas\* |
| Asistentes a Guardianes del Cumplimiento (82) | Etapa "Otra", hasta revisarlos uno por uno (13) |
| Ex clientes (Churn), como base de reactivación\*\* | |
| Contactos **sin país o sin tipo de cliente** (no se excluyen por falta de dato) | |

\*Las 143 Empresas Reguladas siguen otro marco (disposiciones de la CNBV), así que el newsletter les aporta poco. Se puede revisar si conviene incluirlas cuando haya secciones que les apliquen.
\*\*Ex clientes: se excluye a quien se fue porque dejó de ser sujeto obligado, si ese motivo está registrado.

### Filtro 3 · ¿Lo **lee**? (higiene de la base)

- **Clientes:** reciben siempre, aunque no abran. Es parte del servicio y su información es valiosa.
- **Todos los demás:** si suman **8 o más envíos sin abrir ni hacer clic**, salen de la lista general y pasan a una **campaña de reactivación** de 2 correos ("¿Quieres seguir recibiendo Regcheq al Día?"). Quien no responda queda fuera.

Esto protege la entregabilidad: si se envía de forma constante a quien nunca abre, los proveedores de correo empiezan a mandar el newsletter a spam, también para quienes sí lo leen.

## 3. Resultado: la lista general y sus segmentos

Con los tres filtros, la **lista general estimada es de unos 4,200 contactos**, frente a los 5,828 contactos de marketing actuales. Es una estimación porque los filtros se cruzan; el número exacto lo da la lista activa de HubSpot una vez creada.

Todos reciben **el mismo newsletter**. Los segmentos sirven para **medir** (qué lee cada grupo) y para ajustar en el futuro el cierre (06 · Hablemos):

| Segmento | Quién | Contactos de marketing (aprox.) | Qué medimos |
|---|---|---|---|
| **A · Clientes** | Cliente + Evangelizador | 954 | Clics a CX y a guías, asistencia a webinars |
| **B · En proceso de compra** | Oportunidad + SQL + MQL | ~1,120 activos | Demos agendadas |
| **C · Leads y suscriptores** | Lead + Suscriptor | ~2,190 activos | Clics a contenido, avance a MQL |
| **D · Aliados y comunidad** | Alianzas + asistentes a Guardianes | ~100 | Reenvíos, coorganización de eventos |
| **E · Ex clientes** | Churn | ~110 activos | Reactivación (demos y respuestas) |

## 4. Cómo se arma en HubSpot

1. **Tipo de suscripción** nuevo: "Newsletter Regcheq al Día". Así, quien se da de baja del newsletter puede seguir recibiendo los comunicados de servicio y viceversa.
2. **Propiedad** nueva "Segmento newsletter" (A–E), llenada por un flujo de trabajo a partir de la etapa del ciclo de vida.
3. **Lista activa** "Newsletter · Base general" con los tres filtros. Se actualiza sola: un lead nuevo entra y un descartado sale, sin trabajo manual.
4. **Lista activa** "Newsletter · Reactivación" para quienes superen los 8 envíos sin interacción (clientes excluidos).
5. **Lista de exclusión** fija: Descartados, Empresas Reguladas, países distintos de México y bajas.

## 5. Limpieza de datos (en paralelo, no bloquea el arranque)

| Acción | Por qué | Responsable |
|---|---|---|
| Completar **país** en los 5,200 contactos sin él (con el código de área del teléfono, el dominio o la empresa asociada) | Hoy no se puede separar México de otros países con certeza | Marketing |
| Completar **tipo de cliente** y **sector de Actividad Vulnerable** | Solo ~60 contactos tienen sector. Sin ese dato no se puede personalizar por sector a futuro | Comercial + CX |
| Agregar el campo "Sector" al formulario de suscripción | Que los nuevos ya lleguen con el dato | Marketing |
| Revisar los 96 clientes que **no son contactos de marketing** | Hoy no reciben el newsletter | CX |
| **No** convertir en masa a los 24,864 contactos que no son de marketing | Encarece el plan de HubSpot y la mayoría no ha dado señales de interés. Se convierten solo por acción (formulario, evento, demo) | Marketing |

## 6. Decisiones pendientes

1. **Empresas Reguladas:** ¿quedan fuera hasta tener contenido para ellas?
2. **Ex clientes:** ¿se incluyen como base de reactivación?
3. **Umbral de inactividad:** 8 envíos sin interacción es un estándar razonable; puede ser más estricto (6) o más laxo (10).
4. **Clientes que no son contactos de marketing (96):** ¿se convierten para que reciban el newsletter?
