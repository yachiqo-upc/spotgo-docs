### 4.2.3. Sprint 3

El Sprint 3 documenta el desarrollo y la integración de SpotGo para el Trabajo Final (TB2). Se consolidaron SpotGo Driver Android App, SpotGo Parking Admin Flutter App y el Backend, y se incorporó SpotGo Administration Web App para SuperAdmin. Como parte de la mejora continua, se rediseñó la Landing Page durante el Sprint 3. La entrega integró los flujos de conductor, operación del estacionamiento y administración de clientes B2B. Firebase App Distribution reúne las compilaciones móviles para la revisión del grupo SpotGo QA. El Product Backlog asignó 12 elementos al sprint, con un total de 42 Story Points.

#### *4.2.3.1. Sprint Planning 3*

El resumen de planificación se reconstruyó a partir de la revisión del Sprint 2, el backlog y los cambios de desarrollo. La planificación del Sprint 3 concentró el cierre del TB2 en completar Parking Admin Flutter, incorporar el panel SuperAdmin, corregir los flujos de Driver y rediseñar la Landing Page. El equipo distribuyó el trabajo por componente y coordinó los ajustes en los contratos REST, las pruebas por rol y la entrega de ambas aplicaciones mediante Firebase App Distribution.

<table>
  <tr>
    <td><strong>Sprint #</strong></td>
    <td>Sprint 3</td>
  </tr>
  <tr>
    <th colspan="2" align="left">Sprint Planning Background</th>
  </tr>
  <tr>
    <td><strong>Date</strong></td>
    <td>2026-11-23 (fecha referencial, previa a las primeras entregas del sprint)</td>
  </tr>
  <tr>
    <td><strong>Time</strong></td>
    <td>6:00 p. m. (hora referencial, según la planificación anterior)</td>
  </tr>
  <tr>
    <td><strong>Location</strong></td>
    <td>Coordinación virtual (modalidad referencial, según la planificación anterior)</td>
  </tr>
  <tr>
    <td><strong>Prepared By</strong></td>
    <td>Equipo Yachiqo</td>
  </tr>
  <tr>
    <td><strong>Attendees (to planning meeting)</strong></td>
    <td>Equipo registrado para el sprint: Carhuaz Centeno, Briguite Eryka / Contreras Rojas, Cesar Jair / Cotrina Siclla, Sofia Alessandra / Rojas Tello, Nestor Alonso / Ruiz Mideyros, Adrian.</td>
  </tr>
  <tr>
    <td><strong>Sprint 2 Review Summary</strong></td>
    <td>Se presentó la Landing Page desplegada, los flujos de Driver conectados al Backend y el avance del 40% de Parking Admin Flutter. La revisión incluyó sesiones de invitados, ocupación por zona, alertas y servicios REST documentados con Swagger.</td>
  </tr>
  <tr>
    <td><strong>Sprint 2 Retrospective Summary</strong></td>
    <td>El avance de Flutter y la integración de Driver con el Backend mostraron la necesidad de revisar los recorridos completos por rol. Para el cierre se priorizaron la consistencia de los contratos REST, la validación con compilaciones identificadas y la recopilación de evidencias por repositorio.</td>
  </tr>
  <tr>
    <th colspan="2" align="left">Sprint Goal &amp; User Stories</th>
  </tr>
  <tr>
    <td><strong>Sprint 3 Goal</strong></td>
    <td>Cerrar los flujos del TB2, publicar el rediseño de la Landing Page, incorporar el panel SuperAdmin y distribuir dos compilaciones móviles a los evaluadores. El objetivo se revisó con los despliegues, las suites de prueba y el registro de ambas versiones en Firebase App Distribution. El sprint abarcó US07, US08, US10, US20, US21, US22, US23, US24, US25, US26, TS02 y TS04.</td>
  </tr>
  <tr>
    <td><strong>Sprint 3 Velocity</strong></td>
    <td>42 Story Points planificados.</td>
  </tr>
  <tr>
    <td><strong>Sum of Story Points</strong></td>
    <td>42 Story Points, distribuidos en 34 de diez historias de usuario y 8 de dos historias técnicas.</td>
  </tr>
</table>

#### *4.2.3.2. Aspect Leaders and Collaborators*

La Leadership-and-Collaboration Matrix (LACX) refleja las responsabilidades del Sprint 3. **L (Leader)** identifica a la persona a cargo del aspecto y **C (Collaborator)** identifica a quien contribuyó con correcciones.

