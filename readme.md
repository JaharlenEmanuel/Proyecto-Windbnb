# ¡Bienvenidos al proyecto! 🎉

Este repositorio es una plantilla diseñada para ayudarte a comenzar rápidamente con una aplicación de búsqueda de alojamientos. Sigue estos pasos para configurar tu entorno y empezar a trabajar:

## 1. Usa esta plantilla
Haz clic en el botón **"Use this template"** en la parte superior derecha de este repositorio para crear un nuevo proyecto basado en esta plantilla. 📂

## 2. Instala las dependencias
Después de clonar tu nuevo repositorio, abre la terminal en la carpeta del proyecto y ejecuta:
```bash
npm install
```
Esto instalará todo lo necesario para que el proyecto funcione. ✅

## 3. Compila los estilos de Tailwind CSS ✂️
Para que los estilos de Tailwind funcionen mientras trabajas, ejecuta:
```bash
npm run tw
```
Este comando se encargará de compilar los estilos cada vez que uses clases de Tailwind en tu HTML. 🎨

## 4. Características principales ✨

### 🔍 **Sistema de Búsqueda Avanzado**
- **Filtrado por ciudad**: Busca alojamientos en Helsinki, Turku, Vaasa y Oulu
- **Filtrado por huéspedes**: Selecciona la cantidad exacta de adultos y niños
- **Búsqueda inteligente**: Sugerencias automáticas al escribir nombres de ciudades
- **Resultados en tiempo real**: Los filtros se aplican instantáneamente

### 🌙 **Modo Oscuro/Claro**
- **Toggle interactivo**: Cambia entre temas con un solo clic
- **Persistencia**: Recuerda tu preferencia entre sesiones
- **Transiciones suaves**: Animaciones fluidas al cambiar de tema
- **Diseño adaptable**: Todos los componentes se adaptan al tema seleccionado

### 📱 **Diseño Responsive**
- **Mobile-first**: Optimizado para dispositivos móviles
- **Grid adaptable**: Se ajusta automáticamente a diferentes tamaños de pantalla
- **Interacciones táctiles**: Diseñado para uso en touch devices

## 5. Archivos importantes 📂

- **`src/scripts/stays.js`**: Contiene los datos de todos los alojamientos disponibles. ¡Tu fuente principal de información! 📊
- **`src/scripts/main.js`**: Archivo principal donde escribirás la lógica de tu aplicación. 🛠️
- **`src/scripts/utils.js`**: Funciones auxiliares para filtros, búsquedas y manejo del tema oscuro. 🔧
- **`src/images/design/`**: Referencias visuales del diseño esperado. 🖼️
- **`index.html`**: Estructura principal con todos los componentes integrados. 🖋️

```plaintext
📂 ├── src/
    📜 ├── scripts/
         📄 ├── stays.js          # Datos de alojamientos
         📄 ├── main.js           # Lógica principal
         📄 └── utils.js          # Utilidades y filtros
    🖼️ ├── images/
         🖼️ └── design/           # Diseños de referencia
📄 ├── index.html                 # Estructura HTML
📦 ├── package.json
📖 └── README.md
🚫 └── .gitignore
```

## 6. Funcionalidades clave 🚀

### 🔎 **Cómo usar los filtros:**
1. **Haz clic en la barra de búsqueda** para abrir el modal de filtros
2. **Selecciona una ciudad** escribiendo o eligiendo de las sugerencias
3. **Especifica huéspedes** con los contadores de adultos y niños
4. **Haz clic en "Buscar"** para aplicar los filtros

### 🌓 **Cómo cambiar el tema:**
- **Haz clic en el botón de luna/sol** en la esquina superior derecha
- El sistema recordará automáticamente tu preferencia

### 📊 **Visualización de resultados:**
- **Tarjetas informativas** con fotos, ratings y detalles
- **Contador dinámico** que muestra el número de resultados
- **Estados vacíos** cuando no hay coincidencias

## 7. ¡Manos a la obra! 🎯

Ya tienes todo configurado para comenzar. Explora los filtros, prueba el modo oscuro y experimenta con las diferentes funcionalidades.

**Consejo profesional**: ¡No olvides ejecutar `npm run tw` cada vez que agregues nuevas clases de Tailwind!

Si tienes dudas sobre el sistema de filtros, la implementación del modo oscuro o cualquier otra funcionalidad, no dudes en preguntar. ¡Éxito en tu proyecto! 💪

---

**¡Diviértete construyendo!** 🎨🚀
