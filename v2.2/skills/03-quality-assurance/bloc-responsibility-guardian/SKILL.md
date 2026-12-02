# Skill: BLoC Responsibility Guardian - Modularidad Blindada

Este manual define los principios, patrones y señales de alerta para garantizar que cada BLoC tenga responsabilidades bien definidas y que la comunicación entre BLoCs siga patrones consistentes. Su objetivo es prevenir BLoCs sobrecargados, datos duplicados y parpadeos en la UI por mala asignación de responsabilidades.

**Cuándo aplicar este skill:**
- Al diseñar un BLoC nuevo
- Al agregar campos, eventos o handlers a un BLoC existente
- Al detectar parpadeos (flashes) en la UI durante transiciones de estado
- Durante auditorías de código (quality-auditor)
- Cuando un widget necesita acceder a múltiples BLoCs para mostrar un dato

---

## 1. Principio de Responsabilidad Única por BLoC

### 1.1 La Regla del "Por Qué Cambia"

Un BLoC debe tener **UNA sola razón para cambiar**. Si puedes identificar dos o más razones independientes por las que un BLoC necesitaría modificarse, debe separarse.

**Pregunta clave:** "Si modifico la lógica de X, ¿tengo que tocar este BLoC?"
- Si la respuesta es **NO** → X no pertenece a este BLoC
- Si la respuesta es **SÍ** → X sí pertenece, pero verifica que no haya otras razones

**Ejemplo — Anti-pattern:**
```dart
class DispatchBloc {
  // Responsabilidad 1: Proceso de despacho (líneas, totales, confirmación)
  // Responsabilidad 2: Gestión de catálogo de productos (cargar, seleccionar)
  // Responsabilidad 3: Métricas del día (resumen diario)
  // ❌ TRES razones para cambiar = TRES BLoCs separados
}
```

**Ejemplo — Pattern correcto:**
```dart
class ProductsBloc { ... }      // Razón: CRUD de catálogo
class DispatchBloc { ... }      // Razón: Proceso de despacho
class DailySummaryBloc { ... }  // Razón: Métricas del día
// ✅ Cada BLoC tiene UNA razón para cambiar
```

### 1.2 El Test de los Dos Dominios

Si el estado de un BLoC tiene campos de **dos dominios diferentes**, es señal de que debe separarse.

**Señal de alerta:**
```dart
class DispatchState {
  final List<ProductEntity> products;        // Dominio: Catálogo
  final List<DispatchLineEntity> lines;      // Dominio: Despacho
  final DailySummaryEntity dailySummary;     // Dominio: Métricas
  // ❌ Tres dominios en un solo estado
}
```

**Excepción válida:** Un BLoC puede tener datos de otro dominio como **snapshot** (copia local para autonomía), pero NO como fuente de verdad. Ver Sección 2.

---

## 2. Clasificación de Datos: Owner vs Consumer vs Snapshot

### 2.1 Data Owner (Fuente de Verdad)

El BLoC que **carga, persiste y es fuente de verdad** de un dato. Solo debe existir UN Data Owner por cada conjunto de datos.

**Características del Owner:**
- Tiene el UseCase para cargar datos de la fuente (DB, API)
- Emite estados cuando los datos cambian
- Es el punto de referencia para otros BLoCs que necesitan esos datos

**Ejemplo:**
```dart
// ProductsBloc es el Data Owner del catálogo de productos
class ProductsBloc {
  final GetProductsUseCase _getProductsUseCase; // ✅ Carga de DB
  
  void _onProductsStarted(...) async {
    final result = await _getProductsUseCase(...); // ✅ Fuente de verdad
    // ...
  }
}
```

### 2.2 Data Consumer (Consumidor)

BLoCs que **necesitan leer** los datos pero no los poseen. Los reciben vía sincronización desde el Owner.

**Características del Consumer:**
- NO tiene UseCase para cargar esos datos
- Recibe los datos vía eventos (sincronización desde la UI)
- Puede tener una copia local (snapshot) para ser autónomo

**Ejemplo:**
```dart
// DispatchBloc es Data Consumer del catálogo de productos
class DispatchBloc {
  // ❌ NO tiene GetProductsUseCase
  // ✅ Recibe productos vía evento DispatchCatalogUpdated
  
  void _onCatalogUpdated(DispatchCatalogUpdated event, ...) {
    final newProducts = event.products; // ✅ Recibe, no carga
    // ...
  }
}
```

### 2.3 Data Snapshot (Copia Local para Autonomía)

