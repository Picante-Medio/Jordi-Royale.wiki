# Descripción
Sistemas que manejan todo aquello que pueda reducir la vida de una entidad.

# Sistemas
- `DamageSystem`: Sistema que recorre todos las entidades con componente de daño, comprueba si han chocado con una entidad que tenga componente de vida y, si esta entidad debe ser dañada (Factor que se determina por el campo  `damageType` de `DamageComponent`), resta el daño del `DamageComponent` al `HPComponent` correspondiente.
- `FartonSystem`: Sistema responsable de activar el ataque "Farton" de Jordi, un proyectil que viaja en línea recta hacia el enemigo más cercano y lo daña al contacto.
- `AliOliSystem`: **SIN HACER**. Sistema responsable de activar el ataque "ali-oli" de Jordi, un area de daño alrededor de Jordi que afecta a los enemigos.
- `PaellaSystem`: **SIN HACER**. Sistema responsable de activar el ataque "paella" de Jordi, un proyectil que orbita a su alrededor y daña a los enemigos que toque.
