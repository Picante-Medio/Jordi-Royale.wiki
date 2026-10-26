# Descripción
Componente que almacena la experiencia acumulada y el nivel que tiene actualmente el jugador.

# Implementación
```cpp
HCOMPONENT(LevelComponent)
    // Nivel actual
    DEFAULT_SERIALIZED_MEMBER(int, level, 1)

    // Experiencia actual
    unsigned long int currentExperience = 0;

    // Experiencia que se necesita para subir de nivel
    unsigned long int experienceToNextLevel = 100;
END_HCOMPONENT()
```