Un Consumer puede mantener una **copia local** de los datos para ser autónomo durante su ciclo de vida. Esto es válido cuando:
- El BLoC necesita los datos para calcular estados internos
- Los datos no cambian frecuentemente durante la vida del BLoC
- Se necesita preservar los datos durante transiciones de estado (ej: `confirming`)

**Regla del Snapshot:**
- El snapshot se actualiza cuando el Owner notifica cambios
- El snapshot NO se carga de DB directamente
- El snapshot puede divergir temporalmente del Owner (ventana de consistencia eventual)

**Ejemplo:**
```dart
class DispatchState {
  // Snapshot del catálogo (copia local para autonomía)
  final List<ProductEntity> products; // ✅ Snapshot, no fuente de verdad
  
  // selectedProduct es estado propio del despacho
  final ProductEntity? selectedProduct; // ✅ Responsabilidad del despacho
}
```

### 2.4 Checklist de Propiedad de Datos

Antes de agregar un campo a un BLoC, preguntar:

| Pregunta | Si SÍ → | Si NO → |
|---|---|---|
| ¿Este BLoC es la fuente de verdad de este dato? | → Es Owner, debe tener UseCase | → Es Consumer o Snapshot |
| ¿Otro BLoC ya carga este dato de DB? | → ❌ DUPLICACIÓN, refactorizar | → ✅ Puede ser Consumer |
| ¿Necesito este dato para cálculos internos? | → Mantener como Snapshot | → Leer del Owner vía UI |
| ¿Este dato cambia frecuentemente durante mi ciclo de vida? | → Sincronizar vía eventos | → Puede ser copia estática |

---

## 3. Scope de BLoCs: Global vs Feature vs Route

### 3.1 Clasificación por Alcance

| Scope | Cuándo usar | Ciclo de vida | Registro en GetIt | Provisión |
|---|---|---|---|---|
| **Global** | Más de 2 features lo necesitan | Toda la app | `registerLazySingleton` | `MultiBlocProvider` en raíz |
| **Feature** | Una feature, múltiples pantallas | Mientras la feature esté activa | `registerFactory` | `BlocProvider` en ShellRoute de la feature |
| **Route** | Una sola pantalla | Mientras la ruta esté activa | `registerFactory` | `BlocProvider` en GoRoute builder |

### 3.2 Checklist de Decisión de Scope

```
¿Más de 2 features necesitan este BLoC?
├── SÍ → ¿Los datos son críticos para la app (auth, catálogos)?
│   ├── SÍ → Global (registerLazySingleton + MultiBlocProvider raíz)
│   └── NO → ¿Existe un feature shell que agrupe estas features?
│       ├── SÍ → Feature-scoped en ese shell
│       └── NO → Global (es compartido, debe ser accesible)
└── NO → ¿Múltiples pantallas dentro de la misma feature?
    ├── SÍ → Feature-scoped (BlocProvider en ShellRoute)
    └── NO → Route-scoped (BlocProvider en GoRoute builder)
```

### 3.3 Ejemplos de Scope

**Global:**
```dart
// tlaxi_app.dart
MultiBlocProvider(
  providers: [
    BlocProvider<AuthBloc>.value(value: getIt<AuthBloc>()),        // Auth
    BlocProvider<ProductsBloc>.value(value: getIt<ProductsBloc>()), // Catálogo
  ],
  child: MaterialApp.router(...),
)

// products_dependencies.dart
getIt.registerLazySingleton<ProductsBloc>(() => ProductsBloc(...));
```

**Feature-scoped:**
```dart
// app_router.dart
ShellRoute(
  builder: (context, state, child) => BlocProvider<OnboardingBloc>(
    create: (_) => getIt<OnboardingBloc>(),
    child: child,
  ),
  routes: [
    GoRoute(path: Routes.onboardingStoreName, ...),
    GoRoute(path: Routes.onboardingPrice, ...),
  ],
)
```

**Route-scoped:**
```dart
// app_router.dart
GoRoute(
  path: Routes.dispatch,
  builder: (context, state) => BlocProvider(
    create: (_) => getIt<DispatchBloc>()..add(const DispatchStarted()),
    child: const DispatchPage(),
  ),
)
```

### 3.4 Señales de Scope Incorrecto

