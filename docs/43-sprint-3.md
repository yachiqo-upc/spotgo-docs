### 4.2.3. Sprint 3

El Sprint 3 documenta el desarrollo y la integración de SpotGo para el Trabajo Final (TB2). Se consolidaron SpotGo Driver Android App, SpotGo Parking Admin Flutter App y el Backend, y se incorporó SpotGo Administration Web App para SuperAdmin. Como parte de la mejora continua, se rediseñó la Landing Page durante el Sprint 3. La entrega integró los flujos de conductor, operación del estacionamiento y administración de clientes B2B. La distribución de las dos aplicaciones móviles a los evaluadores se realizará mediante Firebase App Distribution. El Product Backlog asignó 12 elementos al sprint, con un total de 42 Story Points.

#### *4.2.3.1. Sprint Planning 3*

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
    <td></td>
  </tr>
  <tr>
    <td><strong>Time</strong></td>
    <td></td>
  </tr>
  <tr>
    <td><strong>Location</strong></td>
    <td></td>
  </tr>
  <tr>
    <td><strong>Prepared By</strong></td>
    <td>Equipo Yachiqo</td>
  </tr>
  <tr>
    <td><strong>Attendees (to planning meeting)</strong></td>
    <td></td>
  </tr>
  <tr>
    <td><strong>Sprint 2 Review Summary</strong></td>
    <td>Se presentó la Landing Page desplegada, los flujos de Driver conectados al Backend y el avance del 40% de Parking Admin Flutter. La revisión incluyó sesiones de invitados, ocupación por zona, alertas y servicios REST documentados con Swagger.</td>
  </tr>
  <tr>
    <td><strong>Sprint 2 Retrospective Summary</strong></td>
    <td>El trabajo de cierre se concentró en completar los flujos operativos de Flutter, incorporar el panel SuperAdmin y coordinar la integración, las pruebas y la distribución de los clientes.</td>
  </tr>
  <tr>
    <th colspan="2" align="left">Sprint Goal &amp; User Stories</th>
  </tr>
  <tr>
    <td><strong>Sprint 3 Goal</strong></td>
    <td>Completar al 100% el alcance previsto para la entrega final, incluido el panel web SuperAdmin, y distribuir las dos aplicaciones móviles mediante Firebase App Distribution. El sprint abarcó US07, US08, US10, US20, US21, US22, US23, US24, US25, US26, TS02 y TS04.</td>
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

![Figura 138](../assets/images/sprint-3/fig-138-trello-sprint-backlog-3.png)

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
| Ruiz Mideyros, Adrian | Correcciones generales en los cinco repositorios del producto y distribución de Driver Android y Parking Admin Flutter mediante Firebase App Distribution. La distribución está pendiente. |

#### *4.2.3.4. Development Evidence for Sprint Review*

