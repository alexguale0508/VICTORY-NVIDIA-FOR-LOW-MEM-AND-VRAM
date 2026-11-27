# Pruebas en una RTX 3060 Ti

Equipo de prueba del 27 de noviembre de 2026. Ryzen 5 3600, GeForce RTX 3060 Ti
de 8 GB y 16 GB de RAM. El perfil recomendado para empezar es Series S con
DLSS en Calidad y generación de fotogramas desactivada.

Los seis registros de esta serie cubren aproximadamente **59 minutos** entre
el inicio y la última entrada de cada sesión, sumados. Incluyen arranque, menús,
cargas, diagnóstico y partida. El tiempo de juego activo no quedó registrado
por separado y no se completó una prueba de todo el juego.

- Una captura en partida marcó **7,8 FPS**, cerca de 128 ms por cuadro.
- Una secuencia 3D llegó a unos **3 FPS** con presión de RAM. En otra muestra
  quedaron unos 870 MiB de RAM libre y Windows leyó páginas del disco.
- DLSS en Calidad se ejecutó en la GPU durante la prueba instrumentada.
  Aparecieron artefactos de color en una prueba con DLSS en Rendimiento y
  queda pendiente verificar su causa. No se confirmaron 12–13 FPS sostenidos.
- En una prueba aislada, la conversión de texturas tardó aproximadamente un
  10 % menos en RGBA8 a 1080p y entre un 15 % y un 17 % menos en BC1.
  BC7 cambió poco. Esos porcentajes corresponden a la conversión, por separado
  de los FPS de la partida.
- Pasaron 42 pruebas de formatos, 34 de sincronización y 14 de wave64.
  Se validaron dos shaders DXIL y se crearon sus pipelines D3D12 en la RTX.
  Un tercer shader sigue pendiente de una traducción que encaje en la
  memoria compartida disponible.

## Precompilar shaders antes del primer inicio

Desde PowerShell, en la raíz del repositorio, con Rust y las herramientas C++
de Visual Studio instaladas, apunta a la carpeta de tu copia del juego.

```powershell
$game = 'D:\Games\MyDump'
cargo build --release --locked -p victory
.\Get-NVIDIA-DLSS.cmd
.\target\release\victory.exe shaders --jobs 4 $game
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\play-foxhound.ps1 -Exe (Join-Path $game 'game_scarlett_master.exe') -SeriesS -Dlss quality -NoFrameGenReady
```

Se recomienda ejecutar `shaders` antes de jugar. Recorre los archivos que puede
leer y guarda las traducciones encontradas en la caché local de VIctory.
La coincidencia de la caché también depende de la configuración del traductor
y del hardware. Algunos shaders y pipelines pueden compilarse al aparecer.
Cuatro trabajadores son un punto de partida para una máquina de 16 GB.

Después de una partida, el lanzador habrá registrado los pipelines detectados.
Para preparar los ya conocidos antes de otra sesión, cierra el juego y ejecuta
`.\target\release\victory.exe warm --jobs 2`. Resulta especialmente pertinente
después de actualizar el traductor o el controlador. Puedes ver los FPS y
tiempos de cuadro durante el juego con **F3**.

Consulta la [política de archivos](asset-policy.md) antes de compartir
resultados. Los datos del juego, registros, cachés y archivos del SDK de NVIDIA
se administran localmente.
