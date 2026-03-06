# Entornos/7.2        Daniel Ríos Zea

```mermaid
graph LR

Usuario1((Usuario))

subgraph "Ej1"
    E1_CU1([Encender luces])
    E1_CU2([Apagar luces])
end

Usuario1 --- E1_CU1
Usuario1 --- E1_CU2
```

```mermaid
graph LR

Cliente2((Cliente))
Admin2((Administrador))

subgraph "Ej2"
    E2_CU1([Comprar Producto])
    E2_CU2([Aplicar Cupón Descuento])
    E2_CU3([Gestionar Stock])
    
    E2_CU2 -.->|&lt;&lt;extend&gt;&gt;| E2_CU1
end

Cliente2 --- E2_CU1
Admin2 --- E2_CU3

```

```mermaid
graph LR

Espectador3((Espectador))
Editor3((Editor de Contenido))
Pasarela3((Pasarela de Pagos))

subgraph "Ej3"
    E3_CU1([Reproducir Película])
    E3_CU2([Validar Suscripción])
    E3_CU3([Activar Subtítulos])
    E3_CU4([Subir Nuevo Video])
    E3_CU5([Renovar Suscripción])
end

Espectador3 --- E3_CU1
Espectador3 --- E3_CU5
Editor3 --- E3_CU4
E3_CU5 --- Pasarela3

E3_CU1 -.->|&lt;&lt;include&gt;&gt;| E3_CU2
E3_CU3 -.->|&lt;&lt;extend&gt;&gt;| E3_CU1
```
