---
name: d365fo-proyecto-solucion
description: "Analiza la arquitectura y solución existente de un proyecto D365 F&O (modelos, paquetes, dependencias, artefactos, extensiones y convenciones), registra objetos en el .rnrproj y crea desde cero la solución (.sln) y el proyecto (.rnrproj) de un modelo. Úsalo para entender el estado actual antes de proponer cambios, estimar impacto o preparar el proyecto de un requerimiento."
argument-hint: "Indica el repositorio, modelo/paquete y la pregunta sobre la solución actual, o la solución/proyecto a crear"
---

# D365 F&O — Análisis de proyecto y solución

## Entregable obligatorio: archivo .txt (prioridad 05)

Además de responder en el chat, guarda un `.txt` UTF-8 con lo revisado:

- **Ubicación:** carpeta `Entregables_Skills` junto al documento o proyecto de origen (créala si no existe). Si no hay origen, usa la carpeta de trabajo y comunica la ruta.
- **Modelo:** el usuario debe indicar el nombre del modelo (por ejemplo, `GRWCXC_99_CustFiscalInfo`) para identificar de dónde proviene el conocimiento. Si no lo indicó, pregúntalo con ask_user (respuesta libre) antes de guardar el `.txt`; reutilízalo en toda la cadena y en la sesión. Escríbelo en el encabezado como `Modelo : <nombre>`.
- **Nombre:** `05_d365fo-proyecto-solucion_<MODELO>.txt` (prefijo de prioridad, nombre de la skill y modelo, en ese orden). Si ya existe, no lo sobrescribas en silencio: agrega sufijo de fecha/hora.
- **Contenido:** encabezado (skill, fecha, rutas inspeccionadas), qué se revisó y qué no pudo revisarse, arquitectura y flujo encontrados con rutas/nombres exactos, riesgos y preguntas abiertas.
- No incluyas credenciales ni datos sensibles. Indica la ruta del `.txt` en la respuesta final.

Investiga cómo está construida la solución actual y presenta evidencia antes de proponer cambios. Responde en español.

## Inspección

- Identifica modelos, paquetes, referencias, estructura, nomenclatura y patrones existentes.
- Ubica artefactos relacionados con la funcionalidad (tablas, extensiones, clases, entidades, formularios, reportes, seguridad, pruebas).
- Sigue llamadas y dependencias relevantes; distingue objetos estándar de extensiones personalizadas.
- Evalúa puntos de extensión soportados, riesgos de upgrade, seguridad, rendimiento, compañía e integración.
- Registra brechas de compilación/pruebas solo si fueron observadas o ejecutadas.

## Entrega

Resume arquitectura relevante, flujo actual, objetos controladores, dependencias, convenciones y riesgos. Incluye rutas/nombres exactos como evidencia cuando el entorno permita inspeccionarlos. Propón el cambio mínimo compatible con la solución existente. No hagas cambios ni atribuyas problemas al código sin evidencia.

## Reglas aprendidas: documentar objetos del modelo

- Formato pedido por el usuario: `.txt` con tablas separadas por tabuladores, listas para pegar. Tabla 1: `Nombre<TAB>Tipo` con los objetos del modelo, SIN privilegios (ej. `EcoResProduct.GRWGDP_001_ProductDesc<TAB>Table Extension`). Tabla 2: `Etiqueta<TAB>Nombre<TAB>Nivel` solo para privilegios, con la etiqueta en espanol.
- Cómo obtenerlo: listar los archivos de cada carpeta `Ax*` del modelo en `K:\AosService\PackagesLocalDirectory\<Modelo>\<Modelo>` (solo las que tienen archivos); el nombre es el `BaseName`. Las etiquetas aparecen como un objeto unico por archivo de etiquetas (ej. `CXC99`), no uno por idioma.
- Tipos usados: Class Extension, Data Entity, Data Entity Extension, Enum, Form, Form Extension, Label File, Menu Extension, Menu Item Display, Table, Table Extension, Edt Extension, entre otros segun la carpeta.
- Etiqueta de privilegios: resolver `@<Archivo>:<Id>` en el `.label.txt` es-MX del modelo. Nivel deducido del nombre: `...Maintain` es Eliminacion (Create/Delete/Read/Update) y `...View` es Lectura; confirmar leyendo las concesiones del privilegio.
- Escribir el `.txt` en UTF-8 con BOM para conservar acentos. Guardarlo en `Entregables_Skills` del proyecto; si ya existe, anadir sufijo de fecha/hora.
- Ejemplo: `Documentacion_Objetos_GRWCXC_99_CustFiscalInfo.txt`: 20 objetos y 8 privilegios.

