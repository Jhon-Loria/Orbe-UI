# Orbe UI

Un proyecto Flutter con efectos visuales avanzados y shaders personalizados.

## Características

- 🎨 Efectos de shader personalizados
- 🌊 Partículas y animaciones fluidas
- 🎮 Interfaz de usuario interactiva
- 📱 Compatible con múltiples plataformas (Android, iOS, Web, Desktop)

## Tecnologías Utilizadas

- **Flutter** - Framework de desarrollo multiplataforma
- **Dart** - Lenguaje de programación
- **GLSL** - Shaders personalizados
- **Custom Painters** - Renderizado personalizado

## Estructura del Proyecto

```
lib/
├── main.dart                 # Punto de entrada de la aplicación
├── assets.dart              # Configuración de assets
├── styles.dart              # Estilos globales
├── common/                  # Componentes comunes
│   ├── reactive_widget.dart
│   ├── shader_effect.dart
│   ├── shader_painter.dart
│   ├── ticking_builder.dart
│   └── ui_scaler.dart
├── orb_shader/              # Sistema de shaders para orbes
│   ├── orb_shader_config.dart
│   ├── orb_shader_painter.dart
│   └── orb_shader_widget.dart
└── title_screen/            # Pantalla de título
    ├── particle_overlay.dart
    ├── title_screen_ui.dart
    └── title_screen.dart
```

## Assets

El proyecto incluye:
- **Fuentes**: Exo (Bold, Medium)
- **Imágenes**: Fondos, botones, efectos de luz
- **Shaders**: Efectos visuales personalizados en GLSL

## Instalación

1. Asegúrate de tener Flutter instalado en tu sistema
2. Clona este repositorio:
   ```bash
   git clone https://github.com/Jhon-Loria/Orbe-UI.git
   cd Orbe-UI
   ```
3. Instala las dependencias:
   ```bash
   flutter pub get
   ```
4. Ejecuta la aplicación:
   ```bash
   flutter run
   ```

## Plataformas Soportadas

- ✅ Android
- ✅ iOS
- ✅ Web
- ✅ Windows
- ✅ macOS
- ✅ Linux

## Contribuir

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## Autor

**Jhon Loria**
- GitHub: [@Jhon-Loria](https://github.com/Jhon-Loria)
