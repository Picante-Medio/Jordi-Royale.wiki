# Descripción
Almacena información relevante para el sistema de música dinámica: Volúmenes, nombre de la pista y tiempo de transición.

# Implementación
```cpp
HCOMPONENT(DynamicAudioComponent)
    // Volumen cuando una pista está activa
    DEFAULT_SERIALIZED_MEMBER(float, maxVolume, 1.0f);

    // Volumen cuando una pista no está activa
    DEFAULT_SERIALIZED_MEMBER(float, minVolume, .0f);

    // Nombre del archivo de audio
    DEFAULT_SERIALIZED_MEMBER(std::string, audioName, "");

    // Tiempo de fade-in o fade-out
    DEFAULT_SERIALIZED_MEMBER(float, interpolationMiliseconds, 1500.0f);
END_HCOMPONENT()
```