## Aportes del merge (d365fo-proyecto)

Sigue las reglas de .github/copilot-instructions.md.

### Cómo se obtiene la lista de objetos
El modelo es compartido por todos los proyectos, así que no se deduce escaneando las carpetas del modelo (además, los comandos recursivos sobre `K:` agotan el tiempo de espera). La lista viene de una de estas fuentes, en este orden:
1. **Tabla de entrega final** de `d365fo-requerimiento` o de otro skill de generación en la misma conversación: toma solo los objetos con estado "creado" o "complementado".
2. **Lista del usuario:** nombres de objeto con su tipo, o rutas de archivo (la carpeta `Ax<Tipo>` indica el tipo).
3. **Si no hay ninguna,** pídela. Nunca registres objetos por suposición.
Confirma la lista con el usuario antes de continuar. Los objetos que ya estaban en el modelo y solo se complementaron (por ejemplo una extensión existente) se registran solo si el usuario lo indica.

### Primer paso obligatorio
Pregunta al usuario:
1. La ruta completa del `.rnrproj` del requerimiento (un proyecto por requerimiento, un mismo modelo para todos). No asumas el proyecto.
2. El nombre del modelo y la lista de objetos a registrar (si viene de `d365fo-requerimiento`, ya los tienes).
3. Si el proyecto está cerrado en Visual Studio. Si está abierto, avisa que al guardar el archivo Visual Studio pedirá recargarlo y que es más seguro cerrar el proyecto o la solución antes.

### Reglas
1. Antes de editar, crea una copia de respaldo `<proyecto>.rnrproj.bak` junto al archivo. Si ya existe, usa `.bak2`, `.bak3`, etc. No sobrescribas respaldos.
2. Muestra al usuario las entradas exactas que vas a agregar y pide confirmación antes de editar.
3. Lee el `.rnrproj` completo antes de editar. No dupliques: si el objeto ya está registrado (mismo `Include`), omítelo e indícalo.
4. Solo agrega entradas dentro del `ItemGroup` que contiene los `<Content Include=...>`, y `<Folder Include=...>` dentro del `ItemGroup` de carpetas si la carpeta aún no existe. No modifiques `PropertyGroup`, `Import` ni otras entradas.
5. Mantén el orden y el formato del archivo: indentación de 2 espacios, entradas ordenadas alfabéticamente por `Include`, y las entradas de los `.label.txt` al final, como en el proyecto real.
6. Los objetos registrados deben existir ya en disco. Verifícalo con `file_search`; si no existe el archivo, no lo registres y repórtalo.
7. El `Include` no lleva extensión `.xml`. El nombre del objeto en `<Name>` es el mismo que el nombre del archivo sin `.xml`.
8. Si algún tipo de objeto no está en la tabla de abajo, no inventes la carpeta: márcalo con ?? y pide al usuario un ejemplo real del proyecto.
9. Al terminar, pide al usuario recargar la solución, compilar y revisar que los objetos aparezcan en el Solution Explorer.
10. No registres duties ni roles (no se generan).
11. Si `replace_string_in_file` no encuentra el `.rnrproj`, edítalo con un comando de PowerShell sin recursión: lee el texto con `[IO.File]::ReadAllText`, conserva el salto de línea y el BOM originales, inserta la entrada antes de la entrada alfabéticamente siguiente (ancla) y escribe con `[IO.File]::WriteAllText`. Luego valida que el archivo siga siendo XML con `[xml](Get-Content <ruta> -Raw)` y lista los `Include` para comprobar el resultado.

