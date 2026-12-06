# QA Testing Portfolio: DemoBlaze E-commerce

Este repositorio contiene la documentación, diseño y ejecución de un ciclo completo de pruebas manuales para **DemoBlaze**, una plataforma e-commerce de demostración (BlazeMeter).

## 🎯 Objetivo del Proyecto
Verificar que un visitante anónimo puede explorar el catálogo, gestionar su carrito y completar una compra de manera exitosa, asegurando además que la plataforma maneja correctamente la validación de datos inválidos en el *checkout* y formularios secundarios.

## 🛠️ Herramientas Utilizadas
- **Jira:** Gestión de casos de prueba, trazabilidad y reporte de bugs.
- **Técnicas de Testing:** Partición de equivalencia, valores límite, pruebas negativas y error guessing.
- **Entorno:** Chromium 149.0.7827.55 | Windows 11 Pro.

---

## 📊 Resumen de Ejecución
Se diseñó y ejecutó una suite de **20 casos de prueba** (10 positivos, 10 negativos) cubriendo 7 módulos clave del sitio.

- ✅ **Casos Pasados:** 11
- ❌ **Casos Fallados:** 9
- 🐛 **Bugs Reportados:** 7 (1 Crítico, 2 Altos, 3 Medios, 1 Bajo)

El módulo más inestable resultó ser el **Checkout / Carrito**, concentrando los problemas más graves que impactan directamente el flujo de compra.

---

## 🚨 Bugs Destacados (Hallazgos Críticos)

### 1. BUG-01: Carrito compartido por sesión vacía (Severidad: Crítica)
**Problema:** Los visitantes que entran por un enlace directo a un producto (sin pasar por el *Home*) no reciben una cookie de sesión. Al agregar al carrito, comparten la sesión con otros usuarios anónimos. 
**Impacto:** Riesgo extremo de cobros incorrectos. En la prueba, una compra de un teléfono de $360 USD se facturó por más de $70,000 USD debido a productos acumulados por otros visitantes fantasmas.

### 2. BUG-02: Compra exitosa con carrito vacío (Severidad: Alta)
**Problema:** El sistema permite procesar un *Place Order* sin productos en el carrito.
**Impacto:** Generación de órdenes de compra con monto $0 USD, ensuciando la base de datos de transacciones.

### 3. BUG-03: Checkout acepta datos bancarios inválidos (Severidad: Alta)
**Problema:** El formulario de pago no valida el formato de los datos ingresados. Acepta letras en el número de tarjeta (ej. `abcd`) y meses inexistentes (ej. `mes 13`).
**Impacto:** Riesgo de fraude y fallos en la pasarela de pago real.

---

## 📂 Contenido del Repositorio

- `Ciclo de Pruebas Manuales - DemoBlaze.pdf`: Documento formal del plan de pruebas, alcance, criterios y reporte detallado.
- `DemoBlaze_bugs_jira_import.csv`: Archivo estructurado para importación directa de los bugs reportados a Jira.
- `DemoBlaze_TestCases_Jira_Import.csv`: Archivo estructurado con los 20 casos de prueba listos para importar a Jira.
- `/evidencia`: Carpeta que contiene las capturas de pantalla de los errores documentados durante la ejecución.

---
*Este proyecto es parte de mi portafolio profesional como QA Tester, demostrando habilidades en diseño de pruebas, análisis funcional y reporte estructurado de incidencias.*
