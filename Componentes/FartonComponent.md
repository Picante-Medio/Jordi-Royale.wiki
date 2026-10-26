# Descripción
Componente que almacena la información exclusiva de los proyectiles de tipo *fartón* que dispara Jordi a los enemigos.

# Implementación

```cpp
HCOMPONENT(FartonComponent)
    // Distancia a la que muere el proyectil
    DEFAULT_SERIALIZED_MEMBER(float, maxDist, 15.0f)

    // Velocidad de movimiento del proyectil
    DEFAULT_SERIALIZED_MEMBER(float, speed, 6.0f)

    // distancia que lleva recorrida
    float distance = 0.0f;
END_HCOMPONENT()
```
