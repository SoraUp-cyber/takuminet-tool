TAKUMINET TOOL – INTEGRACIÓN PARA GODOT, UNITY Y MOTORES INDIE
---------------------------------------------------------------

Este paquete permite que cualquier motor (Godot, Unity, Unreal,
Construct, GameMaker, etc.) identifique tu juego en TakumiNet
usando un archivo estándar llamado:

    gameinfo.takumi

Cada juego tiene su propio archivo "gameinfo.takumi".
Este archivo lo genera TakumiNet automáticamente.

---------------------------------------
CONTENIDO DEL PAQUETE
---------------------------------------

1) gameinfo.takumi  
   → Archivo de identificación del juego.
   → Contiene ID, nombre, desarrollador y URL del juego.

2) takumi-config.json  
   → Configuración del proyecto y motor del desarrollador.

3) logo.png  
   → Logo oficial de TakumiNet para mostrar en el motor.

---------------------------------------
CÓMO USAR (GODOT / UNITY)
---------------------------------------

1. Debes colocar "gameinfo.takumi" dentro del proyecto.
2. El motor leerá este archivo para obtener:
   - ID del juego
   - Nombre
   - Desarrollador
   - URL del perfil en TakumiNet
3. Con esa info el motor puede:
   ✔ Mostrar “Disponible en TakumiNet”
   ✔ Mostrar el logo oficial
   ✔ Enviar estadísticas
   ✔ Abrir la página de tu juego

---------------------------------------
FORMATO DEL ARCHIVO gameinfo.takumi
---------------------------------------

TAKUMINET_GAME_ID=123
GAME_NAME=Super Juego
DEVELOPER=MiNombreDev
URL=https://takuminet-app.netlify.app/perfil-juegos.html?id=123

---------------------------------------
GRACIAS POR USAR TAKUMI NET
---------------------------------------