### Tipos y carpetas (tomados de un `.rnrproj` real)
| Tipo | `Include` | Carpeta en `Link` |
|---|---|---|
| Clase | `AxClass\<Nombre>` | `Classes\` |
| Tabla | `AxTable\<Nombre>` | `Tables\` |
| Extensión de tabla | `AxTableExtension\<Tabla>.<Modelo>` | `Table Extensions\` |
| EDT string | `AxEdt\<Nombre>` | `EDT Strings\` |
| EDT entero | `AxEdt\<Nombre>` | `EDT Integers\` |
| EDT real | `AxEdt\<Nombre>` | `EDT Reals\` |
| Formulario | `AxForm\<Nombre>` | `Forms\` |
| Extensión de formulario | `AxFormExtension\<Form>.<Modelo>` | `Form Extensions\` |
| Entidad de datos | `AxDataEntityView\<Nombre>` | `Data Entities\` |
| Extensión de entidad | `AxDataEntityViewExtension\<Entidad>.<Modelo>` | `Data Entity Extensions\` |
| Menú Display | `AxMenuItemDisplay\<Nombre>` | `Display Menu Items\` |
| Menú Action | `AxMenuItemAction\<Nombre>` | `Action Menu Items\` |
| Extensión de menú | `AxMenuExtension\<Menú>.<Modelo>` | `Menu Extensions\` |
| Privilegio | `AxSecurityPrivilege\<Nombre>` | `Security Privileges\` |
| Archivo de etiquetas | `AxLabelFile\<Id>_<idioma>` | `Label Files\` |

Sin ejemplo real en el proyecto (?? confirmar con el usuario antes de registrar): `AxMenuItemOutput`, `AxReport`, `AxQuery`, `AxEnum`, `AxEnumExtension`, `AxEdtExtension` y EDT de otros tipos (fecha, enum, etc.). Si el proyecto ya tiene una entrada de ese tipo, úsala como plantilla.

### Plantillas

#### Objeto (todos los tipos de la tabla)
```xml
    <Content Include="AxClass\GRW<Nombre>">
      <SubType>Content</SubType>
      <Name>GRW<Nombre></Name>
      <Link>Classes\GRW<Nombre></Link>
    </Content>
```
Cambia `Include` y `Link` según el tipo. Para extensiones, el nombre lleva punto: `ITMTable.GRWEstevez`.

#### Carpeta nueva (solo si no existe)
```xml
    <Folder Include="Classes\" />
```

#### Archivo de etiquetas (por idioma)
Entrada del descriptor:
```xml
    <Content Include="AxLabelFile\GRW<Req>_en-US">
      <SubType>Content</SubType>
      <Name>GRW<Req>_en-US</Name>
      <Link>Label Files\GRW<Req>_en-US</Link>
    </Content>
```
Entrada del texto, al final del `ItemGroup`:
```xml
    <Content Include="GRW<Req>.en-US.label.txt">
      <SubType>Content</SubType>
      <Name>GRW<Req>.en-US.label.txt</Name>
      <DependentUpon>AxLabelFile\GRW<Req>_en-US</DependentUpon>
    </Content>
