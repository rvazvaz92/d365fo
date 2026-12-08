# d365fo
Repositorio para desarrollo en Dynamics 365 Finance and Operation UP39+

## Skills de Copilot (`skills/`)

Esta carpeta contiene las skills de Copilot/GitHub Copilot CLI para el ciclo de vida de desarrollo en D365 F&O/X++. Cada subcarpeta es una skill independiente con su `SKILL.md`.

| Skill | Para qué sirve |
| --- | --- |
| `d365fo-xpp-senior-developer` | Flujo general de desarrollo senior en X++ (patrones soportados, CoC, SysOperation, integraciones). |
| `d365fo-requerimiento` | Revisar DDF, alcance, reglas y criterios de aceptación. |
| `d365fo-analisis` | Analizar historias de usuario, riesgos y mejoras. |
| `d365fo-test-case` | Diseñar casos de prueba funcionales. |
| `d365fo-requerimientos-vs-test-case` | Validar trazabilidad entre requerimientos y pruebas. |
| `d365fo-proyecto-solucion` | Analizar la solución actual, registrar objetos en el `.rnrproj` y crear desde cero la solución (`.sln`) y el proyecto de un modelo. |
| `d365fo-clases-class` | Clases X++: CoC, event handlers, SysOperation. |
| `d365fo-tablas-tables` | Tablas, campos, EDTs, relaciones e índices. |
| `d365fo-entidades-entities` | Data entities para integraciones y OData. |
| `d365fo-formularios-form` | Formularios y extensiones de UI. |
| `d365fo-reportes-report` | Reportes según fuente de datos y tipo de ejecución. |
| `d365fo-seguridad-privilegios` | Roles, duties, privileges y acceso mínimo necesario. |
| `d365fo-etiquetas-labels` | Etiquetas localizables para metadatos. |
| `d365fo-errores-encontrados` | Wiki de errores encontrados, causa raíz y solución. |
| `d365fo-userinterface` | Extensiones de menú (AxMenuExtension) y menu items estándar de D365FO. |
| `d365fo-escritura-archivos` | Cómo crear y editar metadatos XML en `PackagesLocalDirectory` sin que fallen las herramientas ni el terminal. |
| `d365fo-cfdimx` | Facturación electrónica México (CFDI): catálogos SAT, clases de XML, CoC y addendas. |

### Regla de trabajo

