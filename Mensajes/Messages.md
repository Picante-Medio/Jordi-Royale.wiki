# Descripción
Structs que heredan de la clase `HUGO::Message` y que los sistemas emplean para comunicarse entre ellos.

# Mensajes
- `ActivatePaellaMessage`: **SIN USAR**. Mensaje que activaría el funcionamiento de `PaellaSystem`.
- `ChangeEnemyDensityMessage`: Contiene la nueva densidad de enemigos. Lo emplea `EnemySpawnSystem` para saber cada cuánto tiene que hacer aparecer un nuevo enemigo.
- `ChangeSceneMessage`: Contiene la escena a cambiar y si la actual debe ser destruida. Usado por `ChangeSceneSystem` para cambiar de escena.
- `ChestGrabMessage`: Notifica que el jugador ha recogido un cofre.
- `DynamicTrackMessage`: Contiene a qué pista afectada y si encenderla, apagarla o invertir su estado. Usado por `DynamicAudioSystem` para cambiar la música.
- `EnemyDeadMessage`: Notifica que un enemigo ha sido destruido y envía ese enemigo.
- `HealPlayerMessage`: Notifica que se debe curar al jugador y cuánto se debe curar. Usado por `DamageSystem` para curar al jugador.
- `IncreaseEnemyLevelMessage`: Notifica que los enemigos deben ser más fuertes y resistentes. Usado por `EnemySpawnSystem` para alterar las estadisticas de los nuevos enemigos.
- `LeveledUpMessage`: Notifica que el jugador ha subido de nivel. Usado por `StatSystem` para cambiar la UI.
- `PlayerDeadMessage`: Notifica que el jugador ha muerto. Usado por `ChangeSceneSystem` para cambiar a la escena `lose_scene`
- `SpawnBossMessage`: Notifica que debe aparecer un enemigo de tipo *jefe*. Usado poer `EnemySpawnSystem`, responsable de hacer aparecer los jefes.
- `UpdateAliOliWeaponMessage`: **SIN USAR**. Mensaje que activaría el funcionamiento de `AliOliSystem`.
- `XPGrabMessage`: Contiene cuánta experiencia va a obtener el jugador. Usado por `LevelingSystem` para cambiar la experiencia y el nivel del jugador.
