# Descripción
Componente de todo aquello que puede ser recogido por el jugador

# Implementación
```cpp
HCOMPONENT(PickableComponent)
    // Distancia a la que el jugador tiene que estar para recoger este objeto
    DEFAULT_SERIALIZED_MEMBER(float, pickupRadius, 0.5f);
END_HCOMPONENT()
```
