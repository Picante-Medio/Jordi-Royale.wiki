# Descripción
Componente que almacena toda la información que es exclusiva del jugador.

# Implementación

```cpp
HCOMPONENT(PlayerComponent)
    // Fuerza que se aplica al saltar
    DEFAULT_SERIALIZED_MEMBER(float, jumpPower, 500.0f);

    // Radio de alcance para recoger experiencia
    DEFAULT_SERIALIZED_MEMBER(float, xpPickupRange, 5.0f);

    // Radio de alcance para recoger otros objetos
    DEFAULT_SERIALIZED_MEMBER(float, objectPickupRange, 1.0f);

    // Número de saltos que puede dar en el aire
    DEFAULT_SERIALIZED_MEMBER(HUGO::Int, airJumps, 0);
END_HCOMPONENT()
```
