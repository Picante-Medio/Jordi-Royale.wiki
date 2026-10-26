# Descripción
Almacena el daño que hace una entidad y a quién puede hacerle daño

# Implementación
```cpp
HCOMPONENT(DamageComponent)

    enum DamageType{ // A quién daña la entidad
        Enemy,       // Daña a enemigos
        Player,      // Daña al jugador
        None         // No daña a nada
    };

    // El daño que hace
    DEFAULT_SERIALIZED_MEMBER(HUGO::Int, Damage, 10); 

    // A quién daña la entidad
    DEFAULT_SERIALIZED_MEMBER(HUGO::Int, DamType, 1);

END_HCOMPONENT()
```