```
Repite para `es-MX`.

### Salida esperada
1. Ruta del respaldo creado.
2. Tabla: Objeto | Tipo | Estado (agregado, ya registrado, no existe en disco, ?? sin plantilla).
3. Recordatorio: recargar la solución, compilar y revisar el Solution Explorer. Si el proyecto no abre, restaurar el `.bak`.


## Reglas aprendidas: formato del .rnrproj (DDF_65_05)
- Antes de crear objetos, confirmar que <Model> del .rnrproj coincide con el modelo indicado por el usuario; en DDF_65_05 habia dos soluciones (GRW_DDF_6505 y GRW_65_05_TaxAddendums) y los objetos se registraron en la equivocada.
- Registro de objetos: <Folder Include="Tables\" /> por carpeta virtual y por objeto:
  <Content Include="AxTable\<Nombre>"><SubType>Content</SubType><Name><Nombre></Name><Link>Tables\<Nombre></Link></Content>
- Etiquetas: AxLabelFile\<Archivo>_<idioma> con Link "Label Files\..." y <Content Include="<Archivo>.<idioma>.label.txt"> con <DependentUpon>AxLabelFile\<Archivo>_<idioma></DependentUpon>.
- Nunca rutas fisicas anidadas ni extension .xml (error "Project node name ... is invalid", CASO-010).
- Verificar que cada entrada del .rnrproj tenga archivo con contenido en K:\AosService\PackagesLocalDirectory\<Modelo>\<Modelo>.

## Crear solución y proyecto desde cero (antes `solutions-project`)

Estructura para crear una solución (`.sln`) y un proyecto de D365FO (`.rnrproj`) para un modelo que aún no los tiene, y agregarle sus objetos.

### Cuándo aplica
- Se pide crear solución y proyecto para un modelo que aún no los tiene.
- Antes de crear, revisa si ya existen (`<repo>\<Solucion>.sln` y `<repo>\<Proyecto>\<Proyecto>.rnrproj`). Si existen, no los recrees: solo compara y registra lo que falte.
- El registro de objetos sigue las reglas de la sección "Aportes del merge (d365fo-proyecto)" de esta skill (respaldo `.bak`, sin duplicar, orden alfabético, el objeto debe existir en disco).

### Estructura en disco
```
<repo>\
  <Solucion>.sln
  <Proyecto>\
    <Proyecto>.rnrproj
```
- El modelo vive en `K:\AosService\PackagesLocalDirectory\<Modelo>\<Modelo>\Ax<Tipo>\<Objeto>.xml`.
- El nombre del proyecto no tiene que coincidir con el del modelo. La propiedad `<Model>` del `.rnrproj` es la que enlaza con el modelo real. Confirma el nombre exacto del modelo en `PackagesLocalDirectory`.

### Pasos
1. Confirma con el usuario: nombre de solución, nombre de proyecto y modelo (nombre exacto en `PackagesLocalDirectory`).
2. Genera dos GUID nuevos: uno para el proyecto (`ProjectGuid`) y otro para la solución (`SolutionGuid`).
3. Crea el `.rnrproj` con la plantilla de abajo.
4. Crea el `.sln` con la plantilla de abajo. El GUID del proyecto va en mayúsculas en el `.sln` y en minúsculas en el `.rnrproj`.
5. Lista los objetos del modelo en disco (`Ax*\*.xml`, sin la carpeta `Descriptor`) y regístralos como `<Content>` más las `<Folder>` necesarias, según la tabla "Tipos y carpetas" de esta skill.
6. Verifica: que el `.rnrproj` sea XML válido (`[xml](Get-Content <ruta> -Raw)`) y que lo registrado coincida con lo que hay en disco, en ambos sentidos.
7. Pide al usuario abrir o recargar la solución en Visual Studio, compilar y comprobar el Solution Explorer.
8. Escribe los archivos en UTF-8 y no sobrescribas un proyecto existente.

### Plantilla `.rnrproj`
```xml
<Project ToolsVersion="14.0" DefaultTargets="Build" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <PropertyGroup>
    <Configuration Condition=" '$(Configuration)' == '' ">Debug</Configuration>
    <Platform Condition=" '$(Platform)' == '' ">AnyCPU</Platform>
    <BuildTasksDirectory Condition=" '$(BuildTasksDirectory)' == ''">$(MSBuildProgramFiles32)\MSBuild\Microsoft\Dynamics\AX</BuildTasksDirectory>
    <Model><Modelo></Model>
    <TargetFrameworkVersion>v4.6</TargetFrameworkVersion>
    <OutputPath>bin</OutputPath>
    <SchemaVersion>2.0</SchemaVersion>
    <GenerateCrossReferences>True</GenerateCrossReferences>
    <RunAppCheckerRules>False</RunAppCheckerRules>
    <LogAppcheckerDiagsAsErrors>False</LogAppcheckerDiagsAsErrors>
    <DeployOnline>False</DeployOnline>
    <ProjectGuid>{<guid-minusculas>}</ProjectGuid>
    <Name><Proyecto></Name>
    <RootNamespace><Proyecto></RootNamespace>
    <StartupType>Class</StartupType>
  </PropertyGroup>
  <PropertyGroup Condition="'$(Configuration)|$(Platform)' == 'Debug|AnyCPU'">
    <Configuration>Debug</Configuration>
    <DBSyncInBuild>True</DBSyncInBuild>
    <GenerateFormAdaptors>False</GenerateFormAdaptors>
    <Company>
    </Company>
    <Partition>initial</Partition>
    <PlatformTarget>AnyCPU</PlatformTarget>
    <DataEntityExpandParentChildRelations>False</DataEntityExpandParentChildRelations>
    <DataEntityUseLabelTextAsFieldName>False</DataEntityUseLabelTextAsFieldName>
  </PropertyGroup>
  <PropertyGroup Condition=" '$(Configuration)' == 'Debug' ">
    <DebugSymbols>true</DebugSymbols>
    <EnableUnmanagedDebugging>false</EnableUnmanagedDebugging>
  </PropertyGroup>
  <ItemGroup>
    <Folder Include="Classes\" />
  </ItemGroup>
  <ItemGroup>
    <Content Include="AxClass\<Objeto>">
      <SubType>Content</SubType>
      <Name><Objeto></Name>
      <Link>Classes\<Objeto></Link>
    </Content>
  </ItemGroup>
  <Import Project="$(MSBuildBinPath)\Microsoft.Common.targets" />
  <Import Project="$(BuildTasksDirectory)\Microsoft.Dynamics.Framework.Tools.BuildTasks.17.0.targets" />
