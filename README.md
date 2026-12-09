# Ajolotito Hambriento

Aplicación Flutter construida paso a paso con **TDD (Test-Driven Development)** que enseña buenas prácticas de **notificaciones locales** en Android e iOS usando una mascota virtual (un ajolote mexicano).

## Arquitectura

```text
lib/
├── dominio/                # Dart puro, 100% probado sin dispositivo
│   ├── reloj.dart
│   ├── mascota.dart
│   ├── categoria.dart
│   ├── mensajes.dart
│   ├── politica.dart
│   ├── payload.dart
│   ├── planificador.dart
│   ├── puerto.dart
│   ├── almacen.dart
│   ├── gestor_permiso.dart
│   └── servicio.dart
├── infra/                  # Único contacto con plugins reales
│   ├── puerto_real.dart
│   └── almacen_prefs.dart
├── presentacion/
│   ├── ajolote_vm.dart
│   ├── dibujo_ajolote.dart
│   ├── pantalla_ajolote.dart
│   └── pantalla_ajustes.dart
├── app.dart
└── main.dart
test/
├── falsos.dart
├── mascota_test.dart
├── politica_payload_test.dart
├── planificador_test.dart
├── permiso_test.dart
├── servicio_test.dart
├── vm_test.dart
└── pantalla_test.dart
```

## Funcionalidades principales

- **Modelo basado en punto de partida y predicción**: calcula la saciedad (`100 -> 40 -> 15 -> 0`) sin temporizadores en segundo plano y predice cuándo programar avisos.
- **Canales y categorías independientes**: `Hambre del ajolote` (alta importancia) y `Sorpresas y juegos` (baja importancia).
- **Política de cortesía**: horario de silencio automático (`22:00` a `08:00`), colapso de avisos cercanos y tope diario priorizado (máximo 3 por día).
- **Permiso en contexto**: diálogo previo explicativo antes del diálogo del sistema, sin insistir tras un rechazo y con acceso a Ajustes del sistema.
- **Payloads versionados y defensivos** (`v1:alimentar`, `v1:alimentarYa`, `v1:jugar`, `v1:inicio`) con botón de acción directa *"Dar de comer"*.
- **Primer plano vs. segundo plano** y **Modo clase** (`600 pts/h`, donde 1 hora pasa en 1 minuto).

## Ejecución y pruebas

```bash
flutter pub get
flutter analyze
flutter test
flutter run
```
