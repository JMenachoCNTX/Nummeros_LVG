# Nummeros_LVG — guía para Claude

## Para qué sirve
"Sistema de Cotizaciones": calcula el **precio de venta de vehículos importados en Bolivia** con IVA (13 %),
IT (3 %) e IUE (25 %) para lograr un margen neto deseado. Fórmula: `P = C / (0.87 − 0.03 − M / 0.75)`.
Tiene datos y fotos del vehículo, historial/inventario de cotizaciones (`COT-AAAA-0001`), un **cálculo
interno** (para el personal) y una **proforma** (para el cliente), configuración de la empresa e
impresión/PDF desde el navegador. Exporta/importa el historial en `.json`.

## Para qué empresa
- **JUNKERS** (empresa que importa y vende; nombre y logo configurables).
- Desarrollado por **NUMMEROS by CONTAX**. Licencia propietaria (`LICENSE`).

## Cómo está armado (archivos principales)
- `index.html` — todo el sistema en un solo archivo (~120 KB, HTML + CSS + JS, logos en base64).
  Las tasas de impuestos están en las constantes `IVA`, `IT` e `IUE`.
- `firestore.rules` — reglas de Firestore.
- `SETUP-FIREBASE.md` — pasos para crear el proyecto Firebase, activar acceso anónimo y pegar reglas.
- `README.md` — explicación detallada (menciona una carpeta `assets/` y `.gitignore` que NO existen en el repo).

## Dónde se guardan los datos
- **localStorage** del navegador (siempre, como respaldo).
- **Firebase Firestore** (proyecto `sistema-cotizaciones-junkers`, config escrita en `index.html`):
  colección `cotizaciones` y documento `config/empresa`. Ingreso anónimo, sin usuario ni clave.
- Ojo: el README dice "no se envía ningún dato a internet", pero con Firebase activo sí se sincroniza.

## Cómo se publica
- No hay archivo `CNAME`. Si GitHub Pages está activo, sería en la dirección `github.io` del repositorio.
- Las reglas (`firestore.rules`) se pegan a mano en la consola de Firebase (ver `SETUP-FIREBASE.md`).
- Commits: "Update index.html" / "Add files via upload" (subidos desde la web de GitHub), sin número de versión.

## Cuidados importantes
- El repositorio es **PÚBLICO**: no subir datos reales de clientes, costos ni márgenes.
- Las reglas de Firestore necesitan endurecerse (mejora pendiente; Jhonny tiene el detalle aparte).
- La configuración web de Firebase (apiKey) es pública por diseño; lo que protege los datos son las reglas.
- El nombre "LVG" no aparece dentro del código; el sistema es de JUNKERS.
