# HTML Reader

Lector y biblioteca de archivos HTML locales para Windows. Funciona **sin conexión** y **sin registro**: eliges una carpeta y la app lista todos tus `.html` para leerlos en un visor seguro que no carga nada de Internet.

## Características

- **Biblioteca a partir de una carpeta**: escanea hasta 4 niveles de subcarpetas, ordena de forma natural (`2` antes que `10`) y se actualiza sola cuando cambia el contenido.
- **Importar arrastrando**: suelta archivos o carpetas en la ventana (o usa `Ctrl + O`). Si un HTML usa CSS, imágenes, scripts o fuentes, se copian junto con él.
- **Lector aislado**: bloquea las peticiones a Internet, solo sirve archivos de tu carpeta, deniega permisos (cámara, micrófono, ubicación…) y pregunta antes de abrir enlaces externos.
- **Apariencia**: tema Sistema, Claro u Oscuro y 10 colores de acento.
- **Portable**: un único `.exe`, sin instalación y sin necesidad de instalar .NET.

### Atajos de teclado

| Tecla | Acción |
|---|---|
| `Ctrl + O` | Añadir o abrir HTML |
| `F5` | Refrescar la biblioteca |
| `F11` | Pantalla completa (en el lector) |
| `Esc` | Salir de pantalla completa o cerrar Ajustes |
| `Alt + ←` | Volver atrás |

## Instalación en Windows

1. Descarga [`HtmlReader.exe`](https://github.com/AppsBy-S/html-reader/releases/download/v1.0.0/HtmlReader.exe) (también disponible en la sección [Releases](https://github.com/AppsBy-S/html-reader/releases/latest)).
2. Guárdalo en una carpeta donde tengas permiso de escritura (por ejemplo `D:\Programas\HTML Reader\`). La app creará ahí la carpeta `HtmlReader-datos\` con sus ajustes.
3. Haz doble clic. La primera vez te pedirá qué carpeta usar como biblioteca.
4. (Opcional) Para abrir los `.html` con doble clic: clic derecho en un `.html` → *Abrir con* → *Elegir otra aplicación* → selecciona `HtmlReader.exe`.

**Requisitos**: Windows 10 u 11 de 64 bits con Microsoft Edge WebView2 Runtime (viene de serie en Windows 11 y en Windows 10 actualizado).

**Aviso de SmartScreen**: el `.exe` no está firmado digitalmente, así que Windows puede mostrar "Windows protegió su PC". Pulsa *Más información* → *Ejecutar de todas formas*.

El primer arranque tarda un poco más porque .NET extrae sus bibliotecas en `%TEMP%`; los siguientes son rápidos.

## Código fuente

El archivo [`HtmlReader_documentacion_tecnica.md`](HtmlReader_documentacion_tecnica.md) contiene la documentación técnica completa (arquitectura, datos que guarda, límites internos) y el código fuente en C# / XAML.

Tecnología: C# 11, .NET 8, WPF y Microsoft Edge WebView2.

## Licencia

Publicado bajo la [licencia MIT](LICENSE).
