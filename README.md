# Citas

Aplicación web frontend para **crear, listar y eliminar citas** (nombre, fecha, hora y síntomas). Está hecha con **Angular 12**, gestiona el estado en memoria (sin backend ni persistencia) y usa **Bootstrap 5** para la interfaz.

Proyecto generado con [Angular CLI](https://github.com/angular/angular-cli) **12.2.10**.

---

## Características

- Formulario para agregar citas con validación de campos obligatorios.
- Listado dinámico de citas creadas.
- Eliminación de una cita por índice.
- Comunicación padre–hijo con `@Input` / `@Output` (`EventEmitter`).
- Binding bidireccional con `[(ngModel)]` (`FormsModule`).
- UI responsive con Bootstrap 5.1.3 (CDN).

> **Nota:** las citas viven solo en el array `listCitas` del componente raíz. Al recargar la página se pierden.

---

## Stack técnico

| Tecnología | Versión (aprox.) |
|---|---|
| Angular | ~12.2.0 |
| Angular CLI | ~12.2.10 |
| TypeScript | ~4.3.5 |
| RxJS | ~6.6.0 |
| Zone.js | ~0.11.4 |
| Bootstrap (CDN) | 5.1.3 |
| Karma / Jasmine | tests unitarios |

---

## Estructura del proyecto

```
src/
├── app/
│   ├── app.component.ts          # Contenedor: estado listCitas, agregar/eliminar
│   ├── app.component.html        # Layout en dos columnas
│   ├── app.module.ts             # Declaraciones + FormsModule
│   └── components/
│       ├── crear-cita/           # Formulario (emite nuevaCita)
│       └── list-citas/           # Listado (recibe listadoCitas, emite deleteCita)
├── assets/
├── environments/
├── index.html                    # Bootstrap + fuentes
├── main.ts
├── polyfills.ts
└── styles.css
```

### Flujo de datos

1. `CrearCitaComponent` valida el formulario y emite el objeto cita por `nuevaCita`.
2. `AppComponent.agregarCita()` lo agrega a `listCitas`.
3. `ListCitasComponent` recibe `listadoCitas` por `@Input` y lo renderiza.
4. Al eliminar, emite el índice por `deleteCita` y el padre hace `splice`.

### Modelo de una cita

```ts
{
  nombre: string;
  fecha: string;   // input type="date"
  hora: string;    // input type="time"
  sintomas: string;
}
```

---

## Requisitos

- **Node.js** compatible con Angular 12 (recomendado: **Node 12–14**; en la práctica también suele funcionar con 16).
- **npm** (incluido con Node).

### Nota sobre Node moderno (18+)

Si usas Node 17+ / 18+ / 20+ / 24+, `ng serve` puede fallar por OpenSSL (`error:0308010C:digital envelope routines::unsupported`). Para un preview local temporal en Windows:

```bat
set NODE_OPTIONS=--openssl-legacy-provider&& ng serve
```

En PowerShell (solo sesión actual):

```powershell
$env:NODE_OPTIONS="--openssl-legacy-provider"
npm start
```

Lo ideal a medio plazo es usar un Node soportado (nvm-windows / fnm) o migrar Angular.

---

## Instalación

```bash
# Clonar o abrir el repositorio
cd citas

# Instalar dependencias
npm install
```

Si el árbol de dependencias es conflictivo en Node reciente:

```bash
npm install --legacy-peer-deps
```

---

## Scripts disponibles

| Comando | Descripción |
|---|---|
| `npm start` / `ng serve` | Servidor de desarrollo en `http://localhost:4200/` (recarga automática). |
| `npm run build` / `ng build` | Build de producción → `dist/citas/`. |
| `npm run watch` | Build en modo `development` con watch. |
| `npm test` / `ng test` | Tests unitarios con Karma + Jasmine. |

### Desarrollo

```bash
npm start
```

Abre [http://localhost:4200/](http://localhost:4200/). Los cambios en el código recargan la app.

### Build de producción

```bash
npm run build
```

Artefactos en `dist/citas/`. La configuración por defecto del build es **production** (`angular.json`).

### Tests

```bash
npm test
```

Ejecuta la suite con Karma. Hay specs generados para `AppComponent`, `CrearCitaComponent` y `ListCitasComponent`.

---

## Uso de la aplicación

1. Completa **Nombre**, **Fecha**, **Hora** y **Síntomas**.
2. Pulsa **Agregar Cita**.
3. Si falta algún campo, verás el aviso *“Todos los campos son obligatorios”*.
4. La cita aparece en la columna derecha.
5. **Eliminar** quita esa cita del listado.
6. Si no hay citas, se muestra *“No hay citas para mostrar”*.

---

## Scaffolding (Angular CLI)

```bash
ng generate component nombre-componente
ng generate service nombre-servicio
# También: directive | pipe | class | guard | interface | enum | module
```

Más ayuda: `ng help` o la [documentación del Angular CLI](https://angular.io/cli).

---

## Limitaciones actuales

- Sin API / base de datos: todo es en memoria.
- Sin enrutamiento (`RouterModule` no está configurado).
- Sin autenticación ni roles.
- Tipado laxo (`any[]` / `any`) en el listado de citas.
- Los `console.log` del flujo de alta son de depuración.

---

## Posibles mejoras

- Interface `Cita` tipada y carpeta `models/`.
- Persistencia con `localStorage` o un backend REST.
- Servicio dedicado (`CitasService`) en lugar de estado solo en el padre.
- Edición de citas y filtros por fecha.
- Migración a una versión LTS reciente de Angular.

---

## Licencia

Proyecto privado (`"private": true` en `package.json`).