- **Route-scoped pero compartido:** Si un BLoC route-scoped necesita acceder a datos de otro BLoC route-scoped de una ruta diferente, probablemente debería ser feature-scoped o global.
- **Factory pero global:** Si un BLoC está registrado como `registerFactory` pero múltiples rutas lo necesitan y cada una crea su propia instancia, probablemente debería ser `registerLazySingleton`.
- **Singleton pero efímero:** Si un BLoC está registrado como singleton pero solo se usa en una ruta, está consumiendo memoria innecesariamente.

---

## 4. Patrones de Comunicación entre BLoCs

### 4.1 UI-Mediated (Recomendado)

La UI actúa como orquestador: escucha un BLoC y dispara eventos en otro. **Sin dependencias directas entre BLoCs.**

**Cuándo usar:**
- BLoCs que necesitan sincronizar datos
- Comunicación entre BLoCs de diferentes features
- Flujo de datos unidireccional (A → UI → B)

**Ejemplo:**
```dart
// DispatchPage orquesta la sincronización ProductsBloc → DispatchBloc
class DispatchPage extends StatefulWidget { ... }

class _DispatchPageState extends State<DispatchPage> {
  @override
  Widget build(BuildContext context) {
    return BlocListener<ProductsBloc, ProductsState>(
      listenWhen: (prev, curr) => curr.isLoaded,
      listener: (context, productsState) {
        // UI escucha ProductsBloc y dispara evento en DispatchBloc
        context.read<DispatchBloc>().add(
          DispatchCatalogUpdated(productsState.products),
        );
      },
      child: ...,
    );
  }
}
```

**Ventajas:**
- BLoCs desacoplados (no se conocen entre sí)
- Fácil de testear (cada BLoC es independiente)
- Flujo de datos explícito y trazable

### 4.2 Shared State vía Events (Evitar)

Un BLoC escucha directamente el stream de otro BLoC. **Crea acoplamiento.**

**Cuándo evitar:**
- Casi siempre. Solo en casos muy específicos donde la UI-mediated no es viable.

**Ejemplo (anti-pattern):**
```dart
class DispatchBloc {
  DispatchBloc(ProductsBloc productsBloc) {
    // ❌ DispatchBloc depende directamente de ProductsBloc
    productsBloc.stream.listen((state) {
      if (state is ProductsLoaded) {
        add(DispatchCatalogUpdated(state.products));
      }
    });
  }
}
```

### 4.3 Event Bus Global (Casos Específicos)

Un bus de eventos global para comunicación cross-cutting. **Usar con moderación.**

**Cuándo usar:**
- Eventos que afectan múltiples features simultáneamente
- Notificaciones de sistema (conectividad, autenticación)
- Cuando UI-mediated sería demasiado complejo (muchos BLoCs escuchando)

**Ejemplo:**
```dart
// Event bus para eventos globales
class EventBus {
  static final EventBus instance = EventBus._();
  EventBus._();
  
  final _controller = StreamController<AppEvent>.broadcast();
  Stream<AppEvent> get stream => _controller.stream;
  
  void dispatch(AppEvent event) => _controller.add(event);
}

// BLoC escucha eventos globales
class SyncBloc {
  SyncBloc() {
    EventBus.instance.stream.where((e) => e is ConnectivityChanged).listen(...);
  }
}
```

### 4.4 Matriz de Decisión de Comunicación

| Escenario | Patrón recomendado |
|---|---|
| BLoC A necesita datos de BLoC B | UI-Mediated |
| BLoC A notifica a BLoC B de un cambio | UI-Mediated |
| Múltiples BLoCs necesitan reaccionar a un evento | Event Bus (si son >3) o UI-Mediated |
| BLoC necesita datos de otro BLoC de diferente feature | UI-Mediated (con BLoC global) |
| BLoC necesita datos de otro BLoC de la misma feature | UI-Mediated o Shared State (si están en el mismo shell) |

---

## 5. Señales de Alerta (Red Flags)

### 5.1 Red Flags de Responsabilidad Excesiva

| Red Flag | Descripción | Acción |
|---|---|---|
| **RF1: Múltiples UseCases del mismo tipo** | Un BLoC tiene 2+ UseCases de carga de datos diferentes | Separar en BLoCs distintos |
| **RF2: Carga de datos que otro BLoC ya carga** | Un BLoC carga de DB datos que otra feature ya tiene | Eliminar UseCase, sincronizar vía UI |
| **RF3: Estado con múltiples dominios** | El estado tiene campos de 2+ dominios diferentes | Separar en BLoCs por dominio |
| **RF4: Factory pero compartido** | BLoC factory que múltiples rutas necesitan | Cambiar a singleton si es global |
| **RF5: Widget necesita múltiples BLoCs** | Un widget hace `context.read<BLoC_A>()` y `context.read<BLoC_B>()` para UN dato | Revisar si un BLoC está haciendo demasiado |
| **RF6: Parpadeos en la UI** | Flashes al cambiar de estado (ej: precio $0.00 momentáneo) | Revisar si un BLoC está perdiendo datos en transiciones |

