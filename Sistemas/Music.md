# Descripción
Sistemas que se encargan del tratado de las capas de música que se escuchan en el juego

# Sistemas
- `AudoEventsSystem`: Registra en la consola de comandos la función `toggle(trackname)`, que envía un mensaje para activar una pista de música dado su nombre.
- `DynamicAudioSystem`: Escucha el mensaje `DynamicAudioMessage` y, usando sus campos, altera el estado de una pista de música.
- `MusicSystem`: Activa las pistas que corresponden a la música del menú principal y la escena de juego dependiendo de en cuál de estas se encuentre.
