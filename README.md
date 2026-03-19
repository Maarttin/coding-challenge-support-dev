# Coding Challenge: Soporte TechCorp 🚨

¡Hola! Gracias por aplicar. Para esta prueba técnica, queremos simular un escenario real de nuestro día a día. No hay requerimientos abstractos, sino un problema real de soporte que debes resolver.

Se evaluará tu capacidad para:
- Entender código existente (Node.js, React/Next.js, Tailwind).
- Utilizar herramientas de IA (Claude, Cursor, Gemini, etc.) para acelerar tu diagnóstico y resolución.
- Priorizar tareas críticas bajo presión.
- Mantener el orden y las buenas prácticas al corregir bugs.

## El Contexto

Acabas de iniciar tu día y recibes el siguiente mensaje por Slack de José (Project Manager):

> **De:** José
> **Para:** Equipo de Soporte
> 
> "Hola chicos, buenos días. Les paso contexto de unos inconvenientes urgentes que tenemos en la plataforma de TechCorp. Austin (del cliente) me indica que no puede ingresar a resolver los tickets desde su celular, el botón de 'Resolver' simplemente no le hace nada. 
>
> Además, al parecer están teniendo que recargar toda la página para ver cuando un ticket cambia de estado. Es un tema urgente porque las personas de soporte de ellos no pueden gestionar los casos marcados como 'Urgente', dicen que el sistema se queda cargando y nunca termina. Ya estoy creando los tickets en Jira.
> 
> Y por último, y esto es lo más crítico: me acaban de confirmar que un usuario pudo ver los tickets de OTRA empresa. Necesitamos revisar qué está interfiriendo ahí con la base de datos o el servicio, no podemos tener esa fuga de datos.
>
> Me confirman cuando lo tengan listo para coordinar pruebas finales con ellos. Mil gracias."

## Tu Misión

1. Clona este repositorio e instala las dependencias (`npm install`).
2. Levanta la base de datos local poblada de prueba (`npm run db:setup`) y el servidor (`npm run dev`).
3. Identifica y resuelve los 4 problemas mencionados por José en su mensaje.
4. Sube tu código a un repositorio público (GitHub/GitLab) y envíanos el enlace.

**Nota:** Tienes total libertad de usar herramientas de IA para apoyarte. Lo que nos importa es cómo analizas el problema, cómo guías a la IA y la calidad de la solución final. ¡Éxitos!

## Resumen de lo realizado

1. Botón "Resolver" no funciona en móvil

Problema:
El botón no respondía en dispositivos móviles.

Causa:
Un footer con position: fixed y alto z-index cubría el contenido, impidiendo la interacción con los elementos detrás.

Solución:
Se agregó padding-bottom al contenedor principal para evitar que el contenido quedara oculto detrás del footer.

Resultado:
Los botones vuelven a ser clickeables en móvil.

2. Cambios no se reflejan sin recargar

Problema:
Al resolver un ticket, la UI no se actualizaba automáticamente.

Causa:
Se estaba mutando directamente el estado de React (tickets), por lo que React no detectaba cambios.

Solución:
Se implementó una actualización inmutable del estado usando map.

Resultado:
La interfaz se actualiza correctamente sin necesidad de recargar la página.

3. Tickets urgentes se quedan cargando

Problema:
Los tickets con prioridad "Urgente" se quedaban en estado "Resolviendo..." indefinidamente.

Causa:
Una promesa (sendEmailNotification) nunca se resolvía y bloqueaba el flujo debido al uso de await.

Solución:
Se eliminó el await para evitar bloquear la ejecución, permitiendo que la notificación se ejecute de forma asíncrona.

Resultado:
Los tickets se resuelven correctamente sin bloqueos.

4. Fuga de datos entre empresas 

Problema:
Usuarios podían ver y modificar tickets de otras empresas.

Causa:
Las consultas a la base de datos no filtraban por companyId.

Solución:
Se agregó filtrado por companyId en todos los endpoints y validación de pertenencia antes de modificar datos.

Resultado:
Se garantiza el aislamiento de datos entre empresas.
