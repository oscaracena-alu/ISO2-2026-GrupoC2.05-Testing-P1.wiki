# 🚗 Wiki del Proyecto: ISO2-2026-GrupoC2.05-Testing-P1

Bienvenido a la wiki del repositorio correspondiente al **Problema 1: Cálculo del Coste de Estancia en Aparcamiento** de la asignatura **Ingeniería del Software II** (Curso 2026/2027) — Grupo C2.05.

---

## 🔗 Enlaces Generales
* **Repositorio Central del Grupo:** [ISO26-ISO2-3C2.05](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05)
* **Hub Central en la Wiki Principal:** [Parte Testing en Wiki Principal](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/wiki/Parte-Testing)
* **Código Fuente (GitHub):** [ISO2-2026-GrupoC2.05-Testing-P1](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P1)

---

## 👥 Responsables y Distribución de Roles

Conforme al modelo de rotación colaborativa entre problemas:

| Paso | Descripción | Rama Git / Fichero | Responsables |
| :--- | :--- | :--- | :--- |
| **Paso 1** | ✅ Implementación del programa en Maven (lógica de dominio y CLI) | Rama `develop` | **Sub-equipo 1:** Óscar Aceña Herrera (`@oscaracena-alu`) y Rodrigo Juanes Díaz-Carralero (`@Rodrigo-Juanes`) |
| **Paso 2** | ✅ Diseño formal de casos de prueba teóricos | `documents/ISO2-2026-GrupoC2.05-Testing-P1.pdf` | **Sub-equipo 2:** Gabriel Martín García-Aranda (`@GabrielM67`) y Miguel Ángel León Mata (`@Miguel-Angel-14`) |
| **Paso 3** | ✅ Implementación de tests unitarios (JUnit) y cobertura | Rama `hotfix` | **Sub-equipo 3:** Pedro Molero Arenas (`@pedro-molero`), Rubén León Castellanos (`@Ruben179`) y Javier Prieto Jaime (`@JaviP19`) |

> **Leyenda de estado:** ✅ Completado | 🟡 En progreso | ⏳ Pendiente

---

## 📄 Paso 2: Memoria Técnica de Casos de Prueba (Ejercicio Teórico)

* **Documento PDF oficial de entrega:** [`ISO2-2026-GrupoC2.05-Testing-P1.pdf`](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P1/blob/develop/documents/ISO2-2026-GrupoC2.05-Testing-P1.pdf)
* **Fuentes LaTeX:** Disponibles en la carpeta [`documents/`](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P1/tree/develop/documents).
* **Resumen de técnicas aplicadas:**
  * Particiones de equivalencia y análisis de valores límite (AVL).
  * Conjetura de errores (CE).
  * Análisis combinatorio y cobertura *Each-Use*.
  * Cobertura *Pairwise* (verificada mediante PICT).
  * Cobertura de decisiones y cobertura MC/DC.

---

## 🧪 Paso 3: Informe de Pruebas Unitarias y Cobertura (Prácticas de Laboratorio)

* **Rama de trabajo:** `hotfix`
* **Herramientas de testing:** JUnit 5 (Jupiter), Maven Surefire, JaCoCo.
* **Umbral exigido:** Cobertura $\ge 80\%$ en métodos críticos de negocio.

### Resumen de Ejecución de Pruebas (Surefire)
* **Total de pruebas ejecutadas:** 15 (13 en `EstanciaTest` + 1 en `FechaHoraTest` + 1 en `CalculadoraParkingTest`)
* **Pruebas superadas:** 15
* **Fallos / Errores / Omitidas:** 0

### Resultados de Cobertura de Código (JaCoCo)

| Paquete / Clase | % Instrucciones | % Ramas | % Líneas | % Métodos | Estado |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `domain.Estancia` | 100 % (78/78) | 100 % (10/10) | 100 % (21/21) | 100 % (4/4) | ✅ |
| `domain.FechaHora` | 100 % (19/19) | — | 100 % (5/5) | 100 % (3/3) | ✅ |
| `exceptions.*` (2 clases) | 100 % (8/8) | — | 100 % (4/4) | 100 % (2/2) | ✅ |
| `ui.CalculadoraParking` | 95,0 % (57/60) | — | 93,3 % (14/15) | 66,7 % (2/3) | ✅ |
| **Total Proyecto** | **98,2 % (162/165)** | **100 % (10/10)** | **97,8 % (44/45)** | **91,7 % (11/12)** | **✅ Superado ($\ge 80\%$)** |

![Informe de cobertura JaCoCo](test-coverage.png)

---

## 🤖 Uso de Inteligencia Artificial

* **Herramientas y modelos:** **Antigravity (Gemini 4 Hydrogen)** (Sub-equipo 1), **Claude** y **ChatGPT** (Sub-equipos 2 y 3). Servicios en la nube, sin cuantización local.
* **Forma de trabajo (*Man-in-the-Loop*):** Validación previa de la propuesta antes de escribir código o documentación, ajuste humano frente al enunciado, generación asistida y validación final de pruebas y cobertura.
* **Aplicación por fase:**
  * **Paso 1 (Implementación Maven):** Asistencia en estructura de dominio y excepciones (Antigravity / Gemini 4 Hydrogen).
  * **Paso 2 (Diseño teórico y LaTeX):** Apoyo en particiones, valores límite, tablas lógicas y redacción (Claude / ChatGPT).
  * **Paso 3 (JUnit y JaCoCo):** Apoyo en tests parametrizados y verificación de cobertura (Claude / ChatGPT).
