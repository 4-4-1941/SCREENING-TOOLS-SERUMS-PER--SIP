# Tamizajes clínicos SERUMS

Colección de tamizajes clínicos en HTML para uso en consulta. No requiere instalación: se abre en el navegador.

**Entrada:** `index.html` redirige a `toolkit.html`, que es el catálogo con todos los tamizajes.

## Tamizajes

| Tamizaje | Archivo | ¿Guarda datos? |
|---|---|---|
| ASSIST | `assist.html` | Sí, requiere cuenta profesional |
| AUDIT | `audit.html` | Sí, requiere cuenta profesional |
| AUDIT-C | `audit-c.html` | No |
| CRAFFT | `crafft.html` | Sí, requiere cuenta profesional |
| GAD-7 | `gad7.html` | Sí, requiere cuenta profesional |
| GDS-15 Yesavage | `gds15-yesavage.html` | No |
| M-CHAT-R/F | `mchat-rf.html` | No |
| MMSE | `mmse.html` | No |
| Nutrición clínica | `nutricion.html` | No |
| PCL-5 | `pcl5.html` | No |
| Pfeiffer | `pfeiffer.html` | No |
| PHQ-9 | `phq9.html` | Sí, requiere cuenta profesional |
| PSC Pediátrico | `psc-pediatrico.html` | No |
| SRQ-18 | `srq18.html` | No |
| TDAH | `tdah.html` | Sí, requiere cuenta profesional |
| WAST | `wast.html` | Sí, requiere cuenta profesional |
| Simulador de referencia y contrarreferencia | `simulador-referencia.html` | No |

## Guardado de datos

Los tamizajes que guardan requieren inicio de sesión con cuenta profesional. Los registros se guardan en la tabla `tamizajes_clinicos` del proyecto Supabase SERUM-APP-PROD. Los demás no guardan ni envían datos.

## Advertencia clínica

Los resultados son de cribado, no diagnósticos. Verifica los puntos de corte con la fuente oficial antes de usarlos en consulta.

## Detalle del tamizaje AUDIT

Test de Identificación de Trastornos por Consumo de Alcohol. Basado en el manual oficial de la Organización Mundial de la Salud (OMS), 2001. Versión v2.0. Tipo: tamizaje preventivo.

### Adaptación lingüística para Perú

Herramienta diseñada para aplicarse en diversas regiones del Perú, con traducciones culturalmente adaptadas:

- Español
- Quechua
- Aymara
- Conihua
- Shipibo

Cada adaptación incluye traducción exacta de las 10 preguntas, notas contextuales y términos locales para "trago estándar".

### Características

- Pregunta por pregunta, con indicador de progreso.
- Auto-avance: al seleccionar una respuesta, avanza automáticamente.
- Navegación por teclado: flechas ← → y Enter para avanzar.
- Interpretación clínica: zonas de riesgo I-IV según el manual OMS.
- Punto de corte: 8 (general) · 7 (mujeres y mayores de 65 años).
- Responsive: funciona en móviles, tablets y escritorio.
- Imprimible.

### Uso

- Autoevaluación: para que las personas conozcan su nivel de riesgo.
- Personal de salud: tamizaje en consultorios y campañas.
- Zonas rurales: adaptado para comunidades quechuas, aymaras y amazónicas.
- Investigación: base para estudios epidemiológicos en Perú.

### Base científica

Basado en el Manual del AUDIT de la OMS (2001), desarrollado por:

- Thomas F. Babor, University of Connecticut
- John C. Higgins-Biddle, University of Connecticut
- John B. Saunders, University of Queensland
- Maristela G. Monteiro, Organización Mundial de la Salud

Referencia: WHO/MSD/MSB/01.6a

### Licencia y derechos

- Licencia indicada en el README original: Creative Commons BY-NC.
- © SIP SYSTEM INTELLIGENCE PLATFORM. Todos los derechos reservados.
- Desarrollado para la salud pública en Perú.

## Archivos técnicos

- `.nojekyll`: archivo vacío. Indica a GitHub Pages que no procese el sitio con Jekyll. No tiene contenido ni efecto visible.
