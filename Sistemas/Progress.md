# Descripción
Sistemas que manejan aspectos del progreso del juego, como el aumento progresivo de la dificultad, la subida de nivel, etc.

# Sistemas
- `DropSystem`: Se encarga de que los enemigos hagan aparecer experiencia al morir y los jefes hagan aparecer cofres al morir.
- `EnemySpawnSystem`: Hace que aparezcan enemigos alrededor del jugador. La frecuencia de estas apariciones cambia en función del mensaje `ChangeEnemyDensityMessage`. También reacciona al mensaje `SpawnBossMessage` haciendo aparecer un jefe y al mensaje `IncreaseEnemyLevelMessage` aumentando las estadísticas de los enemigos que aparecerán.
- `LevelingSystem`: Se encarga de acumular la experiencia del jugador cuando recibe el mensaje `XPGrabMessage` y evaluar si se debe de subir de nivel o no. Si se alcanza la experiencia necesaria para subir de nivel envía el mensaje `LevelUpMessage`.
- `PickupSystem`: Comprueba la distancia del jugador con respecto a los cofres y las esferas de experiencia y, si está lo suficientemente cerca, las elimina y envía el mensaje `XPGrabMessage` o `ChestGrabbedMessage`.
 - `ProgressionSystem`: Maneja la UI del cronómetro en pantalla y, en función del tiempo que ha pasado, envía los mensajes `IncreaseEnemyLevelMessage`, `SpawnBossMessage` y `ChangeEnemyDensityMessage`.
 - `StatSystem`: Muestra la vida, la experiencia y el nivel actuales del jugador. Cambia la UI reaccionando a los eventos de modificación de los componentes `HPComponent` y `LevelComponent`.
 - `UpgradeSystem`: **SIN HACER**. Haría al jugador elegir mejoras al subir de nivel
