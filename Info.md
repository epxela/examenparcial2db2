# ConnectU - Sección I: Conceptos Fundamentales

## 1. Base de datos basada en grafos

Una base de datos basada en grafos es un sistema de gestión de datos que utiliza estructuras de grafos (nodos, aristas y propiedades) para representar y almacenar información. Los datos se modelan como una red interconectada donde las entidades son nodos y las relaciones entre ellas son aristas.

**Dos ventajas principales sobre bases relacionales tradicionales:**

- **Consultas de relaciones más eficientes**: Las bases de datos de grafos están optimizadas para recorrer relaciones complejas sin necesidad de múltiples JOINs costosos. En ConnectU, encontrar "amigos de amigos" o "grupos de estudio relacionados" es mucho más rápido.

- **Flexibilidad en el esquema**: Permiten agregar nuevos tipos de nodos y relaciones sin alterar la estructura existente, ideal para redes sociales que evolucionan constantemente (nuevas funcionalidades como mentorías, proyectos colaborativos, etc.).

## 2. Redis y problemas que resuelve

**Redis** resuelve principalmente problemas de acceso rápido a datos y almacenamiento temporal:

- **Cache de alto rendimiento**: Almacena datos frecuentemente accedidos en memoria RAM
- **Sesiones de usuario**: Manejo rápido de autenticación y estado
- **Contadores en tiempo real**: Likes, visualizaciones, notificaciones
- **Colas de mensajes**: Procesamiento asíncrono de tareas

Se clasifica como base de datos clave-valor porque almacena datos como pares simples donde cada valor se asocia a una clave única, permitiendo acceso directo y extremadamente rápido (O(1)) sin necesidad de consultas complejas.

## 3. Diferencia entre nodo y relación en Neo4j

**Nodo**: 

Representa una entidad o objeto del dominio. En ConnectU serían:
  - Estudiantes
  - Cursos
  - Profesores
  - Grupos de estudio
  - Universidades

**Relación**: 

Representa la conexión o interacción entre dos nodos. En ConnectU serían:
  - SIGUE (estudiante → estudiante)
  - PERTENECE_A (estudiante → grupo)
  - RECOMIENDA (estudiante → curso)
  - IMPARTE (profesor → curso)

## 4. Propiedades en Neo4j

Las propiedades son atributos que pueden asignarse tanto a nodos como a relaciones para almacenar información específica.

**Aplicación en el modelo de red social ConnectU:**

**Propiedades de nodos:**
- Estudiante: {nombre: "Ana García", carrera: "Ingeniería", semestre: 6, email: "ana@universidad.edu"}
- Curso: {codigo: "CS101", nombre: "Programación", creditos: 4, dificultad: "intermedio"}

**Propiedades de relaciones:**
- SIGUE: {desde: "2024-01-15", tipo: "académico"}
- RECOMIENDA: {puntuacion: 4.5, comentario: "Excelente profesor", fecha: "2024-03-10"}
- PERTENECE_A: {rol: "moderador", activo: true, fecha_ingreso: "2024-02-01"}

Esto permite realizar consultas sofisticadas como encontrar estudiantes de mi carrera que recomendaron cursos con puntuación mayor que 4.0 en los últimos 3 meses.

## Parte A – Modelado en Neo4j

### a) Modelo del Grafo - ConnectU

**Descripción del Grafo:**
```
(Estudiante:Juan) -[:SIGUE]-> (Estudiante:María)
                  -[:PERTENECE_A]-> (GrupoEstudio:Grupo_BD)
                  -[:RECOMIENDA]-> (Profesor:Carlos_García)

(Estudiante:María) -[:PERTENECE_A]-> (GrupoEstudio:Grupo_BD)
                   -[:PERTENECE_A]-> (GrupoEstudio:Grupo_IA)

(GrupoEstudio:Grupo_BD) -[:ASOCIADO_A]-> (Curso:Bases_de_Datos_II)
(GrupoEstudio:Grupo_IA) -[:ASOCIADO_A]-> (Curso:Inteligencia_Artificial)

(Estudiante:Ana) -[:PERTENECE_A]-> (GrupoEstudio:Grupo_BD)
                 -[:RECOMIENDA]-> (Profesor:Carlos_García)
```

**Representación Visual:**