<table>
  <tr>
    <th align="left">Team Member<br>(Last Name, First Name)</th>
    <th align="left">GitHub Username</th>
    <th align="center">Backend (100%)</th>
    <th align="center">SpotGo Driver Android App (100%)</th>
    <th align="center">SpotGo Parking Admin Flutter App (100%)</th>
    <th align="center">Landing Page (100%)</th>
    <th align="center">SpotGo Administration Web App (100%)</th>
    <th align="center">Distribución móvil</th>
  </tr>
  <tr>
    <td align="left">Carhuaz Centeno, Briguite Eryka</td>
    <td align="left">@briicarhuaz</td>
    <td align="center"></td>
    <td align="center">C</td>
    <td align="center"></td>
    <td align="center"><strong>L</strong></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <td align="left">Contreras Rojas, Cesar Jair</td>
    <td align="left">@CesarJrCR</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center">C</td>
    <td align="center"></td>
    <td align="center"><strong>L</strong></td>
    <td align="center"></td>
  </tr>
  <tr>
    <td align="left">Cotrina Siclla, Sofia Alessandra</td>
    <td align="left">@IamAndreek</td>
    <td align="center"></td>
    <td align="center">C</td>
    <td align="center"><strong>L</strong></td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <td align="left">Rojas Tello, Nestor Alonso</td>
    <td align="left">@nes-ro</td>
    <td align="center"></td>
    <td align="center"><strong>L</strong></td>
    <td align="center">C</td>
    <td align="center"></td>
    <td align="center"></td>
    <td align="center"></td>
  </tr>
  <tr>
    <td align="left">Ruiz Mideyros, Adrian</td>
    <td align="left">@AdrixRyz</td>
    <td align="center"><strong>L</strong></td>
    <td align="center">C</td>
    <td align="center">C</td>
    <td align="center">C</td>
    <td align="center">C</td>
    <td align="center"><strong>L</strong></td>
  </tr>
</table>

#### *4.2.3.3. Sprint Backlog 3*

El Sprint Backlog reúne las historias de usuario y las historias técnicas del Product Backlog asignadas al Sprint 3. El panel SuperAdmin forma parte del objetivo de cierre e integra los flujos de alta empresarial y habilitación de cuentas de US14 y US15, contabilizados en el Sprint 2.

