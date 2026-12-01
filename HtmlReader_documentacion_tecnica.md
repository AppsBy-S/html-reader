# HTML Reader — Documentación técnica y código fuente

> Documento generado el 24/11/2026 a partir del programa instalado en
> `%LOCALAPPDATA%\Programs\HTML Reader`.
> El código se ha obtenido **descompilando** `HtmlReader.dll` (ILSpy 9.1 para C# y BamlDecompiler para las vistas XAML).
> No es el código fuente original del autor: los comentarios, algunos nombres de variables locales y el formato se han perdido,
> pero la lógica es la misma que la del programa compilado.

---

## 1. Ficha técnica

| Dato | Valor |
|---|---|
| Nombre del producto | HTML Reader |
| Ensamblado | `HtmlReader` v1.0.0.0 (configuración *Release*) |
| Compañía declarada | HtmlReader |
| Lenguaje | C# 11 |
| Framework | .NET 8 (runtime 8.0.33) — `Microsoft.NETCore.App` + `Microsoft.WindowsDesktop.App` |
| Interfaz | WPF (Windows Presentation Foundation) con ventana sin marco (`WindowChrome`) |
| Motor de renderizado HTML | Microsoft Edge **WebView2** (SDK 1.0.2903.40) |
| Plataforma | Windows x64 (mínimo declarado Windows 7; en la práctica Windows 10/11 por WebView2) |
| Tipo de ejecutable | WinExe (aplicación gráfica, sin consola) |
| Instalador original | Inno Setup (`unins000.exe` / `unins000.dat`) |
| Distribución original | *Self-contained*: ~260 archivos (runtime .NET completo junto al .exe), sin necesidad de instalar .NET |
| Idioma de la interfaz | Español |

### Dependencias externas
- **WebView2 Runtime** de Microsoft Edge. Viene de serie en Windows 11 y en Windows 10 actualizados. Si falta, la app muestra el aviso *"Falta Microsoft Edge WebView2"*.
- Nada más: el runtime de .NET va incluido.

---

## 2. Qué hace el programa

HTML Reader es un **lector/biblioteca de archivos HTML locales que funciona sin conexión**.

1. **Carpeta vinculada (biblioteca).** El usuario elige una carpeta. La app la recorre (hasta 4 niveles de subcarpetas) y lista todos los `.html` / `.htm`, ordenados de forma "natural" (como el Explorador de Windows: `2` antes que `10`). Ignora archivos ocultos/de sistema, enlaces simbólicos y las carpetas de recursos de páginas guardadas (`pagina_files`, `pagina_archivos`). Un `FileSystemWatcher` refresca la lista automáticamente cuando cambia algo en la carpeta.
2. **Importar.** Al arrastrar archivos/carpetas a la ventana, abrir con Ctrl+O o abrir un `.html` con la app ("Abrir con…"), el archivo **se copia** a la carpeta vinculada:
   - HTML suelto sin recursos → se copia a la raíz (si ya existe con el mismo contenido, se reutiliza; si no, se renombra `nombre (2).html`).
   - HTML con recursos (CSS, imágenes, scripts, fuentes referenciados por `src`, `href`, `srcset`, `url()`, `@import`…) → se crea una subcarpeta con el HTML y todos sus recursos relativos (máx. 2000 recursos, archivos de texto analizados hasta 20 MB).
   - Carpeta → se copia completa (límite 5000 archivos y 2 GB) y se abre su `index.html` o el primer HTML que encuentre.
3. **Lector seguro (sandbox).** Los documentos no se abren como `file://`, sino a través de un dominio virtual `https://htmlreader.example/doc/<ruta>`. La app intercepta todas las peticiones del navegador y:
   - Sirve sólo archivos **dentro** de la carpeta vinculada (bloquea `..\` y rutas fuera).
   - Añade una cabecera **Content-Security-Policy** que impide cargar nada de Internet.
   - **Bloquea** todas las peticiones `http/https/ws/wss` externas (403).
   - Al pulsar un enlace a Internet pregunta: *Abrir aquí*, *Abrir en el navegador* o *Cancelar*. `mailto:` y `tel:` piden confirmación; otros esquemas se rechazan.
   - Deniega todos los permisos (cámara, micro, ubicación…), desactiva DevTools, autocompletado y guardado de contraseñas, y arranca WebView2 con `--disable-background-networking`.
4. **Apariencia.** Tema Sistema / Claro / Oscuro (sigue el cambio de tema de Windows en vivo) y 10 colores de acento. El icono de la app se dibuja por código con el color de acento y se aplica a los accesos directos.
5. **Pantalla completa** en el lector, barra de progreso de carga, avisos tipo *toast* y página propia de "No se encuentra el archivo".

### Atajos de teclado

| Tecla | Acción |
|---|---|
| `Ctrl + O` | Añadir/abrir HTML desde un diálogo |
| `F5` | Refrescar la biblioteca |
| `F11` | Pantalla completa (en el lector) |
| `Esc` | Salir de pantalla completa / cerrar Ajustes |
| `Alt + ←` o botón "Atrás" del ratón | Volver atrás |

### Línea de comandos
- `HtmlReader.exe archivo1.html carpeta2 …` → importa y abre esos elementos al arrancar.
- `HtmlReader.exe --export-icon ruta.ico` → genera el icono (.ico multi-tamaño 16–256 px) y cierra.

### Colores de acento

| Clave | Nombre | Hex |
|---|---|---|
| Blue | Azul | `#1E88E5` |
| Indigo | Índigo | `#3949AB` |
| Purple | Morado | `#8E24AA` |
| Pink | Rosa | `#D81B60` |
| Red | Rojo | `#E53935` |
| Orange | Naranja | `#F4511E` |
| Amber | Ámbar | `#FFB300` |
| Green | Verde | `#43A047` |
| Teal (por defecto) | Turquesa | `#00897B` |
| Graphite | Grafito | `#546E7A` |

---

## 3. Arquitectura

```
App (arranque)
 ├─ SettingsStore ── settings.json  (tema, acento, carpeta vinculada)
 ├─ ThemeManager ─── paletas claro/oscuro + acento → recursos WPF dinámicos
 └─ MainWindow  (pila de pantallas + arrastrar/soltar + atajos + toasts)
     ├─ LibraryView / LibraryViewModel ── HtmlLibrary.Scan() + FileSystemWatcher
     ├─ ReaderView ── WebView2
     │    ├─ WebViewEnvironment (entorno WebView2 compartido)
     │    ├─ ReaderSandbox (intercepta navegación y peticiones)
     │    ├─ LocalContent (URL virtual ↔ ruta de disco)
     │    └─ MimeTypes
     ├─ SettingsView / SettingsViewModel
     └─ Components: PromptDialog, MessageState, AccentBar
 Data: HtmlImporter, HtmlLibrary, PathUtil, AppSettings, HtmlDocument…
 Native: NativeMethods (DWM modo oscuro/esquinas, StrCmpLogicalW, SHChangeNotify)
 Icons: IconRenderer (dibuja el icono), ShortcutIcons (actualiza .lnk)
```

| Espacio de nombres | Responsabilidad |
|---|---|
| `HtmlReader` | Arranque (`App`) y rutas de datos (`AppPaths`) |
| `HtmlReader.Data` | Modelo, ajustes, escaneo de biblioteca e importación |
| `HtmlReader.Ui` | Ventana principal, MVVM básico (`ObservableObject`, `RelayCommand`) |
| `HtmlReader.Ui.Library` | Pantalla de biblioteca |
| `HtmlReader.Ui.Reader` | Lector WebView2 y sandbox |
| `HtmlReader.Ui.Settings` | Pantalla de ajustes |
| `HtmlReader.Ui.Theme` | Tema claro/oscuro y acento |
| `HtmlReader.Ui.Components` | Diálogos y controles reutilizables |
| `HtmlReader.Ui.Icons` | Icono generado por código |
| `HtmlReader.Native` | Llamadas a la API de Windows (P/Invoke) |

### Límites internos (constantes)

| Constante | Valor | Dónde |
|---|---|---|
| Profundidad máxima de escaneo | 4 subcarpetas | `HtmlLibrary.MaxDepth` |
| Archivos máx. al copiar una carpeta | 5 000 | `HtmlImporter.MaxFolderFiles` |
| Tamaño máx. al copiar una carpeta | 2 GB | `HtmlImporter.MaxFolderBytes` |
| Recursos máx. por HTML | 2 000 | `HtmlImporter.MaxResources` |
| Tamaño máx. de archivo analizado | 20 MB | `HtmlImporter.MaxScannedFileBytes` |
| Comparación byte a byte (duplicados) | hasta 64 MB | `HtmlImporter.SameContent` |
| Duración del aviso (toast) | 3,5 s | `MainWindow` |
| Tamaño de ventana inicial / mínimo | 1100×760 / 520×380 | `mainwindow.xaml` |

---

## 4. Datos que guarda

| Versión | Carpeta de datos |
|---|---|
| Instalada (original) | `%LOCALAPPDATA%\HtmlReader\` |
| **Portable** (la de este paquete) | `HtmlReader-datos\` **junto al .exe** |

Contenido de esa carpeta:
- `settings.json` — ajustes, por ejemplo:
  ```json
  { "Theme": "System", "Accent": "Teal", "FolderPath": "D:\\Mis HTML" }
  ```
  Se guarda de forma atómica (escribe `.tmp` y lo renombra).
- `WebView2\` — perfil/caché del motor de navegador.
- `icons\` — iconos `.ico` generados por color de acento.

Los documentos HTML **no** se guardan aquí, sino en la carpeta vinculada que elija el usuario.

---

## 5. Versión portable (`HtmlReader.exe`)

### Qué es
Un **único archivo `.exe` (~64 MB)** que contiene el programa y el runtime completo de .NET 8 + WPF + WebView2 SDK. No requiere instalación ni .NET instalado. Se puede llevar en un USB o una carpeta de red.

### Cómo se ha construido
1. Se tomó `HtmlReader.dll`, `HtmlReader.deps.json` y `HtmlReader.runtimeconfig.json` del programa instalado.
2. El runtime se obtuvo de los paquetes oficiales de Microsoft en NuGet con **la misma versión exacta** que la instalación (`Microsoft.NETCore.App.Runtime.win-x64 8.0.33`, `Microsoft.WindowsDesktop.App.Runtime.win-x64 8.0.33`, `Microsoft.Web.WebView2 1.0.2903.40`). Se comprobó que los 243 archivos que declara `deps.json` estaban presentes y con el mismo tamaño que los instalados.
3. **Única modificación del programa:** en `AppPaths` se cambió la carpeta de datos (instrucciones IL del constructor estático, con Mono.Cecil):
   ```csharp
   // Original
   DataDir = Path.Combine(Environment.GetFolderPath(SpecialFolder.LocalApplicationData), "HtmlReader");
   // Portable
   DataDir = Path.Combine(Path.GetDirectoryName(Environment.ProcessPath), "HtmlReader-datos");
   ```
4. Se empaquetó todo con el empaquetador oficial de .NET (`Microsoft.NET.HostModel` → `Bundler`, el mismo que usa `dotnet publish -p:PublishSingleFile=true`) sobre `singlefilehost.exe` 8.0.33, con compresión y bibliotecas nativas incluidas, subsistema gráfico (sin consola) y el icono/información de versión del original.

### Cómo usarla
1. Copiar `HtmlReader.exe` a una carpeta **con permiso de escritura** (por ejemplo `D:\Portables\HTML Reader\`), porque creará ahí `HtmlReader-datos\`.
2. Doble clic. La primera vez preguntará qué carpeta usar como biblioteca.
3. Para usarla con "Abrir con…", elegir el `.exe` portable como aplicación.

### Detalles a tener en cuenta
- **Primer arranque algo más lento**: las DLL nativas de WPF y WebView2 se extraen una vez a `%TEMP%\.net\HtmlReader\…` (comportamiento estándar de .NET single-file). Los siguientes arranques reutilizan esa extracción.
- Los ajustes de la versión instalada **no se migran**; basta con volver a elegir la carpeta y el tema. Se puede copiar `%LOCALAPPDATA%\HtmlReader\settings.json` a `HtmlReader-datos\` si se quiere conservar.
- Sigue necesitando **WebView2 Runtime** en el equipo (presente en Windows 10/11 actualizados).
- El .exe **no está firmado digitalmente** (el original tampoco): Windows SmartScreen puede mostrar el aviso "Windows protegió su PC" → *Más información* → *Ejecutar de todas formas*.
- Puede convivir con la versión instalada; no comparten datos.

### Cómo reconstruirla uno mismo (con el SDK de .NET 8)
El proyecto descompilado no recompila directamente las vistas porque las pantallas están como BAML/XAML generado. La vía fiable es la usada aquí: reempaquetar los binarios. Si se dispone del proyecto original del autor:
```bash
dotnet publish -c Release -r win-x64 --self-contained true ^
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true ^
  -p:EnableCompressionInSingleFile=true
```

---

## 6. Código fuente descompilado

Orden: arranque → datos → interfaz → lector → componentes → vistas XAML.
Se han eliminado de los `.cs` los comentarios automáticos de ILSpy (`//IL_xxxx: Unknown result type…`) para mejorar la lectura. El archivo `<>z__ReadOnlySingleElementList` (clase auxiliar generada por el compilador) se omite.
**El código mostrado es el del programa original** (carpeta de datos en `%LOCALAPPDATA%`); el cambio de la versión portable se describe en el punto 5.


### 6.1 `HtmlReader.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk.WindowsDesktop">
  <PropertyGroup>
    <AssemblyName>HtmlReader</AssemblyName>
    <GenerateAssemblyInfo>False</GenerateAssemblyInfo>
    <OutputType>WinExe</OutputType>
    <UseWPF>True</UseWPF>
    <TargetFramework>netcoreapp8.0</TargetFramework>
    <PlatformTarget>x64</PlatformTarget>
  </PropertyGroup>
  <PropertyGroup>
    <LangVersion>12.0</LangVersion>
    <AllowUnsafeBlocks>True</AllowUnsafeBlocks>
  </PropertyGroup>
  <PropertyGroup>
    <ApplicationIcon>app.ico</ApplicationIcon>
    <ApplicationManifest>app.manifest</ApplicationManifest>
    <RootNamespace />
  </PropertyGroup>
  <ItemGroup>
    <None Remove="ui/library/libraryview.baml" />
    <None Remove="ui/components/messagestate.baml" />
    <None Remove="ui/components/promptdialog.baml" />
    <None Remove="ui/theme/styles.baml" />
    <None Remove="ui/components/accentbar.baml" />
    <None Remove="ui/settings/settingsview.baml" />
    <None Remove="ui/mainwindow.baml" />
    <None Remove="ui/reader/readerview.baml" />
    <None Remove="app.baml" />
    <EmbeddedResource Include="ui/library/libraryview.baml" LogicalName="ui/library/libraryview.baml" />
    <EmbeddedResource Include="ui/components/messagestate.baml" LogicalName="ui/components/messagestate.baml" />
    <EmbeddedResource Include="ui/components/promptdialog.baml" LogicalName="ui/components/promptdialog.baml" />
    <EmbeddedResource Include="ui/theme/styles.baml" LogicalName="ui/theme/styles.baml" />
    <EmbeddedResource Include="ui/components/accentbar.baml" LogicalName="ui/components/accentbar.baml" />
    <EmbeddedResource Include="ui/settings/settingsview.baml" LogicalName="ui/settings/settingsview.baml" />
    <EmbeddedResource Include="ui/mainwindow.baml" LogicalName="ui/mainwindow.baml" />
    <EmbeddedResource Include="ui/reader/readerview.baml" LogicalName="ui/reader/readerview.baml" />
    <EmbeddedResource Include="app.baml" LogicalName="app.baml" />
  </ItemGroup>
  <ItemGroup>
    <Reference Include="PresentationCore" />
    <Reference Include="Microsoft.Win32.SystemEvents" />
    <Reference Include="Microsoft.Web.WebView2.Core" />
    <Reference Include="Microsoft.Web.WebView2.Wpf" />
  </ItemGroup>
</Project>
```

### 6.2 `Properties/AssemblyInfo.cs`

```csharp
using System.Diagnostics;
using System.Reflection;
using System.Runtime.CompilerServices;
using System.Runtime.Versioning;
using System.Windows.Resources;

[assembly: AssemblyAssociatedContentFile("webview2loader.dll")]
[assembly: AssemblyCompany("HtmlReader")]
[assembly: AssemblyConfiguration("Release")]
[assembly: AssemblyFileVersion("1.0.0.0")]
[assembly: AssemblyInformationalVersion("1.0.0")]
[assembly: AssemblyProduct("HTML Reader")]
[assembly: AssemblyTitle("HTML Reader")]
[assembly: TargetPlatform("Windows7.0")]
[assembly: SupportedOSPlatform("Windows7.0")]
[assembly: AssemblyVersion("1.0.0.0")]
[module: RefSafetyRules(11)]
```

### 6.3 `HtmlReader/App.cs`

```csharp
using System;
using System.CodeDom.Compiler;
using System.Diagnostics;
using System.Windows;
using HtmlReader.Data;
using HtmlReader.Ui;
using HtmlReader.Ui.Icons;
using HtmlReader.Ui.Theme;

namespace HtmlReader;

public class App : Application
{
    private bool _contentLoaded;

    public static SettingsStore Settings { get; private set; }

    protected override void OnStartup(StartupEventArgs e)
    {
        ((Application)this).OnStartup(e);
        string[] args = e.Args;
        if (args != null && args.Length == 2 && args[0] == "--export-icon")
        {
            string path = args[1];
            IconRenderer.WriteIco(path, new AppSettings().Accent);
            ((Application)this).Shutdown();
        }
        else
        {
            Settings = new SettingsStore(AppPaths.SettingsFile);
            ThemeManager.Initialize(Settings);
            ((Window)new MainWindow(e.Args)).Show();
        }
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    public void InitializeComponent()
    {
        if (!_contentLoaded)
        {
            _contentLoaded = true;
            Uri uri = new Uri("/HtmlReader;component/app.xaml", UriKind.Relative);
            Application.LoadComponent((object)this, uri);
        }
    }

    [STAThread]
    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    public static void Main()
    {
        App app = new App();
        app.InitializeComponent();
        ((Application)app).Run();
    }
}
```

### 6.4 `app.xaml`

```xml
<Application x:Class="HtmlReader.App" xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" ShutdownMode="OnMainWindowClose" xmlns:htmlreader="clr-namespace:HtmlReader;assembly=HtmlReader">
  <Application.Resources>
    <ResourceDictionary>
      <ResourceDictionary.MergedDictionaries>
        <ResourceDictionary Source="Ui/Theme/Styles.xaml" />
      </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
  </Application.Resources>
</Application>
```

### 6.5 `HtmlReader/AppPaths.cs`

```csharp
using System;
using System.IO;

namespace HtmlReader;

internal static class AppPaths
{
    public static readonly string DataDir = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData), "HtmlReader");

    public static string SettingsFile => Path.Combine(DataDir, "settings.json");

    public static string WebViewData => Path.Combine(DataDir, "WebView2");

    public static string IconsDir => Path.Combine(DataDir, "icons");
}
```

### 6.6 `HtmlReader.Data/AppSettings.cs`

```csharp
namespace HtmlReader.Data;

public sealed record AppSettings(ThemeMode Theme = ThemeMode.System, AccentColor Accent = AccentColor.Teal, string? FolderPath = null);
```

### 6.7 `HtmlReader.Data/ThemeMode.cs`

```csharp
namespace HtmlReader.Data;

public enum ThemeMode
{
    System,
    Light,
    Dark
}
```

### 6.8 `HtmlReader.Data/AccentColor.cs`

```csharp
namespace HtmlReader.Data;

public enum AccentColor
{
    Blue,
    Indigo,
    Purple,
    Pink,
    Red,
    Orange,
    Amber,
    Green,
    Teal,
    Graphite
}
```

### 6.9 `HtmlReader.Data/SettingsExtensions.cs`

```csharp
using System;

namespace HtmlReader.Data;

public static class SettingsExtensions
{
    public static uint Rgb(this AccentColor accent)
    {
        return accent switch
        {
            AccentColor.Blue => 2001125u, 
            AccentColor.Indigo => 3754411u, 
            AccentColor.Purple => 9315498u, 
            AccentColor.Pink => 14162784u, 
            AccentColor.Red => 15022389u, 
            AccentColor.Orange => 16011550u, 
            AccentColor.Amber => 16757504u, 
            AccentColor.Green => 4431943u, 
            AccentColor.Teal => 35195u, 
            AccentColor.Graphite => 5533306u, 
            _ => throw new ArgumentOutOfRangeException("accent"), 
        };
    }

    public static string Label(this AccentColor accent)
    {
        return accent switch
        {
            AccentColor.Blue => "Azul", 
            AccentColor.Indigo => "Índigo", 
            AccentColor.Purple => "Morado", 
            AccentColor.Pink => "Rosa", 
            AccentColor.Red => "Rojo", 
            AccentColor.Orange => "Naranja", 
            AccentColor.Amber => "Ámbar", 
            AccentColor.Green => "Verde", 
            AccentColor.Teal => "Turquesa", 
            AccentColor.Graphite => "Grafito", 
            _ => accent.ToString(), 
        };
    }

    public static string Label(this ThemeMode mode)
    {
        return mode switch
        {
            ThemeMode.Light => "Claro", 
            ThemeMode.Dark => "Oscuro", 
            _ => "Sistema", 
        };
    }
}
```

### 6.10 `HtmlReader.Data/SettingsStore.cs`

```csharp
using System;
using System.IO;
using System.Text.Json;
using System.Text.Json.Serialization;

namespace HtmlReader.Data;

public sealed class SettingsStore
{
    private static readonly JsonSerializerOptions Json = new JsonSerializerOptions
    {
        WriteIndented = true,
        Converters = { (JsonConverter)new JsonStringEnumConverter() }
    };

    private readonly string path;

    public AppSettings Current { get; private set; }

    public event Action<AppSettings>? Changed;

    public SettingsStore(string path)
    {
        this.path = path;
        Current = Load(path);
    }

    public void Update(Func<AppSettings, AppSettings> change)
    {
        AppSettings appSettings = change(Current);
        if (!(appSettings == Current))
        {
            Current = appSettings;
            Save();
            this.Changed?.Invoke(appSettings);
        }
    }

    private static AppSettings Load(string path)
    {
        try
        {
            if (File.Exists(path))
            {
                return JsonSerializer.Deserialize<AppSettings>(File.ReadAllText(path), Json) ?? new AppSettings();
            }
        }
        catch (Exception ex) when (((ex is IOException || ex is UnauthorizedAccessException || ex is JsonException) ? 1 : 0) != 0)
        {
        }
        return new AppSettings();
    }

    private void Save()
    {
        try
        {
            Directory.CreateDirectory(Path.GetDirectoryName(path));
            string sourceFileName = path + ".tmp";
            File.WriteAllText(sourceFileName, JsonSerializer.Serialize(Current, Json));
            File.Move(sourceFileName, path, overwrite: true);
        }
        catch (Exception ex) when (((ex is IOException || ex is UnauthorizedAccessException) ? 1 : 0) != 0)
        {
        }
    }
}
```

### 6.11 `HtmlReader.Data/HtmlDocument.cs`

```csharp
using System;
using System.IO;

namespace HtmlReader.Data;

public sealed record HtmlDocument(string RelativePath, string Name, string Folder, DateTime LastModified, long Size)
{
    public string Title => Path.GetFileNameWithoutExtension(Name);
}
```

### 6.12 `HtmlReader.Data/ImportResult.cs`

```csharp
using System.Collections.Generic;

namespace HtmlReader.Data;

public sealed record ImportResult(IReadOnlyList<string> ToOpen, int Copied, int AlreadyInFolder, int Ignored);
```

### 6.13 `HtmlReader.Data/ImportTooLargeException.cs`

```csharp
using System;

namespace HtmlReader.Data;

public sealed class ImportTooLargeException : Exception
{
    public ImportTooLargeException()
        : base("La carpeta es demasiado grande para copiarla.")
    {
    }
}
```

### 6.14 `HtmlReader.Data/PathUtil.cs`

```csharp
using System;
using System.IO;

namespace HtmlReader.Data;

internal static class PathUtil
{
    public static bool IsInside(string path, string folder)
    {
        string text = Path.GetFullPath(folder);
        if (!text.EndsWith(Path.DirectorySeparatorChar))
        {
            text += Path.DirectorySeparatorChar;
        }
        return Path.GetFullPath(path).StartsWith(text, StringComparison.OrdinalIgnoreCase);
    }

    public static bool IsSameOrInside(string path, string folder)
    {
        if (!IsInside(path, folder))
        {
            return string.Equals(Path.TrimEndingDirectorySeparator(Path.GetFullPath(path)), Path.TrimEndingDirectorySeparator(Path.GetFullPath(folder)), StringComparison.OrdinalIgnoreCase);
        }
        return true;
    }

    public static string RelativeTo(string root, string path)
    {
        return Path.GetRelativePath(root, path).Replace(Path.DirectorySeparatorChar, '/');
    }
}
```

### 6.15 `HtmlReader.Data/HtmlLibrary.cs`

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using HtmlReader.Native;

namespace HtmlReader.Data;

public static class HtmlLibrary
{
    private const int MaxDepth = 4;

    private static readonly string[] ResourceFolderSuffixes = new string[2] { "_files", "_archivos" };

    public static bool IsHtml(string path)
    {
        string text = Path.GetExtension(path).ToLowerInvariant();
        if (text == ".html" || text == ".htm")
        {
            return true;
        }
        return false;
    }

    public static List<HtmlDocument> Scan(string root)
    {
        List<HtmlDocument> list = new List<HtmlDocument>();
        Walk(new DirectoryInfo(root), "", 0, list);
        list.Sort(delegate(HtmlDocument a, HtmlDocument b)
        {
            int num = ((a.Folder.Length != 0) ? 1 : 0).CompareTo((b.Folder.Length != 0) ? 1 : 0);
            if (num != 0)
            {
                return num;
            }
            int num2 = NativeMethods.StrCmpLogicalW(a.Folder, b.Folder);
            return (num2 == 0) ? NativeMethods.StrCmpLogicalW(a.Name, b.Name) : num2;
        });
        return list;
    }

    private static void Walk(DirectoryInfo dir, string relative, int depth, List<HtmlDocument> output)
    {
        List<FileSystemInfo> list;
        try
        {
            list = dir.EnumerateFileSystemInfos().ToList();
        }
        catch (Exception ex) when (((ex is IOException || ex is UnauthorizedAccessException) ? 1 : 0) != 0)
        {
            return;
        }
        HashSet<string> pageNames = (from f in list.OfType<FileInfo>()
            where IsHtml(f.Name)
            select Path.GetFileNameWithoutExtension(f.Name)).ToHashSet<string>(StringComparer.OrdinalIgnoreCase);
        foreach (FileSystemInfo item in list)
        {
            if (item.Name.StartsWith('.') || (item.Attributes & (FileAttributes.Hidden | FileAttributes.System)) != FileAttributes.None)
            {
                continue;
            }
            string text = ((relative.Length == 0) ? item.Name : (relative + "/" + item.Name));
            if (item is DirectoryInfo directoryInfo)
            {
                if (depth < 4 && !directoryInfo.Attributes.HasFlag(FileAttributes.ReparsePoint) && !IsResourceFolder(directoryInfo.Name, pageNames))
                {
                    Walk(directoryInfo, text, depth + 1, output);
                }
            }
            else if (item is FileInfo fileInfo && IsHtml(fileInfo.Name))
            {
                output.Add(new HtmlDocument(text, fileInfo.Name, relative, fileInfo.LastWriteTime, fileInfo.Length));
            }
        }
    }

    private static bool IsResourceFolder(string name, HashSet<string> pageNames)
    {
        return ResourceFolderSuffixes.Any(delegate(string suffix)
        {
            if (name.EndsWith(suffix, StringComparison.OrdinalIgnoreCase))
            {
                HashSet<string> hashSet = pageNames;
                string text = name;
                int length = suffix.Length;
                return hashSet.Contains(text.Substring(0, text.Length - length));
            }
            return false;
        });
    }

    internal static IEnumerable<string> ResourceFoldersOf(string htmlPath)
    {
        string dir = Path.GetDirectoryName(htmlPath);
        string stem = Path.GetFileNameWithoutExtension(htmlPath);
        return ResourceFolderSuffixes.Select((string suffix) => Path.Combine(dir, stem + suffix)).Where(Directory.Exists);
    }
}
```

### 6.16 `HtmlReader.Data/HtmlImporter.cs`

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Net;
using System.Text.RegularExpressions;

namespace HtmlReader.Data;

public static class HtmlImporter
{
    private const int MaxFolderFiles = 5000;

    private const long MaxFolderBytes = 2147483648L;

    private const int MaxResources = 2000;

    private const long MaxScannedFileBytes = 20971520L;

    private static readonly Regex AttributeRefs = new Regex("\\b(?:src|href|poster|data|srcset)\\s*=\\s*(?:\"([^\"]*)\"|'([^']*)'|([^\\s\"'>]+))", RegexOptions.IgnoreCase | RegexOptions.Compiled);

    private static readonly Regex CssRefs = new Regex("url\\(\\s*(?:\"([^\"]*)\"|'([^']*)'|([^)\\s]*))\\s*\\)|@import\\s+(?:\"([^\"]*)\"|'([^']*)')", RegexOptions.IgnoreCase | RegexOptions.Compiled);

    private static readonly Regex HasScheme = new Regex("^[a-z][a-z0-9+.\\-]*:", RegexOptions.IgnoreCase | RegexOptions.Compiled);

    public static ImportResult Import(IEnumerable<string> paths, string root)
    {
        List<string> list = new List<string>();
        int num = 0;
        int num2 = 0;
        int num3 = 0;
        foreach (string path in paths)
        {
            string fullPath = Path.GetFullPath(path);
            if (Directory.Exists(fullPath))
            {
                string text = FindEntry(fullPath);
                if (text == null)
                {
                    num3++;
                    continue;
                }
                if (PathUtil.IsSameOrInside(fullPath, root))
                {
                    list.Add(PathUtil.RelativeTo(root, text));
                    num2++;
                    continue;
                }
                if (PathUtil.IsInside(root, fullPath))
                {
                    num3++;
                    continue;
                }
                string fileName = Path.GetFileName(Path.TrimEndingDirectorySeparator(fullPath));
                string text2 = UniqueDirectory(root, (fileName.Length == 0) ? "Carpeta" : fileName);
                CopyDirectory(fullPath, text2);
                list.Add(PathUtil.RelativeTo(root, Path.Combine(text2, Path.GetRelativePath(fullPath, text))));
                num++;
            }
            else if (File.Exists(fullPath) && HtmlLibrary.IsHtml(fullPath))
            {
                if (PathUtil.IsInside(fullPath, root))
                {
                    list.Add(PathUtil.RelativeTo(root, fullPath));
                    num2++;
                    continue;
                }
                list.Add(PathUtil.RelativeTo(root, ImportFile(fullPath, root, out var reused)));
                if (reused)
                {
                    num2++;
                }
                else
                {
                    num++;
                }
            }
            else
            {
                num3++;
            }
        }
        return new ImportResult(list, num, num2, num3);
    }

    private static string ImportFile(string source, string root, out bool reused)
    {
        string directoryName = Path.GetDirectoryName(source);
        string fileName = Path.GetFileName(source);
        List<string> list = FindResources(source);
        if (list.Count == 0)
        {
            string text = Path.Combine(root, fileName);
            if (File.Exists(text) && SameContent(source, text))
            {
                reused = true;
                return text;
            }
            string text2 = UniqueFile(root, fileName);
            File.Copy(source, text2);
            reused = false;
            return text2;
        }
        string fileNameWithoutExtension = Path.GetFileNameWithoutExtension(source);
        string text3 = Path.Combine(root, fileNameWithoutExtension, fileName);
        if (File.Exists(text3) && SameContent(source, text3))
        {
            reused = true;
            return text3;
        }
        string text4 = UniqueDirectory(root, fileNameWithoutExtension);
        Directory.CreateDirectory(text4);
        string text5 = Path.Combine(text4, fileName);
        File.Copy(source, text5);
        foreach (string item in list)
        {
            string text6 = Path.Combine(text4, Path.GetRelativePath(directoryName, item));
            Directory.CreateDirectory(Path.GetDirectoryName(text6));
            File.Copy(item, text6, overwrite: true);
        }
        reused = false;
        return text5;
    }

    private static List<string> FindResources(string htmlPath)
    {
        string directoryName = Path.GetDirectoryName(htmlPath);
        HashSet<string> hashSet = new HashSet<string>(StringComparer.OrdinalIgnoreCase);
        Queue<string> queue = new Queue<string>();
        queue.Enqueue(htmlPath);
        foreach (string item in HtmlLibrary.ResourceFoldersOf(htmlPath))
        {
            foreach (string item2 in Directory.EnumerateFiles(item, "*", new EnumerationOptions
            {
                RecurseSubdirectories = true,
                IgnoreInaccessible = true
            }))
            {
                if (hashSet.Count >= 2000)
                {
                    break;
                }
                hashSet.Add(item2);
            }
        }
        while (queue.Count > 0 && hashSet.Count < 2000)
        {
            string text = queue.Dequeue();
            string text2;
            try
            {
                if (new FileInfo(text).Length > 20971520)
                {
                    continue;
                }
                text2 = File.ReadAllText(text);
                goto IL_0109;
            }
            catch (Exception ex) when (((ex is IOException || ex is UnauthorizedAccessException) ? 1 : 0) != 0)
            {
            }
            continue;
            IL_0109:
            bool isCss = Path.GetExtension(text).Equals(".css", StringComparison.OrdinalIgnoreCase);
            foreach (string item3 in References(text2, isCss))
            {
                string text3 = Resolve(Path.GetDirectoryName(text), item3);
                if (text3 != null && PathUtil.IsInside(text3, directoryName) && !text3.Equals(htmlPath, StringComparison.OrdinalIgnoreCase) && File.Exists(text3) && hashSet.Add(text3) && (HtmlLibrary.IsHtml(text3) || Path.GetExtension(text3).Equals(".css", StringComparison.OrdinalIgnoreCase)))
                {
                    queue.Enqueue(text3);
                }
            }
        }
        return hashSet.ToList();
    }

    private static IEnumerable<string> References(string text, bool isCss)
    {
        if (!isCss)
        {
            foreach (Match item in AttributeRefs.Matches(text))
            {
                string text2 = FirstGroup(item);
                if (!item.Value.StartsWith("srcset", StringComparison.OrdinalIgnoreCase))
                {
                    yield return text2;
                    continue;
                }
                string[] array = text2.Split(',', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
                foreach (string text3 in array)
                {
                    yield return text3.Split(' ', 2)[0];
                }
            }
        }
        foreach (Match item2 in CssRefs.Matches(text))
        {
            yield return FirstGroup(item2);
        }
    }

    private static string FirstGroup(Match match)
    {
        for (int i = 1; i < match.Groups.Count; i++)
        {
            if (match.Groups[i].Success)
            {
                return match.Groups[i].Value;
            }
        }
        return "";
    }

    private static string? Resolve(string dir, string reference)
    {
        reference = WebUtility.HtmlDecode(reference).Trim();
        bool flag = reference.Length == 0;
        if (!flag)
        {
            bool flag2;
            switch (reference[0])
            {
            case '#':
            case '/':
            case '?':
            case '\\':
                flag2 = true;
                break;
            default:
                flag2 = false;
                break;
            }
            flag = flag2;
        }
        if (flag || HasScheme.IsMatch(reference))
        {
            return null;
        }
        int num = reference.IndexOfAny(new char[2] { '?', '#' });
        if (num >= 0)
        {
            reference = reference.Substring(0, num);
        }
        try
        {
            return Path.GetFullPath(Path.Combine(dir, Uri.UnescapeDataString(reference).Replace('/', Path.DirectorySeparatorChar)));
        }
        catch (Exception ex) when (((ex is ArgumentException || ex is NotSupportedException || ex is PathTooLongException) ? 1 : 0) != 0)
        {
            return null;
        }
    }

    private static string? FindEntry(string dir)
    {
        string[] array = new string[2] { "index.html", "index.htm" };
        foreach (string path in array)
        {
            string text = Path.Combine(dir, path);
            if (File.Exists(text))
            {
                return text;
            }
        }
        HtmlDocument htmlDocument = HtmlLibrary.Scan(dir).FirstOrDefault();
        if ((object)htmlDocument != null)
        {
            return Path.Combine(dir, htmlDocument.RelativePath.Replace('/', Path.DirectorySeparatorChar));
        }
        return null;
    }

    private static void CopyDirectory(string source, string target)
    {
        EnumerationOptions enumerationOptions = new EnumerationOptions
        {
            RecurseSubdirectories = true,
            IgnoreInaccessible = true,
            AttributesToSkip = (FileAttributes.System | FileAttributes.ReparsePoint)
        };
        List<FileInfo> list = new DirectoryInfo(source).EnumerateFiles("*", enumerationOptions).ToList();
        if (list.Count > 5000 || list.Sum((FileInfo f) => f.Length) > 2147483648u)
        {
            throw new ImportTooLargeException();
        }
        Directory.CreateDirectory(target);
        foreach (FileInfo item in list)
        {
            string text = Path.Combine(target, Path.GetRelativePath(source, item.FullName));
            Directory.CreateDirectory(Path.GetDirectoryName(text));
            item.CopyTo(text);
        }
    }

    private static string UniqueFile(string dir, string fileName)
    {
        string fileNameWithoutExtension = Path.GetFileNameWithoutExtension(fileName);
        string extension = Path.GetExtension(fileName);
        string text = Path.Combine(dir, fileName);
        int num = 2;
        while (File.Exists(text) || Directory.Exists(text))
        {
            text = Path.Combine(dir, $"{fileNameWithoutExtension} ({num}){extension}");
            num++;
        }
        return text;
    }

    private static string UniqueDirectory(string dir, string name)
    {
        string text = Path.Combine(dir, name);
        int num = 2;
        while (File.Exists(text) || Directory.Exists(text))
        {
            text = Path.Combine(dir, $"{name} ({num})");
            num++;
        }
        return text;
    }

    private static bool SameContent(string a, string b)
    {
        FileInfo fileInfo = new FileInfo(a);
        FileInfo fileInfo2 = new FileInfo(b);
        if (fileInfo.Length != fileInfo2.Length)
        {
            return false;
        }
        if (fileInfo.Length > 67108864)
        {
            return false;
        }
        return File.ReadAllBytes(a).AsSpan().SequenceEqual(File.ReadAllBytes(b));
    }
}
```

### 6.17 `HtmlReader.Native/NativeMethods.cs`

```csharp
using System;
using System.Runtime.InteropServices;

namespace HtmlReader.Native;

internal static class NativeMethods
{
    private struct POINT
    {
        public int X;

        public int Y;

        public POINT(int x, int y)
        {
            X = x;
            Y = y;
        }
    }

    private struct RECT
    {
        public int Left;

        public int Top;

        public int Right;

        public int Bottom;
    }

    private struct MINMAXINFO
    {
        public POINT Reserved;

        public POINT MaxSize;

        public POINT MaxPosition;

        public POINT MinTrackSize;

        public POINT MaxTrackSize;
    }

    private struct MONITORINFO
    {
        public int Size;

        public RECT Monitor;

        public RECT Work;

        public uint Flags;
    }

    public const int WM_GETMINMAXINFO = 36;

    private const int DWMWA_USE_IMMERSIVE_DARK_MODE = 20;

    private const int DWMWA_WINDOW_CORNER_PREFERENCE = 33;

    private const int DWMWCP_ROUND = 2;

    private const uint MONITOR_DEFAULTTONEAREST = 2u;

    private const int SHCNE_ASSOCCHANGED = 134217728;

    [DllImport("shlwapi.dll", CharSet = CharSet.Unicode)]
    public static extern int StrCmpLogicalW(string a, string b);

    public static void StyleFrame(nint hwnd, bool dark)
    {
        int value = (dark ? 1 : 0);
        DwmSetWindowAttribute(hwnd, 20, ref value, 4);
        int value2 = 2;
        DwmSetWindowAttribute(hwnd, 33, ref value2, 4);
    }

    public static void NotifyIconsChanged()
    {
        SHChangeNotify(134217728, 0u, IntPtr.Zero, IntPtr.Zero);
    }

    public static void FitMaximized(nint hwnd, nint minMaxInfo, bool coverMonitor)
    {
        nint num = MonitorFromWindow(hwnd, 2u);
        MONITORINFO info = new MONITORINFO
        {
            Size = Marshal.SizeOf<MONITORINFO>()
        };
        if (num != IntPtr.Zero && GetMonitorInfo(num, ref info))
        {
            RECT rECT = (coverMonitor ? info.Monitor : info.Work);
            MINMAXINFO structure = Marshal.PtrToStructure<MINMAXINFO>(minMaxInfo);
            structure.MaxPosition = new POINT(rECT.Left - info.Monitor.Left, rECT.Top - info.Monitor.Top);
            structure.MaxSize = new POINT(rECT.Right - rECT.Left, rECT.Bottom - rECT.Top);
            structure.MaxTrackSize = new POINT(Math.Max(structure.MaxTrackSize.X, structure.MaxSize.X), Math.Max(structure.MaxTrackSize.Y, structure.MaxSize.Y));
            Marshal.StructureToPtr(structure, minMaxInfo, fDeleteOld: false);
        }
    }

    [DllImport("dwmapi.dll")]
    private static extern int DwmSetWindowAttribute(nint hwnd, int attribute, ref int value, int size);

    [DllImport("shell32.dll")]
    private static extern void SHChangeNotify(int eventId, uint flags, nint item1, nint item2);

    [DllImport("user32.dll")]
    private static extern nint MonitorFromWindow(nint hwnd, uint flags);

    [DllImport("user32.dll")]
    private static extern bool GetMonitorInfo(nint monitor, ref MONITORINFO info);
}
```

### 6.18 `HtmlReader.Ui.Theme/ThemeManager.cs`

```csharp
using System;
using System.Windows;
using System.Windows.Media;
using System.Windows.Threading;
using HtmlReader.Data;
using Microsoft.Win32;

namespace HtmlReader.Ui.Theme;

public static class ThemeManager
{
    private sealed record Palette(uint Background, uint Surface, uint SurfaceVariant, uint OnSurface, uint OnSurfaceVariant, uint Outline, uint Banner, uint OnBanner);

    private static readonly Palette Light = new Palette(16185337u, 16777215u, 15527923u, 1777444u, 6121074u, 14212579u, 16774102u, 5980928u);

    private static readonly Palette Dark = new Palette(987670u, 1580066u, 2304305u, 15133423u, 10200497u, 3225668u, 3813408u, 15915161u);

    public static bool IsDark { get; private set; }

    public static AccentColor Accent { get; private set; }

    public static event Action? Applied;

    public static void Initialize(SettingsStore settings)
    {
        Apply(settings.Current);
        settings.Changed += Apply;
        SystemEvents.UserPreferenceChanged += (UserPreferenceChangedEventHandler)delegate(object _, UserPreferenceChangedEventArgs e)
        {
            if ((int)e.Category == 4 && settings.Current.Theme == ThemeMode.System)
            {
                Application current = Application.Current;
                if (current != null)
                {
                    ((DispatcherObject)current).Dispatcher.InvokeAsync((Action)delegate
                    {
                        Apply(settings.Current);
                    });
                }
            }
        };
    }

    private static void Apply(AppSettings settings)
    {
        IsDark = settings.Theme switch
        {
            ThemeMode.Light => false, 
            ThemeMode.Dark => true, 
            _ => SystemUsesDarkTheme(), 
        };
        Accent = settings.Accent;
        Palette palette = (IsDark ? Dark : Light);
        Color color = FromRgb(palette.OnSurface);
        Color val = FromRgb(settings.Accent.Rgb());
        if (IsDark)
        {
            val = Lerp(val, Colors.White, 0.15);
        }
        Color color2 = (IsLight(val) ? FromRgb(1316636u) : Colors.White);
        Color color3 = ((!IsDark && IsLight(val)) ? Lerp(val, Colors.Black, 0.35) : val);
        ResourceDictionary resources = Application.Current.Resources;
        resources[(object)"BackgroundBrush"] = Brush(FromRgb(palette.Background));
        resources[(object)"SurfaceBrush"] = Brush(FromRgb(palette.Surface));
        resources[(object)"SurfaceVariantBrush"] = Brush(FromRgb(palette.SurfaceVariant));
        resources[(object)"OnSurfaceBrush"] = Brush(color);
        resources[(object)"OnSurfaceVariantBrush"] = Brush(FromRgb(palette.OnSurfaceVariant));
        resources[(object)"OutlineBrush"] = Brush(FromRgb(palette.Outline));
        resources[(object)"HoverBrush"] = Brush(WithAlpha(color, 15));
        resources[(object)"SelectedBrush"] = Brush(WithAlpha(color, 23));
        resources[(object)"ScrollThumbBrush"] = Brush(WithAlpha(color, 80));
        resources[(object)"BannerBrush"] = Brush(FromRgb(palette.Banner));
        resources[(object)"OnBannerBrush"] = Brush(FromRgb(palette.OnBanner));
        resources[(object)"AccentBrush"] = Brush(val);
        resources[(object)"AccentTextBrush"] = Brush(color3);
        resources[(object)"OnAccentBrush"] = Brush(color2);
        resources[(object)"OnAccentHoverBrush"] = Brush(WithAlpha(color2, 36));
        resources[(object)"OnAccentPressedBrush"] = Brush(WithAlpha(color2, 58));
        resources[(object)"AccentContainerBrush"] = Brush(WithAlpha(val, (byte)(IsDark ? 51 : 34)));
        ThemeManager.Applied?.Invoke();
    }

    private static bool SystemUsesDarkTheme()
    {
        using RegistryKey registryKey = Registry.CurrentUser.OpenSubKey("Software\\Microsoft\\Windows\\CurrentVersion\\Themes\\Personalize");
        return registryKey?.GetValue("AppsUseLightTheme") is int num && num == 0;
    }

    public static bool IsLight(Color color)
    {
        return 0.2126 * Linear(((Color)(ref color)).R) + 0.7152 * Linear(((Color)(ref color)).G) + 0.0722 * Linear(((Color)(ref color)).B) > 0.4;
        static double Linear(byte channel)
        {
            double num = (double)(int)channel / 255.0;
            if (!(num <= 0.03928))
            {
                return Math.Pow((num + 0.055) / 1.055, 2.4);
            }
            return num / 12.92;
        }
    }

    public static Color FromRgb(uint rgb)
    {
        return Color.FromRgb((byte)(rgb >> 16), (byte)(rgb >> 8), (byte)rgb);
    }

    public static Color Lerp(Color from, Color to, double amount)
    {
        return Color.FromRgb((byte)Math.Round((double)(int)((Color)(ref from)).R + (double)(((Color)(ref to)).R - ((Color)(ref from)).R) * amount), (byte)Math.Round((double)(int)((Color)(ref from)).G + (double)(((Color)(ref to)).G - ((Color)(ref from)).G) * amount), (byte)Math.Round((double)(int)((Color)(ref from)).B + (double)(((Color)(ref to)).B - ((Color)(ref from)).B) * amount));
    }

    private static Color WithAlpha(Color color, byte alpha)
    {
        return Color.FromArgb(alpha, ((Color)(ref color)).R, ((Color)(ref color)).G, ((Color)(ref color)).B);
    }

    private static SolidColorBrush Brush(Color color)
    {
        SolidColorBrush val = new SolidColorBrush(color);
        ((Freezable)val).Freeze();
        return val;
    }
}
```

### 6.19 `ui/theme/styles.xaml`

```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" xmlns:ui="clr-namespace:HtmlReader.Ui">
  <FontFamily x:Key="UiFont">Segoe UI Variable Text, Segoe UI</FontFamily>
  <FontFamily x:Key="IconFont">Segoe Fluent Icons, Segoe MDL2 Assets</FontFamily>
  <BooleanToVisibilityConverter x:Key="BoolToVisibility" />
  <ui:EmptyToCollapsedConverter x:Key="EmptyToCollapsed" />
  <Style x:Key="FocusRing">
    <Setter Property="Control.Template">
      <Setter.Value>
        <ControlTemplate>
          <Rectangle Margin="-2" RadiusX="7" RadiusY="7" Stroke="{DynamicResource AccentTextBrush}" StrokeThickness="2" />
        </ControlTemplate>
      </Setter.Value>
    </Setter>
  </Style>
  <Style x:Key="BarFocusRing">
    <Setter Property="Control.Template">
      <Setter.Value>
        <ControlTemplate>
          <Rectangle Margin="2" Stroke="{DynamicResource OnAccentBrush}" StrokeThickness="2" />
        </ControlTemplate>
      </Setter.Value>
    </Setter>
  </Style>
  <Style x:Key="BarButton" TargetType="{x:Type Button}">
    <Setter Property="Width" Value="40" />
    <Setter Property="Height" Value="40" />
    <Setter Property="Foreground" Value="{DynamicResource OnAccentBrush}" />
    <Setter Property="FontFamily" Value="{StaticResource IconFont}" />
    <Setter Property="FontSize" Value="15" />
    <Setter Property="FrameworkElement.FocusVisualStyle" Value="{StaticResource BarFocusRing}" />
    <Setter Property="WindowChrome.IsHitTestVisibleInChrome" Value="True" />
    <Setter Property="Template">
      <Setter.Value>
        <ControlTemplate TargetType="{x:Type Button}">
          <Border Name="Bg" Background="#00FFFFFF">
            <ContentPresenter HorizontalAlignment="Center" VerticalAlignment="Center" />
          </Border>
          <ControlTemplate.Triggers>
            <Trigger Property="UIElement.IsMouseOver" Value="True">
              <Setter TargetName="Bg" Value="{DynamicResource OnAccentHoverBrush}" Property="Border.Background" />
            </Trigger>
            <Trigger Property="IsPressed" Value="True">
              <Setter TargetName="Bg" Value="{DynamicResource OnAccentPressedBrush}" Property="Border.Background" />
            </Trigger>
            <Trigger Property="IsEnabled" Value="False">
              <Setter Property="UIElement.Opacity" Value="0.4" />
            </Trigger>
          </ControlTemplate.Triggers>
        </ControlTemplate>
      </Setter.Value>
    </Setter>
  </Style>
  <Style x:Key="CaptionButton" TargetType="{x:Type Button}" BasedOn="{StaticResource BarButton}">
    <Setter Property="Width" Value="46" />
    <Setter Property="FontSize" Value="10" />
    <Setter Property="IsTabStop" Value="False" />
  </Style>
  <Style x:Key="CaptionCloseButton" TargetType="{x:Type Button}" BasedOn="{StaticResource CaptionButton}">
    <Setter Property="Template">
      <Setter.Value>
        <ControlTemplate TargetType="{x:Type Button}">
          <Border Name="Bg" Background="#00FFFFFF">
            <ContentPresenter Name="Glyph" HorizontalAlignment="Center" VerticalAlignment="Center" />
          </Border>
          <ControlTemplate.Triggers>
            <Trigger Property="UIElement.IsMouseOver" Value="True">
              <Setter TargetName="Bg" Property="Border.Background" Value="#C42B1C" />
              <Setter Property="Foreground" Value="#FFFFFFFF" />
            </Trigger>
            <Trigger Property="IsPressed" Value="True">
              <Setter TargetName="Bg" Property="Border.Background" Value="#B3271A" />
            </Trigger>
          </ControlTemplate.Triggers>
        </ControlTemplate>
      </Setter.Value>
    </Setter>
  </Style>
  <Style x:Key="ButtonBase" TargetType="{x:Type Button}">
    <Setter Property="Padding" Value="16,7" />
    <Setter Property="FontSize" Value="13" />
    <Setter Property="FontWeight" Value="SemiBold" />
    <Setter Property="BorderThickness" Value="0" />
    <Setter Property="FrameworkElement.FocusVisualStyle" Value="{StaticResource FocusRing}" />
    <Setter Property="Template">
      <Setter.Value>
        <ControlTemplate TargetType="{x:Type Button}">
          <Grid>
            <Border Background="{TemplateBinding Control.Background}" CornerRadius="6" />
            <Border Name="Overlay" Background="{TemplateBinding Control.Foreground}" CornerRadius="6" Opacity="0" />
            <ContentPresenter Margin="{TemplateBinding Control.Padding}" HorizontalAlignment="Center" VerticalAlignment="Center" RecognizesAccessKey="True" />
          </Grid>
          <ControlTemplate.Triggers>
            <Trigger Property="UIElement.IsMouseOver" Value="True">
              <Setter TargetName="Overlay" Property="UIElement.Opacity" Value="0.09" />
            </Trigger>
            <Trigger Property="IsPressed" Value="True">
              <Setter TargetName="Overlay" Property="UIElement.Opacity" Value="0.18" />
            </Trigger>
            <Trigger Property="IsEnabled" Value="False">
              <Setter Property="UIElement.Opacity" Value="0.45" />
            </Trigger>
          </ControlTemplate.Triggers>
        </ControlTemplate>
      </Setter.Value>
    </Setter>
  </Style>
  <Style x:Key="PrimaryButton" TargetType="{x:Type Button}" BasedOn="{StaticResource ButtonBase}">
    <Setter Property="Background" Value="{DynamicResource AccentBrush}" />
    <Setter Property="Foreground" Value="{DynamicResource OnAccentBrush}" />
  </Style>
  <Style x:Key="TonalButton" TargetType="{x:Type Button}" BasedOn="{StaticResource ButtonBase}">
    <Setter Property="Background" Value="{DynamicResource AccentContainerBrush}" />
    <Setter Property="Foreground" Value="{DynamicResource OnSurfaceBrush}" />
  </Style>
  <Style x:Key="TextButton" TargetType="{x:Type Button}" BasedOn="{StaticResource ButtonBase}">
    <Setter Property="Background" Value="#00FFFFFF" />
    <Setter Property="Foreground" Value="{DynamicResource AccentTextBrush}" />
    <Setter Property="Padding" Value="12,7" />
  </Style>
  <Style x:Key="ChoiceRadio" TargetType="{x:Type RadioButton}">
    <Setter Property="Foreground" Value="{DynamicResource OnSurfaceBrush}" />
    <Setter Property="FrameworkElement.FocusVisualStyle" Value="{StaticResource FocusRing}" />
    <Setter Property="Template">
      <Setter.Value>
        <ControlTemplate TargetType="{x:Type RadioButton}">
          <StackPanel Orientation="Horizontal" Background="#00FFFFFF">
            <Grid Width="20" Height="20" VerticalAlignment="Center">
              <Ellipse Name="Outer" Stroke="{DynamicResource OnSurfaceVariantBrush}" StrokeThickness="2" />
              <Ellipse Name="Dot" Width="10" Height="10" Fill="{DynamicResource AccentBrush}" Visibility="Collapsed" />
            </Grid>
            <ContentPresenter Margin="8,0,0,0" VerticalAlignment="Center" />
          </StackPanel>
          <ControlTemplate.Triggers>
            <Trigger Property="UIElement.IsMouseOver" Value="True">
              <Setter TargetName="Outer" Value="{DynamicResource OnSurfaceBrush}" Property="Shape.Stroke" />
            </Trigger>
            <Trigger Property="ToggleButton.IsChecked" Value="True">
              <Setter TargetName="Outer" Value="{DynamicResource AccentBrush}" Property="Shape.Stroke" />
              <Setter TargetName="Dot" Property="Visibility" Value="Visible" />
            </Trigger>
          </ControlTemplate.Triggers>
        </ControlTemplate>
      </Setter.Value>
    </Setter>
  </Style>
  <Style x:Key="DocumentItem" TargetType="{x:Type ListBoxItem}">
    <Setter Property="Padding" Value="12,9" />
    <Setter Property="Margin" Value="0,1" />
    <Setter Property="FrameworkElement.FocusVisualStyle" Value="{x:Null}" />
    <Setter Property="HorizontalContentAlignment" Value="Stretch" />
    <Setter Property="Foreground" Value="{DynamicResource OnSurfaceBrush}" />
    <Setter Property="Template">
      <Setter.Value>
        <ControlTemplate TargetType="{x:Type ListBoxItem}">
          <Border Name="Bg" Background="#00FFFFFF" BorderBrush="#00FFFFFF" BorderThickness="2" CornerRadius="8" Padding="{TemplateBinding Control.Padding}">
            <ContentPresenter />
          </Border>
          <ControlTemplate.Triggers>
            <Trigger Property="UIElement.IsMouseOver" Value="True">
              <Setter TargetName="Bg" Value="{DynamicResource HoverBrush}" Property="Border.Background" />
            </Trigger>
            <Trigger Property="ListBoxItem.IsSelected" Value="True">
              <Setter TargetName="Bg" Value="{DynamicResource SelectedBrush}" Property="Border.Background" />
            </Trigger>
            <Trigger Property="UIElement.IsKeyboardFocused" Value="True">
              <Setter TargetName="Bg" Value="{DynamicResource AccentTextBrush}" Property="Border.BorderBrush" />
            </Trigger>
          </ControlTemplate.Triggers>
        </ControlTemplate>
      </Setter.Value>
    </Setter>
  </Style>
  <Style x:Key="Card" TargetType="{x:Type Border}">
    <Setter Property="Background" Value="{DynamicResource SurfaceBrush}" />
    <Setter Property="BorderBrush" Value="{DynamicResource OutlineBrush}" />
    <Setter Property="BorderThickness" Value="1" />
    <Setter Property="Border.CornerRadius" Value="10" />
    <Setter Property="Border.Padding" Value="20,16" />
  </Style>
  <Style x:Key="SectionHeader" TargetType="{x:Type TextBlock}">
    <Setter Property="FontSize" Value="12" />
    <Setter Property="FontWeight" Value="SemiBold" />
    <Setter Property="Foreground" Value="{DynamicResource AccentTextBrush}" />
    <Setter Property="Margin" Value="4,24,0,8" />
  </Style>
  <Style x:Key="ItemTitle" TargetType="{x:Type TextBlock}">
    <Setter Property="FontSize" Value="14" />
    <Setter Property="FontWeight" Value="SemiBold" />
  </Style>
  <Style x:Key="SupportingText" TargetType="{x:Type TextBlock}">
    <Setter Property="FontSize" Value="12" />
    <Setter Property="Foreground" Value="{DynamicResource OnSurfaceVariantBrush}" />
    <Setter Property="TextWrapping" Value="Wrap" />
  </Style>
  <Style x:Key="ThinProgress" TargetType="{x:Type ProgressBar}">
    <Setter Property="ProgressBar.IsIndeterminate" Value="True" />
    <Setter Property="Template">
      <Setter.Value>
        <ControlTemplate TargetType="{x:Type ProgressBar}">
          <Grid ClipToBounds="True" Background="#00FFFFFF">
            <Rectangle Name="Bar" Width="180" HorizontalAlignment="Left" Fill="{DynamicResource AccentBrush}">
              <UIElement.RenderTransform>
                <TranslateTransform X="-180" />
              </UIElement.RenderTransform>
            </Rectangle>
          </Grid>
          <ControlTemplate.Triggers>
            <Trigger Property="UIElement.IsVisible" Value="True">
              <TriggerBase.EnterActions>
                <BeginStoryboard Name="Run">
                  <Storyboard RepeatBehavior="Forever">
                    <DoubleAnimation Storyboard.TargetName="Bar" Storyboard.TargetProperty="(UIElement.RenderTransform).(TranslateTransform.X)" From="-180" To="2400" Duration="0:0:1.6" />
                  </Storyboard>
                </BeginStoryboard>
              </TriggerBase.EnterActions>
              <TriggerBase.ExitActions>
                <StopStoryboard BeginStoryboardName="Run" />
              </TriggerBase.ExitActions>
            </Trigger>
          </ControlTemplate.Triggers>
        </ControlTemplate>
      </Setter.Value>
    </Setter>
  </Style>
  <Style x:Key="{x:Type ToolTip}" TargetType="{x:Type ToolTip}">
    <Setter Property="Foreground" Value="{DynamicResource OnSurfaceBrush}" />
    <Setter Property="Background" Value="{DynamicResource SurfaceBrush}" />
    <Setter Property="BorderBrush" Value="{DynamicResource OutlineBrush}" />
    <Setter Property="FontFamily" Value="{StaticResource UiFont}" />
    <Setter Property="FontSize" Value="12" />
    <Setter Property="ToolTip.HasDropShadow" Value="False" />
    <Setter Property="Template">
      <Setter.Value>
        <ControlTemplate TargetType="{x:Type ToolTip}">
          <Border Background="{TemplateBinding Control.Background}" BorderBrush="{TemplateBinding Control.BorderBrush}" BorderThickness="1" Padding="8,5">
            <ContentPresenter />
          </Border>
        </ControlTemplate>
      </Setter.Value>
    </Setter>
  </Style>
  <Style x:Key="ScrollThumb" TargetType="{x:Type Thumb}">
    <Setter Property="Template">
      <Setter.Value>
        <ControlTemplate TargetType="{x:Type Thumb}">
          <Border Name="Thumb" Margin="2" CornerRadius="3" Background="{DynamicResource ScrollThumbBrush}" />
          <ControlTemplate.Triggers>
            <Trigger Property="UIElement.IsMouseOver" Value="True">
              <Setter TargetName="Thumb" Value="{DynamicResource OnSurfaceVariantBrush}" Property="Border.Background" />
            </Trigger>
            <Trigger Property="Thumb.IsDragging" Value="True">
              <Setter TargetName="Thumb" Value="{DynamicResource OnSurfaceVariantBrush}" Property="Border.Background" />
            </Trigger>
          </ControlTemplate.Triggers>
        </ControlTemplate>
      </Setter.Value>
    </Setter>
  </Style>
  <Style x:Key="{x:Type ScrollBar}" TargetType="{x:Type ScrollBar}">
    <Setter Property="Width" Value="10" />
    <Setter Property="MinWidth" Value="10" />
    <Setter Property="Template">
      <Setter.Value>
        <ControlTemplate TargetType="{x:Type ScrollBar}">
          <Grid Background="#00FFFFFF">
            <Track Name="PART_Track" IsDirectionReversed="True">
              <Track.Thumb>
                <Thumb Style="{StaticResource ScrollThumb}" />
              </Track.Thumb>
            </Track>
          </Grid>
        </ControlTemplate>
      </Setter.Value>
    </Setter>
    <Style.Triggers>
      <Trigger Property="ScrollBar.Orientation" Value="Horizontal">
        <Setter Property="Width" Value="Auto" />
        <Setter Property="MinWidth" Value="0" />
        <Setter Property="Height" Value="10" />
        <Setter Property="MinHeight" Value="10" />
        <Setter Property="Template">
          <Setter.Value>
            <ControlTemplate TargetType="{x:Type ScrollBar}">
              <Grid Background="#00FFFFFF">
                <Track Name="PART_Track" IsDirectionReversed="False">
                  <Track.Thumb>
                    <Thumb Style="{StaticResource ScrollThumb}" />
                  </Track.Thumb>
                </Track>
              </Grid>
            </ControlTemplate>
          </Setter.Value>
        </Setter>
      </Trigger>
    </Style.Triggers>
  </Style>
</ResourceDictionary>
```

### 6.20 `HtmlReader.Ui/ObservableObject.cs`

```csharp
using System.Collections.Generic;
using System.ComponentModel;
using System.Runtime.CompilerServices;

namespace HtmlReader.Ui;

public abstract class ObservableObject : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler? PropertyChanged;

    protected bool Set<T>(ref T field, T value, [CallerMemberName] string? name = null)
    {
        if (EqualityComparer<T>.Default.Equals(field, value))
        {
            return false;
        }
        field = value;
        Raise(name);
        return true;
    }

    protected void Raise([CallerMemberName] string? name = null)
    {
        this.PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
    }
}
```

### 6.21 `HtmlReader.Ui/RelayCommand.cs`

```csharp
using System;
using System.Windows.Input;

namespace HtmlReader.Ui;

public sealed class RelayCommand(Action<object?> execute) : ICommand
{
    public event EventHandler? CanExecuteChanged
    {
        add
        {
        }
        remove
        {
        }
    }

    public bool CanExecute(object? parameter)
    {
        return true;
    }

    public void Execute(object? parameter)
    {
        execute(parameter);
    }
}
```

### 6.22 `HtmlReader.Ui/EmptyToCollapsedConverter.cs`

```csharp
using System;
using System.Globalization;
using System.Windows;
using System.Windows.Data;

namespace HtmlReader.Ui;

public sealed class EmptyToCollapsedConverter : IValueConverter
{
    public object Convert(object? value, Type targetType, object? parameter, CultureInfo culture)
    {
        bool flag = ((value == null || (value is string text && text == "")) ? true : false);
        return (object)(Visibility)(flag ? 2 : 0);
    }

    public object ConvertBack(object? value, Type targetType, object? parameter, CultureInfo culture)
    {
        throw new NotSupportedException();
    }
}
```

### 6.23 `ui/mainwindow.xaml`

```xml
<Window x:Class="HtmlReader.Ui.MainWindow" xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" Title="HTML Reader" Width="1100" Height="760" MinWidth="520" MinHeight="380" WindowStartupLocation="CenterScreen" Background="{DynamicResource BackgroundBrush}" Foreground="{DynamicResource OnSurfaceBrush}" FontFamily="{StaticResource UiFont}" FontSize="13" UseLayoutRounding="True" AllowDrop="True" xmlns:ui="clr-namespace:HtmlReader.Ui;assembly=HtmlReader">
  <WindowChrome.WindowChrome>
    <WindowChrome CaptionHeight="40" ResizeBorderThickness="6" GlassFrameThickness="1" CornerRadius="0" UseAeroCaptionButtons="False" />
  </WindowChrome.WindowChrome>
  <Grid>
    <Grid.RowDefinitions>
      <RowDefinition />
      <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
    <Grid Name="ScreenHost" />
    <Border Name="DropOverlay" Background="{DynamicResource BackgroundBrush}" Visibility="Collapsed" AllowDrop="True" DragLeave="OnOverlayDragLeave">
      <Grid Margin="20" IsHitTestVisible="False">
        <Rectangle RadiusX="16" RadiusY="16" Fill="{DynamicResource AccentContainerBrush}" Stroke="{DynamicResource AccentBrush}" StrokeThickness="2" StrokeDashArray="5 4" />
        <StackPanel MaxWidth="460" Margin="24" HorizontalAlignment="Center" VerticalAlignment="Center">
          <TextBlock Text="" FontFamily="{StaticResource IconFont}" FontSize="40" Foreground="{DynamicResource AccentTextBrush}" HorizontalAlignment="Center" />
          <TextBlock Text="Suelta para guardar y abrir" Margin="0,16,0,0" FontSize="20" FontWeight="SemiBold" TextAlignment="Center" />
          <TextBlock Name="DropTarget" Margin="0,8,0,0" TextAlignment="Center" TextWrapping="Wrap" Foreground="{DynamicResource OnSurfaceVariantBrush}" />
        </StackPanel>
      </Grid>
    </Border>
    <Border Name="Toast" Grid.Row="1" Padding="16,9" Visibility="Collapsed" Background="{DynamicResource SurfaceVariantBrush}" BorderBrush="{DynamicResource OutlineBrush}" BorderThickness="0,1,0,0">
      <TextBlock Name="ToastText" TextTrimming="CharacterEllipsis" />
    </Border>
  </Grid>
</Window>
```

### 6.24 `HtmlReader.Ui/MainWindow.cs`

```csharp
using System;
using System.CodeDom.Compiler;
using System.Collections.Generic;
using System.ComponentModel;
using System.Diagnostics;
using System.IO;
using System.Linq;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Interop;
using System.Windows.Markup;
using System.Windows.Shell;
using System.Windows.Threading;
using HtmlReader.Data;
using HtmlReader.Native;
using HtmlReader.Ui.Components;
using HtmlReader.Ui.Icons;
using HtmlReader.Ui.Library;
using HtmlReader.Ui.Reader;
using HtmlReader.Ui.Settings;
using HtmlReader.Ui.Theme;
using Microsoft.Win32;

namespace HtmlReader.Ui;

public class MainWindow : Window, IComponentConnector
{
    private enum Screen
    {
        Library,
        Reader,
        Settings
    }

    private const double CaptionHeight = 40.0;

    private const double ResizeBorder = 6.0;

    private readonly SettingsStore settings = App.Settings;

    private readonly LibraryViewModel library;

    private readonly List<FrameworkElement> screens = new List<FrameworkElement>();

    private readonly IReadOnlyList<string> startupFiles;

    private readonly DispatcherTimer toastTimer;

    private nint hwnd;

    private AccentColor? iconAccent;

    private bool fullscreen;

    private bool importing;

    private WindowState stateBeforeFullscreen;

    internal Grid ScreenHost;

    internal Border DropOverlay;

    internal TextBlock DropTarget;

    internal Border Toast;

    internal TextBlock ToastText;

    private bool _contentLoaded;

    private Screen CurrentScreen
    {
        get
        {
            List<FrameworkElement> list = screens;
            FrameworkElement val = list[list.Count - 1];
            if (!(val is ReaderView))
            {
                if (val is SettingsView)
                {
                    return Screen.Settings;
                }
                return Screen.Library;
            }
            return Screen.Reader;
        }
    }

    public MainWindow(IReadOnlyList<string> startupFiles)
    {
        InitializeComponent();
        this.startupFiles = startupFiles;
        library = new LibraryViewModel(settings, ((DispatcherObject)this).Dispatcher);
        LibraryView libraryView = new LibraryView();
        ((FrameworkElement)libraryView).DataContext = library;
        LibraryView libraryView2 = libraryView;
        libraryView2.OpenRequested += OpenDocument;
        libraryView2.AddRequested += AddFromDialog;
        libraryView2.SettingsRequested += OpenSettings;
        libraryView2.PickFolderRequested += delegate
        {
            PickFolder();
        };
        Push((FrameworkElement)(object)libraryView2);
        toastTimer = new DispatcherTimer
        {
            Interval = TimeSpan.FromSeconds(3.5)
        };
        toastTimer.Tick += delegate
        {
            toastTimer.Stop();
            ((UIElement)Toast).Visibility = (Visibility)2;
        };
        ((Window)this).SourceInitialized += OnSourceInitialized;
        ((FrameworkElement)this).Loaded += new RoutedEventHandler(OnLoaded);
        ThemeManager.Applied += OnThemeApplied;
        OnThemeApplied();
    }

    private void OpenDocument(string relativePath)
    {
        string folderPath = settings.Current.FolderPath;
        if (folderPath == null)
        {
            return;
        }
        while (screens.Count > 1)
        {
            Pop();
        }
        ReaderView reader = new ReaderView(folderPath, relativePath);
        reader.CloseRequested += delegate
        {
            List<FrameworkElement> list = screens;
            if ((object)list[list.Count - 1] == reader)
            {
                Pop();
            }
        };
        reader.SettingsRequested += OpenSettings;
        reader.TitleChanged += UpdateTitle;
        reader.FullscreenRequested += SetFullscreen;
        reader.FileDropped += delegate(string path)
        {
            ImportAndOpenAsync(new _003C_003Ez__ReadOnlySingleElementList<string>(path));
        };
        reader.Message += ShowToast;
        Push((FrameworkElement)(object)reader);
    }

    private void OpenSettings()
    {
        if (CurrentScreen != Screen.Settings)
        {
            SetFullscreen(on: false);
            SettingsView settingsView = new SettingsView();
            ((FrameworkElement)settingsView).DataContext = new SettingsViewModel(settings);
            SettingsView settingsView2 = settingsView;
            settingsView2.BackRequested += Pop;
            settingsView2.PickFolderRequested += delegate
            {
                PickFolder();
            };
            Push((FrameworkElement)(object)settingsView2);
        }
    }

    private void Push(FrameworkElement screen)
    {
        if (screens.Count > 0)
        {
            List<FrameworkElement> list = screens;
            ((UIElement)list[list.Count - 1]).Visibility = (Visibility)2;
        }
        screens.Add(screen);
        ((Panel)ScreenHost).Children.Add((UIElement)(object)screen);
        UpdateTitle();
    }

    private void Pop()
    {
        if (screens.Count > 1)
        {
            List<FrameworkElement> list = screens;
            FrameworkElement val = list[list.Count - 1];
            if (val is ReaderView)
            {
                SetFullscreen(on: false);
            }
            screens.RemoveAt(screens.Count - 1);
            ((Panel)ScreenHost).Children.Remove((UIElement)(object)val);
            (val as IDisposable)?.Dispose();
            List<FrameworkElement> list2 = screens;
            ((UIElement)list2[list2.Count - 1]).Visibility = (Visibility)0;
            UpdateTitle();
        }
    }

    private void GoBack()
    {
        List<FrameworkElement> list = screens;
        FrameworkElement val = list[list.Count - 1];
        if (!(val is SettingsView))
        {
            if (val is ReaderView readerView)
            {
                readerView.GoBack();
            }
        }
        else
        {
            Pop();
        }
    }

    private void UpdateTitle()
    {
        List<FrameworkElement> list = screens;
        ((Window)this).Title = ((list[list.Count - 1] is ReaderView readerView) ? (readerView.DocumentTitle + " – HTML Reader") : "HTML Reader");
    }

    private bool PickFolder()
    {
        OpenFolderDialog dialog = new OpenFolderDialog
        {
            Title = "Elige la carpeta con tus archivos HTML"
        };
        string folderPath = settings.Current.FolderPath;
        if (folderPath != null && Directory.Exists(folderPath))
        {
            ((CommonItemDialog)dialog).InitialDirectory = folderPath;
        }
        if (((CommonDialog)dialog).ShowDialog((Window)(object)this) != true)
        {
            return false;
        }
        settings.Update((AppSettings s) => s with
        {
            FolderPath = dialog.FolderName
        });
        return true;
    }

    private void AddFromDialog()
    {
        OpenFileDialog val = new OpenFileDialog
        {
            Title = "Añadir HTML a la biblioteca",
            Filter = "Documentos HTML (*.html;*.htm)|*.html;*.htm",
            Multiselect = true
        };
        if (((CommonDialog)val).ShowDialog((Window)(object)this) == true)
        {
            ImportAndOpenAsync(((FileDialog)val).FileNames);
        }
    }

    private string? EnsureFolder()
    {
        string folderPath = settings.Current.FolderPath;
        if (folderPath != null && Directory.Exists(folderPath))
        {
            return folderPath;
        }
        if (PromptDialog.Show((Window)(object)this, "\ue8b7", (folderPath == null) ? "¿Dónde guardo tus HTML?" : "No se encuentra la carpeta", (folderPath == null) ? "Los archivos que abras se copian a tu carpeta de HTML, así siempre estarán en la biblioteca." : "La carpeta vinculada ya no está disponible. Elige otra para guardar el archivo.", folderPath, "Elegir carpeta", "Cancelar") != 0 || !PickFolder())
        {
            return null;
        }
        return settings.Current.FolderPath;
    }

    private async Task ImportAndOpenAsync(IReadOnlyList<string> paths)
    {
        if (importing || paths.Count == 0)
        {
            return;
        }
        string root = EnsureFolder();
        if (root == null)
        {
            return;
        }
        importing = true;
        try
        {
            ImportResult importResult = await Task.Run(() => HtmlImporter.Import(paths, root));
            library.RefreshAsync(showProgress: false);
            if (importResult.ToOpen.Count > 0)
            {
                OpenDocument(importResult.ToOpen[0]);
            }
            string text = ImportMessage(importResult);
            if (text != null)
            {
                ShowToast(text);
            }
        }
        catch (ImportTooLargeException)
        {
            ShowToast("La carpeta es demasiado grande para copiarla (máximo 5000 archivos y 2 GB).");
        }
        catch (Exception ex2) when (((ex2 is IOException || ex2 is UnauthorizedAccessException) ? 1 : 0) != 0)
        {
            ShowToast("No se pudo guardar en la carpeta: " + ex2.Message);
        }
        finally
        {
            importing = false;
        }
    }

    private static string? ImportMessage(ImportResult result)
    {
        if (result.ToOpen.Count == 0)
        {
            if (result.Ignored <= 0)
            {
                return null;
            }
            return "Solo se pueden abrir archivos .html o .htm, o carpetas que los contengan.";
        }
        List<string> list = new List<string>();
        if (result.Copied == 1)
        {
            list.Add("Guardado en tu carpeta: " + result.ToOpen[0].Split('/')[^1]);
        }
        else if (result.Copied > 1)
        {
            list.Add($"{result.Copied} elementos guardados en tu carpeta");
        }
        else if (result.AlreadyInFolder > 0)
        {
            list.Add("Ya estaba en tu carpeta");
        }
        if (result.Ignored == 1)
        {
            list.Add("1 elemento ignorado (no es HTML)");
        }
        else if (result.Ignored > 1)
        {
            list.Add($"{result.Ignored} elementos ignorados (no son HTML)");
        }
        return string.Join("  ·  ", list);
    }

    protected override void OnDragEnter(DragEventArgs e)
    {
        UpdateDrag(e);
    }

    protected override void OnDragOver(DragEventArgs e)
    {
        UpdateDrag(e);
    }

    protected override void OnDrop(DragEventArgs e)
    {
        ((RoutedEventArgs)e).Handled = true;
        ShowDropOverlay(show: false);
        string[] array = DroppedPaths(e);
        if (array.Length != 0)
        {
            ImportAndOpenAsync(array);
        }
    }

    private void OnOverlayDragLeave(object sender, DragEventArgs e)
    {
        ShowDropOverlay(show: false);
    }

    private void UpdateDrag(DragEventArgs e)
    {
        bool flag = !importing && DroppedPaths(e).Any((string path) => Directory.Exists(path) || HtmlLibrary.IsHtml(path));
        e.Effects = (DragDropEffects)(flag ? 1 : 0);
        ((RoutedEventArgs)e).Handled = true;
        if (flag)
        {
            ShowDropOverlay(show: true);
        }
    }

    private void ShowDropOverlay(bool show)
    {
        if (show != ((UIElement)DropOverlay).IsVisible)
        {
            string folderPath = settings.Current.FolderPath;
            DropTarget.Text = ((folderPath != null && Directory.Exists(folderPath)) ? ("Se copiará a " + folderPath) : "Después elegirás la carpeta donde guardarlo.");
            ((UIElement)DropOverlay).Visibility = (Visibility)((!show) ? 2 : 0);
            ((UIElement)ScreenHost).Visibility = (Visibility)(show ? 1 : 0);
        }
    }

    private static string[] DroppedPaths(DragEventArgs e)
    {
        if (!e.Data.GetDataPresent(DataFormats.FileDrop) || !(e.Data.GetData(DataFormats.FileDrop) is string[] result))
        {
            return Array.Empty<string>();
        }
        return result;
    }

    protected override void OnPreviewKeyDown(KeyEventArgs e)
    {
        Key val = (((int)e.Key == 156) ? e.SystemKey : e.Key);
        ModifierKeys modifiers = Keyboard.Modifiers;
        Key val2 = val;
        if ((int)val2 <= 58)
        {
            if ((int)val2 == 13)
            {
                if (fullscreen)
                {
                    SetFullscreen(on: false);
                }
                else
                {
                    if (CurrentScreen != Screen.Settings)
                    {
                        goto IL_00b4;
                    }
                    Pop();
                }
                goto IL_00bc;
            }
            if ((int)val2 != 23)
            {
                if ((int)val2 == 58 && (int)modifiers == 2)
                {
                    AddFromDialog();
                    goto IL_00bc;
                }
            }
            else if ((int)modifiers == 1)
            {
                goto IL_00ac;
            }
        }
        else if ((int)val2 != 94)
        {
            if ((int)val2 != 100)
            {
                if ((int)val2 == 122)
                {
                    goto IL_00ac;
                }
            }
            else if (CurrentScreen == Screen.Reader)
            {
                SetFullscreen(!fullscreen);
                goto IL_00bc;
            }
        }
        else if (CurrentScreen == Screen.Library)
        {
            library.RefreshAsync();
            goto IL_00bc;
        }
        goto IL_00b4;
        IL_00b4:
        ((UIElement)this).OnPreviewKeyDown(e);
        return;
        IL_00ac:
        GoBack();
        goto IL_00bc;
        IL_00bc:
        ((RoutedEventArgs)e).Handled = true;
    }

    protected override void OnMouseDown(MouseButtonEventArgs e)
    {
        ((UIElement)this).OnMouseDown(e);
        if ((int)e.ChangedButton == 3)
        {
            ((RoutedEventArgs)e).Handled = true;
            GoBack();
        }
    }

    private void SetFullscreen(bool on)
    {
        if (on == fullscreen || (on && CurrentScreen != Screen.Reader))
        {
            return;
        }
        fullscreen = on;
        WindowChrome windowChrome = WindowChrome.GetWindowChrome((Window)(object)this);
        if (on)
        {
            stateBeforeFullscreen = ((Window)this).WindowState;
            windowChrome.CaptionHeight = 0.0;
            windowChrome.ResizeBorderThickness = new Thickness(0.0);
            ((Window)this).WindowStyle = (WindowStyle)0;
            if ((int)((Window)this).WindowState == 2)
            {
                ((Window)this).WindowState = (WindowState)0;
            }
            ((Window)this).WindowState = (WindowState)2;
        }
        else
        {
            ((Window)this).WindowStyle = (WindowStyle)1;
            ((Window)this).WindowState = (WindowState)0;
            windowChrome.CaptionHeight = 40.0;
            windowChrome.ResizeBorderThickness = new Thickness(6.0);
            if ((int)stateBeforeFullscreen == 2)
            {
                ((Window)this).WindowState = (WindowState)2;
            }
        }
        foreach (ReaderView item in screens.OfType<ReaderView>())
        {
            item.SetChromeVisible(!on);
        }
        if (on)
        {
            ShowToast("Pantalla completa  ·  pulsa F11 o Esc para salir");
        }
    }

    private void ShowToast(string message)
    {
        ToastText.Text = message;
        ((UIElement)Toast).Visibility = (Visibility)0;
        toastTimer.Stop();
        toastTimer.Start();
    }

    private void OnSourceInitialized(object? sender, EventArgs e)
    {
        hwnd = new WindowInteropHelper((Window)(object)this).Handle;
        HwndSource obj = HwndSource.FromHwnd((IntPtr)hwnd);
        if (obj != null)
        {
            obj.AddHook(new HwndSourceHook(WndProc));
        }
        NativeMethods.StyleFrame(hwnd, ThemeManager.IsDark);
    }

    private nint WndProc(nint window, int message, nint wParam, nint lParam, ref bool handled)
    {
        if (message == 36)
        {
            NativeMethods.FitMaximized(window, lParam, fullscreen);
        }
        return IntPtr.Zero;
    }

    private void OnLoaded(object sender, RoutedEventArgs e)
    {
        if (startupFiles.Count > 0)
        {
            ImportAndOpenAsync(startupFiles);
        }
    }

    private void OnThemeApplied()
    {
        if (hwnd != IntPtr.Zero)
        {
            NativeMethods.StyleFrame(hwnd, ThemeManager.IsDark);
        }
        if (iconAccent == ThemeManager.Accent)
        {
            return;
        }
        AccentColor accent = ThemeManager.Accent;
        iconAccent = accent;
        byte[] ico = IconRenderer.EncodeIco(accent);
        ((Window)this).Icon = IconRenderer.ToWindowIcon(ico);
        Task.Run(delegate
        {
            try
            {
                ShortcutIcons.Apply(accent, ico);
            }
            catch (Exception)
            {
            }
        });
    }

    protected override void OnClosed(EventArgs e)
    {
        ThemeManager.Applied -= OnThemeApplied;
        while (screens.Count > 1)
        {
            Pop();
        }
        library.Dispose();
        ((Window)this).OnClosed(e);
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    public void InitializeComponent()
    {
        if (!_contentLoaded)
        {
            _contentLoaded = true;
            Uri uri = new Uri("/HtmlReader;component/ui/mainwindow.xaml", UriKind.Relative);
            Application.LoadComponent((object)this, uri);
        }
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    [EditorBrowsable(EditorBrowsableState.Never)]
    void IComponentConnector.Connect(int connectionId, object target)
    {
        switch (connectionId)
        {
        case 1:
            ScreenHost = (Grid)target;
            break;
        case 2:
            DropOverlay = (Border)target;
            ((UIElement)DropOverlay).DragLeave += new DragEventHandler(OnOverlayDragLeave);
            break;
        case 3:
            DropTarget = (TextBlock)target;
            break;
        case 4:
            Toast = (Border)target;
            break;
        case 5:
            ToastText = (TextBlock)target;
            break;
        default:
            _contentLoaded = true;
            break;
        }
    }
}
```

### 6.25 `HtmlReader.Ui.Library/LibraryState.cs`

```csharp
namespace HtmlReader.Ui.Library;

public enum LibraryState
{
    Loading,
    NoFolder,
    Unavailable,
    Empty,
    Loaded
}
```

### 6.26 `HtmlReader.Ui.Library/DocumentItem.cs`

```csharp
using System;
using System.Globalization;
using HtmlReader.Data;

namespace HtmlReader.Ui.Library;

public sealed class DocumentItem(HtmlDocument document)
{
    public string RelativePath => document.RelativePath;

    public string Title => document.Title;

    public string Detail { get; } = (document.Folder.Length == 0) ? FormatDate(document.LastModified) : (document.Folder.Replace('/', '\\') + "  ·  " + FormatDate(document.LastModified));

    private static string FormatDate(DateTime date)
    {
        return date.ToString("d MMM yyyy, HH:mm", CultureInfo.CurrentCulture);
    }
}
```

### 6.27 `HtmlReader.Ui.Library/LibraryViewModel.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.IO;
using System.Threading.Tasks;
using System.Windows.Threading;
using HtmlReader.Data;

namespace HtmlReader.Ui.Library;

public sealed class LibraryViewModel : ObservableObject, IDisposable
{
    private readonly SettingsStore settings;

    private readonly Dispatcher dispatcher;

    private readonly DispatcherTimer debounce;

    private FileSystemWatcher? watcher;

    private string? watchedFolder;

    private string? folder;

    private int version;

    private LibraryState state;

    private bool isLoading;

    public ObservableCollection<DocumentItem> Documents { get; } = new ObservableCollection<DocumentItem>();

    public string? FolderPath => folder;

    public LibraryState State
    {
        get
        {
            return state;
        }
        private set
        {
            if (Set(ref state, value, "State"))
            {
                Raise("ShowList");
                Raise("ShowMessage");
                Raise("MessageGlyph");
                Raise("MessageTitle");
                Raise("MessageBody");
                Raise("MessageAction");
            }
        }
    }

    public bool IsLoading
    {
        get
        {
            return isLoading;
        }
        private set
        {
            Set(ref isLoading, value, "IsLoading");
        }
    }

    public bool ShowList => State == LibraryState.Loaded;

    public bool ShowMessage
    {
        get
        {
            LibraryState libraryState = State;
            if ((uint)(libraryState - 1) <= 2u)
            {
                return true;
            }
            return false;
        }
    }

    public string CountText
    {
        get
        {
            if (Documents.Count != 1)
            {
                return $"{Documents.Count} documentos";
            }
            return "1 documento";
        }
    }

    public string MessageGlyph => State switch
    {
        LibraryState.Unavailable => "\ue7ba", 
        LibraryState.Empty => "\ue8a5", 
        _ => "\ue8b7", 
    };

    public string MessageTitle => State switch
    {
        LibraryState.Unavailable => "No se encuentra la carpeta", 
        LibraryState.Empty => "No hay archivos HTML", 
        _ => "Vincula una carpeta", 
    };

    public string MessageBody => State switch
    {
        LibraryState.Unavailable => "Puede que se haya movido, borrado o que la unidad esté desconectada. Vuelve a conectarla o elige otra carpeta.", 
        LibraryState.Empty => "Esta carpeta no tiene archivos .html ni .htm. Arrastra uno a esta ventana para guardarlo aquí y abrirlo.", 
        _ => "Elige la carpeta donde guardas tus archivos .html. También puedes arrastrar un HTML a esta ventana.", 
    };

    public string MessageAction => State switch
    {
        LibraryState.Unavailable => "Elegir otra carpeta", 
        LibraryState.Empty => "Añadir HTML", 
        _ => "Elegir carpeta", 
    };

    public LibraryViewModel(SettingsStore settings, Dispatcher dispatcher)
    {
        this.settings = settings;
        this.dispatcher = dispatcher;
        folder = settings.Current.FolderPath;
        debounce = new DispatcherTimer(TimeSpan.FromMilliseconds(600.0), (DispatcherPriority)4, (EventHandler)delegate
        {
            debounce.Stop();
            RefreshAsync(showProgress: false);
        }, dispatcher);
        debounce.Stop();
        settings.Changed += OnSettingsChanged;
        RefreshAsync();
    }

    public async Task RefreshAsync(bool showProgress = true)
    {
        int current = ++version;
        string root = folder;
        Watch(root);
        if (root == null)
        {
            Documents.Clear();
            IsLoading = false;
            State = LibraryState.NoFolder;
            return;
        }
        if (showProgress)
        {
            IsLoading = true;
        }
        List<HtmlDocument> list = await Task.Run(() => (!Directory.Exists(root)) ? null : HtmlLibrary.Scan(root));
        if (current != version)
        {
            return;
        }
        IsLoading = false;
        Documents.Clear();
        if (list == null)
        {
            State = LibraryState.Unavailable;
            return;
        }
        foreach (HtmlDocument item in list)
        {
            Documents.Add(new DocumentItem(item));
        }
        Raise("CountText");
        State = ((list.Count == 0) ? LibraryState.Empty : LibraryState.Loaded);
    }

    public void Dispose()
    {
        settings.Changed -= OnSettingsChanged;
        debounce.Stop();
        watcher?.Dispose();
    }

    private void OnSettingsChanged(AppSettings updated)
    {
        if (!(updated.FolderPath == folder))
        {
            folder = updated.FolderPath;
            Raise("FolderPath");
            RefreshAsync();
        }
    }

    private void Watch(string? root)
    {
        if (root == watchedFolder && watcher != null)
        {
            return;
        }
        watcher?.Dispose();
        watcher = null;
        watchedFolder = root;
        if (root == null || !Directory.Exists(root))
        {
            return;
        }
        try
        {
            watcher = new FileSystemWatcher(root)
            {
                IncludeSubdirectories = true,
                NotifyFilter = (NotifyFilters.FileName | NotifyFilters.DirectoryName | NotifyFilters.LastWrite)
            };
            watcher.Created += OnFolderChanged;
            watcher.Deleted += OnFolderChanged;
            watcher.Changed += OnFolderChanged;
            watcher.Renamed += OnFolderChanged;
            watcher.Error += delegate
            {
                dispatcher.InvokeAsync((Action)ScheduleRefresh);
            };
            watcher.EnableRaisingEvents = true;
        }
        catch (Exception ex) when (((ex is IOException || ex is ArgumentException || ex is UnauthorizedAccessException) ? 1 : 0) != 0)
        {
            watcher = null;
        }
    }

    private void OnFolderChanged(object sender, FileSystemEventArgs e)
    {
        dispatcher.InvokeAsync((Action)ScheduleRefresh);
    }

    private void ScheduleRefresh()
    {
        debounce.Stop();
        debounce.Start();
    }
}
```

### 6.28 `ui/library/libraryview.xaml`

```xml
<UserControl x:Class="HtmlReader.Ui.Library.LibraryView" xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" xmlns:c="clr-namespace:HtmlReader.Ui.Components" xmlns:library="clr-namespace:HtmlReader.Ui.Library">
  <FrameworkElement.Resources>
    <ResourceDictionary>
      <Style x:Key="ClickableDocumentItem" TargetType="{x:Type ListBoxItem}" BasedOn="{StaticResource DocumentItem}">
        <EventSetter Event="MouseLeftButtonUp" Handler="OnItemClicked" />
      </Style>
    </ResourceDictionary>
  </FrameworkElement.Resources>
  <Grid>
    <Grid.RowDefinitions>
      <RowDefinition Height="Auto" />
      <RowDefinition Height="2" />
      <RowDefinition />
    </Grid.RowDefinitions>
    <c:AccentBar Title="HTML Reader" Subtitle="{Binding FolderPath}">
      <c:AccentBar.Actions>
        <StackPanel Orientation="Horizontal">
          <Button Style="{StaticResource BarButton}" Content="" ToolTip="Añadir HTML (Ctrl+O)" AutomationProperties.Name="Añadir HTML" Click="OnAdd" />
          <Button Style="{StaticResource BarButton}" Content="" ToolTip="Actualizar (F5)" AutomationProperties.Name="Actualizar" Click="OnRefresh" />
          <Button Style="{StaticResource BarButton}" Content="" ToolTip="Ajustes" AutomationProperties.Name="Ajustes" Click="OnSettings" />
        </StackPanel>
      </c:AccentBar.Actions>
    </c:AccentBar>
    <ProgressBar Grid.Row="1" Style="{StaticResource ThinProgress}" Visibility="{Binding IsLoading, Converter={StaticResource BoolToVisibility}}" />
    <Grid Row="2" Visibility="{Binding ShowList, Converter={StaticResource BoolToVisibility}}">
      <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition />
      </Grid.RowDefinitions>
      <Grid MaxWidth="880" Margin="16,18,16,6">
        <TextBlock Margin="14,0" Style="{StaticResource SupportingText}" FontWeight="SemiBold" Text="{Binding CountText}" />
      </Grid>
      <ListBox Name="DocumentList" Grid.Row="1" ItemContainerStyle="{StaticResource ClickableDocumentItem}" Background="#00FFFFFF" BorderThickness="0" Padding="16,0,16,16" ScrollViewer.HorizontalScrollBarVisibility="Disabled" VirtualizingPanel.ScrollUnit="Pixel" ItemsSource="{Binding Documents}" KeyDown="OnListKeyDown">
        <ItemsControl.ItemsPanel>
          <ItemsPanelTemplate>
            <VirtualizingStackPanel MaxWidth="880" />
          </ItemsPanelTemplate>
        </ItemsControl.ItemsPanel>
        <ItemsControl.ItemTemplate>
          <DataTemplate>
            <Grid>
              <Grid.ColumnDefinitions>
                <ColumnDefinition Width="Auto" />
                <ColumnDefinition />
              </Grid.ColumnDefinitions>
              <Border Width="38" Height="38" CornerRadius="9" Background="{DynamicResource AccentContainerBrush}">
                <TextBlock Text="" FontFamily="{StaticResource IconFont}" FontSize="16" Foreground="{DynamicResource AccentTextBrush}" HorizontalAlignment="Center" VerticalAlignment="Center" />
              </Border>
              <StackPanel Grid.Column="1" Margin="14,0,0,0" VerticalAlignment="Center">
                <TextBlock FontSize="14" TextTrimming="CharacterEllipsis" Text="{Binding Title}" />
                <TextBlock Margin="0,2,0,0" FontSize="12" Foreground="{DynamicResource OnSurfaceVariantBrush}" TextTrimming="CharacterEllipsis" Text="{Binding Detail}" />
              </StackPanel>
            </Grid>
          </DataTemplate>
        </ItemsControl.ItemTemplate>
      </ListBox>
    </Grid>
    <c:MessageState Action="OnMessageAction" Grid.Row="2" Glyph="{Binding MessageGlyph}" Heading="{Binding MessageTitle}" Body="{Binding MessageBody}" ActionText="{Binding MessageAction}" Visibility="{Binding ShowMessage, Converter={StaticResource BoolToVisibility}}" />
  </Grid>
</UserControl>
```

### 6.29 `HtmlReader.Ui.Library/LibraryView.cs`

```csharp
using System;
using System.CodeDom.Compiler;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Diagnostics;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Input;
using System.Windows.Markup;

namespace HtmlReader.Ui.Library;

public class LibraryView : UserControl, IComponentConnector, IStyleConnector
{
    internal ListBox DocumentList;

    private bool _contentLoaded;

    private LibraryViewModel Model => (LibraryViewModel)((FrameworkElement)this).DataContext;

    public event Action<string>? OpenRequested;

    public event Action? AddRequested;

    public event Action? SettingsRequested;

    public event Action? PickFolderRequested;

    public LibraryView()
    {
        InitializeComponent();
    }

    private void OnItemClicked(object sender, MouseButtonEventArgs e)
    {
        ListBoxItem val = (ListBoxItem)((sender is ListBoxItem) ? sender : null);
        if (val != null && ((FrameworkElement)val).DataContext is DocumentItem documentItem)
        {
            this.OpenRequested?.Invoke(documentItem.RelativePath);
        }
    }

    private void OnListKeyDown(object sender, KeyEventArgs e)
    {
        if ((int)e.Key == 6 && ((Selector)DocumentList).SelectedItem is DocumentItem documentItem)
        {
            ((RoutedEventArgs)e).Handled = true;
            this.OpenRequested?.Invoke(documentItem.RelativePath);
        }
    }

    private void OnAdd(object sender, RoutedEventArgs e)
    {
        this.AddRequested?.Invoke();
    }

    private void OnRefresh(object sender, RoutedEventArgs e)
    {
        Model.RefreshAsync();
    }

    private void OnSettings(object sender, RoutedEventArgs e)
    {
        this.SettingsRequested?.Invoke();
    }

    private void OnMessageAction(object sender, RoutedEventArgs e)
    {
        if (Model.State == LibraryState.Empty)
        {
            this.AddRequested?.Invoke();
        }
        else
        {
            this.PickFolderRequested?.Invoke();
        }
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    public void InitializeComponent()
    {
        if (!_contentLoaded)
        {
            _contentLoaded = true;
            Uri uri = new Uri("/HtmlReader;component/ui/library/libraryview.xaml", UriKind.Relative);
            Application.LoadComponent((object)this, uri);
        }
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    internal Delegate _CreateDelegate(Type delegateType, string handler)
    {
        return Delegate.CreateDelegate(delegateType, this, handler);
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    [EditorBrowsable(EditorBrowsableState.Never)]
    void IComponentConnector.Connect(int connectionId, object target)
    {
        switch (connectionId)
        {
        case 2:
            ((ButtonBase)(Button)target).Click += new RoutedEventHandler(OnAdd);
            break;
        case 3:
            ((ButtonBase)(Button)target).Click += new RoutedEventHandler(OnRefresh);
            break;
        case 4:
            ((ButtonBase)(Button)target).Click += new RoutedEventHandler(OnSettings);
            break;
        case 5:
            DocumentList = (ListBox)target;
            ((UIElement)DocumentList).KeyDown += new KeyEventHandler(OnListKeyDown);
            break;
        default:
            _contentLoaded = true;
            break;
        }
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    [EditorBrowsable(EditorBrowsableState.Never)]
    void IStyleConnector.Connect(int connectionId, object target)
    {
        if (connectionId == 1)
        {
            EventSetter val = new EventSetter();
            val.Event = UIElement.MouseLeftButtonUpEvent;
            val.Handler = (Delegate)new MouseButtonEventHandler(OnItemClicked);
            ((Collection<SetterBase>)(object)((Style)target).Setters).Add((SetterBase)(object)val);
        }
    }
}
```

### 6.30 `HtmlReader.Ui.Reader/WebViewEnvironment.cs`

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.Web.WebView2.Core;

namespace HtmlReader.Ui.Reader;

internal static class WebViewEnvironment
{
    private static Task<CoreWebView2Environment>? shared;

    public static async Task<CoreWebView2Environment> GetAsync()
    {
        if (shared == null)
        {
            shared = CoreWebView2Environment.CreateAsync((string)null, AppPaths.WebViewData, new CoreWebView2EnvironmentOptions("--disable-background-networking", (string)null, (string)null, false, (List<CoreWebView2CustomSchemeRegistration>)null));
        }
        try
        {
            return await shared;
        }
        catch
        {
            shared = null;
            throw;
        }
    }
}
```

### 6.31 `HtmlReader.Ui.Reader/LocalContent.cs`

```csharp
using System;
using System.IO;
using System.Linq;
using HtmlReader.Data;

namespace HtmlReader.Ui.Reader;

internal static class LocalContent
{
    public const string Host = "htmlreader.example";

    private const string Prefix = "/doc/";

    public static string UrlFor(string relativePath)
    {
        return "https://htmlreader.example/doc/" + string.Join('/', relativePath.Split('/', '\\').Select(Uri.EscapeDataString));
    }

    public static bool IsLocal(Uri uri)
    {
        if (uri.Scheme == Uri.UriSchemeHttps && uri.IsDefaultPort)
        {
            return uri.Host.Equals("htmlreader.example", StringComparison.OrdinalIgnoreCase);
        }
        return false;
    }

    public static string? RelativePathOf(Uri uri)
    {
        string absolutePath = uri.AbsolutePath;
        if (!absolutePath.StartsWith("/doc/", StringComparison.Ordinal))
        {
            return null;
        }
        string text = absolutePath;
        int length = "/doc/".Length;
        return Uri.UnescapeDataString(text.Substring(length, text.Length - length));
    }

    public static string? Resolve(string root, string relativePath)
    {
        string candidate;
        try
        {
            candidate = Path.GetFullPath(Path.Combine(root, relativePath.Replace('/', Path.DirectorySeparatorChar).TrimStart(Path.DirectorySeparatorChar)));
        }
        catch (Exception ex) when (((ex is ArgumentException || ex is NotSupportedException || ex is PathTooLongException) ? 1 : 0) != 0)
        {
            return null;
        }
        if (!PathUtil.IsSameOrInside(candidate, root))
        {
            return null;
        }
        if (Directory.Exists(candidate))
        {
            return new string[2] { "index.html", "index.htm" }.Select((string name) => Path.Combine(candidate, name)).FirstOrDefault(File.Exists);
        }
        if (!File.Exists(candidate))
        {
            return null;
        }
        return candidate;
    }
}
```

### 6.32 `HtmlReader.Ui.Reader/MimeTypes.cs`

```csharp
using System;
using System.Collections.Generic;
using System.IO;

namespace HtmlReader.Ui.Reader;

internal static class MimeTypes
{
    private static readonly Dictionary<string, string> ByExtension = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase)
    {
        [".html"] = "text/html",
        [".htm"] = "text/html",
        [".xhtml"] = "application/xhtml+xml",
        [".css"] = "text/css",
        [".js"] = "text/javascript",
        [".mjs"] = "text/javascript",
        [".json"] = "application/json",
        [".map"] = "application/json",
        [".txt"] = "text/plain",
        [".md"] = "text/plain",
        [".csv"] = "text/csv",
        [".xml"] = "application/xml",
        [".svg"] = "image/svg+xml",
        [".png"] = "image/png",
        [".jpg"] = "image/jpeg",
        [".jpeg"] = "image/jpeg",
        [".gif"] = "image/gif",
        [".webp"] = "image/webp",
        [".avif"] = "image/avif",
        [".bmp"] = "image/bmp",
        [".ico"] = "image/x-icon",
        [".woff"] = "font/woff",
        [".woff2"] = "font/woff2",
        [".ttf"] = "font/ttf",
        [".otf"] = "font/otf",
        [".mp3"] = "audio/mpeg",
        [".m4a"] = "audio/mp4",
        [".wav"] = "audio/wav",
        [".ogg"] = "audio/ogg",
        [".mp4"] = "video/mp4",
        [".webm"] = "video/webm",
        [".pdf"] = "application/pdf",
        [".wasm"] = "application/wasm"
    };

    public static string Of(string path)
    {
        if (!ByExtension.TryGetValue(Path.GetExtension(path), out string value))
        {
            return "application/octet-stream";
        }
        return value;
    }
}
```

### 6.33 `HtmlReader.Ui.Reader/ReaderSandbox.cs`

```csharp
using System;
using System.IO;
using System.Net;
using System.Text;
using System.Windows.Threading;
using Microsoft.Web.WebView2.Core;

namespace HtmlReader.Ui.Reader;

internal sealed class ReaderSandbox
{
    private const string ContentSecurityPolicy = "default-src 'self' data: blob: 'unsafe-inline' 'unsafe-eval'; connect-src 'self' data: blob:";

    private readonly CoreWebView2 web;

    private readonly string root;

    private readonly Dispatcher dispatcher;

    public bool ExternalMode { get; private set; }

    public event Action<Uri>? LinkRequested;

    public event Action<string>? FileDropped;

    public ReaderSandbox(CoreWebView2 web, string root, Dispatcher dispatcher)
    {
        this.web = web;
        this.root = root;
        this.dispatcher = dispatcher;
        web.AddWebResourceRequestedFilter("*", (CoreWebView2WebResourceContext)0, (CoreWebView2WebResourceRequestSourceKinds)(-1));
        web.WebResourceRequested += OnResourceRequested;
        web.NavigationStarting += OnNavigationStarting;
        web.FrameNavigationStarting += OnFrameNavigationStarting;
        web.NewWindowRequested += OnNewWindowRequested;
        web.LaunchingExternalUriScheme += OnLaunchingExternalUriScheme;
        web.PermissionRequested += delegate(object? _, CoreWebView2PermissionRequestedEventArgs e)
        {
            e.State = (CoreWebView2PermissionState)2;
        };
    }

    public void OpenExternal(Uri uri)
    {
        ExternalMode = true;
        web.Navigate(uri.AbsoluteUri);
    }

    private void OnNavigationStarting(object? sender, CoreWebView2NavigationStartingEventArgs e)
    {
        if (!Uri.TryCreate(e.Uri, UriKind.Absolute, out Uri uri))
        {
            return;
        }
        if (uri.IsFile)
        {
            e.Cancel = true;
            Post(delegate
            {
                this.FileDropped?.Invoke(uri.LocalPath);
            });
        }
        else if (LocalContent.IsLocal(uri))
        {
            ExternalMode = false;
        }
        else if (IsWeb(uri) && !ExternalMode)
        {
            e.Cancel = true;
            Post(delegate
            {
                this.LinkRequested?.Invoke(uri);
            });
        }
    }

    private void OnFrameNavigationStarting(object? sender, CoreWebView2NavigationStartingEventArgs e)
    {
        if (Uri.TryCreate(e.Uri, UriKind.Absolute, out Uri result) && (result.IsFile || (IsWeb(result) && !LocalContent.IsLocal(result) && !ExternalMode)))
        {
            e.Cancel = true;
        }
    }

    private void OnNewWindowRequested(object? sender, CoreWebView2NewWindowRequestedEventArgs e)
    {
        e.Handled = true;
        if (!Uri.TryCreate(e.Uri, UriKind.Absolute, out Uri uri) || uri.IsFile || uri.Scheme == "about")
        {
            return;
        }
        if (LocalContent.IsLocal(uri) || (IsWeb(uri) && ExternalMode))
        {
            Post(delegate
            {
                web.Navigate(uri.AbsoluteUri);
            });
        }
        else
        {
            Post(delegate
            {
                this.LinkRequested?.Invoke(uri);
            });
        }
    }

    private void OnLaunchingExternalUriScheme(object? sender, CoreWebView2LaunchingExternalUriSchemeEventArgs e)
    {
        e.Cancel = true;
        if (Uri.TryCreate(e.Uri, UriKind.Absolute, out Uri uri))
        {
            Post(delegate
            {
                this.LinkRequested?.Invoke(uri);
            });
        }
    }

    private void OnResourceRequested(object? sender, CoreWebView2WebResourceRequestedEventArgs e)
    {
        if (!Uri.TryCreate(e.Request.Uri, UriKind.Absolute, out Uri result))
        {
            return;
        }
        if (LocalContent.IsLocal(result))
        {
            e.Response = (ExternalMode ? Status(403, "Forbidden") : ServeLocal(result));
            return;
        }
        bool flag = !ExternalMode;
        if (flag)
        {
            bool flag2;
            switch (result.Scheme)
            {
            case "http":
            case "https":
            case "ws":
            case "wss":
                flag2 = true;
                break;
            default:
                flag2 = false;
                break;
            }
            flag = flag2;
        }
        if (flag)
        {
            e.Response = Status(403, "Forbidden");
        }
    }

    private CoreWebView2WebResourceResponse ServeLocal(Uri uri)
    {
        string text = LocalContent.RelativePathOf(uri);
        string text2 = ((text == null) ? null : LocalContent.Resolve(root, text));
        if (text2 == null)
        {
            return NotFound(text ?? uri.AbsolutePath);
        }
        try
        {
            FileStream fileStream = new FileStream(text2, FileMode.Open, FileAccess.Read, FileShare.ReadWrite | FileShare.Delete);
            string text3 = "Content-Type: " + MimeTypes.Of(text2) + "\r\nCache-Control: no-cache\r\nContent-Security-Policy: default-src 'self' data: blob: 'unsafe-inline' 'unsafe-eval'; connect-src 'self' data: blob:\r\nX-DNS-Prefetch-Control: off";
            return web.Environment.CreateWebResourceResponse((Stream)fileStream, 200, "OK", text3);
        }
        catch (Exception ex) when (((ex is IOException || ex is UnauthorizedAccessException) ? 1 : 0) != 0)
        {
            return NotFound(text);
        }
    }

    private CoreWebView2WebResourceResponse NotFound(string path)
    {
        string s = "<!doctype html><meta charset=\"utf-8\"><meta name=\"color-scheme\" content=\"light dark\"><title>No encontrado</title><body style=\"font-family:'Segoe UI',sans-serif;margin:48px;line-height:1.5\"><h2 style=\"font-weight:600\">No se encuentra el archivo</h2><p><code>" + WebUtility.HtmlEncode(path) + "</code> no está en la carpeta vinculada.</p></body>";
        return web.Environment.CreateWebResourceResponse((Stream)new MemoryStream(Encoding.UTF8.GetBytes(s)), 404, "Not Found", "Content-Type: text/html; charset=utf-8");
    }

    private CoreWebView2WebResourceResponse Status(int code, string reason)
    {
        return web.Environment.CreateWebResourceResponse((Stream)null, code, reason, "");
    }

    private void Post(Action action)
    {
        dispatcher.InvokeAsync(action);
    }

    private static bool IsWeb(Uri uri)
    {
        string scheme = uri.Scheme;
        if (scheme == "http" || scheme == "https")
        {
            return true;
        }
        return false;
    }
}
```

### 6.34 `ui/reader/readerview.xaml`

```xml
<UserControl x:Class="HtmlReader.Ui.Reader.ReaderView" xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" xmlns:c="clr-namespace:HtmlReader.Ui.Components" xmlns:wv2="clr-namespace:Microsoft.Web.WebView2.Wpf;assembly=Microsoft.Web.WebView2.Wpf" xmlns:reader="clr-namespace:HtmlReader.Ui.Reader">
  <Grid>
    <Grid.RowDefinitions>
      <RowDefinition Height="Auto" />
      <RowDefinition Height="Auto" />
      <RowDefinition Height="2" />
      <RowDefinition />
    </Grid.RowDefinitions>
    <c:AccentBar x:Name="Bar" Back="OnBack" ShowBack="True">
      <c:AccentBar.Actions>
        <StackPanel Orientation="Horizontal">
          <Button Style="{StaticResource BarButton}" Content="" ToolTip="Pantalla completa (F11)" AutomationProperties.Name="Pantalla completa" Click="OnFullscreen" />
          <Button Style="{StaticResource BarButton}" Content="" ToolTip="Ajustes" AutomationProperties.Name="Ajustes" Click="OnSettings" />
        </StackPanel>
      </c:AccentBar.Actions>
    </c:AccentBar>
    <Border Name="ExternalBanner" Grid.Row="1" Padding="14,4,6,4" Background="{DynamicResource BannerBrush}" Visibility="Collapsed">
      <DockPanel>
        <Button DockPanel.Dock="Right" Style="{StaticResource TextButton}" Foreground="{DynamicResource OnBannerBrush}" Content="Volver al documento" Click="OnReturnToDocument" />
        <TextBlock Text="" FontFamily="{StaticResource IconFont}" FontSize="14" Foreground="{DynamicResource OnBannerBrush}" VerticalAlignment="Center" />
        <TextBlock Name="ExternalText" Margin="10,0,0,0" VerticalAlignment="Center" Foreground="{DynamicResource OnBannerBrush}" TextTrimming="CharacterEllipsis" />
      </DockPanel>
    </Border>
    <ProgressBar Name="Progress" Grid.Row="2" Style="{StaticResource ThinProgress}" Visibility="Collapsed" />
    <wv2:WebView2 Name="Web" Grid.Row="3" />
    <c:MessageState x:Name="ErrorState" Grid.Row="3" Glyph="" Visibility="Collapsed" />
  </Grid>
</UserControl>
```

### 6.35 `HtmlReader.Ui.Reader/ReaderView.cs`

```csharp
using System;
using System.CodeDom.Compiler;
using System.ComponentModel;
using System.Diagnostics;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Interop;
using System.Windows.Markup;
using System.Windows.Threading;
using HtmlReader.Ui.Components;
using HtmlReader.Ui.Theme;
using Microsoft.Web.WebView2.Core;
using Microsoft.Web.WebView2.Wpf;

namespace HtmlReader.Ui.Reader;

public class ReaderView : UserControl, IDisposable, IComponentConnector
{
    private const string EscapeScript = "document.addEventListener('keydown', e => { if (e.key === 'Escape' && !e.defaultPrevented && !document.fullscreenElement) window.chrome.webview.postMessage('escape'); });";

    private readonly string root;

    private readonly string relativePath;

    private readonly string fallbackTitle;

    private ReaderSandbox? sandbox;

    private string? lastLocalUrl;

    private bool started;

    private bool disposed;

    private bool promptOpen;

    private bool externalPage;

    private bool chromeVisible = true;

    internal AccentBar Bar;

    internal Border ExternalBanner;

    internal TextBlock ExternalText;

    internal ProgressBar Progress;

    internal WebView2 Web;

    internal MessageState ErrorState;

    private bool _contentLoaded;

    public string DocumentTitle { get; private set; }

    public event Action? CloseRequested;

    public event Action? SettingsRequested;

    public event Action? TitleChanged;

    public event Action<bool>? FullscreenRequested;

    public event Action<string>? FileDropped;

    public event Action<string>? Message;

    public ReaderView(string root, string relativePath)
    {
        InitializeComponent();
        this.root = root;
        this.relativePath = relativePath;
        fallbackTitle = Path.GetFileNameWithoutExtension(relativePath.Split('/')[^1]);
        string documentTitle = (Bar.Title = fallbackTitle);
        DocumentTitle = documentTitle;
        ((FrameworkElement)this).Loaded += new RoutedEventHandler(OnLoaded);
        ThemeManager.Applied += ApplyColorScheme;
    }

    public void GoBack()
    {
        CoreWebView2 coreWebView = Web.CoreWebView2;
        if (coreWebView != null && coreWebView.CanGoBack)
        {
            Web.CoreWebView2.GoBack();
        }
        else
        {
            this.CloseRequested?.Invoke();
        }
    }

    public void SetChromeVisible(bool visible)
    {
        chromeVisible = visible;
        ((UIElement)Bar).Visibility = (Visibility)((!visible) ? 2 : 0);
        UpdateBanner();
    }

    public void Dispose()
    {
        if (!disposed)
        {
            disposed = true;
            ThemeManager.Applied -= ApplyColorScheme;
            ((HwndHost)Web).Dispose();
        }
    }

    private async void OnLoaded(object sender, RoutedEventArgs e)
    {
        if (started)
        {
            return;
        }
        started = true;
        try
        {
            WebView2 web = Web;
            await web.EnsureCoreWebView2Async(await WebViewEnvironment.GetAsync());
        }
        catch (WebView2RuntimeNotFoundException)
        {
            ShowError("Falta Microsoft Edge WebView2", "HTML Reader lo usa para mostrar los documentos. Viene con Windows 11; en Windows 10 instala \"WebView2 Runtime\" desde la web de Microsoft y vuelve a abrir la app.");
            return;
        }
        catch (Exception ex2) when (!disposed)
        {
            ShowError("No se pudo abrir el lector", ex2.Message);
            return;
        }
        if (disposed)
        {
            return;
        }
        CoreWebView2 core = Web.CoreWebView2;
        Configure(core.Settings);
        ApplyColorScheme();
        sandbox = new ReaderSandbox(core, root, ((DispatcherObject)this).Dispatcher);
        sandbox.LinkRequested += OnLinkRequested;
        sandbox.FileDropped += delegate(string path)
        {
            this.FileDropped?.Invoke(path);
        };
        core.DocumentTitleChanged += delegate
        {
            UpdateTitle();
        };
        core.SourceChanged += delegate
        {
            UpdateLocation();
        };
        core.NavigationStarting += delegate(object? _, CoreWebView2NavigationStartingEventArgs args)
        {
            if (!args.Cancel)
            {
                ((UIElement)Progress).Visibility = (Visibility)0;
            }
        };
        core.NavigationCompleted += delegate
        {
            ((UIElement)Progress).Visibility = (Visibility)2;
        };
        core.ContainsFullScreenElementChanged += delegate
        {
            this.FullscreenRequested?.Invoke(core.ContainsFullScreenElement);
        };
        core.WebMessageReceived += delegate(object? _, CoreWebView2WebMessageReceivedEventArgs args)
        {
            try
            {
                if (args.TryGetWebMessageAsString() == "escape")
                {
                    this.FullscreenRequested?.Invoke(obj: false);
                }
            }
            catch (ArgumentException)
            {
            }
        };
        await core.AddScriptToExecuteOnDocumentCreatedAsync("document.addEventListener('keydown', e => { if (e.key === 'Escape' && !e.defaultPrevented && !document.fullscreenElement) window.chrome.webview.postMessage('escape'); });");
        if (!disposed)
        {
            core.Navigate(LocalContent.UrlFor(relativePath));
        }
    }

    private static void Configure(CoreWebView2Settings settings)
    {
        settings.AreDevToolsEnabled = false;
        settings.AreHostObjectsAllowed = false;
        settings.IsWebMessageEnabled = true;
        settings.IsStatusBarEnabled = true;
        settings.IsPasswordAutosaveEnabled = false;
        settings.IsGeneralAutofillEnabled = false;
        settings.IsReputationCheckingRequired = false;
    }

    private void ApplyColorScheme()
    {
        CoreWebView2 coreWebView = Web.CoreWebView2;
        if (coreWebView != null)
        {
            coreWebView.Profile.PreferredColorScheme = (CoreWebView2PreferredColorScheme)((!ThemeManager.IsDark) ? 1 : 2);
        }
    }

    private void OnLinkRequested(Uri uri)
    {
        if (promptOpen || disposed || sandbox == null)
        {
            return;
        }
        Window window = Window.GetWindow((DependencyObject)(object)this);
        if (window == null)
        {
            return;
        }
        promptOpen = true;
        try
        {
            string scheme = uri.Scheme;
            if ((scheme == "http" || scheme == "https") ? true : false)
            {
                switch (PromptDialog.Show(window, "\ue774", "¿Abrir enlace externo?", "Este enlace lleva a Internet. HTML Reader funciona sin conexión y solo se conecta si tú lo permites.", uri.AbsoluteUri, "Abrir aquí", "Abrir en el navegador", "Cancelar"))
                {
                case 0:
                    sandbox.OpenExternal(uri);
                    break;
                case 1:
                    OpenWithSystem(uri);
                    break;
                }
                return;
            }
            scheme = uri.Scheme;
            if ((scheme == "mailto" || scheme == "tel") ? true : false)
            {
                if (PromptDialog.Show(window, "\ue8a7", "¿Abrir con otra aplicación?", "Este enlace se abrirá con la aplicación predeterminada de Windows.", uri.OriginalString, "Abrir", "Cancelar") == 0)
                {
                    OpenWithSystem(uri);
                }
            }
            else
            {
                this.Message?.Invoke("Los enlaces \"" + uri.Scheme + ":\" no se pueden abrir desde un documento.");
            }
        }
        finally
        {
            promptOpen = false;
        }
    }

    private void OpenWithSystem(Uri uri)
    {
        try
        {
            Process.Start(new ProcessStartInfo(uri.AbsoluteUri)
            {
                UseShellExecute = true
            });
        }
        catch (Exception ex) when (((ex is Win32Exception || ex is InvalidOperationException) ? 1 : 0) != 0)
        {
            this.Message?.Invoke("Windows no tiene ninguna aplicación para abrir este enlace.");
        }
    }

    private void UpdateLocation()
    {
        if (Uri.TryCreate(Web.CoreWebView2.Source, UriKind.Absolute, out Uri result))
        {
            if (LocalContent.IsLocal(result))
            {
                lastLocalUrl = result.AbsoluteUri;
            }
            bool flag = !LocalContent.IsLocal(result);
            if (flag)
            {
                string scheme = result.Scheme;
                bool flag2 = ((scheme == "http" || scheme == "https") ? true : false);
                flag = flag2;
            }
            externalPage = flag;
            ExternalText.Text = "Página de Internet: " + result.Host;
            UpdateBanner();
        }
    }

    private void UpdateBanner()
    {
        ((UIElement)ExternalBanner).Visibility = (Visibility)((!externalPage || !chromeVisible) ? 2 : 0);
    }

    private void UpdateTitle()
    {
        string text = Web.CoreWebView2.DocumentTitle?.Trim();
        if (string.IsNullOrEmpty(text) || text.Contains("htmlreader.example", StringComparison.OrdinalIgnoreCase) || Uri.IsWellFormedUriString(text, UriKind.Absolute))
        {
            text = ((externalPage && Uri.TryCreate(Web.CoreWebView2.Source, UriKind.Absolute, out Uri result)) ? result.Host : fallbackTitle);
        }
        string documentTitle = (Bar.Title = text);
        DocumentTitle = documentTitle;
        this.TitleChanged?.Invoke();
    }

    private void ShowError(string title, string body)
    {
        ((UIElement)Web).Visibility = (Visibility)2;
        ErrorState.Heading = title;
        ErrorState.Body = body;
        ((UIElement)ErrorState).Visibility = (Visibility)0;
    }

    private void OnBack(object sender, RoutedEventArgs e)
    {
        GoBack();
    }

    private void OnFullscreen(object sender, RoutedEventArgs e)
    {
        this.FullscreenRequested?.Invoke(obj: true);
    }

    private void OnSettings(object sender, RoutedEventArgs e)
    {
        this.SettingsRequested?.Invoke();
    }

    private void OnReturnToDocument(object sender, RoutedEventArgs e)
    {
        CoreWebView2 coreWebView = Web.CoreWebView2;
        if (coreWebView != null)
        {
            coreWebView.Navigate(lastLocalUrl ?? LocalContent.UrlFor(relativePath));
        }
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    public void InitializeComponent()
    {
        if (!_contentLoaded)
        {
            _contentLoaded = true;
            Uri uri = new Uri("/HtmlReader;component/ui/reader/readerview.xaml", UriKind.Relative);
            Application.LoadComponent((object)this, uri);
        }
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    internal Delegate _CreateDelegate(Type delegateType, string handler)
    {
        return Delegate.CreateDelegate(delegateType, this, handler);
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    [EditorBrowsable(EditorBrowsableState.Never)]
    void IComponentConnector.Connect(int connectionId, object target)
    {
        switch (connectionId)
        {
        case 1:
            Bar = (AccentBar)target;
            break;
        case 2:
            ((ButtonBase)(Button)target).Click += new RoutedEventHandler(OnFullscreen);
            break;
        case 3:
            ((ButtonBase)(Button)target).Click += new RoutedEventHandler(OnSettings);
            break;
        case 4:
            ExternalBanner = (Border)target;
            break;
        case 5:
            ((ButtonBase)(Button)target).Click += new RoutedEventHandler(OnReturnToDocument);
            break;
        case 6:
            ExternalText = (TextBlock)target;
            break;
        case 7:
            Progress = (ProgressBar)target;
            break;
        case 8:
            Web = (WebView2)target;
            break;
        case 9:
            ErrorState = (MessageState)target;
            break;
        default:
            _contentLoaded = true;
            break;
        }
    }
}
```

### 6.36 `HtmlReader.Ui.Settings/ThemeOption.cs`

```csharp
using System;
using HtmlReader.Data;

namespace HtmlReader.Ui.Settings;

public sealed class ThemeOption(ThemeMode mode, Action<ThemeMode> select) : ObservableObject()
{
    private bool selected;

    public string Label => mode.Label();

    public bool IsSelected
    {
        get
        {
            return selected;
        }
        set
        {
            if (Set(ref selected, value, "IsSelected") && value)
            {
                select(mode);
            }
        }
    }

    internal void Sync(ThemeMode current)
    {
        selected = current == mode;
        Raise("IsSelected");
    }
}
```

### 6.37 `HtmlReader.Ui.Settings/AccentOption.cs`

```csharp
using System.Windows;
using System.Windows.Media;
using HtmlReader.Data;
using HtmlReader.Ui.Theme;

namespace HtmlReader.Ui.Settings;

public sealed class AccentOption(AccentColor accent) : ObservableObject()
{
    private bool selected;

    public AccentColor Accent => accent;

    public string Label => accent.Label();

    public Brush Swatch { get; } = Frozen(ThemeManager.FromRgb(accent.Rgb()));

    public Brush CheckBrush { get; } = Frozen(ThemeManager.IsLight(ThemeManager.FromRgb(accent.Rgb())) ? Color.FromRgb((byte)20, (byte)23, (byte)28) : Colors.White);

    public bool IsSelected
    {
        get
        {
            return selected;
        }
        internal set
        {
            Set(ref selected, value, "IsSelected");
        }
    }

    private static Brush Frozen(Color color)
    {
        SolidColorBrush val = new SolidColorBrush(color);
        ((Freezable)val).Freeze();
        return (Brush)val;
    }
}
```

### 6.38 `HtmlReader.Ui.Settings/SettingsViewModel.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Windows.Input;
using HtmlReader.Data;

namespace HtmlReader.Ui.Settings;

public sealed class SettingsViewModel : ObservableObject, IDisposable
{
    private readonly SettingsStore settings;

    public IReadOnlyList<ThemeOption> Themes { get; }

    public IReadOnlyList<AccentOption> Accents { get; }

    public ICommand SelectAccent { get; }

    public string AccentLabel => settings.Current.Accent.Label();

    public string? FolderPath => settings.Current.FolderPath;

    public bool HasFolder => FolderPath != null;

    public string FolderText => FolderPath ?? "Ninguna carpeta vinculada";

    public string Version => "Versión " + (typeof(App).Assembly.GetName().Version?.ToString(3) ?? "1.0.0");

    public SettingsViewModel(SettingsStore settings)
    {
        this.settings = settings;
        Themes = (from mode in Enum.GetValues<ThemeMode>()
            select new ThemeOption(mode, delegate(ThemeMode selected)
            {
                settings.Update((AppSettings s) => s with
                {
                    Theme = selected
                });
            })).ToList();
        Accents = (from accent in Enum.GetValues<AccentColor>()
            select new AccentOption(accent)).ToList();
        SelectAccent = new RelayCommand(delegate(object? parameter)
        {
            if (parameter is AccentColor)
            {
                AccentColor accent = (AccentColor)parameter;
                settings.Update((AppSettings s) => s with
                {
                    Accent = accent
                });
            }
        });
        settings.Changed += OnChanged;
        OnChanged(settings.Current);
    }

    public void Dispose()
    {
        settings.Changed -= OnChanged;
    }

    private void OnChanged(AppSettings current)
    {
        foreach (ThemeOption theme in Themes)
        {
            theme.Sync(current.Theme);
        }
        foreach (AccentOption accent in Accents)
        {
            accent.IsSelected = accent.Accent == current.Accent;
        }
        Raise("AccentLabel");
        Raise("FolderPath");
        Raise("HasFolder");
        Raise("FolderText");
    }
}
```

### 6.39 `ui/settings/settingsview.xaml`

```xml
<UserControl x:Class="HtmlReader.Ui.Settings.SettingsView" xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" xmlns:c="clr-namespace:HtmlReader.Ui.Components" xmlns:settings="clr-namespace:HtmlReader.Ui.Settings">
  <Grid>
    <Grid.RowDefinitions>
      <RowDefinition Height="Auto" />
      <RowDefinition />
    </Grid.RowDefinitions>
    <c:AccentBar Back="OnBack" Title="Ajustes" ShowBack="True" />
    <ScrollViewer Grid.Row="1" VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Disabled">
      <StackPanel MaxWidth="720" Margin="24,4,24,32">
        <TextBlock Text="Apariencia" Style="{StaticResource SectionHeader}" />
        <Border Style="{StaticResource Card}">
          <StackPanel>
            <TextBlock Text="Tema" Style="{StaticResource ItemTitle}" />
            <ItemsControl Margin="0,12,0,0" Focusable="False" ItemsSource="{Binding Themes}">
              <ItemsControl.ItemsPanel>
                <ItemsPanelTemplate>
                  <StackPanel Orientation="Horizontal" />
                </ItemsPanelTemplate>
              </ItemsControl.ItemsPanel>
              <ItemsControl.ItemTemplate>
                <DataTemplate>
                  <RadioButton Style="{StaticResource ChoiceRadio}" GroupName="ThemeMode" Margin="0,0,28,0" Content="{Binding Label}" IsChecked="{Binding IsSelected, Mode=TwoWay}" />
                </DataTemplate>
              </ItemsControl.ItemTemplate>
            </ItemsControl>
            <Border Height="1" Margin="0,18" Background="{DynamicResource OutlineBrush}" />
            <TextBlock Text="Color dominante" Style="{StaticResource ItemTitle}" />
            <ItemsControl Margin="-4,10,0,0" Focusable="False" ItemsSource="{Binding Accents}">
              <ItemsControl.ItemsPanel>
                <ItemsPanelTemplate>
                  <WrapPanel />
                </ItemsPanelTemplate>
              </ItemsControl.ItemsPanel>
              <ItemsControl.ItemTemplate>
                <DataTemplate>
                  <Button Width="44" Height="44" Margin="0,0,2,2" FocusVisualStyle="{StaticResource FocusRing}" ToolTip="{Binding Label}" AutomationProperties.Name="{Binding Label}" Command="{Binding DataContext.SelectAccent, RelativeSource={RelativeSource AncestorType=UserControl}}" CommandParameter="{Binding Accent}">
                    <Control.Template>
                      <ControlTemplate TargetType="{x:Type Button}">
                        <Grid Background="#00FFFFFF">
                          <Ellipse Name="Hover" Margin="2" Stroke="{DynamicResource OutlineBrush}" StrokeThickness="2" Visibility="Collapsed" />
                          <Ellipse Margin="2" Stroke="{DynamicResource OnSurfaceBrush}" StrokeThickness="2" Visibility="{Binding IsSelected, Converter={StaticResource BoolToVisibility}}" />
                          <Ellipse Margin="7" Fill="{Binding Swatch}" />
                          <TextBlock Text="" FontFamily="{StaticResource IconFont}" FontSize="14" HorizontalAlignment="Center" VerticalAlignment="Center" Foreground="{Binding CheckBrush}" Visibility="{Binding IsSelected, Converter={StaticResource BoolToVisibility}}" />
                        </Grid>
                        <ControlTemplate.Triggers>
                          <Trigger Property="UIElement.IsMouseOver" Value="True">
                            <Setter TargetName="Hover" Property="UIElement.Visibility" Value="Visible" />
                          </Trigger>
                        </ControlTemplate.Triggers>
                      </ControlTemplate>
                    </Control.Template>
                  </Button>
                </DataTemplate>
              </ItemsControl.ItemTemplate>
            </ItemsControl>
            <TextBlock Margin="0,6,0,0" FontWeight="SemiBold" Text="{Binding AccentLabel}" />
            <TextBlock Margin="0,4,0,0" Style="{StaticResource SupportingText}" Text="Se aplica a la barra superior, los botones y el icono de la app: el de la ventana y los accesos directos del menú Inicio, el escritorio y la barra de tareas." />
          </StackPanel>
        </Border>
        <TextBlock Text="Carpeta vinculada" Style="{StaticResource SectionHeader}" />
        <Border Style="{StaticResource Card}">
          <Grid>
            <Grid.ColumnDefinitions>
              <ColumnDefinition Width="Auto" />
              <ColumnDefinition />
            </Grid.ColumnDefinitions>
            <Border Width="38" Height="38" VerticalAlignment="Top" CornerRadius="9" Background="{DynamicResource AccentContainerBrush}">
              <TextBlock Text="" FontFamily="{StaticResource IconFont}" FontSize="16" Foreground="{DynamicResource AccentTextBrush}" HorizontalAlignment="Center" VerticalAlignment="Center" />
            </Border>
            <StackPanel Grid.Column="1" Margin="14,0,0,0">
              <TextBlock FontSize="14" TextWrapping="Wrap" Text="{Binding FolderText}" />
              <TextBlock Margin="0,4,0,0" Style="{StaticResource SupportingText}" Text="La biblioteca muestra sus archivos .html y .htm. Los HTML que arrastres a la ventana se guardan aquí." />
              <StackPanel Margin="0,14,0,0" Orientation="Horizontal">
                <Button Style="{StaticResource TonalButton}" Content="Cambiar carpeta" Click="OnPickFolder" />
                <Button Style="{StaticResource TextButton}" Content="Abrir en el Explorador" Margin="8,0,0,0" Visibility="{Binding HasFolder, Converter={StaticResource BoolToVisibility}}" Click="OnOpenFolder" />
              </StackPanel>
            </StackPanel>
          </Grid>
        </Border>
        <TextBlock Text="Acerca de" Style="{StaticResource SectionHeader}" />
        <Border Style="{StaticResource Card}">
          <StackPanel>
            <TextBlock Text="HTML Reader" Style="{StaticResource ItemTitle}" />
            <TextBlock Margin="0,2,0,0" Style="{StaticResource SupportingText}" Text="{Binding Version}" />
            <TextBlock Margin="0,10,0,0" Style="{StaticResource SupportingText}" Text="Los documentos se abren sin conexión, desde tu carpeta. Los enlaces a Internet solo se abren si lo confirmas." />
          </StackPanel>
        </Border>
      </StackPanel>
    </ScrollViewer>
  </Grid>
</UserControl>
```

### 6.40 `HtmlReader.Ui.Settings/SettingsView.cs`

```csharp
using System;
using System.CodeDom.Compiler;
using System.ComponentModel;
using System.Diagnostics;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Markup;

namespace HtmlReader.Ui.Settings;

public class SettingsView : UserControl, IDisposable, IComponentConnector
{
    private bool _contentLoaded;

    private SettingsViewModel Model => (SettingsViewModel)((FrameworkElement)this).DataContext;

    public event Action? BackRequested;

    public event Action? PickFolderRequested;

    public SettingsView()
    {
        InitializeComponent();
    }

    public void Dispose()
    {
        Model.Dispose();
    }

    private void OnBack(object sender, RoutedEventArgs e)
    {
        this.BackRequested?.Invoke();
    }

    private void OnPickFolder(object sender, RoutedEventArgs e)
    {
        this.PickFolderRequested?.Invoke();
    }

    private void OnOpenFolder(object sender, RoutedEventArgs e)
    {
        string folderPath = Model.FolderPath;
        if (folderPath != null && Directory.Exists(folderPath))
        {
            Process.Start(new ProcessStartInfo("explorer.exe", "\"" + folderPath + "\"")
            {
                UseShellExecute = true
            });
        }
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    public void InitializeComponent()
    {
        if (!_contentLoaded)
        {
            _contentLoaded = true;
            Uri uri = new Uri("/HtmlReader;component/ui/settings/settingsview.xaml", UriKind.Relative);
            Application.LoadComponent((object)this, uri);
        }
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    internal Delegate _CreateDelegate(Type delegateType, string handler)
    {
        return Delegate.CreateDelegate(delegateType, this, handler);
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    [EditorBrowsable(EditorBrowsableState.Never)]
    void IComponentConnector.Connect(int connectionId, object target)
    {
        switch (connectionId)
        {
        case 1:
            ((ButtonBase)(Button)target).Click += new RoutedEventHandler(OnPickFolder);
            break;
        case 2:
            ((ButtonBase)(Button)target).Click += new RoutedEventHandler(OnOpenFolder);
            break;
        default:
            _contentLoaded = true;
            break;
        }
    }
}
```

### 6.41 `ui/components/promptdialog.xaml`

```xml
<Window x:Class="HtmlReader.Ui.Components.PromptDialog" xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" Width="480" SizeToContent="Height" ResizeMode="NoResize" ShowInTaskbar="False" WindowStartupLocation="CenterOwner" Background="{DynamicResource SurfaceBrush}" Foreground="{DynamicResource OnSurfaceBrush}" FontFamily="{StaticResource UiFont}" FontSize="13" UseLayoutRounding="True" xmlns:components="clr-namespace:HtmlReader.Ui.Components;assembly=HtmlReader">
  <WindowChrome.WindowChrome>
    <WindowChrome CaptionHeight="0" GlassFrameThickness="1" ResizeBorderThickness="0" UseAeroCaptionButtons="False" />
  </WindowChrome.WindowChrome>
  <Border BorderBrush="{DynamicResource OutlineBrush}" BorderThickness="1" Padding="24,22,24,20">
    <StackPanel>
      <StackPanel Orientation="Horizontal">
        <Border Width="36" Height="36" CornerRadius="18" Background="{DynamicResource AccentContainerBrush}">
          <TextBlock Name="GlyphText" FontFamily="{StaticResource IconFont}" FontSize="16" Foreground="{DynamicResource AccentTextBrush}" HorizontalAlignment="Center" VerticalAlignment="Center" />
        </Border>
        <TextBlock Name="TitleText" Margin="12,0,0,0" VerticalAlignment="Center" FontSize="17" FontWeight="SemiBold" TextWrapping="Wrap" />
      </StackPanel>
      <TextBlock Name="BodyText" Margin="0,14,0,0" LineHeight="20" TextWrapping="Wrap" Foreground="{DynamicResource OnSurfaceVariantBrush}" />
      <Border Name="DetailBox" Margin="0,12,0,0" Padding="10,8" CornerRadius="6" Background="{DynamicResource SurfaceVariantBrush}">
        <TextBlock Name="DetailText" FontFamily="Cascadia Mono, Consolas" FontSize="12" TextWrapping="Wrap" />
      </Border>
      <StackPanel Name="ButtonsPanel" Margin="0,20,0,0" HorizontalAlignment="Right" Orientation="Horizontal" />
    </StackPanel>
  </Border>
</Window>
```

### 6.42 `HtmlReader.Ui.Components/PromptDialog.cs`

```csharp
using System;
using System.CodeDom.Compiler;
using System.ComponentModel;
using System.Diagnostics;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Input;
using System.Windows.Interop;
using System.Windows.Markup;
using HtmlReader.Native;
using HtmlReader.Ui.Theme;

namespace HtmlReader.Ui.Components;

public class PromptDialog : Window, IComponentConnector
{
    private int result = -1;

    internal TextBlock GlyphText;

    internal TextBlock TitleText;

    internal TextBlock BodyText;

    internal Border DetailBox;

    internal TextBlock DetailText;

    internal StackPanel ButtonsPanel;

    private bool _contentLoaded;

    private PromptDialog()
    {
        InitializeComponent();
        ((Window)this).SourceInitialized += delegate
        {
            NativeMethods.StyleFrame(new WindowInteropHelper((Window)(object)this).Handle, ThemeManager.IsDark);
        };
        ((UIElement)this).PreviewKeyDown += (KeyEventHandler)delegate(object _, KeyEventArgs e)
        {
            if ((int)e.Key == 13)
            {
                ((RoutedEventArgs)e).Handled = true;
                ((Window)this).Close();
            }
        };
    }

    public static int Show(Window owner, string glyph, string title, string body, string? detail, params string[] buttons)
    {
        PromptDialog promptDialog = new PromptDialog();
        ((Window)promptDialog).Owner = owner;
        ((Window)promptDialog).Title = title;
        PromptDialog dialog = promptDialog;
        dialog.GlyphText.Text = glyph;
        dialog.TitleText.Text = title;
        dialog.BodyText.Text = body;
        if (detail == null)
        {
            ((UIElement)dialog.DetailBox).Visibility = (Visibility)2;
        }
        else
        {
            dialog.DetailText.Text = detail;
        }
        for (int i = 0; i < buttons.Length; i++)
        {
            int index = i;
            string text = ((i == 0) ? "PrimaryButton" : ((i == buttons.Length - 1) ? "TextButton" : "TonalButton"));
            Button val = new Button
            {
                Content = buttons[i],
                Style = (Style)((FrameworkElement)dialog).FindResource((object)text),
                Margin = new Thickness((double)((i != 0) ? 8 : 0), 0.0, 0.0, 0.0),
                IsDefault = (i == 0)
            };
            ((ButtonBase)val).Click += (RoutedEventHandler)delegate
            {
                dialog.result = index;
                ((Window)dialog).Close();
            };
            ((Panel)dialog.ButtonsPanel).Children.Add((UIElement)(object)val);
        }
        ((FrameworkElement)dialog).Loaded += (RoutedEventHandler)delegate
        {
            UIElement obj = ((Panel)dialog.ButtonsPanel).Children[0];
            UIElement obj2 = ((obj is Button) ? obj : null);
            if (obj2 != null)
            {
                obj2.Focus();
            }
        };
        ((Window)dialog).ShowDialog();
        return dialog.result;
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    public void InitializeComponent()
    {
        if (!_contentLoaded)
        {
            _contentLoaded = true;
            Uri uri = new Uri("/HtmlReader;component/ui/components/promptdialog.xaml", UriKind.Relative);
            Application.LoadComponent((object)this, uri);
        }
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    [EditorBrowsable(EditorBrowsableState.Never)]
    void IComponentConnector.Connect(int connectionId, object target)
    {
        switch (connectionId)
        {
        case 1:
            GlyphText = (TextBlock)target;
            break;
        case 2:
            TitleText = (TextBlock)target;
            break;
        case 3:
            BodyText = (TextBlock)target;
            break;
        case 4:
            DetailBox = (Border)target;
            break;
        case 5:
            DetailText = (TextBlock)target;
            break;
        case 6:
            ButtonsPanel = (StackPanel)target;
            break;
        default:
            _contentLoaded = true;
            break;
        }
    }
}
```

### 6.43 `ui/components/messagestate.xaml`

```xml
<UserControl x:Class="HtmlReader.Ui.Components.MessageState" xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" x:Name="Root" xmlns:components="clr-namespace:HtmlReader.Ui.Components;assembly=HtmlReader">
  <StackPanel MaxWidth="420" Margin="24" HorizontalAlignment="Center" VerticalAlignment="Center">
    <Border Width="72" Height="72" HorizontalAlignment="Center" CornerRadius="36" Background="{DynamicResource AccentContainerBrush}">
      <TextBlock FontFamily="{StaticResource IconFont}" FontSize="30" Foreground="{DynamicResource AccentTextBrush}" HorizontalAlignment="Center" VerticalAlignment="Center" Text="{Binding Glyph, ElementName=Root}" />
    </Border>
    <TextBlock Margin="0,18,0,0" FontSize="18" FontWeight="SemiBold" TextAlignment="Center" TextWrapping="Wrap" Text="{Binding Heading, ElementName=Root}" />
    <TextBlock Margin="0,8,0,0" FontSize="13" LineHeight="20" Foreground="{DynamicResource OnSurfaceVariantBrush}" TextAlignment="Center" TextWrapping="Wrap" Text="{Binding Body, ElementName=Root}" />
    <Button Style="{StaticResource PrimaryButton}" Margin="0,20,0,0" HorizontalAlignment="Center" Content="{Binding ActionText, ElementName=Root}" Visibility="{Binding ActionText, ElementName=Root, Converter={StaticResource EmptyToCollapsed}}" Click="OnAction" />
  </StackPanel>
</UserControl>
```

### 6.44 `HtmlReader.Ui.Components/MessageState.cs`

```csharp
using System;
using System.CodeDom.Compiler;
using System.ComponentModel;
using System.Diagnostics;
using System.Runtime.CompilerServices;
using System.Threading;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Markup;

namespace HtmlReader.Ui.Components;

public class MessageState : UserControl, IComponentConnector
{
    public static readonly DependencyProperty GlyphProperty = Register("Glyph");

    public static readonly DependencyProperty HeadingProperty = Register("Heading");

    public static readonly DependencyProperty BodyProperty = Register("Body");

    public static readonly DependencyProperty ActionTextProperty = Register("ActionText");

    [CompilerGenerated]
    private RoutedEventHandler? m_Action;

    internal MessageState Root;

    private bool _contentLoaded;

    public string? Glyph
    {
        get
        {
            return (string)((DependencyObject)this).GetValue(GlyphProperty);
        }
        set
        {
            ((DependencyObject)this).SetValue(GlyphProperty, (object)value);
        }
    }

    public string? Heading
    {
        get
        {
            return (string)((DependencyObject)this).GetValue(HeadingProperty);
        }
        set
        {
            ((DependencyObject)this).SetValue(HeadingProperty, (object)value);
        }
    }

    public string? Body
    {
        get
        {
            return (string)((DependencyObject)this).GetValue(BodyProperty);
        }
        set
        {
            ((DependencyObject)this).SetValue(BodyProperty, (object)value);
        }
    }

    public string? ActionText
    {
        get
        {
            return (string)((DependencyObject)this).GetValue(ActionTextProperty);
        }
        set
        {
            ((DependencyObject)this).SetValue(ActionTextProperty, (object)value);
        }
    }

    public event RoutedEventHandler Action
    {
        [CompilerGenerated]
        add
        {
            RoutedEventHandler val = this.m_Action;
            RoutedEventHandler val2;
            do
            {
                val2 = val;
                RoutedEventHandler value2 = (RoutedEventHandler)Delegate.Combine((Delegate?)(object)val2, (Delegate?)(object)value);
                val = Interlocked.CompareExchange(ref this.m_Action, value2, val2);
            }
            while (val != val2);
        }
        [CompilerGenerated]
        remove
        {
            RoutedEventHandler val = this.m_Action;
            RoutedEventHandler val2;
            do
            {
                val2 = val;
                RoutedEventHandler value2 = (RoutedEventHandler)Delegate.Remove((Delegate?)(object)val2, (Delegate?)(object)value);
                val = Interlocked.CompareExchange(ref this.m_Action, value2, val2);
            }
            while (val != val2);
        }
    }

    public MessageState()
    {
        InitializeComponent();
    }

    private void OnAction(object sender, RoutedEventArgs e)
    {
        RoutedEventHandler? obj = this.Action;
        if (obj != null)
        {
            obj.Invoke((object)this, e);
        }
    }

    private static DependencyProperty Register(string name)
    {
        return DependencyProperty.Register(name, typeof(string), typeof(MessageState), new PropertyMetadata((PropertyChangedCallback)null));
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    public void InitializeComponent()
    {
        if (!_contentLoaded)
        {
            _contentLoaded = true;
            Uri uri = new Uri("/HtmlReader;component/ui/components/messagestate.xaml", UriKind.Relative);
            Application.LoadComponent((object)this, uri);
        }
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    [EditorBrowsable(EditorBrowsableState.Never)]
    void IComponentConnector.Connect(int connectionId, object target)
    {
        switch (connectionId)
        {
        case 1:
            Root = (MessageState)target;
            break;
        case 2:
            ((ButtonBase)(Button)target).Click += new RoutedEventHandler(OnAction);
            break;
        default:
            _contentLoaded = true;
            break;
        }
    }
}
```

### 6.45 `ui/components/accentbar.xaml`

```xml
<UserControl x:Class="HtmlReader.Ui.Components.AccentBar" xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation" xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml" x:Name="Root" Height="40" xmlns:components="clr-namespace:HtmlReader.Ui.Components;assembly=HtmlReader">
  <Border Background="{DynamicResource AccentBrush}">
    <Grid>
      <Grid.ColumnDefinitions>
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="*" />
        <ColumnDefinition Width="Auto" />
        <ColumnDefinition Width="Auto" />
      </Grid.ColumnDefinitions>
      <Button Name="BackButton" Style="{StaticResource BarButton}" Content="" ToolTip="Atrás" AutomationProperties.Name="Atrás" Visibility="Collapsed" Click="OnBack" />
      <StackPanel Name="Titles" Grid.Column="1" Margin="14,0,12,0" VerticalAlignment="Center">
        <TextBlock Foreground="{DynamicResource OnAccentBrush}" FontSize="13" FontWeight="SemiBold" TextTrimming="CharacterEllipsis" Text="{Binding Title, ElementName=Root}" />
        <TextBlock Foreground="{DynamicResource OnAccentBrush}" Opacity="0.8" FontSize="11" TextTrimming="CharacterEllipsis" Text="{Binding Subtitle, ElementName=Root}" Visibility="{Binding Subtitle, ElementName=Root, Converter={StaticResource EmptyToCollapsed}}" />
      </StackPanel>
      <ContentPresenter Grid.Column="2" Content="{Binding Actions, ElementName=Root}" />
      <StackPanel Grid.Column="3" Margin="6,0,0,0" Orientation="Horizontal">
        <Button Style="{StaticResource CaptionButton}" Content="" ToolTip="Minimizar" AutomationProperties.Name="Minimizar" Click="OnMinimize" />
        <Button Name="MaximizeButton" Style="{StaticResource CaptionButton}" Content="" ToolTip="Maximizar" AutomationProperties.Name="Maximizar" Click="OnMaximize" />
        <Button Style="{StaticResource CaptionCloseButton}" Content="" ToolTip="Cerrar" AutomationProperties.Name="Cerrar" Click="OnClose" />
      </StackPanel>
    </Grid>
  </Border>
</UserControl>
```

### 6.46 `HtmlReader.Ui.Components/AccentBar.cs`

```csharp
using System;
using System.CodeDom.Compiler;
using System.ComponentModel;
using System.Diagnostics;
using System.Runtime.CompilerServices;
using System.Threading;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Markup;

namespace HtmlReader.Ui.Components;

public class AccentBar : UserControl, IComponentConnector
{
    public static readonly DependencyProperty TitleProperty = DependencyProperty.Register("Title", typeof(string), typeof(AccentBar), new PropertyMetadata((object)""));

    public static readonly DependencyProperty SubtitleProperty = DependencyProperty.Register("Subtitle", typeof(string), typeof(AccentBar), new PropertyMetadata((PropertyChangedCallback)null));

    public static readonly DependencyProperty ShowBackProperty = DependencyProperty.Register("ShowBack", typeof(bool), typeof(AccentBar), new PropertyMetadata((object)false, (PropertyChangedCallback)delegate(DependencyObject d, DependencyPropertyChangedEventArgs _)
    {
        ((AccentBar)(object)d).UpdateBack();
    }));

    public static readonly DependencyProperty ActionsProperty = DependencyProperty.Register("Actions", typeof(object), typeof(AccentBar), new PropertyMetadata((PropertyChangedCallback)null));

    private Window? window;

    [CompilerGenerated]
    private RoutedEventHandler? m_Back;

    internal AccentBar Root;

    internal Button BackButton;

    internal StackPanel Titles;

    internal Button MaximizeButton;

    private bool _contentLoaded;

    public string Title
    {
        get
        {
            return (string)((DependencyObject)this).GetValue(TitleProperty);
        }
        set
        {
            ((DependencyObject)this).SetValue(TitleProperty, (object)value);
        }
    }

    public string? Subtitle
    {
        get
        {
            return (string)((DependencyObject)this).GetValue(SubtitleProperty);
        }
        set
        {
            ((DependencyObject)this).SetValue(SubtitleProperty, (object)value);
        }
    }

    public bool ShowBack
    {
        get
        {
            return (bool)((DependencyObject)this).GetValue(ShowBackProperty);
        }
        set
        {
            ((DependencyObject)this).SetValue(ShowBackProperty, (object)value);
        }
    }

    public object? Actions
    {
        get
        {
            return ((DependencyObject)this).GetValue(ActionsProperty);
        }
        set
        {
            ((DependencyObject)this).SetValue(ActionsProperty, value);
        }
    }

    public event RoutedEventHandler Back
    {
        [CompilerGenerated]
        add
        {
            RoutedEventHandler val = this.m_Back;
            RoutedEventHandler val2;
            do
            {
                val2 = val;
                RoutedEventHandler value2 = (RoutedEventHandler)Delegate.Combine((Delegate?)(object)val2, (Delegate?)(object)value);
                val = Interlocked.CompareExchange(ref this.m_Back, value2, val2);
            }
            while (val != val2);
        }
        [CompilerGenerated]
        remove
        {
            RoutedEventHandler val = this.m_Back;
            RoutedEventHandler val2;
            do
            {
                val2 = val;
                RoutedEventHandler value2 = (RoutedEventHandler)Delegate.Remove((Delegate?)(object)val2, (Delegate?)(object)value);
                val = Interlocked.CompareExchange(ref this.m_Back, value2, val2);
            }
            while (val != val2);
        }
    }

    public AccentBar()
    {
        InitializeComponent();
        ((FrameworkElement)this).Loaded += (RoutedEventHandler)delegate
        {
            window = Window.GetWindow((DependencyObject)(object)this);
            if (window != null)
            {
                window.StateChanged += OnWindowStateChanged;
                OnWindowStateChanged(null, EventArgs.Empty);
            }
        };
        ((FrameworkElement)this).Unloaded += (RoutedEventHandler)delegate
        {
            if (window != null)
            {
                window.StateChanged -= OnWindowStateChanged;
            }
            window = null;
        };
    }

    private void UpdateBack()
    {
        ((UIElement)BackButton).Visibility = (Visibility)((!ShowBack) ? 2 : 0);
        ((FrameworkElement)Titles).Margin = new Thickness((double)(ShowBack ? 4 : 14), 0.0, 12.0, 0.0);
    }

    private void OnBack(object sender, RoutedEventArgs e)
    {
        RoutedEventHandler? obj = this.Back;
        if (obj != null)
        {
            obj.Invoke((object)this, e);
        }
    }

    private void OnMinimize(object sender, RoutedEventArgs e)
    {
        if (window != null)
        {
            window.WindowState = (WindowState)1;
        }
    }

    private void OnMaximize(object sender, RoutedEventArgs e)
    {
        if (window != null)
        {
            window.WindowState = (WindowState)(((int)window.WindowState != 2) ? 2 : 0);
        }
    }

    private void OnClose(object sender, RoutedEventArgs e)
    {
        Window? obj = window;
        if (obj != null)
        {
            obj.Close();
        }
    }

    private void OnWindowStateChanged(object? sender, EventArgs e)
    {
        Window? obj = window;
        bool flag = obj != null && (int)obj.WindowState == 2;
        ((ContentControl)MaximizeButton).Content = (flag ? "\ue923" : "\ue922");
        ((FrameworkElement)MaximizeButton).ToolTip = (flag ? "Restaurar" : "Maximizar");
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    public void InitializeComponent()
    {
        if (!_contentLoaded)
        {
            _contentLoaded = true;
            Uri uri = new Uri("/HtmlReader;component/ui/components/accentbar.xaml", UriKind.Relative);
            Application.LoadComponent((object)this, uri);
        }
    }

    [DebuggerNonUserCode]
    [GeneratedCode("PresentationBuildTasks", "8.0.33.0")]
    [EditorBrowsable(EditorBrowsableState.Never)]
    void IComponentConnector.Connect(int connectionId, object target)
    {
        switch (connectionId)
        {
        case 1:
            Root = (AccentBar)target;
            break;
        case 2:
            BackButton = (Button)target;
            ((ButtonBase)BackButton).Click += new RoutedEventHandler(OnBack);
            break;
        case 3:
            Titles = (StackPanel)target;
            break;
        case 4:
            ((ButtonBase)(Button)target).Click += new RoutedEventHandler(OnMinimize);
            break;
        case 5:
            MaximizeButton = (Button)target;
            ((ButtonBase)MaximizeButton).Click += new RoutedEventHandler(OnMaximize);
            break;
        case 6:
            ((ButtonBase)(Button)target).Click += new RoutedEventHandler(OnClose);
            break;
        default:
            _contentLoaded = true;
            break;
        }
    }
}
```

### 6.47 `HtmlReader.Ui.Icons/IconRenderer.cs`

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Windows;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using HtmlReader.Data;
using HtmlReader.Ui.Theme;

namespace HtmlReader.Ui.Icons;

public static class IconRenderer
{
    private static readonly Color Background = Color.FromRgb((byte)13, (byte)17, (byte)23);

    private static readonly Color Letters = Color.FromRgb((byte)230, (byte)237, (byte)243);

    private static readonly Geometry Brackets = Parse("M44,33 L38,38 L44,43 M51.5,43 L56.5,33 M64,33 L70,38 L64,43");

    private static readonly Geometry Html = Parse("M35.5,48 L35.5,60 M42.5,48 L42.5,60 M35.5,54 L42.5,54 M45.5,48 L52.5,48 M49,48 L49,60 M55.5,60 L55.5,48 L59,55 L62.5,48 L62.5,60 M65.5,48 L65.5,60 L72.5,60");

    private static readonly Geometry Cursor = Parse("M36,67 L42,67");

    private static readonly Rect FullView = new Rect(28.0, 24.0, 52.0, 52.0);

    private static readonly Rect CompactView = new Rect(32.0, 16.0, 44.0, 44.0);

    private static readonly int[] IcoSizes = new int[8] { 16, 20, 24, 32, 40, 48, 64, 256 };

    public static BitmapSource Render(AccentColor accent, int size)
    {
        bool flag = size <= 24;
        Rect val = (flag ? CompactView : FullView);
        SolidColorBrush brush = new SolidColorBrush(ThemeManager.Lerp(ThemeManager.FromRgb(accent.Rgb()), Colors.White, 0.2));
        DrawingVisual val2 = new DrawingVisual();
        DrawingContext val3 = val2.RenderOpen();
        try
        {
            double num = (double)size / ((Rect)(ref val)).Width;
            val3.PushTransform((Transform)new ScaleTransform(num, num));
            val3.PushTransform((Transform)new TranslateTransform(0.0 - ((Rect)(ref val)).X, 0.0 - ((Rect)(ref val)).Y));
            val3.DrawRoundedRectangle((Brush)new SolidColorBrush(Background), (Pen)null, val, ((Rect)(ref val)).Width * 0.22, ((Rect)(ref val)).Width * 0.22);
            if (flag)
            {
                val3.DrawGeometry((Brush)null, RoundPen((Brush)(object)brush, 3.6), Brackets);
            }
            else
            {
                val3.DrawGeometry((Brush)null, RoundPen((Brush)(object)brush, 2.6), Brackets);
                val3.DrawGeometry((Brush)null, SquarePen((Brush)new SolidColorBrush(Letters), 2.2), Html);
                val3.DrawGeometry((Brush)null, SquarePen((Brush)(object)brush, 2.4), Cursor);
            }
        }
        finally
        {
            ((IDisposable)val3)?.Dispose();
        }
        RenderTargetBitmap val4 = new RenderTargetBitmap(size, size, 96.0, 96.0, PixelFormats.Pbgra32);
        val4.Render((Visual)(object)val2);
        ((Freezable)val4).Freeze();
        return (BitmapSource)val4;
    }

    public static byte[] EncodeIco(AccentColor accent)
    {
        List<(int, byte[])> list = IcoSizes.Select((int size) => (size: size, data: EncodeEntry(Render(accent, size), size))).ToList();
        using MemoryStream memoryStream = new MemoryStream();
        using BinaryWriter binaryWriter = new BinaryWriter(memoryStream);
        binaryWriter.Write((short)0);
        binaryWriter.Write((short)1);
        binaryWriter.Write((short)list.Count);
        int num = 6 + 16 * list.Count;
        foreach (var (num2, array) in list)
        {
            binaryWriter.Write((byte)((num2 < 256) ? ((uint)num2) : 0u));
            binaryWriter.Write((byte)((num2 < 256) ? ((uint)num2) : 0u));
            binaryWriter.Write((byte)0);
            binaryWriter.Write((byte)0);
            binaryWriter.Write((short)1);
            binaryWriter.Write((short)32);
            binaryWriter.Write(array.Length);
            binaryWriter.Write(num);
            num += array.Length;
        }
        foreach (var item2 in list)
        {
            byte[] item = item2.Item2;
            binaryWriter.Write(item);
        }
        binaryWriter.Flush();
        return memoryStream.ToArray();
    }

    public static void WriteIco(string path, AccentColor accent)
    {
        Directory.CreateDirectory(Path.GetDirectoryName(Path.GetFullPath(path)));
        File.WriteAllBytes(path, EncodeIco(accent));
    }

    public static ImageSource ToWindowIcon(byte[] ico)
    {
        return (ImageSource)(object)BitmapFrame.Create((Stream)new MemoryStream(ico), (BitmapCreateOptions)0, (BitmapCacheOption)1);
    }

    private static byte[] EncodeEntry(BitmapSource bitmap, int size)
    {
        using MemoryStream memoryStream = new MemoryStream();
        if (size >= 256)
        {
            ((BitmapEncoder)new PngBitmapEncoder
            {
                Frames = { BitmapFrame.Create(bitmap) }
            }).Save((Stream)memoryStream);
            return memoryStream.ToArray();
        }
        FormatConvertedBitmap val = new FormatConvertedBitmap(bitmap, PixelFormats.Bgra32, (BitmapPalette)null, 0.0);
        int num = size * 4;
        byte[] array = new byte[num * size];
        ((BitmapSource)val).CopyPixels((Array)array, num, 0);
        int num2 = (size + 31) / 32 * 4;
        using BinaryWriter binaryWriter = new BinaryWriter(memoryStream);
        binaryWriter.Write(40);
        binaryWriter.Write(size);
        binaryWriter.Write(size * 2);
        binaryWriter.Write((short)1);
        binaryWriter.Write((short)32);
        binaryWriter.Write(0);
        binaryWriter.Write(num * size + num2 * size);
        binaryWriter.Write(0);
        binaryWriter.Write(0);
        binaryWriter.Write(0);
        binaryWriter.Write(0);
        for (int num3 = size - 1; num3 >= 0; num3--)
        {
            binaryWriter.Write(array, num3 * num, num);
        }
        binaryWriter.Write(new byte[num2 * size]);
        binaryWriter.Flush();
        return memoryStream.ToArray();
    }

    private static Pen RoundPen(Brush brush, double thickness)
    {
        return new Pen(brush, thickness)
        {
            StartLineCap = (PenLineCap)2,
            EndLineCap = (PenLineCap)2,
            LineJoin = (PenLineJoin)2
        };
    }

    private static Pen SquarePen(Brush brush, double thickness)
    {
        return new Pen(brush, thickness)
        {
            StartLineCap = (PenLineCap)1,
            EndLineCap = (PenLineCap)1,
            LineJoin = (PenLineJoin)0
        };
    }

    private static Geometry Parse(string data)
    {
        Geometry obj = Geometry.Parse(data);
        ((Freezable)obj).Freeze();
        return obj;
    }
}
```

### 6.48 `HtmlReader.Ui.Icons/ShortcutIcons.cs`

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Runtime.InteropServices;
using HtmlReader.Data;
using HtmlReader.Native;

namespace HtmlReader.Ui.Icons;

public static class ShortcutIcons
{
    private const string ShortcutName = "HTML Reader.lnk";

    public static void Apply(AccentColor accent, byte[] ico)
    {
        string processPath = Environment.ProcessPath;
        List<string> list = Candidates().Where(File.Exists).ToList();
        if (processPath == null || list.Count == 0)
        {
            return;
        }
        string text = Path.Combine(AppPaths.IconsDir, "html-reader-" + accent.ToString().ToLowerInvariant() + ".ico");
        Type typeFromProgID = Type.GetTypeFromProgID("WScript.Shell");
        if ((object)typeFromProgID == null)
        {
            return;
        }
        try
        {
            if (!File.Exists(text))
            {
                Directory.CreateDirectory(AppPaths.IconsDir);
                File.WriteAllBytes(text, ico);
            }
            bool flag = false;
            dynamic val = Activator.CreateInstance(typeFromProgID);
            try
            {
                foreach (string item in list)
                {
                    dynamic val2 = val.CreateShortcut(item);
                    try
                    {
                        string a = val2.TargetPath;
                        string text2 = text + ",0";
                        if (string.Equals(a, processPath, StringComparison.OrdinalIgnoreCase) && !string.Equals((string)val2.IconLocation, text2, StringComparison.OrdinalIgnoreCase))
                        {
                            val2.IconLocation = text2;
                            val2.Save();
                            flag = true;
                        }
                    }
                    finally
                    {
                        Marshal.FinalReleaseComObject(val2);
                    }
                }
            }
            finally
            {
                Marshal.FinalReleaseComObject(val);
            }
            if (flag)
            {
                NativeMethods.NotifyIconsChanged();
            }
        }
        catch (Exception ex) when (((ex is IOException || ex is UnauthorizedAccessException || ex is COMException) ? 1 : 0) != 0)
        {
        }
    }

    private static IEnumerable<string> Candidates()
    {
        yield return Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.Programs), "HTML Reader.lnk");
        yield return Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.DesktopDirectory), "HTML Reader.lnk");
        yield return Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData), "Microsoft\\Internet Explorer\\Quick Launch\\User Pinned\\TaskBar", "HTML Reader.lnk");
    }
}
```

### 6.49 `app.manifest`

```xml
<?xml version="1.0" encoding="utf-8"?>
<assembly manifestVersion="1.0" xmlns="urn:schemas-microsoft-com:asm.v1">
  <assemblyIdentity version="1.0.0.0" name="HtmlReader.app" />

  <trustInfo xmlns="urn:schemas-microsoft-com:asm.v2">
    <security>
      <requestedPrivileges xmlns="urn:schemas-microsoft-com:asm.v3">
        <requestedExecutionLevel level="asInvoker" uiAccess="false" />
      </requestedPrivileges>
    </security>
  </trustInfo>

  <compatibility xmlns="urn:schemas-microsoft-com:compatibility.v1">
    <application>
      <!-- Windows 10 y 11 -->
      <supportedOS Id="{8e0f7a12-bfb3-4fe8-b9a5-48fd50a15a9a}" />
    </application>
  </compatibility>

  <application xmlns="urn:schemas-microsoft-com:asm.v3">
    <windowsSettings>
      <dpiAware xmlns="http://schemas.microsoft.com/SMI/2005/WindowsSettings">true/pm</dpiAware>
      <dpiAwareness xmlns="http://schemas.microsoft.com/SMI/2016/WindowsSettings">PerMonitorV2</dpiAwareness>
      <longPathAware xmlns="http://schemas.microsoft.com/SMI/2016/WindowsSettings">true</longPathAware>
    </windowsSettings>
  </application>
</assembly>
```
