# Descripción
Componente que almacena la vida de toda entidad que pueda recibir daño y morir.

# Implementación
```cpp
HCOMPONENT(HPComponent)
    // Vida máxima
    DEFAULT_SERIALIZED_MEMBER(HUGO::Int, HPMax, 100);

    // Vida actual
    DEFAULT_SERIALIZED_MEMBER(HUGO::Int, CurrentHP, 100);

    // Si la vida ha llegado a 0 en algún momento
    bool dead = false;
END_HCOMPONENT()
```
