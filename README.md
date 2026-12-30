# cromtek-laudus

App web de Laudus de Cromtek, publicada con GitHub Pages. Aquí se aprueba todo lo que los orquestadores piden escribir en Laudus.

- Los pedidos viven en la base (Supabase `cromtek-operaciones`, tabla `laudus.escrituras`) y solo se leen o cambian con funciones `laudus.lau_*`, que primero preguntan a `control.puede` si el usuario tiene el permiso `laudus:aprobar`.
- Este repositorio es público: aquí no van claves de servidor, tokens ni datos. La clave que aparece en `index.html` es la clave publicable de Supabase, pública por diseño.
- **En Laudus no se escribe desde la app.** Aquí solo se aprueba. Escribe el programa del PC (`G:\Mi unidad\LAUDUSLOCO\escritor\laudus_escritor.py`), y solo lo aprobado y firmado aquí.

## Cómo se aprueba

Cada aprobación se firma en el navegador con una clave que no sale de él. El programa del PC acepta solo firmas de navegadores registrados en ese PC (pestaña «Este navegador»). La firma cubre el número del pedido y su contenido exacto: si algo cambia después de aprobar, el programa no escribe.

## Cómo se muestra un pedido

La vista (asiento, factura, cobro, bodega, qué cambia) sale del mismo texto que se firma. Lo que la vista no sabe explicar aparece en «Además lleva», y el envío exacto está en «Detalle técnico». El asiento de facturas y cobros lo calcula la página con las reglas de Laudus; si el caso no es conocido, lo dice y no lo muestra.

## Funciones

- App: `lau_yo`, `lau_pedidos(estado)`, `lau_aprobar(id, huella, firma, clave_id)`, `lau_rechazar(id, motivo)`, `lau_nombres(ids)` (números y nombres de cuentas, proveedores, clientes, personas y productos, y la última lectura del documento que se corrige o borra).
- Orquestadores (por MCP): `lau_pedir(solicitante, motivo, metodo, ruta, cuerpo, verificar, marca)` y `lau_retirar(id, motivo)`.
- Programa del PC: `agente_escrituras`, `agente_escritura_tomar`, `agente_escritura_terminar`.

Todo lo demás (fichas de la API, reglas, dueños de cada escritura) está en `G:\Mi unidad\LAUDUSLOCO\`.
