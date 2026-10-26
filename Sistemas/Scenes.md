# Descripción
Sistemas que dan el funcionamiento a la UI de la escena a la que corresponden o manejan mensajes que afectan a las escenas.

# Sistemas
- `LoseSceneSystem`: Da el funcionamiento a los botones de la UI de la escena `lose_scene`.
- `MainMenuSystem`: Da el funcionamiento a los botones de la UI de la escena `main_menu`.
- `PauseSystem`: Da el funcionamiento a los botones de la UI de la escena `pause_scene`.

- `PauseEventSystem`: Detecta el input del jugador para enviar el mensaje de cambio a la escena de pausa.
- `ChangeSceneSystem`: Escucha el mensaje de cambio de escena y llama al método `changeScene` o `changeAndDestroyPreviousScene` de la clase `IScene`.
