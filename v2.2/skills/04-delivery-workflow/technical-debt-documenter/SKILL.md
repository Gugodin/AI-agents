# Skill: Technical Debt Documenter - Detección y Documentación de Deuda Técnica

Este skill guía al Technical Lead para identificar, evaluar y documentar deuda técnica de forma estructurada durante el desarrollo. Su objetivo es capturar decisiones técnicas pragmáticas que funcionen hoy pero que deban resolverse en el futuro.

**Cuándo aplicar este skill:**
- Durante el desarrollo, cuando se detecta una violación de principios arquitectónicos
- Cuando se toma un atajo temporal para cumplir un deadline
- Cuando se identifica código que funciona pero no es óptimo
- Durante auditorías de código o revisiones de arquitectura
- Cuando un widget/BLoC/feature crece más de lo esperado

---

## 1. ¿Qué es Deuda Técnica?

Deuda técnica son decisiones de implementación que:
- ✅ **Funcionan correctamente** hoy
- ⚠️ **Violan principios** establecidos (SRP, DRY, SOLID, etc.)
- ⚠️ **Pueden causar problemas** de escalabilidad o mantenimiento
- ⚠️ **Son soluciones temporales** que necesitan refactorización

**NO es deuda técnica:**
- ❌ Bugs o errores de funcionalidad
- ❌ Features incompletas (eso es trabajo pendiente, no deuda)
- ❌ Código que no cumple estándares pero funciona bien

---

## 2. Señales de Alerta para Detectar Deuda

### 2.1 Deuda de Arquitectura

| Señal | Ejemplo | Skill relacionado |
|---|---|---|
| BLoC con múltiples responsabilidades | DispatchBloc carga productos Y gestiona despacho | `bloc-responsibility-guardian` |
| Estado con múltiples dominios | AuthState tiene campos de Auth + Onboarding | `bloc-responsibility-guardian` |
| Duplicación de datos | Dos BLoCs cargan el mismo dato de DB | `bloc-responsibility-guardian` |
| Scope incorrecto | BLoC route-scoped pero compartido entre features | `bloc-responsibility-guardian` |
| Dependencias circulares | A depende de B, B depende de A | `dependency-manager` |

### 2.2 Deuda de Rendimiento

| Señal | Ejemplo |
|---|---|
| Queries ineficientes | Cargar todos los datos cuando solo necesitas 10 |
| Reconstrucciones excesivas | Widget que se reconstruye en cada cambio de estado |
| Sin caché | Datos que se cargan repetidamente sin necesidad |

### 2.3 Deuda de UX

| Señal | Ejemplo |
|---|---|
| Parpadeos en UI | Skeleton que aparece en momentos incorrectos |
| Estados inconsistentes | Datos obsoletos que no se actualizan |
| Falta de feedback | Usuario no sabe si una acción fue exitosa |

---

## 3. Flujo de Documentación de Deuda

### Paso 1: Detectar la Deuda

Durante el desarrollo, identifica una señal de alerta (ver Sección 2).

### Paso 2: Evaluar si es Deuda Real

Responder estas preguntas:

```
¿Funciona correctamente hoy?
├── NO → No es deuda, es un bug. Corregir inmediatamente.
└── SÍ → Continuar

¿Viola algún principio establecido?
├── NO → No es deuda, es una decisión válida.
└── SÍ → Continuar

¿Hay una razón pragmática para hacerlo así (deadline, complejidad, etc.)?
├── NO → Refactorizar ahora, no es deuda.
└── SÍ → Es deuda técnica. Continuar al Paso 3.
```

### Paso 3: Preguntar al Usuario

**ANTES de documentar, preguntar al usuario:**

```
He detectado una posible deuda técnica:

[Descripción breve de la deuda]

¿Quieres que la documente en docs/deuda-tecnica/ para resolverla en el futuro?

Opciones:
- Sí, documentarla
- No, refactorizar ahora
- No, ignorarla (no documentar)
```

**Importante:** NO documentar sin preguntar primero. El usuario debe decidir.

### Paso 4: Documentar la Deuda (si el usuario acepta)

#### 4.1 Determinar Categoría y ID

**Categorías:**
- `architecture/` — Deudas de arquitectura y diseño
- `performance/` — Deudas de rendimiento
- `ux/` — Deudas de UX/UI