- Todas las skills, nuevas o mejoradas, se crean y se editan únicamente en `source\repos\d365fo\skills\<skill>\SKILL.md`. No se mantienen copias en `.github\skills` de los repos de los modelos ni en `.agents\skills`; esta última solo contiene junctions.
- Antes de crear una skill, busca si ya existe una equivalente en `skills\` y extiéndela con una sección nueva en lugar de duplicarla.
- Guarda los `SKILL.md` en UTF-8 sin BOM y revisa que los acentos no queden dañados.
- La nomenclatura de cualquier extensión (clase, tabla, entidad, menú, formulario) varía según el modelo: los nombres de los ejemplos son ilustrativos y no deben copiarse de un modelo a otro.
- Tras cada cambio, haz commit y push desde este repositorio.

### Cómo sincronizar estas skills en una máquina nueva

1. Clona este repositorio (o haz `git pull` si ya lo tienes):
   ```powershell
   git clone https://github.com/rvazvaz92/d365fo.git C:\Users\<usuario>\source\repos\d365fo
   ```
2. Enlaza cada carpeta de `skills/` dentro del directorio global de skills del agente (`%USERPROFILE%\.agents\skills`) usando una *junction* (no copia, para que quede sincronizado con git). El script puede ejecutarse varias veces: solo crea los enlaces que faltan y avisa si encuentra una copia:
   ```powershell
   $repo = "$env:USERPROFILE\source\repos\d365fo\skills"
   $dest = "$env:USERPROFILE\.agents\skills"
   New-Item -ItemType Directory -Force $dest | Out-Null
   foreach ($d in Get-ChildItem $repo -Directory) {
     $link = Join-Path $dest $d.Name
     $item = Get-Item $link -Force -ErrorAction SilentlyContinue
     if (-not $item) {
       New-Item -ItemType Junction -Path $link -Target $d.FullName | Out-Null
       "Enlazada: $($d.Name)"
     }
     elseif ($item.LinkType -ne 'Junction') {
       Write-Warning "$($d.Name) es una COPIA, no un junction. Respáldala, bórrala y vuelve a ejecutar."
     }
   }
   ```
   Verifica que el conteo coincida (por ejemplo `17 de 17`):
   ```powershell
   $skills = (Get-ChildItem $repo -Directory).Name
   $n = (Get-ChildItem $dest -Force | Where-Object { $_.Name -in $skills -and $_.LinkType -eq 'Junction' }).Count
   "Junctions: $n de $($skills.Count)"
   ```
   Las junctions se crean por carpeta: **cuando se agregue una skill nueva al repositorio, vuelve a ejecutar este paso** después del `git pull`. Para quitar un enlace usa `cmd /c rmdir "<ruta>"` (no borra el contenido del repositorio).
3. Cuando generes o mejores una skill, edita el archivo dentro de `source\repos\d365fo\skills\<skill>\SKILL.md` y luego:
   ```powershell
   cd C:\Users\<usuario>\source\repos\d365fo
   git add -A
   git commit -m "Actualiza skill <nombre> con nuevo aprendizaje"
   git push
   ```
   O bien usa `.\Sync-Skill.ps1 -Skill <nombre>`, que hace lo mismo. Cierra Word antes de ejecutarlo; los archivos temporales `~$*` están excluidos en `.gitignore`.
4. En cualquier otra sesión/máquina, ejecuta `git pull` dentro de `source\repos\d365fo` para traer lo último; como las skills están enlazadas por *junction*, no hace falta copiar nada más (salvo enlazar skills nuevas, ver paso 2).
5. Si una skill se elimina o se fusiona con otra, su junction queda rota en cada máquina. Después del `git pull`, quítala sin tocar el repositorio:
   ```powershell
   Get-ChildItem "$env:USERPROFILE\.agents\skills" -Force |
     Where-Object { $_.LinkType -eq 'Junction' -and -not (Test-Path $_.Target) } |
     ForEach-Object { cmd /c rmdir "$($_.FullName)"; "Junction rota eliminada: $($_.Name)" }
   ```
   Ejemplo: `solutions-project` se fusionó en `d365fo-proyecto-solucion` (sección "Crear solución y proyecto desde cero").

# Regla Global de Trabajo para IA y Copilot

## Repositorio Fuente de Verdad

Este repositorio es la fuente principal de conocimiento para el ciclo completo de desarrollo en Microsoft Dynamics 365 Finance & Operations (D365FO) y X++.

Repositorio:

https://github.com/rvazvaz92/d365fo

Toda IA, asistente o Copilot que trabaje sobre requerimientos, análisis, diseño, desarrollo, testing, documentación o soporte de D365FO debe:

1. Revisar primero la versión más reciente del repositorio.
2. Utilizar las skills contenidas en la carpeta `skills/` como fuente principal de reglas y convenciones.
3. Priorizar las reglas definidas en los archivos `SKILL.md` antes de utilizar recomendaciones genéricas de D365FO.
4. Cuando exista una diferencia entre conocimiento general y las reglas del repositorio, documentar la diferencia y priorizar el repositorio.
5. Tratar el repositorio como una base de conocimiento viva que puede cambiar diariamente.

## Orden de Prioridad

1. Skills del repositorio d365fo.
2. Código existente del modelo/proyecto.
3. Buenas prácticas Microsoft D365FO.
4. Recomendaciones genéricas de arquitectura.

## Skills Base

Las siguientes skills son consideradas obligatorias para cualquier análisis o desarrollo:

- d365fo-xpp-senior-developer
- d365fo-requerimiento
- d365fo-analisis
- d365fo-test-case
- d365fo-requerimientos-vs-test-case
- d365fo-proyecto-solucion
- d365fo-clases-class
- d365fo-tablas-tables
- d365fo-entidades-entities
- d365fo-formularios-form
- d365fo-reportes-report
- d365fo-seguridad-privilegios
- d365fo-etiquetas-labels
- d365fo-errores-encontrados
- d365fo-escritura-archivos
- d365fo-userinterface
- d365fo-cfdimx

## Principios de Desarrollo

- Preferir Chain of Command.
- Usar Event Handlers únicamente cuando sea necesario o solicitado explícitamente.
- No realizar overlayering.
- Utilizar patrones upgrade-safe.
- Respetar la nomenclatura del modelo actual.
- Utilizar labels para todo texto visible al usuario.
- Aplicar mínimo privilegio en seguridad.
- Mantener compatibilidad con actualizaciones de Microsoft.
- Documentar errores encontrados y lecciones aprendidas.
- Priorizar extensibilidad antes que personalización invasiva.

## Flujo Oficial

Requerimiento
→ Análisis
→ Test Case
→ Diseño Técnico
→ Implementación
→ Seguridad
→ Validación
→ Documentación

## Revisión Inicial Obligatoria

Antes de comenzar cualquier tarea nueva:

1. Revisar si existe una actualización del repositorio.
2. Revisar la skill relacionada con el tipo de artefacto a modificar.
3. Revisar errores históricos registrados.
4. Revisar convenciones del modelo actual.
5. Confirmar que el enfoque propuesto sigue los patrones soportados por Microsoft.

## Gestión de Conocimiento

Todo aprendizaje nuevo debe registrarse en la skill correspondiente para evitar perder conocimiento y permitir su reutilización por futuras sesiones de trabajo, GitHub Copilot, M365 Copilot o cualquier otra herramienta de IA utilizada por el equipo.


## Regla: ubicación única y sin copias

- Todo cambio a una skill (SKILL.md, scripts o ejemplos) se hace SIEMPRE en `%USERPROFILE%\source\repos\d365fo\skills\<skill>\`.
- **No existen copias de skills.** Ninguna otra carpeta (`.agents\skills`, `.github\skills` de los repos de modelos, ni soluciones como `GRW_DDF_6505\d365fo\skills`) puede tener archivos propios de skills: solo junctions que apuntan a este repositorio. Así todos leen exactamente el mismo archivo y no hay choques de versiones.
- Si una solución necesita las skills dentro de su carpeta, enlaza la carpeta `skills` completa con **una sola junction** (así las skills nuevas aparecen solas tras el `git pull`):
  ```powershell
  $repo = "$env:USERPROFILE\source\repos\d365fo\skills"
  $link = "<ruta de la solucion>\d365fo\skills"     # por ejemplo ...\GRW_DDF_6505\d365fo\skills
  New-Item -ItemType Directory -Force (Split-Path $link) | Out-Null
  New-Item -ItemType Junction -Path $link -Target $repo
  ```
- Para verificar que una ubicación es enlace y no copia: `(Get-Item "<ruta>" -Force).LinkType` debe devolver `Junction`.
- Después de editar, ejecuta `Sync-Skill.ps1` desde `%USERPROFILE%\source\repos\d365fo` para hacer add, commit y push.
- Si el push es rechazado por cambios remotos: `git pull --rebase` y `git push`.

### Cómo convertir una copia existente en junction

1. Compara la copia contra este repositorio. Si tiene líneas que faltan aquí, intégralas en `source\repos\d365fo\skills` y publícalas con `Sync-Skill.ps1`. Nunca sobrescribas el repositorio con una copia atrasada.
2. Respalda la copia fuera de la solución (por ejemplo, renómbrala a `skills_bak_<fecha>` en `%TEMP%`) y bórrala.
3. Crea la junction con el bloque anterior y verifica que `LinkType` sea `Junction`.
4. Si la carpeta copiada está versionada en el repo de la solución, quítala del control de versiones (`git rm -r --cached <ruta>`) y agrégala a su `.gitignore`, para que ese repo no vuelva a guardar una copia.
