# Trabajo M3L4 - Modelo de Cajas y Posicionamiento CSS

## 📋 Descripción del Proyecto

Este proyecto contiene dos ejercicios prácticos sobre el **modelo de cajas CSS** y **posicionamiento** (position), desarrollados como parte del módulo 3, lección 4 del curso Desarrollador Frontend V2.0 - SENCE Chile.

**Autor:** Eduardo Pérez Espíndola  
**Fecha:** 3 de Diciembre, 2025  
**Curso:** Desarrollador Frontend - Trainee V2.0-2025

---

## 🎯 Objetivos de Aprendizaje

### Ejercicio 1: Modelo de Cajas y Grid Layout

- Aplicar el modelo de cajas CSS (margin, padding, border)
- Utilizar CSS Grid para layouts complejos
- Implementar diseño responsive
- Manejar diferentes tipos de bordes (solid, dotted)
- Posicionar elementos en una cuadrícula

### Ejercicio 2: Posicionamiento CSS (Badge)

- Comprender `position: relative` y `position: absolute`
- Crear badges flotantes con posicionamiento
- Utilizar `z-index` para controlar el apilamiento
- Implementar elementos que flotan sobre otros
- Aplicar animaciones CSS

---

## 📁 Estructura del Proyecto

```
Trabajo-M3L4/
├── index.html              # Ejercicio 1: Modelo de cajas con Grid
├── badge.html              # Ejercicio 2: Badge con position
├── README.md               # Documentación del proyecto
└── assets/
    └── css/
        ├── styles.css      # Estilos del ejercicio 1
        └── badge.css       # Estilos del ejercicio 2
```

---

## 📄 Ejercicio 1: Modelo de Cajas con Grid Layout

### Archivo: `index.html`

**Descripción:**
Página web que muestra 4 cajas con diferentes estilos, organizadas en un layout de cuadrícula usando CSS Grid.

**Características implementadas:**

#### Layout y Distribución:

- ✅ **CSS Grid Layout** con 2 columnas
- ✅ **Caja 1 (Verde/Roja punteada)**: Arriba izquierda
- ✅ **Caja 2 (Azul)**: Derecha, ocupa 2 filas de altura
- ✅ **Caja 3 (Negra)**: Centro izquierda
- ✅ **Caja 4 (Rosa/Gris)**: Abajo, ocupa todo el ancho

#### Técnicas CSS Utilizadas:

- `display: grid` - Layout de cuadrícula
- `grid-template-columns` - Definición de columnas
- `grid-column` - Posicionamiento horizontal
- `grid-row` - Posicionamiento vertical y spanning
- `border` con diferentes estilos (solid, dotted)
- `padding` y `margin` para espaciado
- `border-radius` para esquinas redondeadas

#### Diseño Responsive:

```css
@media (max-width: 768px) {
  /* En móviles: todas las cajas se apilan en una columna */
  body {
    grid-template-columns: 1fr;
  }
}
```

---

## 🏷️ Ejercicio 2: Badge con Posicionamiento

### Archivo: `badge.html`

**Descripción:**
Implementación de un badge (notificación) flotante en la esquina de un botón usando posicionamiento CSS.

**Instrucciones implementadas:**

1. ✅ **Crear un botón contenedor**

   - Elemento `<button>` que actúa como contenedor

2. ✅ **Position: relative al contenedor**

   ```css
   .btn-contenedor {
     position: relative;
   }
   ```

   - El botón es la referencia para el posicionamiento

3. ✅ **Span con clase `.badge`**

   - Círculo rojo con un número
   - Representa notificaciones pendientes

4. ✅ **Position: absolute al badge**

   ```css
   .badge {
     position: absolute;
   }
   ```

   - Se posiciona relativo al botón contenedor

5. ✅ **Ubicación en esquina superior**

   ```css
   .badge {
     top: -5px;
     right: -5px;
   }
   ```

   - Posicionado fuera del botón para efecto flotante

