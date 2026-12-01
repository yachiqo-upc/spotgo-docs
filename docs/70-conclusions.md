# Conclusiones

**Conclusiones**

- La entrega integra los recorridos principales de SpotGo. Driver consulta zonas, reserva y revisa comprobantes desde Android. Parking Admin supervisa la ocupación, gestiona sesiones de invitados y consulta reportes desde Flutter. SuperAdmin cuenta con un panel web para incorporar clientes empresariales y administrar sus cuentas.
- Las entrevistas aportaron evidencia cualitativa sobre los supuestos del proyecto. Los conductores valoraron la selección en el mapa y el resumen previo al pago, y pidieron aclarar la vigencia de los datos, los mensajes de error y el acceso a ayuda. Los administradores encontraron útiles los indicadores de ocupación y solicitaron indicadores de actualización, alertas más informativas y confirmaciones al guardar cambios. Estos hallazgos respaldan la utilidad de los recorridos evaluados y orientan las mejoras de usabilidad.
- La reducción esperada del tiempo de búsqueda y de los incidentes de estacionamiento indebido requiere una línea base y mediciones en los estacionamientos piloto. Las entrevistas aportan percepciones sobre la experiencia y las pruebas técnicas comprueban el comportamiento en los escenarios ejecutados.
- El Backend modular administra reservas, pagos y ocupación como responsabilidades diferenciadas. La entrega académica usa pagos y lecturas simuladas en los escenarios de demostración. El sistema genera comprobantes virtuales y registra documentos de facturación de prueba.
- MapLibre fue un componente de aprendizaje autónomo aplicado a Driver. Su integración permite presentar la cartografía de OpenStreetMap junto con las zonas de SpotGo y delegar la navegación de ruta a Google Maps. La separación permitió mantener visible la disponibilidad propia del producto en el mapa de exploración.
- Para el TB2 se actualizó la Landing Page en GitHub Pages, se documentaron los despliegues del Backend y Admin Web en Render y se distribuyeron Driver Android 1.0.5 (6) y Parking Admin Flutter 1.0.3 (4) al grupo SpotGo QA. Las capturas de Firebase registran la publicación y las invitaciones. La verificación técnica en un teléfono físico se registró para Driver Android. Al momento de las capturas de Firebase, las invitaciones aún no registraban aceptaciones ni descargas.

**Recomendaciones**

1. **Priorizar las mejoras de las entrevistas.** Mostrar la vigencia de disponibilidad y ocupación, dar instrucciones de recuperación ante errores y facilitar el acceso a ayuda desde los recorridos de reserva y pago. En Parking Admin, hacer explícitos el estado del sensor, la prioridad de las alertas y el resultado de guardar o publicar cambios.
2. **Validar las compilaciones distribuidas en dispositivos físicos.** Registrar instalación, inicio de sesión y resultado de los recorridos principales por rol. Incluir una reserva con pago simulado, conciliación de un rechazo, recuperación de conectividad, consulta de ocupación y alta B2B.
3. **Medir el impacto durante los pilotos.** Registrar una línea base del tiempo de búsqueda y de las incidencias de estacionamiento indebido. Comparar los resultados posteriores usando los mismos criterios y anotar fallas de conectividad y de sensores.
4. **Preparar el paso de demostración a operación.** Separar los datos de prueba de los entornos persistentes. Formalizar migraciones, copias de seguridad y observabilidad antes de operar con datos reales, y validar los servicios externos que correspondan a pagos, facturación y notificaciones.
5. **Vincular cada versión con sus evidencias.** Conservar junto al identificador del commit o compilación los resultados de pruebas, el despliegue, las capturas y los hallazgos de usuarios que motivan cambios en el backlog.

**Video Final Expo**

**Video Final Expo Link:** [Exposición final de SpotGo](https://youtu.be/Ii_Wsk_z1iI)

**Video App Validation**

**Video App Validation Link:** [https://youtu.be/kWX9GiAq3sg](https://youtu.be/kWX9GiAq3sg)

**Video About The Product**

**Video About The Product Link:** [https://youtu.be/XaufOkVEBGQ](https://youtu.be/XaufOkVEBGQ)

**Video About The Team**

**Video About The Team Link:** [https://youtu.be/M6W0GvS4ez4](https://youtu.be/M6W0GvS4ez4)