**ID:** Formato `[CATEGORIA]-[NNN]`
- `AUTH-001`, `PERF-001`, `UX-001`
- El número es secuencial por categoría
- Verificar en `docs/deuda-tecnica/README.md` cuál es el siguiente ID disponible

#### 4.2 Crear el Archivo de Deuda

**Ubicación:** `docs/deuda-tecnica/[categoria]/[ID]-[slug-descriptivo].md`

**Template completo:**

```markdown
# [ID]: [Título Corto]

**Categoría:** [Arquitectura / Performance / UX]  
**Prioridad:** [Alta / Media / Baja]  
**Esfuerzo Estimado:** [Pequeño / Mediano / Grande]  
**Estado:** Pendiente  
**Fecha de Detección:** [YYYY-MM-DD]  
**Detectado por:** [Nombre del agente/sesión]  
**Relacionado con:** [Otros IDs, commits, o contexto]

---

## Contexto

Descripción de qué se detectó y por qué es deuda técnica.

Incluir:
- Código relevante (si aplica)
- Principio violado (SRP, DRY, etc.)
- Razón pragmática por la que se hizo así

## Impacto

### Impacto Actual
- ¿Qué problemas causa hoy?
- ¿Afecta funcionalidad, rendimiento, mantenimiento?

### Impacto Futuro
- ¿Qué problemas podría causar si no se resuelve?
- ¿Afecta escalabilidad, nuevas features?

### Impacto en UX
- ¿Afecta la experiencia del usuario?

## Solución Propuesta

Descripción de cómo resolver la deuda.

Incluir:
- Opciones consideradas (si hay más de una)
- Recomendación con justificación
- Trade-offs de cada opción

## Criterios de Aceptación

Lista de condiciones que deben cumplirse para considerar la deuda resuelta:

- [ ] Criterio 1
- [ ] Criterio 2
- [ ] 0 errores/warnings en `flutter analyze`
- [ ] Todos los tests pasando

---

## Resolución

**Estado:** Pendiente  
**Fecha de Resolución:** —  
**Resuelto por:** —  
**Commits:** —

### Notas de Implementación

*(Espacio para documentar cómo se resolvió, problemas encontrados, learnings, etc. Se llena cuando se resuelva la deuda.)*

---

## Referencias

- **Skill aplicado:** [Nombre del skill que detectó la deuda]
- **Auditoría:** [Contexto de cuándo se detectó]
- **Handoff relacionado:** [Si aplica]
```

#### 4.3 Actualizar el README.md

Agregar la nueva deuda a la tabla en `docs/deuda-tecnica/README.md`:

```markdown
| [ID]([ruta-relativa-al-md]) | [Título] | [Categoría] | [Prioridad] | [Esfuerzo] | Pendiente | [YYYY-MM-DD] |
```

Actualizar el contador al final del README:

```markdown
**Total:** X deudas técnicas (Y pendientes, Z resueltas)
```

#### 4.4 Hacer Commit

```bash
git add docs/deuda-tecnica/
git commit -m "docs: agregar deuda técnica [ID] - [título corto]"
git push origin development
```

---

## 4. Prioridad y Esfuerzo

### 4.1 Prioridad

| Prioridad | Cuándo usar | Ejemplo |
|---|---|---|
| **Alta** | Causa bugs, bloquea features, o viola principios críticos | BLoC con 5 responsabilidades, duplicación de datos |
| **Media** | Afecta mantenibilidad pero no funcionalidad | Scope incorrecto, comunicación no óptima |
| **Baja** | Cosmético, mejora futura sin impacto inmediato | Mezcla de dominios en estado (si funciona bien) |

### 4.2 Esfuerzo Estimado

| Esfuerzo | Cuándo usar | Ejemplo |
|---|---|---|
| **Pequeño** | < 1 hora de trabajo | Renombrar variables, extraer método |
| **Mediano** | 1-4 horas de trabajo | Separar BLoC, refactorizar módulo |
| **Grande** | > 4 horas de trabajo | Rediseñar arquitectura, migrar datos |

---

## 5. Resolución de Deuda

Cuando se resuelve una deuda técnica:

### Paso 1: Implementar la Solución

Seguir los criterios de aceptación definidos en el archivo de la deuda.

