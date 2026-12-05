# AI Developer & Compilation Guidelines for Pocket IDE

> **NOTICE FOR AI AGENTS (Manus, Claude, Cursor, Copilot, etc.)**:
> Read this document **before** modifying code or diagnosing build failures in this repository.
> When you fix or update anything that caused a build/compilation failure, append your findings to the [Incident Log](#incident-log) at the bottom of this file.

---

## 1. Quick Verification Commands

Before committing or pushing, verify your code with these fast commands:

```bash
# 1. Fast Kotlin-only compilation check (skips NDK, C++ and asset sync; takes ~15-30s):
./gradlew :app:compileOnlineDebugKotlin

# 2. Fast check with plain console output (shows exact file and line number errors):
./gradlew :app:compileOnlineDebugKotlin --console=plain

# 3. Full APK assembly as run by GitHub Actions:
./gradlew assembleOnlineDebug
```

---

## 2. Core Architectural & Jetpack Compose Rules

### Rule 1: Jetpack Compose Animation vs. Coroutine Scopes
- **`Animatable.snapTo(...)` and `Animatable.animateTo(...)` are `suspend` functions.**
- In `detectDragGestures` or `detectHorizontalDragGestures`, the `onDrag`, `onDragStart`, `onDragEnd`, and `onDragCancel` callbacks are **synchronous lambdas** `(PointerInputChange, Offset) -> Unit`.
- **NEVER** call `drawerOffset.snapTo(...)` or `drawerOffset.animateTo(...)` directly inside `onDrag`:
  ```kotlin
  // ❌ ILLEGAL - Causes "Suspension functions can only be called within coroutine body"
  onDrag = { change, amount ->
      drawerOffset.snapTo(...)
  }

  // ✅ CORRECT - Launch within the composable's rememberCoroutineScope()
  onDrag = { change, amount ->
      change.consume()
      drawerScope.launch {
          drawerOffset.snapTo(...)
      }
  }
  ```

### Rule 2: Pointer Event Imports
- In Jetpack Compose, `consume()` is a **member function** on `androidx.compose.ui.input.pointer.PointerInputChange` (i.e. `change.consume()`).
- **NEVER** write `import androidx.compose.ui.input.pointer.consume`. It is not a top-level package function and will cause `Unresolved reference 'consume'`.
- Only import:
  ```kotlin
  import androidx.compose.ui.input.pointer.pointerInput
  ```

### Rule 3: File Size & Modularity (`PocketDevApp.kt`)
- `app/src/main/java/com/jarves/mh/ui/PocketDevApp.kt` is a large file (>8,700 lines).
- When editing:
  - Do not blindly insert imports at arbitrary lines.
  - Verify that your composables have the proper coroutine scope (`rememberCoroutineScope()`) and density context (`LocalDensity.current`).
  - Ensure brackets `{ ... }` match before and after replacing composable blocks.

---

## Incident Log

### Incident #1: GitHub Actions APK Build Failure on Commit `c40474b`
- **Date**: 2026-12-05
- **Commit**: `c40474b` (*"Make modern drawer follow touch gestures"*)
- **Trigger**: GitHub Actions workflow `Create or Generate App` failed at step `Compile and Assemble APK`.
- **Target File**: `app/src/main/java/com/jarves/mh/ui/PocketDevApp.kt`

#### Errors Encountered:
```
e: file:///.../PocketDevApp.kt:216:42 Unresolved reference 'consume'.
e: file:///.../PocketDevApp.kt:6354:42 Suspension functions can only be called within coroutine body.
e: file:///.../PocketDevApp.kt:6442:46 Suspension functions can only be called within coroutine body.
```

#### Root Cause:
1. An unnecessary and invalid package import `import androidx.compose.ui.input.pointer.consume` was added to line 216.
2. In `ModernFilesWorkspace`, gesture drag handlers (`detectDragGestures`) attempted to call `drawerOffset.snapTo(...)` directly inside `onDrag`. Because `snapTo` is a suspend function and `onDrag` is not a coroutine body, the Kotlin compiler rejected the code.

#### Resolution:
1. Removed `import androidx.compose.ui.input.pointer.consume`.
2. Wrapped both `drawerOffset.snapTo` calls in `drawerScope.launch { ... }` so they execute within the active `rememberCoroutineScope()`.
3. Verified compilation with `./gradlew :app:compileOnlineDebugKotlin --console=plain` (Build Succeeded).

---

*(Future AI models: append subsequent incidents above this line following the same structure)*