6. ✅ **Z-index alto**
   ```css
   .badge {
     z-index: 10;
   }
   ```
   - Asegura que flote encima del botón

#### Características Adicionales:

- 🎨 Fondo con gradiente azul
- 🔴 Badge circular con borde blanco
- ✨ Animación `pulse` continua
- 💫 Efectos hover en el botón
- 📱 Totalmente responsive

---

## 🛠️ Tecnologías Utilizadas

- **HTML5**: Estructura semántica
- **CSS3**: Estilos avanzados
  - CSS Grid Layout
  - Flexbox
  - Position (relative/absolute)
  - Animaciones CSS (@keyframes)
  - Media Queries
  - Gradientes lineales
  - Box-shadow y efectos visuales

---

## 🎨 Conceptos CSS Aplicados

### Modelo de Cajas (Box Model)

```
┌─────────────────────────────────┐
│         Margin (exterior)        │
│  ┌───────────────────────────┐  │
│  │     Border (borde)        │  │
│  │  ┌─────────────────────┐  │  │
│  │  │  Padding (relleno)  │  │  │
│  │  │  ┌───────────────┐  │  │  │
│  │  │  │   Content     │  │  │  │
│  │  │  └───────────────┘  │  │  │
│  │  └─────────────────────┘  │  │
│  └───────────────────────────┘  │
└─────────────────────────────────┘
```

### Posicionamiento CSS

| Tipo       | Descripción                      | Uso en Proyecto      |
| ---------- | -------------------------------- | -------------------- |
| `static`   | Posicionamiento por defecto      | Elementos base       |
| `relative` | Relativo a su posición original  | Contenedor del badge |
| `absolute` | Relativo al ancestro posicionado | Badge flotante       |
| `z-index`  | Control del apilamiento          | Badge sobre botón    |

### CSS Grid

**Propiedades principales:**

- `display: grid` - Activa el grid
- `grid-template-columns: 1fr 1fr` - 2 columnas iguales
- `grid-column: 1 / 3` - Elemento ocupa 2 columnas
- `grid-row: 1 / 3` - Elemento ocupa 2 filas
- `gap: 20px` - Espacio entre elementos

---

## 📱 Diseño Responsive

Ambos ejercicios incluyen media queries para adaptarse a diferentes tamaños de pantalla:

**Breakpoint:** 768px

- **Desktop (> 768px)**: Grid de 2 columnas, layout complejo
- **Mobile (≤ 768px)**: Columna única, elementos apilados

---

## 🚀 Cómo Usar el Proyecto

### Ver los Ejercicios

1. **Ejercicio 1 - Modelo de Cajas:**

   ```
   Abrir: index.html en el navegador
   ```

2. **Ejercicio 2 - Badge:**
   ```
   Abrir: badge.html en el navegador
   ```

### Estructura de Archivos

- `index.html` - Ejercicio de Grid Layout
- `badge.html` - Ejercicio de Position
- `assets/css/styles.css` - Estilos del ejercicio 1
- `assets/css/badge.css` - Estilos del ejercicio 2

---

## 📊 Características Implementadas

### Ejercicio 1: Grid Layout

✅ CSS Grid con 2 columnas  
✅ 4 cajas con diferentes estilos  
✅ Spanning de filas y columnas  
✅ Bordes personalizados (solid, dotted)  
✅ Diseño responsive  
✅ Texto justificado  
✅ Espaciado y padding consistente

### Ejercicio 2: Badge Position

✅ Position relative en contenedor  
✅ Position absolute en badge  
✅ Ubicación con top y right  
✅ Z-index para superposición  
✅ Badge circular con número  
✅ Animación pulse  
✅ Efectos hover  
✅ Gradiente de fondo  
✅ Sombras y efectos visuales

---

## 🎓 Conceptos Clave Aprendidos

### 1. Box Model