**Trello Board Link:** [https://trello.com/invite/b/6aa6e46ebebf57986f7fcd37/ATTIc1ae2804c4145e3b8bfd53325b170b9bFBAEB587/spotgo-trello-board](https://trello.com/invite/b/6aa6e46ebebf57986f7fcd37/ATTIc1ae2804c4145e3b8bfd53325b170b9bFBAEB587/spotgo-trello-board)

*Figura 138 (Trello Board: Sprint Backlog 3)*  
![Trello Board: Sprint Backlog 3](../assets/images/figures/138-s3-trello-sprint-backlog-3.png)

<table>
  <thead>
    <tr><th colspan="3">User Story</th><th colspan="6">Work-Item / Task</th></tr>
    <tr><th>Id</th><th>Title</th><th>Story Points</th><th>Id</th><th>Title</th><th>Description</th><th>Estimation (Hours)</th><th>Assigned To</th><th>Status</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>US07</td><td>Consultar el panel operativo móvil</td><td align="center">5</td>
      <td>T01</td><td>Panel operativo</td><td>Integrar indicadores del estacionamiento, ocupación y alertas dentro del alcance del Parking Admin.</td><td>—</td><td>Flutter y Backend</td><td>Done</td>
    </tr>
    <tr>
      <td>US08</td><td>Generar reportes de ocupación</td><td align="center">3</td>
      <td>T02</td><td>Reportes por zona</td><td>Filtrar por zona y rango de fechas y presentar el resumen de las observaciones registradas.</td><td>—</td><td>Flutter y Backend</td><td>Done</td>
    </tr>
    <tr>
      <td>US10</td><td>Incorporar accesibilidad y opciones de idioma en la aplicación móvil</td><td align="center">3</td>
      <td>T03</td><td>Accesibilidad e idioma</td><td>Revisar textos, etiquetas accesibles y navegación. Incorporar inglés y español latinoamericano en Driver.</td><td>—</td><td>Android y Flutter</td><td>Done</td>
    </tr>
    <tr>
      <td>US20</td><td>Gestionar planes de suscripción</td><td align="center">5</td>
      <td>T04</td><td>Planes y suscripciones</td><td>Integrar el catálogo, la consulta de vigencia y el flujo de contratación según el rol.</td><td>—</td><td>Android, Flutter y Backend</td><td>Done</td>
    </tr>
    <tr>
      <td>US21</td><td>Consultar comprobantes y facturas</td><td align="center">2</td>
      <td>T05</td><td>Consulta de documentos</td><td>Mostrar documentos asociados a operaciones autorizadas y habilitar la consulta del comprobante correspondiente.</td><td>—</td><td>Android y Backend</td><td>Done</td>
    </tr>
    <tr>
      <td>US22</td><td>Gestionar la facturación B2B</td><td align="center">2</td>
      <td>T06</td><td>Facturación B2B</td><td>Consultar documentos existentes y actualizar los datos tributarios del cliente empresarial.</td><td>—</td><td>Flutter y Backend</td><td>Done</td>
    </tr>
    <tr>
      <td>US23</td><td>Reproducir el video promocional del producto</td><td align="center">2</td>
      <td>T07</td><td>Video promocional</td><td>Integrar la reproducción del video en la Landing Page y mantenerlo accesible desde el contenido adaptable.</td><td>—</td><td>Landing Page</td><td>Done</td>
    </tr>
    <tr>
      <td>US24</td><td>Cambiar el idioma de la página de presentación</td><td align="center">2</td>
      <td>T08</td><td>Idioma de la Landing Page</td><td>Alternar el contenido entre español e inglés desde el selector de idioma.</td><td>—</td><td>Landing Page</td><td>Done</td>
    </tr>
    <tr>
      <td>US25</td><td>Consultar zonas de estacionamiento cercanas</td><td align="center">5</td>
      <td>T09</td><td>Exploración de estacionamientos</td><td>Consultar zonas cercanas y mostrarlas en el mapa de Driver con su información de disponibilidad.</td><td>—</td><td>Android y Backend</td><td>Done</td>
    </tr>
    <tr>
      <td>US26</td><td>Abrir una ruta en Google Maps</td><td align="center">5</td>
      <td>T10</td><td>Navegación externa</td><td>Abrir la ruta a la zona elegida desde su ficha en la aplicación Driver.</td><td>—</td><td>Android</td><td>Done</td>
    </tr>
    <tr>
      <td>TS02</td><td>Guardar y sincronizar datos en el dispositivo móvil</td><td align="center">3</td>
      <td>T11</td><td>Sincronización de consultas</td><td>Conservar datos de consulta, señalar su vigencia y actualizarlos al restablecer la conexión.</td><td>—</td><td>Android y Flutter</td><td>Done</td>
    </tr>
    <tr>
      <td>TS04</td><td>Registrar y consultar documentos de facturación de prueba</td><td align="center">5</td>
      <td>T12</td><td>Comprobantes y registro de facturación</td><td>Integrar el comprobante virtual de la reserva y el registro y consulta de documentos de facturación de prueba asociados a pagos.</td><td>—</td><td>Backend, Android y Flutter</td><td>Done</td>
    </tr>
    <tr><td colspan="2"><strong>Total de elementos seleccionados</strong></td><td align="center"><strong>42</strong></td><td colspan="6">12 elementos, 10 HU y 2 TS.</td></tr>
  </tbody>
</table>

La columna **Assigned To** identifica los componentes involucrados en cada historia.

**Tareas del Sprint 3 por integrante**

| Integrante | Tareas asignadas |
| --- | --- |
| Carhuaz Centeno, Briguite Eryka | Rediseño de la Landing Page durante el Sprint 3 y correcciones menores a SpotGo Driver Android App. |
| Cotrina Siclla, Sofia Alessandra | Continuación del desarrollo de SpotGo Parking Admin Flutter App y correcciones menores a SpotGo Driver Android App. |
| Contreras Rojas, Cesar Jair | Desarrollo de SpotGo Administration Web App y correcciones menores a SpotGo Parking Admin Flutter App. |
| Rojas Tello, Nestor Alonso | Correcciones mayores a SpotGo Driver Android App y correcciones menores a SpotGo Parking Admin Flutter App. |
| Ruiz Mideyros, Adrian | Correcciones generales en los cinco repositorios del producto y distribución de Driver Android y Parking Admin Flutter mediante Firebase App Distribution. La evidencia del grupo de evaluadores se presenta en la sección 4.2.3.8. |

#### *4.2.3.4. Development Evidence for Sprint Review*

| Repository | Branch | Commit Id | Commit Message | Committed on (Date) |
| --- | --- | --- | --- | --- |
| [spotgo-backend](https://github.com/yachiqo-upc/spotgo-backend) | `main` | [`4cc8f83`](https://github.com/yachiqo-upc/spotgo-backend/commit/4cc8f831ae6566d8824329d541caadbb2a97c73a) | `feat: extend parking operations, billing, and audit history` | 2026-11-28 |
| [spotgo-backend](https://github.com/yachiqo-upc/spotgo-backend) | `main` | [`99f2d64`](https://github.com/yachiqo-upc/spotgo-backend/commit/99f2d6470fb73c6045f46020a2c7c1c545ce77d6) | `feat: validate zone lifecycle and manage parking contact and billing data` | 2026-11-30 |
| [spotgo-backend](https://github.com/yachiqo-upc/spotgo-backend) | `main` | [`3f3788e`](https://github.com/yachiqo-upc/spotgo-backend/commit/3f3788e76902ecb5eba203b7f0417cff34128049) | `feat(platform): extend administration and billing capabilities` | 2026-11-30 |
| [spotgo-android-app](https://github.com/yachiqo-upc/spotgo-android-app) | `main` | [`b9518a9`](https://github.com/yachiqo-upc/spotgo-android-app/commit/b9518a97822644ed6a76976b696e648199bd019c) | `feat: add terms and conditions to registration` | 2026-11-27 |
| [spotgo-android-app](https://github.com/yachiqo-upc/spotgo-android-app) | `main` | [`93456b0`](https://github.com/yachiqo-upc/spotgo-android-app/commit/93456b0df0f79ebf9facf6d339f71e82e1cf3a45) | `feat: add driver problem reporting` | 2026-11-28 |
| [spotgo-android-app](https://github.com/yachiqo-upc/spotgo-android-app) | `main` | [`4e4aa6a`](https://github.com/yachiqo-upc/spotgo-android-app/commit/4e4aa6a60afe4f79ab54e5d400aaca0e2d92273b) | `feat(app): update auth, driver profile, and payment screens` | 2026-11-28 |
| [spotgo-flutter-app](https://github.com/yachiqo-upc/spotgo-flutter-app) | `main` | [`5ef4048`](https://github.com/yachiqo-upc/spotgo-flutter-app/commit/5ef404818565d26ca68a286519f071493869deec) | `feat(parking-admin): connect Flutter app to SpotGo API` | 2026-11-25 |
| [spotgo-flutter-app](https://github.com/yachiqo-upc/spotgo-flutter-app) | `main` | [`dec2639`](https://github.com/yachiqo-upc/spotgo-flutter-app/commit/dec2639f5deffdcc7161a4b79a3f063ea967efed) | `feat(reports): add occupancy reports screen with PDF export` | 2026-11-30 |
| [spotgo-flutter-app](https://github.com/yachiqo-upc/spotgo-flutter-app) | `main` | [`308d710`](https://github.com/yachiqo-upc/spotgo-flutter-app/commit/308d7102f6dcdd70fe3e0049c295afdb4a3b7e99) | `feat: improve parking admin workflows and connect to Render` | 2026-12-01 |
| [spotgo-flutter-app](https://github.com/yachiqo-upc/spotgo-flutter-app) | `main` | [`760d26d`](https://github.com/yachiqo-upc/spotgo-flutter-app/commit/760d26d22275c16b00d665e05be147cb6e7b855c) | `feat: ui improvements` | 2026-12-01 |
| [spotgo-admin-web-app](https://github.com/yachiqo-upc/spotgo-admin-web-app) | `main` | [`2017f36`](https://github.com/yachiqo-upc/spotgo-admin-web-app/commit/2017f36b0149667ae597a15b678ef4a398dba7a3) | `feat(scaffolding): Angular 20 app shell with Material theme, routing and mock API core` | 2026-11-27 |
| [spotgo-admin-web-app](https://github.com/yachiqo-upc/spotgo-admin-web-app) | `main` | [`e83b41b`](https://github.com/yachiqo-upc/spotgo-admin-web-app/commit/e83b41bee451d4bc1d3dc863c7b2077e6b5a3a1b) | `feat(tenants): tenant list, detail, edit and onboarding wizard (US14)` | 2026-11-27 |
| [spotgo-admin-web-app](https://github.com/yachiqo-upc/spotgo-admin-web-app) | `main` | [`ad7aa4f`](https://github.com/yachiqo-upc/spotgo-admin-web-app/commit/ad7aa4feb72546ecd89a7614746f7e3c6dabad11) | `feat(accounts): account administration, role assignment and audit log (US15)` | 2026-11-27 |
| [spotgo-admin-web-app](https://github.com/yachiqo-upc/spotgo-admin-web-app) | `main` | [`6e63ffa`](https://github.com/yachiqo-upc/spotgo-admin-web-app/commit/6e63ffaac07c1059ba757bdd88d59751d7853786) | `feat(admin): integrate platform management workflows` | 2026-11-30 |

#### *4.2.3.5. Testing Suite Evidence for Sprint Review*

La matriz de revisión de cierre cubre las reglas del Backend, los flujos de cada cliente y la integración por rol. Driver Android pasó 101 pruebas unitarias y lint sin errores. Parking Admin Flutter pasó 33 pruebas y el análisis estático. Admin Web aprobó las 59 pruebas de la suite ejecutada con `npm run test:ci` en Microsoft Edge en modo headless. En PostgreSQL local con el perfil `production`, Driver consultó 48 plazas reservables en Parking Sol y 6 en Miraflores Parking con lecturas simuladas. La verificación de las compilaciones en dispositivos de los evaluadores sigue pendiente.

| Componente | Escenario de revisión | Resultado esperado |
| --- | --- | --- |
| Backend | Acceso a recursos de distintos estacionamientos, generación de reportes y operaciones de Billing. | La API restringe el acceso por rol y estacionamiento, valida los filtros y conserva la asociación entre el pago y su documento. |
| Driver Android | Explorar zonas, abrir una ruta, consultar suscripciones y comprobantes, cambiar de idioma y recuperar la conexión. | El mapa y la ruta corresponden a la zona elegida. Los textos cambian según la configuración y los datos de consulta se actualizan al reconectar. |
| Parking Admin Flutter | Consultar el panel, revisar alertas y generar un reporte por zona y periodo. | Los indicadores y el reporte corresponden al estacionamiento asignado y a los filtros elegidos. |
| Administration Web App | Acceder como SuperAdmin, registrar una empresa y habilitar la cuenta Parking Admin. | El estado de la cuenta registrada se actualiza en el panel y el acceso queda sujeto al rol autorizado. |
| Landing Page | Cambiar de idioma, reproducir el video y revisar la vista móvil. | Se conserva el idioma seleccionado durante la navegación y el reproductor se mantiene utilizable en ambas vistas. |

*Figura 139 (Backend Test Evidence)*  
![Backend Test Evidence](../assets/images/figures/139-s3-backend-test-evidence.png)

*Figura 140 (SpotGo Driver Android App Test Evidence)*  
![SpotGo Driver Android App Test Evidence](../assets/images/figures/140-s3-driver-android-test-evidence.png)

*Figura 141 (SpotGo Parking Admin Flutter App Test Evidence)*  
![SpotGo Parking Admin Flutter App Test Evidence](../assets/images/figures/141-s3-parking-admin-flutter-test-evidence.png)

*Figura 142 (SpotGo Administration Web App Test Evidence)*  
![SpotGo Administration Web App Test Evidence](../assets/images/figures/142-s3-administration-web-test-evidence.png)

*Figura 143 (Landing Page Validation: Mobile View in English with Video Playback)*  
![Landing Page Validation: Mobile View in English with Video Playback](../assets/images/figures/143-s3-landing-page-validation-evidence.png)

#### *4.2.3.6. Execution Evidence for Sprint Review*

**SpotGo Driver Android App**

El conductor consultó las zonas cercanas en el mapa integrado con MapLibre y OpenStreetMap, revisó la ficha de una zona y abrió la ruta en Google Maps. Desde su cuenta consultó los planes de suscripción y el comprobante de una operación. La aplicación incorporó textos en inglés y español latinoamericano, etiquetas accesibles y actualización de datos de consulta al recuperar la conexión.

*Figura 144 (SpotGo Driver Android App: Nearby Zones and Navigation)*  
![SpotGo Driver Android App: Nearby Zones and Navigation](../assets/images/figures/144-s3-driver-nearby-zones-navigation.png)

*Figura 145 (SpotGo Driver Android App: Subscriptions and Receipts)*  
![SpotGo Driver Android App: Subscriptions and Receipts](../assets/images/figures/145-s3-driver-subscriptions-receipts.png)

*Figura 146 (SpotGo Driver Android App: Language and Accessibility)*  
![SpotGo Driver Android App: Language and Accessibility](../assets/images/figures/146-s3-driver-language-accessibility.png)

*Figura 147 (SpotGo Driver Android App: Local Data Synchronization)*  
![SpotGo Driver Android App: Local Data Synchronization](../assets/images/figures/147-s3-driver-local-data-sync.png)

Durante el Sprint 3 también se integró la consulta de los términos y condiciones desde el registro de Driver Android. La captura muestra el documento abierto dentro de la aplicación.

*Figura 147A (SpotGo Driver Android App: Terms and Conditions from Sign Up)*  
![SpotGo Driver Android App: Terms and Conditions from Sign Up](../assets/images/figures/147a-s3-driver-sign-up-terms.png)

**SpotGo Parking Admin Flutter App**

El administrador consultó los indicadores de su estacionamiento y revisó la ocupación y las alertas por zona. Generó un reporte para el periodo seleccionado y consultó la facturación del cliente empresarial. El registro y el cierre de sesiones de invitados se mantuvieron dentro del flujo operativo del estacionamiento.

*Figura 148 (SpotGo Parking Admin Flutter App: Operational Dashboard)*  
![SpotGo Parking Admin Flutter App: Operational Dashboard](../assets/images/figures/148-s3-parking-admin-operational-dashboard.png)

*Figura 149 (SpotGo Parking Admin Flutter App: Occupancy Reports)*  
![SpotGo Parking Admin Flutter App: Occupancy Reports](../assets/images/figures/149-s3-parking-admin-occupancy-reports.png)

*Figura 150 (SpotGo Parking Admin Flutter App: B2B Billing)*  
![SpotGo Parking Admin Flutter App: B2B Billing](../assets/images/figures/150-s3-parking-admin-b2b-billing.png)

**Video de demostración:** [SpotGo Parking Admin Flutter App](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241e177_upc_edu_pe/IQBgikRrq-IyS4gPa2h066CzAXuZTYEqAkbVk5Lv63W4UsM?e=4CuHbd)

**SpotGo Administration Web App**

El panel permite a SuperAdmin registrar un cliente empresarial y crear su cuenta Parking Admin. La figura muestra el paso de revisión con los datos de la empresa, el estacionamiento y la cuenta inicial antes de confirmar el alta.

*Figura 151 (SpotGo Administration Web App: B2B Onboarding Review)*  
![SpotGo Administration Web App: B2B Onboarding Review](../assets/images/figures/151-s3-administration-web-b2b-onboarding.png)

**Landing Page**

Durante el Sprint 3 se rediseñó la Landing Page como parte de la mejora continua de SpotGo. El rediseño se publicó en [`66ea98b`](https://github.com/yachiqo-upc/spotgo-landing/commit/66ea98b234cc68d73614c8c11ff927700d747ad8). La [Landing Page anterior](https://yachiqo-upc.github.io/spotgo-old-landing) permanece disponible como referencia. En la versión rediseñada se integraron el video promocional y el selector para consultar el contenido en español o inglés.

*Figura 152 (SpotGo Landing Page: Promotional Video and Language Selector)*  
![SpotGo Landing Page: Promotional Video and Language Selector](../assets/images/figures/152-s3-landing-video-language-selector.png)

**Requisitos técnicos de las aplicaciones móviles**

| Requisito del Trabajo Final | Implementación y evidencia |
| --- | --- |
| Almacenamiento local | Driver guardó la preferencia de idioma en `SharedPreferences` y conservó temporalmente respuestas de consulta en su caché de sesión. Las figuras 146 y 147 muestran los recorridos de idioma y sincronización. |
| Recurso interno del dispositivo | Driver solicitó permiso de ubicación de Android para usar la posición del dispositivo en el mapa de exploración. El mapa y la consulta de zonas se muestran en la figura 144. |
| Servicio REST desarrollado por el equipo | Driver y Parking Admin consultaron el Backend de SpotGo para sus operaciones. Las figuras 148 y 149 muestran el panel y los reportes, y la sección 4.2.3.7 documenta los contratos REST relacionados. |
| Servicio externo de terceros | Driver utilizó cartografía de OpenStreetMap en el mapa de exploración y abrió la navegación externa en Google Maps a partir de la zona seleccionada. La figura 144 registra ese recorrido. |
| Aprendizaje autónomo | El equipo incorporó MapLibre para mostrar cartografía y marcadores de SpotGo dentro de Driver. La selección permitió mantener la disponibilidad visible en el mapa de la aplicación y abrir Google Maps para la navegación. La figura 144 muestra el resultado de la integración. |

#### *4.2.3.7. Services Documentation Evidence for Sprint Review*

El Backend documentó los contratos REST mediante OpenAPI y Swagger UI. Para reproducir los casos se utiliza una cuenta de demostración con el rol indicado y se autoriza la sesión en Swagger. Las capturas muestran la operación, los parámetros relevantes, el código HTTP y la respuesta, con el token fuera de la imagen.

**OpenAPI / Swagger UI:** [SpotGo Backend](https://spotgo-backend.onrender.com/swagger-ui/index.html)

| Caso | Método y endpoint | Rol y resultado esperado |
| --- | --- | --- |
| Generar un reporte por zona | `POST /api/v1/occupancy-reports` | Parking Admin solicita un reporte para una zona y un intervalo con muestras disponibles. La API devuelve el reporte con estado `201`. |
| Consultar reportes | `GET /api/v1/occupancy-reports` | La API devuelve con estado `200` los reportes dentro del alcance autorizado. |
| Consultar planes | `GET /api/v1/subscriptions/plans` | El cliente consulta el catálogo configurado por el Backend. |
| Consultar un documento de facturación | `GET /api/v1/billing-documents?paymentId={paymentId}` | El cliente consulta el documento asociado a un pago que su cuenta está autorizada a ver. |
| Recuperar el comprobante de una reserva | `GET /api/v1/reservations/{reservationId}/receipt` | Una cuenta autorizada recupera el comprobante en PDF. |
| Incorporar un cliente empresarial | `POST /api/v1/tenants/onboard` | SuperAdmin registra el cliente B2B y su cuenta Parking Admin. La API responde con estado `201`. |

El comprobante virtual de una reserva se obtiene en PDF. El contrato de facturación registra y consulta documentos con serie y número proporcionados por el emisor. La evidencia de Swagger corresponde a las operaciones ejecutadas en SpotGo.

*Figura 153 (OpenAPI/Swagger: Occupancy Report Services)*  
![OpenAPI/Swagger: Occupancy Report Services](../assets/images/figures/153-s3-swagger-occupancy-reports.png)

*Figura 154 (OpenAPI/Swagger: Subscriptions and Billing Documents)*  
![OpenAPI/Swagger: Subscriptions and Billing Documents](../assets/images/figures/154-s3-swagger-subscriptions-billing.png)

*Figura 155 (OpenAPI/Swagger: Floor Plans)*  
![OpenAPI/Swagger: Floor Plans](../assets/images/figures/155-s3-swagger-floor-plans.png)

#### *4.2.3.8. Software Deployment Evidence for Sprint Review*

La Landing Page se mantuvo desplegada en GitHub Pages. Durante el Sprint 3 se actualizó el sitio existente con la versión rediseñada. El Backend se desplegó como Web Service en Render mediante Docker con Java 25 LTS y PostgreSQL en Neon. SpotGo Administration Web App se desplegó como Static Site en Render, la misma plataforma que aloja el Backend como Web Service. El panel se conecta a la API por HTTPS. Ambas aplicaciones están registradas en el proyecto `spotgo-app`. Firebase App Distribution muestra dos versiones asociadas al grupo SpotGo QA.

| Componente | Plataforma | Acceso para la revisión |
| --- | --- | --- |
| Landing Page | GitHub Pages | [Landing Page de SpotGo](https://yachiqo-upc.github.io/spotgo-landing/) |
| Backend | Render Web Service | [Swagger UI de SpotGo](https://spotgo-backend.onrender.com/swagger-ui/index.html) |
| Administration Web App | Render Static Site | [Panel de SpotGo para SuperAdmin](https://spotgo-admin-web-app.onrender.com/) |
| Driver Android App | Firebase App Distribution | SpotGo QA |
| Parking Admin Flutter App | Firebase App Distribution | SpotGo QA |

Para reproducir la revisión web, el evaluador abre la URL del Static Site e inicia sesión con el rol SuperAdmin.

Los cambios de cierre del Backend y de los clientes Driver Android y Parking Admin Flutter están integrados en `main`. La versión activa del Backend se comprueba en Render y las rutas de facturación B2B y operaciones de plazas se revisan en Swagger.

| Repositorio | Commit de cierre integrado en `main` |
| --- | --- |
| Backend | [`8a521c6`](https://github.com/yachiqo-upc/spotgo-backend/commit/8a521c654d24bf6e9cea37aa6d2c40fe9fc491e1) |
| Driver Android | [`3e80013`](https://github.com/yachiqo-upc/spotgo-android-app/commit/3e800133e8d8b6fec98f6ecce8f5387d6ce19d49) |
| Parking Admin Flutter | [`0fecd94`](https://github.com/yachiqo-upc/spotgo-flutter-app/commit/0fecd942a5fee0fd978a53094b2183ffa19a90d4) |

*Figura 156 (Sprint 3: Deployment Evidence Landing Page)*  
![Sprint 3: Deployment Evidence Landing Page](../assets/images/figures/156-s3-deployment-landing-page.png)

Las capturas de Render del 1 de diciembre de 2026 muestran como activos el Backend en el commit `5cd3f52` y Admin Web en `c88f569`.

*Figura 157 (Sprint 3: Deployment Evidence Backend)*  
![Sprint 3: Deployment Evidence Backend](../assets/images/figures/157-s3-deployment-backend.png)

*Figura 158 (Sprint 3: Deployment Evidence Administration Web App)*  
![Sprint 3: Deployment Evidence Administration Web App](../assets/images/figures/158-s3-deployment-administration-web.png)

**Distribución móvil mediante Firebase App Distribution**

| Dato de la versión | SpotGo Driver Android App | SpotGo Parking Admin Flutter App |
| --- | --- | --- |
| Versión en el repositorio (`main`) | `1.0.5+6` | `1.0.3+4` |
| Proyecto de Firebase | `spotgo-app` | `spotgo-app` |
| Paquete Android del APK | `com.yachiqo.spotgo` | `com.yachiqo.spotgo_flutter` |
| Versión distribuida (`versionName`) | `1.0.5` | `1.0.3` |
| Número de compilación (`versionCode`) | `6` | `4` |
| Fecha y hora registradas en Firebase (Perú, UTC−5) | 1 de diciembre de 2026, 12:27:34 p. m. | 1 de diciembre de 2026, 12:32:35 p. m. |
| Grupo de evaluadores | SpotGo QA | SpotGo QA |
| Notas de la versión | Mapas centrados en los estacionamientos, selección de plaza en el plano publicado, horarios de reserva por plaza, reportes en pantalla propia, historial de comprobantes y selector de idioma renovado. | Reportes por zona y periodo, reintento al recuperar la conexión y mejoras en planos, personal y facturación B2B. |
| Enlace de la versión para evaluadores |  |  |
| Estado de distribución | Publicada en App Distribution | Publicada en App Distribution |
| Invitaciones enviadas | 2 | 2 |
| Invitaciones aceptadas / descargas al momento de la captura | 0 / 0 | 0 / 0 |
| Verificación de instalación y acceso | APK 1.0.5 probado en un teléfono físico contra Render. Se verificó el plano y la carga de horarios de reserva. |  |

1. Generar un APK firmado por aplicación y comprobar que el paquete coincida con el registrado en Firebase.
2. En Firebase Console, abrir **App Distribution → Releases**, seleccionar la aplicación correspondiente y cargar su APK. Agregar los evaluadores o su grupo y las notas de la versión. Pulsar **Distribute** y copiar el enlace de la versión para evaluadores.
3. Abrir la invitación en un equipo Android con una cuenta autorizada e instalar la compilación. En Driver, comprobar el inicio de sesión, el plano del piso, la selección de plaza y la carga de sus horarios. En Parking Admin, comprobar el inicio de sesión y la carga del panel del estacionamiento. Registrar el resultado junto con la versión instalada.

[Guía oficial de distribución de APK desde Firebase Console](https://firebase.google.com/docs/app-distribution/android/distribute-console)

*Figura 159 (Sprint 3: aplicaciones Driver y Parking Admin registradas en Firebase)*  
![Sprint 3: aplicaciones Driver y Parking Admin registradas en Firebase](../assets/images/figures/159-s3-firebase-apps.png)

*Figura 160 (Sprint 3: grupo SpotGo QA en Firebase App Distribution)*  
![Sprint 3: grupo SpotGo QA en Firebase App Distribution](../assets/images/figures/160-s3-firebase-spotgo-qa.png)

*Figura 160A (Sprint 3: distribución de SpotGo Driver 1.0.5, compilación 6)*  
![Sprint 3: distribución de SpotGo Driver 1.0.5, compilación 6](../assets/images/figures/160a-s3-firebase-driver-release.png)

*Figura 160B (Sprint 3: distribución de SpotGo Parking Admin 1.0.3, compilación 4)*  
![Sprint 3: distribución de SpotGo Parking Admin 1.0.3, compilación 4](../assets/images/figures/160b-s3-firebase-parking-admin-release.png)

#### *4.2.3.9. Team Collaboration Insights during Sprint*

La colaboración de cierre abarcó los cinco repositorios del producto. El trabajo se organizó alrededor del rediseño de la Landing Page, el desarrollo de las aplicaciones Flutter y web administrativa, las correcciones de Android y los ajustes generales en los repositorios. Las capturas de GitHub Insights muestran la actividad de los repositorios durante el periodo de cierre.

*Figura 161 (Sprint 3: Insights SpotGo Landing Page)*  
![Sprint 3: Insights SpotGo Landing Page](../assets/images/figures/161-s3-insights-landing-page.png)

*Figura 162 (Sprint 3: Insights SpotGo Backend)*  
![Sprint 3: Insights SpotGo Backend](../assets/images/figures/162-s3-insights-backend.png)

*Figura 163 (Sprint 3: Insights SpotGo Driver Android App)*  
![Sprint 3: Insights SpotGo Driver Android App](../assets/images/figures/163-s3-insights-driver-android.png)

*Figura 164 (Sprint 3: Insights SpotGo Parking Admin Flutter App)*  
![Sprint 3: Insights SpotGo Parking Admin Flutter App](../assets/images/figures/164-s3-insights-parking-admin-flutter.png)

*Figura 165 (Sprint 3: Insights SpotGo Administration Web App)*  
![Sprint 3: Insights SpotGo Administration Web App](../assets/images/figures/165-s3-insights-administration-web.png)