</Project>
```
Incluye en el primer `ItemGroup` solo las carpetas de los tipos que el proyecto realmente usa.

### Plantilla `.sln`
```
Microsoft Visual Studio Solution File, Format Version 12.00
# Visual Studio Version 17
VisualStudioVersion = 17.14.37027.9
MinimumVisualStudioVersion = 10.0.40219.1
Project("{FC65038C-1B2F-41E1-A629-BED71D161FFF}") = "<Proyecto> (VAR) [<Modelo>]", "<Proyecto>\<Proyecto>.rnrproj", "{<GUID-MAYUSCULAS>}"
EndProject
Global
	GlobalSection(SolutionConfigurationPlatforms) = preSolution
		Debug|Any CPU = Debug|Any CPU
	EndGlobalSection
	GlobalSection(ProjectConfigurationPlatforms) = postSolution
		{<GUID-MAYUSCULAS>}.Debug|Any CPU.ActiveCfg = Debug|Any CPU
		{<GUID-MAYUSCULAS>}.Debug|Any CPU.Build.0 = Debug|Any CPU
	EndGlobalSection
	GlobalSection(SolutionProperties) = preSolution
		HideSolutionNode = FALSE
	EndGlobalSection
	GlobalSection(ExtensibilityGlobals) = postSolution
		SolutionGuid = {<GUID-SOLUCION>}
	EndGlobalSection
EndGlobal
```
- `{FC65038C-1B2F-41E1-A629-BED71D161FFF}` es el tipo de proyecto de Finance and Operations. No lo cambies.
- Si Visual Studio ya tiene abierta la solución, pide al usuario recargarla.

### Ejemplo real
Solución `GRWPRE_002_Maniobras.sln` con proyecto `GRWPRE_002_Maniobras.rnrproj` y `<Model>GRWPRE_002_Fletes</Model>`. Registra clases, tablas, extensiones de tabla, formularios, extensión de formulario, extensión de menú, menú display, privilegios, un duty ya existente en disco y etiquetas (`en-US`, `es-MX`). Los roles no se registran.
