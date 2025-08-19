Advanced Filtering and Searching for Laravel Eloquent
Este paquete proporciona un sistema avanzado de filtrado, búsqueda y ordenación para modelos Eloquent en Laravel. Ofrece una solución flexible y potente para manejar consultas complejas con una sintaxis sencilla.

Características principales
Búsqueda avanzada en múltiples campos con soporte para relaciones

Filtrado flexible con diversos operadores lógicos

Ordenación incluyendo campos de relaciones

Validación automática de parámetros

Soporte para relaciones en todos los aspectos (búsqueda, filtrado, ordenación)

Normalización de términos para búsquedas case-insensitive

Instalación
Simplemente incluye el trait SearchableTrait en tus modelos Eloquent:

php
use App\Models\Traits\SearchableTrait;
use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    use SearchableTrait;
    
    // ...
}
Uso básico
Búsqueda
php
// Ejemplo de solicitud HTTP con parámetros de búsqueda
$request = new Request([
    'searching' => [
        'search' => 'term',
        'fields' => ['name', 'description', 'category.name']
    ]
]);

// Aplicar el filtro avanzado
$results = Product::advancedFilter($request)->get();
Filtrado
php
$request = new Request([
    'searching' => [
        'filters' => [
            [
                'field' => 'price',
                'operator' => '>',
                'value' => 100
            ],
            [
                'field' => 'category.name',
                'operator' => 'like',
                'value' => 'electronics'
            ]
        ]
    ]
]);

$results = Product::advancedFilter($request)->get();
Ordenación
php
$request = new Request([
    'sort' => [
        'field' => 'category.name',
        'direction' => 'desc'
    ]
]);

$results = Product::advancedFilter($request)->get();
Uso avanzado
Operadores de filtrado soportados
Operadores básicos: =, !=, >, <, >=, <=

Operadores especiales:

between / not between (requiere array de 2 valores)

in / not in (acepta array o valor único)

null / not null (ignora el valor)

like / not like (búsqueda parcial case-insensitive)

Ejemplo:

php
$filters = [
    [
        'field' => 'created_at',
        'operator' => 'between',
        'value' => ['2023-01-01', '2023-12-31']
    ],
    [
        'field' => 'status',
        'operator' => 'in',
        'value' => ['active', 'pending']
    ],
    [
        'field' => 'deleted_at',
        'operator' => 'null',
        'boolean' => 'or'
    ]
];
Búsqueda con múltiples términos
Puedes separar términos de búsqueda con punto y coma (;):

php
$search = 'phone;wireless;bluetooth';
// Buscará registros que contengan cualquiera de estos términos
Campos de relación
Puedes buscar, filtrar y ordenar por campos de relaciones usando notación de puntos:

php
// Búsqueda
'fields' => ['category.name', 'manufacturer.country']

// Filtrado
'field' => 'user.profile.age'

// Ordenación
'field' => 'orders.total'
Ejemplos completos
Ejemplo 1: Búsqueda y filtrado combinado
php
$request = new Request([
    'searching' => [
        'search' => 'smartphone;android',
        'fields' => ['name', 'description', 'category.name'],
        'filters' => [
            [
                'field' => 'price',
                'operator' => 'between',
                'value' => [200, 1000]
            ],
            [
                'field' => 'stock',
                'operator' => '>',
                'value' => 0
            ]
        ]
    ],
    'sort' => [
        'field' => 'category.name',
        'direction' => 'asc'
    ]
]);

$products = Product::advancedFilter($request)->paginate(15);
Ejemplo 2: Filtrado complejo con relaciones
php
$request = new Request([
    'searching' => [
        'filters' => [
            [
                'field' => 'orders.status',
                'operator' => '=',
                'value' => 'completed',
                'boolean' => 'and'
            ],
            [
                'field' => 'orders.created_at',
                'operator' => 'between',
                'value' => ['2023-01-01', '2023-03-31'],
                'boolean' => 'and'
            ],
            [
                'field' => 'profile.subscription',
                'operator' => '=',
                'value' => 'premium',
                'boolean' => 'or'
            ]
        ]
    ]
]);

$users = User::advancedFilter($request)->get();
Consideraciones de rendimiento
Para relaciones complejas, considera agregar índices a las columnas frecuentemente usadas en búsquedas/filtros.

Las búsquedas con LIKE en grandes conjuntos de datos pueden ser lentas.

El ordenamiento por campos de relaciones realiza JOINs, lo que puede impactar el rendimiento con tablas grandes.

Mejoras futuras
Soporte para agregación en filtros (min, max, avg)

Búsqueda full-text para motores que lo soporten

Cacheado de consultas frecuentes

Contribución
¡Las contribuciones son bienvenidas! Por favor abre un issue o envía un PR para cualquier mejora, corrección de bugs o nueva funcionalidad.