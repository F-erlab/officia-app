# Officia · Gestión de papeles

App web para el estudio **Officia Jurídico & Contable** (Luque, Paraguay). Ordena el retiro de comprobantes, el trabajo interno y los avisos a clientes para IVA (mensual) e IRP (anual).

- **Agenda:** retiros según el calendario perpetuo de la DNIT (vencimiento por terminación del RUC, corrido por fines de semana y feriados), con los papeles en el estudio al menos 2 días hábiles antes. Recorrido del día por zona con ruta en Google Maps. Botones para Retirado, No estaban (se reprograma solo) e Incompleto.
- **Flujo:** tablero con el estado de cada trámite (por recibir, no llegaron, incompleto, en archivo, cargado en sistema, presentado), resumen por auxiliar e historial de quién hizo cada cambio.
- **Papeles incompletos:** se marca qué falta y se arma el WhatsApp que lo pide.
- **Avisos:** mensajes prearmados por grupo de clientes que se abren en WhatsApp listos para enviar.
- **Clientes:** alta manual, importación pegando filas desde Excel y "Copiar para Excel" como respaldo.
- **Cada persona ve lo suyo:** al elegir "Soy…", el retirador ve su recorrido y el auxiliar sus clientes.
- **Permisos:** solo el jefe (dueño o Editor de la app en Claude) cambia los Ajustes y elimina clientes.

Todo está en un solo archivo, `index.html`, sin compilación.

Dentro de Claude los datos se comparten en tiempo real entre todos los del estudio. Abierta fuera de Claude (por ejemplo desde GitHub Pages) funciona en **modo demostración**, con clientes de ejemplo que no se guardan.
