# Central de Misiones de Vice City v1.0

> Recuperatorio del Segundo Parcial de **Programación II**, desarrollado en **Java** con genéricos, expresiones lambda y persistencia de datos.
> Tecnicatura Universitaria en Programación – UTN Avellaneda.

![Java](https://img.shields.io/badge/Java-11%2B-orange)
![Genericos](https://img.shields.io/badge/Tema-Genericos%20y%20Lambdas-blue)
![Estado](https://img.shields.io/badge/Estado-Entregado-success)

---

## Datos académicos

| | |
|---|---|
| **Materia** | Programación II |
| **Instancia** | Recuperatorio – Segundo Parcial |
| **Cuatrimestre** | 2º Cuatrimestre 2026 |
| **División** | 322-2 |
| **Docentes** | Baus / Bustos |
| **Alumno** | Papetti, Fabricio |

---

## Descripción

En el universo de **GTA VI**, Jason y Lucia administran desde una central digital las misiones disponibles
en Vice City y sus alrededores. El sistema permite **administrar, buscar, seleccionar, modificar, ordenar y
analizar** misiones, y conserva la información entre sesiones mediante archivos binarios, CSV y TXT.

Cada misión tiene un identificador único e inmutable, nombre, ubicación, recompensa económica, dificultad
(entero entre 1 y 5), tipo (`PRINCIPAL`, `SECUNDARIA`, `CARRERA`, `TRANSPORTE`, `EXPLORACION`) y estado
(`PENDIENTE`, `EN_PROGRESO`, `COMPLETADA`).

El componente central, `CentralMisiones<T>`, es **genérico y no depende de `Mision`**, por lo que puede
reutilizarse para administrar vehículos, personajes o propiedades.

---

## Reglas de negocio

| Regla | Detalle |
|---|---|
| Orden natural | Por `id`, de menor a mayor. |
| Igualdad | Dos misiones son iguales si tienen el mismo `id`. |
| Recompensa | No puede ser negativa. Si lo es, lanza `IllegalArgumentException`. |
| Dificultad | Debe estar entre 1 y 5, definida con constantes `DIFICULTAD_MIN` y `DIFICULTAD_MAX`. |
| Validaciones | Se aplican al construir el objeto y también en cada setter. |
| Duplicados | Agregar una misión con un `id` existente lanza `ElementoDuplicadoException` (no chequeada). |
| `agregarTodos` | Reutiliza `agregar`; ante un duplicado propaga la excepción y conserva lo agregado hasta ese momento. |
| Carga binaria y CSV | Reemplaza los elementos que había almacenados. |

---

## Funcionalidades

- [x] Agregar misiones individualmente o en lote, sin permitir duplicados.
- [x] Obtener una copia de las misiones sin exponer la colección interna.
- [x] Filtrar y contar misiones según un criterio (`Predicate`).
- [x] Actualizar solo las misiones que cumplan una condición (`Consumer`) e informar cuántas se afectaron.
- [x] Eliminar misiones por condición usando explícitamente un `Iterator`.
- [x] Transformar las misiones en otro tipo de dato (`Function`), por ejemplo nombres o recompensas.
- [x] Acumular valores mediante la interfaz funcional propia `Calculador<T>`.
- [x] Ordenar por orden natural o por cualquier `Comparator`.
- [x] Guardar y cargar en archivo binario (serialización) y CSV.
- [x] Exportar reportes TXT con título, criterio de selección y formato definidos por quien llama.
- [x] Crear automáticamente la carpeta de destino si no existe antes de escribir un archivo.

---

## Diseño

### Estructura de tipos

```
        «interface»            «interface»           «interface»
        Administrable<T>       Persistible<T>        CSVSerializable
              ▲                      ▲                     ▲
              └──────────┬───────────┘                     │
                         │                                 │
              CentralMisiones<T extends                    │
              CSVSerializable & Serializable &             │
              Comparable<? super T>>                       │
                         ▲ (usada con T = Mision)          │
                         │                                 │
                      Mision ──────────────────────────────┘
                (Comparable, Serializable, CSVSerializable)
```

### Conceptos aplicados

| Concepto | Aplicación |
|---|---|
| **Genéricos con cotas** | `CentralMisiones<T extends CSVSerializable & Serializable & Comparable<? super T>>`. |
| **Método genérico** | `<R> List<R> transformar(Function<? super T, ? extends R>)`, el tipo de salida se decide en cada llamada. |
| **Wildcards (PECS)** | `List<? extends Mision>` para leer y `List<? super Mision>` para agregar. |
| **Expresiones lambda** | Todas las operaciones del `main` se resuelven con lambdas. |
| **Interfaz funcional propia** | `Calculador<T>` con `double calcular(T elemento)`. |
| **Interfaces** | `Administrable`, `Persistible`, `CSVSerializable` e `Iterable`. |
| **Enumerados** | `TipoMision` y `EstadoMision`. |
| **Excepciones** | `ElementoDuplicadoException` (unchecked) e `IllegalArgumentException` en las validaciones. |
| **Persistencia** | Serialización binaria, CSV y reporte TXT. |
| **Composición** | `CentralMisiones` es dueña de su `List<T>` interna. |
| **Encapsulamiento** | Atributos `private`, `id` `final` y validaciones centralizadas en los setters. |

### Decisiones de diseño

- `CentralMisiones` **no conoce a `Mision`**: solo exige que `T` sea comparable, serializable y convertible a CSV.
- `acumular` está declarado en `Administrable` y no sabe qué atributo se suma; el cálculo llega por parámetro.
- Los métodos `filtrar`, `contar` y `transformar` **no modifican** la colección original.
- `obtenerTodos()` y el iterador trabajan sobre una **copia defensiva**.
- `eliminarSi` usa un `Iterator` explícito y `it.remove()`, la forma segura de borrar mientras se recorre.
- `buscar mejor valor` no se incluye porque esta consigna no lo pide.
- Los límites de dificultad y el encabezado CSV son **constantes `private static final`**.
- La lógica de archivos vive en `ArchivoBinario`, `ArchivoCSV` y `ArchivoTXT`; la clase genérica solo delega.
- `Archivos.crearCarpetaPadre` crea la carpeta de destino antes de escribir, para no fallar si `data` no existe.
- El bonus del 10 % de las misiones principales se calcula **dentro de la lambda**, sin modificar las recompensas.

---

## Estructura del proyecto

```
Recuperatorio-2doParcialProgramacion-II-Papetti-Fabricio/
├── src/
│   ├── app/
│   │   └── App.java
│   ├── config/
│   │   └── AppConfig.java
│   ├── data/
│   │   └── (archivos generados: misiones.bin, misiones.csv, reporte.txt)
│   ├── exceptions/
│   │   └── ElementoDuplicadoException.java
│   ├── model/
│   │   ├── Mision.java
│   │   ├── TipoMision.java
│   │   └── EstadoMision.java
│   ├── persistence/
│   │   ├── CSVSerializable.java
│   │   ├── Persistible.java
│   │   ├── ArchivoBinario.java
│   │   ├── ArchivoCSV.java
│   │   └── ArchivoTXT.java
│   ├── service/
│   │   ├── Administrable.java
│   │   ├── CentralMisiones.java
│   │   └── ServicioMisiones.java
│   └── util/
│       ├── Calculador.java
│       └── Archivos.java
└── README.md
```

---

## Cómo ejecutar

### Requisitos

- JDK 11 o superior
- NetBeans, IntelliJ IDEA, Eclipse o cualquier terminal

### Desde NetBeans

1. **File → Open Project** y seleccionar la carpeta del proyecto.
2. Clic derecho sobre el proyecto → **Clean and Build** (`Shift + F11`).
3. Ejecutar `App.java` con **Run File** (`Shift + F6`).

### Desde la terminal

```bash
# Ejecutar siempre desde la raíz del proyecto (las rutas son relativas)

# Compilar
javac -d out $(find src -name "*.java")

# Ejecutar
java -cp out app.App
```

---

## Salida esperada

Resultados principales con los datos de prueba:

```
Misiones dificiles: 2
Misiones bonificadas: 2
Misiones finalizadas: 1
Total pendiente: $56000.0
Total potencial: $52800.0
Misiones eliminadas: 3
Misiones restantes: 3
```

Reporte generado en `src/data/reporte.txt`:

```
MISIONES PENDIENTES DE ALTA PRIORIDAD
-------------------------------------

[105] El secreto de Leonida - $30000.0
[104] Luces de Vice City - $18000.0
```

Archivo generado en `src/data/misiones.csv`:

```
id,nombre,ubicacion,recompensa,dificultad,tipo,estado
103,Entre las sombras,Downtown,20000.0,5,SECUNDARIA,COMPLETADA
101,Carrera nocturna,Downtown,8000.0,2,CARRERA,PENDIENTE
...
```

---

## Autor

**Fabricio Papetti**
Tecnicatura Universitaria en Programación – UTN Avellaneda