### 5.2 Red Flags de Scope Incorrecto

| Red Flag | Descripción | Acción |
|---|---|---|
| **RF7: Provider not found** | Error "Could not find the correct Provider<X>" | Revisar scope del BLoC, probablemente necesita ser global o feature-scoped |
| **RF8: Instancias duplicadas** | Mismo BLoC se crea múltiples veces cuando debería ser único | Cambiar de factory a singleton |
| **RF9: Datos obsoletos al navegar** | Al volver a una pantalla, los datos no están actualizados | Revisar si el BLoC debería ser global o sincronizar via UI |

### 5.3 Red Flags de Comunicación Incorrecta

| Red Flag | Descripción | Acción |
|---|---|---|
| **RF10: BLoC depende de otro BLoC** | Constructor de BLoC A recibe BLoC B como parámetro | Refactorizar a UI-Mediated |
| **RF11: Sincronización implícita** | Datos se sincronizan sin evento explícito (ej: via stream listener) | Hacer explícito con evento |
| **RF12: UI no orquesta** | La UI no participa en la comunicación entre BLoCs | Agregar BlocListener en la UI |

---

## 6. Checklist Pre-Implementación

Antes de agregar un campo, evento o handler a un BLoC, responder estas preguntas:

### 6.1 Sobre Propiedad de Datos

- [ ] ¿Este dato me pertenece a mí o es de otro BLoC?
- [ ] Si es de otro BLoC, ¿cómo me llega? (evento, sync vía UI)
- [ ] ¿Necesito cargarlo de DB o solo consumirlo?
- [ ] ¿Otro BLoC ya es fuente de verdad de este dato?

### 6.2 Sobre Responsabilidad

- [ ] ¿Esta nueva lógica está dentro de la razón de ser de este BLoC?
- [ ] Si agrego esto, ¿cuántas razones para cambiar tendrá este BLoC?
- [ ] ¿Existe un BLoC más adecuado para esta lógica?

### 6.3 Sobre Scope

- [ ] ¿Qué scope tiene este BLoC? (Global / Feature / Route)
- [ ] ¿Este scope es correcto para lo que necesito?
- [ ] ¿Otras features/rutas necesitarán este BLoC?

### 6.4 Sobre Comunicación

- [ ] ¿Cómo se comunicará este BLoC con otros que necesitan sus datos?
- [ ] ¿La UI orquesta esta comunicación?
- [ ] ¿Hay un evento explícito para la sincronización?

### 6.5 Sobre UI/UX

- [ ] ¿Esta implementación puede causar parpadeos en la UI?
- [ ] ¿Los datos se preservan durante transiciones de estado?
- [ ] ¿Qué pasa si el BLoC del que dependo falla o tarda?

---

## 7. Ejemplo Concreto: Anti-Pattern vs Pattern Correcto

### 7.1 Anti-Pattern: DispatchBloc Sobrecargado

```dart
// ❌ ANTES: DispatchBloc hacía demasiado
class DispatchBloc {
  final GetProductsUseCase _getProductsUseCase;        // Responsabilidad: Catálogo
  final GetTodaySummaryUseCase _getSummaryUseCase;     // Responsabilidad: Métricas
  final ConfirmDispatchUseCase _confirmDispatchUseCase; // Responsabilidad: Despacho
  
  // Estado con 3 dominios
  DispatchState.active({
    required List<ProductEntity> products,             // Dominio: Catálogo
    required ProductEntity? selectedProduct,            // Dominio: Catálogo + Despacho
    required List<DispatchLineEntity> lines,            // Dominio: Despacho
    required DailySummaryEntity dailySummary,           // Dominio: Métricas
  });
}

// Problemas:
// - 3 razones para cambiar
// - 3 dominios en un solo estado
// - Duplica carga de datos (ProductsBloc ya carga productos)
// - Parpadeo al confirmar (pierde products/selectedProduct)
```

### 7.2 Pattern Correcto: Separación de Responsabilidades