### Paso 2: Actualizar el Archivo de Deuda

Llenar la sección "Resolución":

```markdown
## Resolución

**Estado:** Resuelta  
**Fecha de Resolución:** [YYYY-MM-DD]  
**Resuelto por:** [Nombre del agente/sesión]  
**Commits:** [Lista de commits relacionados]

### Notas de Implementación

Descripción de cómo se resolvió:
- Cambios realizados
- Problemas encontrados durante la implementación
- Learnings o insights
- Si se desvió del plan original, explicar por qué
```

### Paso 3: Actualizar el README.md

Cambiar el estado de "Pendiente" a "Resuelta" en la tabla.

Actualizar el contador de deudas resueltas.

### Paso 4: Hacer Commit

```bash
git add docs/deuda-tecnica/
git commit -m "refactor: resolver deuda técnica [ID] - [título corto]"
git push origin development
```

---

## 6. Ejemplo Práctico

### Escenario

Durante el desarrollo, detectas que `AuthBloc` tiene un campo `onboardingComplete` en su estado `authenticated`. Esto mezcla dos dominios (Auth + Onboarding).

### Detección

**Señal:** Estado con múltiples dominios (RF3 del skill `bloc-responsibility-guardian`).

**Evaluación:**
- ¿Funciona correctamente? ✅ SÍ
- ¿Viola algún principio? ✅ SÍ (SRP)
- ¿Hay razón pragmática? ✅ SÍ (simplicidad del router)

**Conclusión:** Es deuda técnica.

### Pregunta al Usuario

```
He detectado una posible deuda técnica:

AuthBloc tiene un campo `onboardingComplete` en su estado `authenticated`,
mezclando dominios de Auth y Onboarding. Funciona correctamente pero viola
el principio de responsabilidad única (SRP).

¿Quieres que la documente en docs/deuda-tecnica/ para resolverla en el futuro?

Opciones:
- Sí, documentarla
- No, refactorizar ahora
- No, ignorarla (no documentar)
```

**Usuario responde:** "Sí, documentarla"

### Documentación

1. **Categoría:** architecture
2. **ID:** AUTH-001 (primer deuda de arquitectura)
3. **Archivo:** `docs/deuda-tecnica/architecture/AUTH-001-onboarding-in-auth-bloc.md`
4. **Contenido:** Ver archivo real en el repositorio
5. **Actualizar README.md:** Agregar fila a la tabla
6. **Commit:** `docs: agregar deuda técnica AUTH-001 - Onboarding status mezclado en AuthBloc`

---

## 7. Reglas para el Technical Lead

1. **Siempre preguntar antes de documentar:** No crear archivos de deuda sin confirmación del usuario.
2. **Ser específico:** La descripción debe ser clara y accionable.
3. **Incluir contexto:** Explicar POR QUÉ es deuda y POR QUÉ se hizo así.
4. **Proponer solución:** No solo reportar el problema, sugerir cómo resolverlo.
5. **Mantener el índice actualizado:** Cada nueva deuda debe aparecer en el README.md.
6. **Revisar deudas existentes:** Antes de documentar una nueva, verificar que no sea duplicada.
7. **Priorizar honestamente:** No marcar todo como "Alta" prioridad. Ser realista.

---

## 8. Checklist Rápido

Antes de documentar una deuda, verificar:

- [ ] ¿Funciona correctamente hoy? (Si NO → es bug, no deuda)
- [ ] ¿Viola algún principio establecido?
- [ ] ¿Hay razón pragmática para hacerlo así?
- [ ] ¿Pregunté al usuario si quiere documentarla?
- [ ] ¿Determiné la categoría correcta (architecture/performance/ux)?
- [ ] ¿Verifiqué el siguiente ID disponible?
- [ ] ¿Creé el archivo con el template completo?
- [ ] ¿Actualicé el README.md con la nueva deuda?
- [ ] ¿Hice commit y push?

---

## Referencias

- **Estructura de deuda técnica:** `docs/deuda-tecnica/README.md`
- **Primer ejemplo:** `docs/deuda-tecnica/architecture/AUTH-001-onboarding-in-auth-bloc.md`
- **Skills relacionados:** `bloc-responsibility-guardian`, `dependency-manager`, `blueprint-foundation`