| Repository | Branch | Commit Id | Commit Message | Committed on (Date) |
| --- | --- | --- | --- | --- |
| [SpotGo Landing Page](https://github.com/yachiqo-upc/spotgo-landing) | `main` | [`66ea98b`](https://github.com/yachiqo-upc/spotgo-landing/commit/66ea98b234cc68d73614c8c11ff927700d747ad8) | `feat: update SpotGo landing page` | 2026-11-24 |
| [SpotGo Driver Android App](https://github.com/yachiqo-upc/spotgo-android-app) | `main` | [`b9518a9`](https://github.com/yachiqo-upc/spotgo-android-app/commit/b9518a97822644ed6a76976b696e648199bd019c) | `feat: add terms and conditions to registration` | 2026-11-27 |

#### *4.2.3.5. Testing Suite Evidence for Sprint Review*

La matriz de revisión de cierre cubre las reglas del Backend, los flujos de cada cliente y la integración por rol.

| Componente | Escenario de revisión | Resultado esperado |
| --- | --- | --- |
| Backend | Acceso a recursos de distintos estacionamientos, generación de reportes y operaciones de Billing. | La API restringe el acceso por rol y estacionamiento, valida los filtros y conserva la asociación entre el pago y su documento. |
| Driver Android | Explorar zonas, abrir una ruta, consultar suscripciones y comprobantes, cambiar de idioma y recuperar la conexión. | El mapa y la ruta corresponden a la zona elegida. Los textos cambian según la configuración y los datos de consulta se actualizan al reconectar. |
| Parking Admin Flutter | Consultar el panel, revisar alertas y generar un reporte por zona y periodo. | Los indicadores y el reporte corresponden al estacionamiento asignado y a los filtros elegidos. |
| Administration Web App | Acceder como SuperAdmin, registrar una empresa y habilitar la cuenta Parking Admin. | El estado de la cuenta registrada se actualiza en el panel y el acceso queda sujeto al rol autorizado. |
| Landing Page | Cambiar de idioma, reproducir el video y revisar la vista móvil. | Se conserva el idioma seleccionado durante la navegación y el reproductor se mantiene utilizable en ambas vistas. |

*Figura 139 (Backend Test Evidence)*

![Figura 139](../assets/images/sprint-3/fig-139-backend-test-evidence.png)

*Figura 140 (SpotGo Driver Android App Test Evidence)*

![Figura 140](../assets/images/sprint-3/fig-140-driver-android-test-evidence.png)

*Figura 141 (SpotGo Parking Admin Flutter App Test Evidence)*

![Figura 141](../assets/images/sprint-3/fig-141-parking-admin-flutter-test-evidence.png)

*Figura 142 (SpotGo Administration Web App Test Evidence)*

![Figura 142](../assets/images/sprint-3/fig-142-administration-web-test-evidence.png)

*Figura 143 (Landing Page Validation: Mobile View in English with Video Playback)*

![Figura 143](../assets/images/sprint-3/fig-143-landing-page-validation-evidence.png)

#### *4.2.3.6. Execution Evidence for Sprint Review*

**SpotGo Driver Android App**

El conductor consultó las zonas cercanas en el mapa integrado con MapLibre y OpenStreetMap, revisó la ficha de una zona y abrió la ruta en Google Maps. Desde su cuenta consultó los planes de suscripción y el comprobante de una operación. La aplicación incorporó textos en inglés y español latinoamericano, etiquetas accesibles y actualización de datos de consulta al recuperar la conexión.

*Figura 144 (SpotGo Driver Android App: Nearby Zones and Navigation)*

![Figura 144](../assets/images/sprint-3/fig-144-driver-nearby-zones-navigation.png)

*Figura 145 (SpotGo Driver Android App: Subscriptions and Receipts)*

![Figura 145](../assets/images/sprint-3/fig-145-driver-subscriptions-receipts.png)

*Figura 146 (SpotGo Driver Android App: Language and Accessibility)*

![Figura 146](../assets/images/sprint-3/fig-146-driver-language-accessibility.png)

*Figura 147 (SpotGo Driver Android App: Local Data Synchronization)*

![Figura 147](../assets/images/sprint-3/fig-147-driver-local-data-sync.png)

Durante el Sprint 3 también se integró la consulta de los términos y condiciones desde el registro de Driver Android. La captura muestra el documento abierto dentro de la aplicación.

*Figura 147A (SpotGo Driver Android App: Terms and Conditions from Sign Up)*

<img src="../assets/images/sprint-3/fig-147a-driver-sign-up-terms.png" alt="Figura 147A" width="450" style="width: 450px; max-width: 100%; height: auto;">

**SpotGo Parking Admin Flutter App**

El administrador consultó los indicadores de su estacionamiento y revisó la ocupación y las alertas por zona. Generó un reporte para el periodo seleccionado y consultó la facturación del cliente empresarial. El registro y el cierre de sesiones de invitados se mantuvieron dentro del flujo operativo del estacionamiento.

*Figura 148 (SpotGo Parking Admin Flutter App: Operational Dashboard)*

![Figura 148](../assets/images/sprint-3/fig-148-parking-admin-operational-dashboard.png)

*Figura 149 (SpotGo Parking Admin Flutter App: Occupancy Reports)*

![Figura 149](../assets/images/sprint-3/fig-149-parking-admin-occupancy-reports.png)

*Figura 150 (SpotGo Parking Admin Flutter App: B2B Billing)*

![Figura 150](../assets/images/sprint-3/fig-150-parking-admin-b2b-billing.png)

**SpotGo Administration Web App**

SuperAdmin registró un cliente empresarial y su cuenta Parking Admin desde el panel de administración. La habilitación de la cuenta completó el flujo de incorporación para que el administrador accediera al estacionamiento asignado.

*Figura 151 (SpotGo Administration Web App: B2B Onboarding and Account Activation)*

![Figura 151](../assets/images/sprint-3/fig-151-administration-web-b2b-onboarding.png)

**Landing Page**

Durante el Sprint 3 se rediseñó la Landing Page como parte de la mejora continua de SpotGo. En la versión rediseñada se integraron el video promocional y el selector para consultar el contenido en español o inglés.

*Figura 152 (SpotGo Landing Page: Promotional Video and Language Selector)*

![Figura 152](../assets/images/sprint-3/fig-152-landing-video-language-selector.png)

**Preview Demonstration Video Link:**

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

![Figura 153](../assets/images/sprint-3/fig-153-swagger-occupancy-reports.png)

*Figura 154 (OpenAPI/Swagger: Subscriptions and Billing Documents)*

![Figura 154](../assets/images/sprint-3/fig-154-swagger-subscriptions-billing.png)

*Figura 155 (OpenAPI/Swagger: B2B Onboarding)*

![Figura 155](../assets/images/sprint-3/fig-155-swagger-b2b-onboarding.png)

#### *4.2.3.8. Software Deployment Evidence for Sprint Review*

La Landing Page se mantuvo desplegada en GitHub Pages. Durante el Sprint 3 se actualizó el sitio existente con la versión rediseñada. El Backend se desplegó como Web Service en Render mediante Docker con Java 25 LTS y PostgreSQL en Neon. SpotGo Administration Web App se desplegó como Static Site en Render, la misma plataforma que aloja el Backend como Web Service. El panel se conecta a la API por HTTPS. La distribución de Driver Android y Parking Admin Flutter a los evaluadores está pendiente.

| Componente | Plataforma | Acceso para la revisión |
| --- | --- | --- |
| Landing Page | GitHub Pages | [Landing Page de SpotGo](https://yachiqo-upc.github.io/spotgo-landing/) |
| Backend | Render Web Service | [Swagger UI de SpotGo](https://spotgo-backend.onrender.com/swagger-ui/index.html) |
| Administration Web App | Render Static Site |  |
| Driver Android App | Firebase App Distribution | Pendiente de distribución |
| Parking Admin Flutter App | Firebase App Distribution | Pendiente de distribución |

Para reproducir la revisión web, el evaluador abre la URL del Static Site e inicia sesión con el rol SuperAdmin.

*Figura 156 (Sprint 3: Deployment Evidence Landing Page)*

![Figura 156](../assets/images/sprint-3/fig-156-deployment-landing-page.png)

*Figura 157 (Sprint 3: Deployment Evidence Backend)*

![Figura 157](../assets/images/sprint-3/fig-157-deployment-backend.png)

*Figura 158 (Sprint 3: Deployment Evidence Administration Web App)*

![Figura 158](../assets/images/sprint-3/fig-158-deployment-administration-web.png)

**Distribución móvil mediante Firebase App Distribution**

| Dato de la versión | SpotGo Driver Android App | SpotGo Parking Admin Flutter App |
| --- | --- | --- |
| Proyecto de Firebase |  |  |
| Paquete Android del APK | `com.yachiqo.spotgo` |  |
| Versión visible (`versionName`) |  |  |
| Número de compilación (`versionCode`) |  |  |
| Nombre del APK firmado |  |  |
| Fecha y hora de distribución (Perú) |  |  |
| Grupo de evaluadores |  |  |
| Notas de la versión |  |  |
| Enlace de la versión para evaluadores |  |  |
| Estado de distribución | Pendiente | Pendiente |
| Verificación de instalación y acceso | Por registrar dispositivo, versión de Android y resultado | Por registrar dispositivo, versión de Android y resultado |

1. Generar un APK firmado por aplicación y comprobar que el paquete coincida con el registrado en Firebase.
2. En Firebase Console, abrir **App Distribution → Releases**, seleccionar la aplicación correspondiente y cargar su APK. Agregar los evaluadores o su grupo y las notas de la versión. Pulsar **Distribute** y copiar el enlace de la versión para evaluadores.
3. Abrir la invitación en un equipo Android con una cuenta autorizada e instalar la compilación. En Driver, comprobar el inicio de sesión y la consulta de zonas. En Parking Admin, comprobar el inicio de sesión y la carga del panel del estacionamiento. Registrar el resultado junto con la versión instalada.

[Guía oficial de distribución de APK desde Firebase Console](https://firebase.google.com/docs/app-distribution/android/distribute-console)

*Figura 159 (Sprint 3: Firebase App Distribution Driver Android App)*

![Figura 159](../assets/images/sprint-3/fig-159-firebase-driver-android.png)

*Figura 160 (Sprint 3: Firebase App Distribution Parking Admin Flutter App)*

![Figura 160](../assets/images/sprint-3/fig-160-firebase-parking-admin-flutter.png)

#### *4.2.3.9. Team Collaboration Insights during Sprint*

La colaboración de cierre abarcó los cinco repositorios del producto. El trabajo se organizó alrededor del rediseño de la Landing Page, el desarrollo de las aplicaciones Flutter y web administrativa, las correcciones de Android y los ajustes generales en los repositorios. Las capturas de GitHub Insights usan el mismo periodo del Sprint 3 para que se pueda revisar la actividad de cada repositorio.

*Figura 161 (Sprint 3: Insights SpotGo Landing Page)*

![Figura 161](../assets/images/sprint-3/fig-161-insights-landing-page.png)

*Figura 162 (Sprint 3: Insights SpotGo Backend)*

![Figura 162](../assets/images/sprint-3/fig-162-insights-backend.png)

*Figura 163 (Sprint 3: Insights SpotGo Driver Android App)*

![Figura 163](../assets/images/sprint-3/fig-163-insights-driver-android.png)

*Figura 164 (Sprint 3: Insights SpotGo Parking Admin Flutter App)*

![Figura 164](../assets/images/sprint-3/fig-164-insights-parking-admin-flutter.png)

*Figura 165 (Sprint 3: Insights SpotGo Administration Web App)*

![Figura 165](../assets/images/sprint-3/fig-165-insights-administration-web.png)