```dart
// ✅ DESPUÉS: Cada BLoC tiene UNA responsabilidad

// 1. ProductsBloc: Owner del catálogo (Global)
class ProductsBloc {
  final GetProductsUseCase _getProductsUseCase;
  // Carga, persiste y es fuente de verdad del catálogo
}

// 2. DailySummaryBloc: Owner de métricas (Route-scoped)
class DailySummaryBloc {
  final GetDailySummaryUseCase _getSummaryUseCase;
  // Carga y emite métricas del día
}

// 3. DispatchBloc: Consumer con snapshot (Route-scoped)
class DispatchBloc {
  final ConfirmDispatchUseCase _confirmDispatchUseCase;
  // NO tiene GetProductsUseCase
  // NO tiene GetDailySummaryUseCase
  
  // Snapshot del catálogo (copia local para autonomía)
  DispatchState.active({
    required List<ProductEntity> products,    // Snapshot, no fuente de verdad
    required ProductEntity? selectedProduct,  // Estado propio del despacho
    required List<DispatchLineEntity> lines,  // Estado propio del despacho
  });
  
  // Recibe catálogo vía evento (sincronización desde UI)
  void _onCatalogUpdated(DispatchCatalogUpdated event, ...) {
    final newProducts = event.products; // Recibe, no carga
    // Actualiza snapshot
  }
}

// 4. UI orquesta la comunicación
class DispatchPage extends StatefulWidget {
  @override
  Widget build(BuildContext context) {
    return BlocListener<ProductsBloc, ProductsState>(
      listenWhen: (prev, curr) => curr.isLoaded,
      listener: (context, productsState) {
        context.read<DispatchBloc>().add(
          DispatchCatalogUpdated(productsState.products),
        );
      },
      child: BlocListener<DispatchBloc, DispatchState>(
        listenWhen: (prev, curr) => prev.isConfirming && curr.isActive,
        listener: (context, state) {
          context.read<DailySummaryBloc>().add(const RefreshDailySummary());
        },
        child: const DispatchView(),
      ),
    );
  }
}

// Resultados:
// ✅ Cada BLoC tiene UNA razón para cambiar
// ✅ Un solo dominio por BLoC (DispatchBloc tiene snapshot, no owner)
// ✅ No hay duplicación de carga
// ✅ Sin parpadeos (selectedProduct se preserva en confirming)
```

---

## 8. Reglas de Verificación para el Auditor

El auditor debe validar estos puntos en cada revisión de código:

### 8.1 Auditoría de Responsabilidades

1. **Conteo de razones para cambiar**: Si un BLoC tiene más de una razón independiente para cambiar, rechazar y solicitar separación.
2. **Análisis de dominios en estado**: Si el estado tiene campos de múltiples dominios, verificar que sean snapshots justificados, no sources of truth.
3. **Revisión de UseCases**: Si un BLoC tiene UseCases que cargan datos que otro BLoC ya carga, marcar como duplicación.

### 8.2 Auditoría de Scope

4. **Verificación de registro**: BLoCs globales deben ser singleton, BLoCs de feature/route deben ser factory.
5. **Verificación de provisión**: BLoCs globales deben estar en MultiBlocProvider raíz, feature en ShellRoute, route en GoRoute.
6. **Detección de Provider not found**: Si se detecta este error en runtime, el scope está mal definido.

### 8.3 Auditoría de Comunicación

7. **Verificación de UI-Mediated**: La comunicación entre BLoCs debe ir vía UI (BlocListener), no dependencias directas.
8. **Verificación de eventos explícitos**: Toda sincronización entre BLoCs debe tener un evento explícito.
9. **Detección de parpadeos**: Si la UI tiene parpadeos al cambiar de estado, revisar si un BLoC está perdiendo datos en transiciones.

### 8.4 Auditoría de UI/UX

10. **Preservación de datos en transiciones**: Los datos críticos (ej: selectedProduct) deben preservarse en estados intermedios (ej: confirming).
11. **Skeleton inteligente**: Si hay skeleton loading, verificar que solo aparezca en la primera carga, no en refresh o confirmaciones.
12. **Tolerancia a fallos**: Si un BLoC falla, verificar que no bloquee features completas (ej: DailySummary puede fallar sin bloquear Despacho).

---

## Referencias

- **Caso real de aplicación**: Refactorización de DispatchBloc (2026-12-02), ver `docs/sprints/mvp-1/fase-03-despacho/handoffs/handoff-2026-12-02-bloc-separation-complete.md`
- **Skills relacionados**: `bloc-specialist`, `dependency-manager`, `blueprint-foundation`
- **Principio SOLID aplicado**: Single Responsibility Principle (SRP) para BLoCs
