# Advanced Eloquent Filtering & Searching (Laravel)

> Trait `SearchableTrait` + helper `AdvancedFilter` para búsquedas, filtros y ordenamientos avanzados en Eloquent, incluyendo **campos relacionados** vía notación con puntos (`relation.field`). Hecho para Laravel 10+ / PHP 8.1+.

## Tabla de contenido
- [Características](#características)
- [Instalación](#instalación)
- [Uso rápido](#uso-rápido)
- [Estructura del Request](#estructura-del-request)
- [Búsqueda (search)](#búsqueda-search)
- [Filtros (filters)](#filtros-filters)
  - [Operadores soportados](#operadores-soportados)
  - [Ejemplos por operador](#ejemplos-por-operador)
- [Ordenamiento (sort)](#ordenamiento-sort)
  - [Ordenar por relaciones (joins automáticos)](#ordenar-por-relaciones-joins-automáticos)
- [Ejemplos completos](#ejemplos-completos)
- [Buenas prácticas y notas](#buenas-prácticas-y-notas)
- [API de bajo nivel (métodos internos)](#api-de-bajo-nivel-métodos-internos)

---

## Características

- ✅ **Búsqueda global** por múltiples términos separados con `;` (OR) y en múltiples campos especificados por el cliente.
- ✅ **Filtros avanzados** con operadores: `=`, `!=`, `>`, `<`, `>=`, `<=`, `between`, `not between`, `in`, `not in`, `null`, `not null`, `like`, `not like`.
- ✅ **Relaciones**: puedes buscar, filtrar y ordenar usando notación con puntos, por ejemplo: `role.name`, `profile.phone`, `company.country.name`.
- ✅ **Ordenamiento** por campos del modelo o de **modelos relacionados** (el trait hace `LEFT JOIN` automáticamente y ordena por el alias correcto).
- ✅ **Case-insensitive** para búsquedas con `LIKE` (se usa `LOWER()`).
- ✅ **Listo para paginar** con `->paginate()` / `->simplePaginate()`.
- ✅ API limpia: `Model::query()->advancedFilter($request)`.

> **Nota:** El helper incluido en este repo se llama `ParseParamsAdvancedFilter`. El trait importaba `App\Helpers\AdvancedFilter`. Puedes **renombrar** la clase a `AdvancedFilter` o **importarla con alias**. Más abajo se explica.

---

## Instalación

1) Copia los archivos a tu proyecto:
```
app/Models/Traits/SearchableTrait.php
app/Helpers/ParseParamsAdvancedFilter.php
```

2) Ajusta el import del helper dentro del trait.

```php
// en App\Models\Traits\SearchableTrait.php
use App\Helpers\ParseParamsAdvancedFilter;
```


3) En tu **modelo Eloquent**, agrega el trait:
```php
use App\Models\Traits\SearchableTrait;

class User extends Model
{
    use SearchableTrait;

    public function role()
    {
        return $this->belongsTo(Role::class);
    }

    public function profile()
    {
        return $this->hasOne(Profile::class);
    }
}
```

---

## Uso rápido

En tu **controller**:
```php
use App\Models\User;
use Illuminate\Http\Request;

class UserController extends Controller
{
    public function index(Request $request)
    {
        $users = User::with(['role','profile'])
            ->advancedFilter($request)   // <- magia aquí
            ->paginate(15);

        return response($users);
    }
}
```

Desde el **frontend**, manda los parámetros (GET o POST). Ejemplo con Axios (GET):
```js
axios.get('/api/users', {
  params: {
    'searching[search]': 'juan;perez',
    'searching[fields][]': ['name','email','role.name'],
    'searching[filters][0][field]': 'status',
    'searching[filters][0][operator]': 'in',
    'searching[filters][0][value][]': ['active', 'pending'],
    'sort[field]': 'role.name',
    'sort[direction]': 'asc'
  }
})
```

---

## Estructura del Request

El helper `parser(Request $request)` (archivo `ParseParamsAdvancedFilter.php`) espera estas claves:

```php
'searching' => [
    'search'  => [
      'q'      => string,      // "term1;term2;term3"
      'fields' => string[],    // ['name','email','role.name']
    ],
    'filters' => [
      // cada item:
      [
        'field'    => string,  // 'name', 'role.name', etc.
        'operator' => string,  // ver operadores soportados
        'value'    => mixed,   // string|number|array|null
      ],
      // ...
    ],
    'sort'    => [
      'field'       => string|null, // 'name' o 'role.name'
      'direction'   => 'asc'|'desc' (default: 'asc'),
      'field_first' => string       // opcional (ej. 'id') – handy para tu UI
    ]
  ]
```

> En la query-string típica de Laravel, esto viaja como `searching[search]`, `searching[fields][]`, `searching[filters][i][...]`, `sort[field]`, etc.

---

## Búsqueda (search)

- `q`: términos separados por `;`. Cada término se busca con `LIKE '%term%'`.
- `fields`: lista de campos donde buscar. Puedes mezclar campos locales y de relaciones (`role.name`, `profile.phone`).

**Cómo funciona internamente**:
- Normaliza cada término con `mb_strtolower()`.
- Hace un `where` anidado y, por cada término, agrega un `orWhere` que agrupa todos los campos (`OR` entre campos y entre términos).
- Para relaciones usa `orWhereHas(relation, ...)`.

**Ejemplo** (buscar “juan” o “perez” en `name`, `email` y `role.name`):
```
searching[search]=juan;perez
searching[fields][]=name
searching[fields][]=email
searching[fields][]=role.name
```

---

## Filtros (filters)

Cada filtro es un diccionario con: `field`, `operator`, `value`.
- Para **relaciones**: si `field` tiene puntos (`company.country.name`), se aplica automáticamente un `whereHas` con el operador correspondiente.

### Operadores soportados

```
=, !=, >, <, >=, <=,
between, not between,
in, not in,
null, not null,
like, not like
```

> Recomendación: para `between`/`not between`, envía `value` como arreglo de **dos** elementos: `[min, max]`.  
> Para `in`/`not in`, envía `value` como arreglo de valores: `['a','b','c']`.

### Ejemplos por operador

- **Igual (=)**  
  Filtra usuarios con `status = 'active'`:
  ```
  searching[filters][0][field]=status
  searching[filters][0][operator]=
  searching[filters][0][value]=active
  ```

- **Distinto (!=)**  
  ```
  searching[filters][0][field]=status
  searching[filters][0][operator]=!=
  searching[filters][0][value]=banned
  ```

- **Mayor que (>)**  
  ```
  searching[filters][0][field]=age
  searching[filters][0][operator]=>
  searching[filters][0][value]=17
  ```

- **Menor o igual (<=)**  
  ```
  searching[filters][0][field]=age
  searching[filters][0][operator]=<=
  searching[filters][0][value]=30
  ```

- **Between**  
  Edades entre 18 y 25 (incluye límites):
  ```
  searching[filters][0][field]=age
  searching[filters][0][operator]=between
  searching[filters][0][value][]=18
  searching[filters][0][value][]=25
  ```

- **Not Between**  
  ```
  searching[filters][0][field]=created_at
  searching[filters][0][operator]=not between
  searching[filters][0][value][]=2025-01-01
  searching[filters][0][value][]=2025-01-31
  ```

- **IN**  
  ```
  searching[filters][0][field]=status
  searching[filters][0][operator]=in
  searching[filters][0][value][]=active
  searching[filters][0][value][]=pending
  ```

- **NOT IN**  
  ```
  searching[filters][0][field]=role_id
  searching[filters][0][operator]=not in
  searching[filters][0][value][]=1
  searching[filters][0][value][]=2
  ```

- **NULL**  
  ```
  searching[filters][0][field]=deleted_at
  searching[filters][0][operator]=null
  ```

- **NOT NULL**  
  ```
  searching[filters][0][field]=last_login_at
  searching[filters][0][operator]=not null
  ```

- **LIKE** (case-insensitive)  
  ```
  searching[filters][0][field]=email
  searching[filters][0][operator]=like
  searching[filters][0][value]=@empresa.com
  ```

- **NOT LIKE** (case-insensitive)  
  ```
  searching[filters][0][field]=name
  searching[filters][0][operator]=not like
  searching[filters][0][value]=test
  ```

- **Relación + operador** (ejemplo con `role.name`)  
  ```
  searching[filters][0][field]=role.name
  searching[filters][0][operator]==
  searching[filters][0][value]=Admin
  ```

- **Usando `boolean = or`**  
  ```
  searching[filters][0][field]=status
  searching[filters][0][operator]==
  searching[filters][0][value]=active
  searching[filters][0][boolean]=or

  searching[filters][1][field]=status
  searching[filters][1][operator]==
  searching[filters][1][value]=pending
  searching[filters][1][boolean]=or
  ```

---

## Ordenamiento (sort)

Parámetros dentro de `sort`:
- `field`: campo local o de relación (e.g., `name`, `role.name`, `company.country.name`).
- `direction`: `asc` o `desc`. Cualquier otro valor cae en `asc` por defecto.

```
// ejemplo
sort[field]=role.name
sort[direction]=asc
```

### Ordenar por relaciones (joins automáticos)

Para campos relacionados, el trait internamente:

1. Separa la ruta por puntos (`company.country.name` → `company` → `country` → `name`).
2. Recorre cada relación y genera `LEFT JOIN` con alias únicos (`{table}_rel_{i}`).
3. Ordena por `alias.field` y mantiene el `SELECT` del `table` base (`base_table.*`).

Esto soporta **cadenas de relaciones** (profundidad > 1).  
Ejemplos de `sort[field]` válidos: `role.name`, `profile.phone`, `company.country.name`.

> Tip: si ves filas duplicadas al joinear relaciones 1:N, puedes agregar `->distinct()` en tu query antes de paginar.

---

## Ejemplos completos

### 1) Búsqueda + múltiples filtros + ordenamiento por relación
```
searching[search]=juan;perez
searching[fields][]=name
searching[fields][]=email
searching[fields][]=role.name

searching[filters][0][field]=status
searching[filters][0][operator]=in
searching[filters][0][value][]=active
searching[filters][0][value][]=pending

searching[filters][1][field]=age
searching[filters][1][operator]=>=
searching[filters][1][value]=18
searching[filters][1][boolean]=and

sort[field]=role.name
sort[direction]=asc
```

### 2) Rango de fechas + filtro en relación + OR boolean
```
searching[filters][0][field]=created_at
searching[filters][0][operator]=between
searching[filters][0][value][]=2025-08-01
searching[filters][0][value][]=2025-08-31

searching[filters][1][field]=role.name
searching[filters][1][operator]==
searching[filters][1][value]=Admin
searching[filters][1][boolean]=or
```

### 3) Todo junto desde JavaScript (objeto)
```js
const payload = {
  searching: {
    search: 'juan;perez',
    fields: ['name','email','role.name'],
    filters: [
      { field: 'status', operator: 'in', value: ['active','pending']},
      { field: 'age', operator: '>=', value: 18 },
    ]
  },
  sort: { field: 'role.name', direction: 'asc' }
};

axios.get('/api/users', { params: payload });
```

---

## Buenas prácticas y notas

- **Valida/whitelistea campos en tu capa de Controller/Request.** Aunque el trait valida operadores, asume que los nombres de campo recibidos son válidos. Puedes limitar qué campos y relaciones expone tu API.
- **Índices**: para búsquedas/ordenamientos frecuentes, agrega índices a columnas usadas (incluyendo claves foráneas).
- **Rendimiento**: ordenar por relaciones hace `LEFT JOIN`. Evita ordenar por relaciones profundas en tablas muy grandes sin índices adecuados.
- **Paginación**: usa `->paginate()` después de `advancedFilter()` para resultados consistentes.
- **Case-insensitive**: se usa `LOWER()` en comparaciones `LIKE`. En bases de datos con collations case-insensitive, esto puede ser redundante.
- **NULL**: operadores `null` y `not null` ignoran el `value`.
- **Entre paréntesis**: los filtros se agrupan en un `where(...)` principal; dentro, cada filtro se añade con el booleano que elijas.

---

## API de bajo nivel (métodos internos)

Estos son los métodos relevantes dentro del trait `SearchableTrait` (resumen):

- `scopeAdvancedFilter(Builder $query, Request $request): Builder`  
  Punto de entrada. Llama al helper `AdvancedFilter::parser($request)`, valida/normaliza y aplica **search**, **filters** y **sort**, en ese orden.

- `applySearch(Builder $query, array $search): Builder`  
  Implementa la búsqueda global sobre campos locales y de relaciones (`orWhereHas`), usando `LOWER(...) LIKE "%term%"` por cada término.

- `applyFilters(Builder $query, array $filters): Builder`  
  Agrupa los filtros en un `where(...)` y delega cada filtro a `applySingleFilter(...)`.

- `applySingleFilter(Builder $query, array $filter): void`  
  Revisa si el `field` apunta a relación (contiene `.`). Si sí, usa `applyRelationFilter(...)`; si no, `applyStandardFilter(...)`.

- `applyStandardFilter(Builder $query, string $field, string $operator, $value, string $boolean): void`  
  Aplica operadores clásicos (`where`, `whereIn`, `whereBetween`, `whereNull`, `like`, etc.). Resuelve alias/tabla con `resolveFieldWithAlias(...)` y normaliza valores con `normalizeTerm(...)`.

- `applyRelationFilter(Builder $query, string $fieldPath, string $operator, $value, string $boolean): void`  
  Convierte `foo.bar.baz` en `whereHas('foo.bar', fn($q) => ...)` y dentro llama `applyStandardFilter(...)` sobre el campo de la relación.

- `applySorting(Builder $query, array $sort): Builder`  
  Si `field` tiene `.`, delega a `applyRelationSort(...)`. Si no, `orderBy(field, direction)`.

- `applyRelationSort(Builder $query, string $fieldPath, string $direction): Builder`  
  Genera `LEFT JOIN` por cada relación en la ruta (`belongsTo` vs otras) con **aliases** tipo `table_rel_{i}` y termina con `orderBy("{alias}.{field}", direction)`.

- `resolveFieldWithAlias(Builder $query, string $field): string`  
  Si no hay `.`, antepone el *table name* del modelo base (evita ambigüedad al joinear).

- `normalizeTerm($term)`  
  Normaliza a minúsculas con `mb_strtolower(trim(...))`. Acepta `string` o `array`.

---

¿Listo para usarlo? Agrégalo a tu modelo, envía parámetros desde tu UI y ¡listo! Cualquier duda o mejora que quieras sumar, abre un issue o PR en tu repo. 🇬🇹
