# Sistema IoT Integrado de Borde para el Monitoreo Hidrometeorológico Local y Alerta Temprana de Desabastecimiento Hídrico en Sabana Centro

---

## Metadatos del Proyecto

| Parámetro | Detalle |
| :--- | :--- |
| **Institución** | Universidad de La Sabana — Facultad de Ingeniería |
| **Programa / Asignatura** | Internet de las Cosas (IoT) |
| **Autor** | Krish Aaron Purmessur, Miguel Angel Coronado, Sofia Guevara Rodriguez |
| **Ubicación de Referencia** | Provincia de Sabana Centro, Cundinamarca, Colombia (4,81° N, 74,03° O, 2.600 m s. n. m.) |
| **Alineación ODS** | **ODS 9:** Industria, Innovación e Infraestructura (Metas 9.4 y 9.5) & **ODS 6:** Agua Limpia y Saneamiento |
| **Simulación** | https://wokwi.com/projects/472473020276293633 |
| **Público Objetivo** | Comités Municipales de Gestión del Riesgo (CMGRD), Juntas de Acción Comunal (JAC), Acueductos Veredales |

---

![Prototipo físico del Challenge #2: caja con pantalla TFT ILI9341 "MONITOR HIDRICO" y sensor HC-SR04 apuntando a un recipiente de pruebas](assets/evidencias/ch2_prototipo_tft_hcsr04.png)

*Figura 1. Prototipo físico del nodo en la mesa de trabajo: caja con TFT ILI9341 "MONITOR HIDRICO" y HC-SR04 sobre un recipiente de pruebas (el YF-S201 visible a la izquierda corresponde a esta etapa y fue podado en el Challenge #3) · Challenge #2 · integración física del nodo con el sensado de nivel.*

---

## Estructura de la Documentación

La validación se reporta en tres niveles: **Simulación (Wokwi)**, **Banco físico (laboratorio)** y **Campo (caseta veredal IP65 definitiva)**. Los dos primeros tienen evidencia; **Campo sigue pendiente**.

* **[1. Resumen General, Motivación, Justificación y Estructura de la Documentación](1.-Resumen-general)**: contexto de El Niño 2026 en Sabana Centro, resumen del nodo, línea de tiempo de evolución **Challenge 1 → Challenge 2 → Challenge 3**, estado de Challenge 3 por nivel de validación y mapa de la wiki (sección 1.5).
* **[2. Solución Propuesta](2.-Solución-Propuesta)**: restricciones de diseño, diagramas de bloques de hardware y software, desarrollo teórico modular, UML, esquemático y tabla de pines, ADR, estándares, modelo de negocio, gateway con IA y matriz comparativa **Challenge #1 → Challenge #2 → Challenge #3**.
* **[3. Configuración Experimental, Resultados y Análisis](3.-Configuración-Experimental)**: banco Wokwi (**Simulación**), protocolo de emulación acelerada, 99/99 aserciones, casos TC-01 a TC-05, evidencia de **Banco físico** (CLI serie, buzzer y LED, gateway Raspberry Pi con SQLite, MQTT y Ubidots) y auditoría de consistencia.
* **[4. Autoevaluación del Protocolo de Pruebas](4.-Autoevaluacion-del-Protocolo-de-Pruebas)**: qué cubre y qué no cubre la suite en Simulación y en Banco físico, requisitos no funcionales con su estado real (Campo pendiente) y rúbrica.
* **[5. Conclusiones, Retos, Trabajo Futuro y Referencias](5.-Conclusiones)**: conclusiones respaldadas por Simulación y Banco físico, retos, hoja de ruta hacia **Campo** (pendiente), diferencias con el informe de diseño y bibliografía.
* **[6. Anexos](6.-Anexos)**: código documentado, derivación de $ET_0$, esquemáticos y simulación, SQL y broker, declaración de uso de IA y roles, guion del pitch.
* **[RA2.3 Cisco Packet Tracer](RA2.3-CiscoPacketTracer)**: documento independiente.
