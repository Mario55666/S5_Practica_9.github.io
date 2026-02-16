# Simulador de Auditoría Perceptiva para Anuncio de App Móvil

[![Licencia: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Curso](https://img.shields.io/badge/Curso-Semiótica%20de%20la%20Imagen-blue)
![Semana](https://img.shields.io/badge/Semana-5-orange)
![Compatibilidad](https://img.shields.io/badge/Compatibilidad-Android%20%7C%20iOS%20%7C%20Web-brightgreen)

## 📋 Descripción general

**Simulador de Auditoría Perceptiva** es una herramienta educativa interactiva diseñada para el curso de **Semiótica de la Imagen (Semana 5)**. Permite a estudiantes y docentes explorar de manera práctica los principios fundamentales de la percepción visual, las leyes de la Gestalt, la jerarquía visual, la accesibilidad (simulación de daltonismo) y el análisis semiótico a través del **diferencial semántico de Osgood**.

El simulador combina **5 capas superpuestas** de un anuncio publicitario para app móvil con controles individuales de desenfoque, opacidad, contraste y escala, además de **filtros de simulación de daltonismo** y un **perfil de Osgood interactivo** totalmente funcional en dispositivos táctiles (Android/iOS).

---

## 🎯 Objetivos de aprendizaje

- **Analizar** cómo la jerarquía visual afecta la comunicación en un anuncio digital
- **Identificar** las leyes de la Gestalt (proximidad, similitud, continuidad, cierre, destino común) en acción
- **Comprender** la relación figura-fondo mediante el control de enfoque por capas
- **Evaluar** el diseño a través del **diferencial semántico de Osgood** en 6 dimensiones críticas
- **Experimentar** con filtros de daltonismo para comprender la importancia del **diseño inclusivo y accesible**
- **Reflexionar** sobre los riesgos de asumir percepciones universales en el diseño
- **Documentar** conclusiones mediante campos de respuesta integrados

---

## 🧩 Componentes del simulador

### 1. Simulador de capas (5 capas superpuestas)

| Capa | Elemento | Función comunicativa | Archivo |
|------|----------|----------------------|---------|
| **Capa 5** | Fondo / ornamentos | Base visual, establece atmósfera | `1_5.png` |
| **Capa 4** | Músico / usuario | Conexión emocional, punto focal | `1_4.png` |
| **Capa 3** | Titular / texto | Mensaje principal del anuncio | `1_3.png` |
| **Capa 2** | Redes sociales (CTA) | Llamado a la acción, íconos | `1_2.png` |
| **Capa 1** | Logo / marca | Identidad, recordación de marca | `1_1.png` |

### 2. Controles por capa (4 parámetros)

| Control | Rango | Descripción |
|---------|-------|-------------|
| **Desenfoque** | 0-12px | Simula falta de enfoque o profundidad de campo |
| **Opacidad** | 20-100% | Controla transparencia y superposición |
| **Contraste** | 70-140% | Ajusta la diferenciación figura-fondo |
| **Escala** | 90-115% | Modifica tamaño relativo (proximidad perceptual) |

### 3. Simulación de daltonismo (5 filtros compatibles con Android)

| Botón | Tipo | Descripción | Filtro aplicado |
|-------|------|-------------|-----------------|
| 🌓 **Normal** | Sin filtro | Colores originales | - |
| 🔴 **Protanopia** | Deficiencia en rojo | Matriz SVG especializada |
| 🟢 **Deuteranopia** | Deficiencia en verde | Matriz SVG especializada |
| 🔵 **Tritanopia** | Deficiencia en azul | Matriz SVG especializada |
| ⚫ **Acromatopsia** | Visión en grises | `grayscale(1) contrast(1.2) brightness(0.9)` |

### 4. Perfil de polaridades de Osgood (interactivo táctil)

| Dimensión | Polaridad izquierda | Polaridad derecha |
|-----------|---------------------|-------------------|
| **Dimensión 1** | Riesgos | Seguridad / Certeza |
| **Dimensión 2** | Sesgos culturales | Neutralidad cultural / Objetividad cultural |
| **Dimensión 3** | Investigación cultural | Ignorancia cultural / Desconocimiento cultural |
| **Dimensión 4** | Adaptación regional | Estandarización global / Uniformidad universal |
| **Dimensión 5** | Accesibilidad visual | Inaccesibilidad visual / Exclusión visual |
| **Dimensión 6** | Tecnología asistiva | Tecnología convencional / Tecnología no adaptada |

### 5. Campos de respuesta (conclusiones)

| Campo | Pregunta guía |
|-------|---------------|
| **Respuesta 1** | Jerarquía visual: ¿qué elemento capta primero la atención? ¿por qué? |
| **Respuesta 2** | Principios Gestalt identificados (proximidad, similitud, continuidad, cierre...) |
| **Respuesta 3** | Relación figura‑fondo y códigos visuales (colores, símbolos culturales) |
| **Respuesta 4** | Impacto de los filtros de daltonismo: ¿se pierde información relevante? |
| **Respuesta 5** | Comparación de configuraciones (texto nítido vs. logo nítido) y propuesta de mejora |

### 6. Exportación de resultados
- 📧 **Envío por correo**: Abre cliente con destino a `c12139@utp.edu.pe`
- 📄 **Generación de PDF** (simulada, preparada para integrar jsPDF + html2canvas)

---

## ✨ Características interactivas

### 📱 Compatibilidad táctil (Android/iOS)
- Eventos `touchstart`, `touchmove`, `touchend` para el perfil Osgood
- Botones con área táctil ampliada y feedback visual
- Scroll suave optimizado para móviles (`-webkit-overflow-scrolling: touch`)

### 🎯 Perfil de Osgood
- **Marcadores arrastrables** con sistema de arrastre táctil y mouse
- **Clic/touch en cualquier punto** de la barra para posicionar
- **Valores en tiempo real** (0.00 a 1.00)
- **6 dimensiones** alineadas con la reflexión crítica

### 🖱️ Controles de capas
- **5 capas independientes** con 4 parámetros cada una
- **Checkboxes** para marcar principios Gestalt observados
- **Círculos de color** para identificar cada capa rápidamente
- **Tags** con nombre de archivo (`1_1.png`, `1_2.png`, etc.)

### 👁️ Filtros de daltonismo
- **Matrices SVG precisas** para simulación profesional
- **Compatibles con Android** (todos los navegadores modernos)
- **Botones con estado activo** y feedback visual
- **Información contextual** sobre utilidad en diseño inclusivo

---

## 🛠️ Tecnologías utilizadas

### Frontend
- **HTML5**: Estructura semántica con viewport para móviles
- **CSS3**: 
  - Variables CSS para tematización
  - Grid y Flexbox para layouts responsivos
  - Efectos glassmorphism con `backdrop-filter`
  - Transiciones suaves y scroll personalizado
  - Media queries para adaptación móvil

- **JavaScript (ES6+)**: 
  - Sistema de arrastre táctil/mouse para Osgood
  - Manipulación dinámica del DOM
  - Validación de formularios
  - Filtros SVG con `feColorMatrix`
  - Eventos táctiles optimizados para Android

---

## 📁 Estructura del proyecto