- Margin: Espacio exterior
- Border: Borde del elemento
- Padding: Espacio interior
- Content: Contenido del elemento

### 2. CSS Grid

- Sistema de cuadrícula bidimensional
- Control preciso del layout
- Spanning de filas y columnas
- Responsive con media queries

### 3. Posicionamiento

- **Relative**: Punto de referencia para hijos
- **Absolute**: Posición relativa al padre posicionado
- **Z-index**: Control del apilamiento
- **Top/Right/Bottom/Left**: Coordenadas de posición

### 4. Técnicas Avanzadas

- Animaciones con @keyframes
- Gradientes CSS
- Box-shadow para profundidad
- Transform para efectos
- Transitions para suavidad

---

## 🔧 Buenas Prácticas Aplicadas

✅ **Código limpio y organizado**  
✅ **Comentarios descriptivos** en CSS  
✅ **Nombres de clases semánticos**  
✅ **Reset CSS básico** para consistencia  
✅ **Box-sizing: border-box** para facilitar cálculos  
✅ **Unidades relativas** (rem, %, fr)  
✅ **Mobile-first approach** con media queries  
✅ **Separación de concerns** (HTML y CSS en archivos distintos)

---

## 📚 Recursos de Referencia

### Documentación Oficial

- [MDN - CSS Grid Layout](https://developer.mozilla.org/es/docs/Web/CSS/CSS_Grid_Layout)
- [MDN - CSS Position](https://developer.mozilla.org/es/docs/Web/CSS/position)
- [MDN - Box Model](https://developer.mozilla.org/es/docs/Learn/CSS/Building_blocks/The_box_model)
- [CSS Tricks - Complete Guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [CSS Tricks - Position](https://css-tricks.com/almanac/properties/p/position/)

### Herramientas Útiles

- [CSS Grid Generator](https://cssgrid-generator.netlify.app/)
- [Can I Use](https://caniuse.com/) - Compatibilidad de navegadores

---

## 💡 Aprendizajes Clave

1. **CSS Grid es potente** para layouts bidimensionales complejos
2. **Position: relative + absolute** es la combinación perfecta para elementos flotantes
3. **Z-index solo funciona** en elementos posicionados
4. **El modelo de cajas** es fundamental para entender el espaciado en CSS
5. **Media queries** son esenciales para diseño responsive
6. **Las animaciones CSS** añaden interactividad sin JavaScript

---

## 🎯 Aplicaciones Prácticas

### Uso del Grid Layout

- Galerías de imágenes
- Layouts de dashboard
- Layouts de revistas/periódicos
- Diseños complejos de productos

### Uso de Position para Badges

- Notificaciones en botones
- Indicadores de carrito de compras
- Contadores de mensajes
- Etiquetas de "nuevo" o "promoción"
- Iconos de estado

---

## 🔄 Posibles Mejoras Futuras

- [ ] Agregar más variaciones de badges (info, warning, success)
- [ ] Implementar dark mode con CSS variables
- [ ] Añadir transiciones más complejas
- [ ] Crear componentes reutilizables
- [ ] Agregar interactividad con JavaScript
- [ ] Implementar accesibilidad (ARIA labels)
- [ ] Optimizar para impresión

---

## 📄 Licencia

Este proyecto es de uso educativo para el curso **Desarrollador Frontend - Trainee V2.0-2025 - SENCE Chile**.

---

## 👤 Autor

**Eduardo Pérez Espíndola**

- GitHub: [@EduardoJavier45](https://github.com/EduardoJavier45)
- Email: eduardo.perez.espindola@edu.udla.cl
- Curso: Desarrollador Frontend V2.0 - SENCE Chile

---

## 🏆 Agradecimientos

Proyecto desarrollado como parte del aprendizaje de CSS avanzado, modelo de cajas y posicionamiento en el marco del curso de Desarrollador Frontend.

---

_Última actualización: 3 de Diciembre, 2025_