![Imagen del grafo](https://podcast502.com/numeros/grafo.png "Grafo")

### b) Consultas Cypher

**1. Encontrar los compañeros de grupo de 'Juan Pérez':**
```cypher
MATCH (juan:Estudiante {nombre: 'Juan Pérez'})-[:PERTENECE_A]->(grupo:GrupoEstudio)
MATCH (compañero:Estudiante)-[:PERTENECE_A]->(grupo)
WHERE compañero <> juan
RETURN compañero.nombre AS compañeros_de_grupo
```

**2. Contar cuántos estudiantes recomiendan al profesor 'Carlos García':**
```cypher
MATCH (estudiante:Estudiante)-[:RECOMIENDA]->(profesor:Profesor {nombre: 'Carlos García'})
RETURN COUNT(estudiante) AS total_recomendaciones
```

**3. Obtener los grupos asociados al curso 'Bases de Datos II':**
```cypher
MATCH (curso:Curso {nombre: 'Bases de Datos II'})<-[:ASOCIADO_A]-(grupo:GrupoEstudio)
RETURN grupo.nombre AS grupos_asociados
```

### Estructura de Nodos y Propiedades

**Nodos:**
- `(:Estudiante {nombre, carrera, semestre, email})`
- `(:GrupoEstudio {nombre, descripcion, fecha_creacion})`
- `(:Curso {nombre, codigo, creditos, semestre})`
- `(:Profesor {nombre, departamento, especialidad})`

**Relaciones con propiedades:**
- `[:SIGUE {fecha_inicio, tipo_relacion}]`
- `[:PERTENECE_A {rol, fecha_ingreso, activo}]`
- `[:ASOCIADO_A {periodo_academico}]`
- `[:RECOMIENDA {puntuacion, comentario, fecha}]`


# Parte B – Redis

## 1. Tres claves Redis para ConnectU

### **Clave 1: `session:user:12345`** - **HASH**
```redis
HSET session:user:12345 
     "user_id" "12345"
     "username" "juan.perez"
     "last_activity" "2024-03-15T10:30:00Z"
     "online_status" "active"
     "current_course" "BD101"
```
**Propósito**: Almacenar información de sesión del usuario con múltiples campos.

### **Clave 2: `notifications:user:12345`** - **LIST**
```redis
LPUSH notifications:user:12345 
      "María te siguió" 
      "Nuevo mensaje en Grupo BD" 
      "Carlos García fue recomendado"
```
**Propósito**: Cola de notificaciones del usuario, donde las más recientes aparecen primero.

### **Clave 3: `trending:groups`** - **SORTED SET**
```redis
ZADD trending:groups 
     150 "grupo_bd_avanzado"
     89 "grupo_ia_machine_learning" 
     76 "grupo_algoritmos"
```
**Propósito**: Ranking de grupos más populares con scores de actividad/miembros.

## 2. Almacenamiento y Recuperación

### **a) Últimos 5 cursos visitados por un estudiante**

**Almacenar:**
```redis
# Agregar nuevo curso visitado al inicio de la lista
LPUSH courses:visited:user:12345 "BD102"
LPUSH courses:visited:user:12345 "IA201"
LPUSH courses:visited:user:12345 "ALG301"

# Mantener solo los últimos 5
LTRIM courses:visited:user:12345 0 4
```

**Recuperar:**
```redis
# Obtener los últimos 5 cursos visitados
LRANGE courses:visited:user:12345 0 4

# Resultado: ["ALG301", "IA201", "BD102", "PROG101", "MAT201"]
```

### **b) Los 3 grupos más populares del momento**

**Almacenar/Actualizar:**
```redis
# Incrementar popularidad cuando alguien se une o interactúa
ZINCRBY trending:groups 1 "grupo_bd_avanzado"
ZINCRBY trending:groups 1 "grupo_ia_machine_learning"

# Establecer score directo basado en métricas
ZADD trending:groups 156 "grupo_bd_avanzado" 92 "grupo_ia_machine_learning"
```

**Recuperar:**
```redis
# Obtener top 3 grupos más populares (mayor score primero)
ZREVRANGE trending:groups 0 2 WITHSCORES

# Resultado: 
# 1) "grupo_bd_avanzado" 2) "156"
# 3) "grupo_ia_machine_learning" 4) "92" 
# 5) "grupo_algoritmos" 6) "76"
```

## 3. ¿Por qué Redis es útil junto con Neo4j?

### **Complementariedad de funciones:**

**Redis (Datos temporales y cache):**
- **Velocidad extrema**: Acceso en microsegundos para datos frecuentes
- **Sesiones de usuario**: Login, preferencias, estado online
- **Cache de consultas**: Resultados de búsquedas populares de Neo4j
- **Métricas en tiempo real**: Contadores, rankings, actividad reciente
- **Datos volátiles**: Notificaciones, carritos de cursos, vistas temporales

**Neo4j (Relaciones persistentes):**
- **Relaciones complejas**: Redes de seguimiento, recomendaciones
- **Consultas analíticas**: "Amigos de amigos", caminos más cortos
- **Persistencia**: Datos principales que deben conservarse
- **Consultas complejas**: Algoritmos de grafos, análisis de comunidades

### **Arquitectura híbrida ideal:**
```
Usuario → Redis (cache/sesión) → Neo4j (consulta principal) → Redis (cache resultado)
```

**Ejemplo práctico:**
1. Usuario busca "grupos de BD" → Redis verifica cache
2. Si no existe → Neo4j ejecuta consulta compleja de recomendaciones
3. Resultado se guarda en Redis por 10 minutos
4. Métricas de búsqueda se actualizan en Redis en tiempo real

**Beneficios combinados:**
- **Performance**: Lo mejor de ambos mundos
- **Escalabilidad**: Redis maneja picos de tráfico
- **Funcionalidad**: Neo4j para lógica compleja, Redis para UX rápida
