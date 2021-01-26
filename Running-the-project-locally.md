## Local deployment

Local deployment of the entire system via Docker Compose is available. It will run PatientWebApp on port 8181, IntegrationAdapters on port 8282, GraphicalEditorServer on port 5001, and an ISA project for showcasing the IntegrationAdapters functionalities on port 8383.
- <i>Prerequisites:</i>  PowerShell, Docker, Docker Compose, .NET Core CLI
- <i>Usage</i>:
  - Directly with Compose. The Compose files are located in the <i>compose/local-deployment</i> folder. The HealthcareSystem solution needs to be built and published in order for the Docker images to build correctly.
  - Via PowerShell scripts added for convenience. The launch script is <i>healthcaresystem-up.ps1</i>, and the shutdown script is <i>healthcaresystem-down.ps1</i>.

## PatientWebApp

<i>Necessary components:</i> PatientWebApp, PatientService, UserService, NotificationService, FeedbackAndSurveyService, ScheduleService, database (MySQL for Development environment, Postgres for Test environment)
  
Currently provided quick launch methods (both will run the PatientWebApp on port 8585):
- <b>PowerShell scripts</b><br>
  Scripts for launch (<i>pwa-up.ps1</i>) and shutdown (<i>pwa-down.ps1</i>) are in the repository root.
  - <i>Prerequisites:</i>  PowerShell, Docker, Docker Compose, .NET Core CLI, free port 8181 (or edit Compose file locally to change port)
  - <i>Usage</i>:  <br><code>.\pwa-up [-noDbBuild] [-noServiceBuild] [-dev]</code> for launch
  <br>Use the <code>-noDbBuild</code> flag if the Docker image for the initialized database has already been built and there have been no changes to the data model or data seeding. It's recommended to use this whenever possible since building the database image slows down the launch. 
  <br>Use the <code>-noServiceBuild</code> flag if the service Docker images have already been built and there have been no changes.
  <br>Use the <code>-dev</code> flag to launch the Development environment, otherwise the Test environment will be used. Using the Test environment is recommended, since the only difference is in the database they use and the Postgres container launches significantly faster.
  <br><code>.\pwa-down [-rmi]</code> for shutdown
  <br>Use the <code>-rmi</code> flag to remove the service Docker images during shutdown.
  <br>The script will remove both the Test and Development environment. There is no need to use the pwa-down script if the app is going to be launched again immediately afterwards (for example during development), since the pwa-up script will clean up the existing containers before restarting.
- <b>Docker Compose file</b>
  <br>If the PowerShell scripts are inconvenient, use the Compose files located in the <i>compose/pwa</i> folder directly.
  - <i>Prerequisites:</i> Docker, Docker Compose, free port 8181 (or edit Compose file locally to change port)
  - <i>Usage</i>: See the PowerShell scripts for an example of usage. In order for the Compose files to work correctly, the solution needs to be published with the Release configuration, and the database Docker image needs to be pre built as:
<br>(<i>HealthcareSystem/Backend/Dockerfile.postgre</i>) with the name <i>seeded-postgre</i> for the Test environment
<br>(<i>HealthcareSystem/Backend/Dockerfile.mysql</i>) with the name <i>seeded-mysql</i> for the Development environment.

## GraphicalEditor
Currently provided quick launch methods for GraphicalEditorServer (both will run the GraphicalEditorServer on port 5001):
- <b>PowerShell scripts</b><br>
  Scripts for launch (<i>ges-up.ps1</i>) and shutdown (<i>ges-down.ps1</i>) are in the repository root.
  - <i>Prerequisites:</i>  PowerShell, Docker, Docker Compose, .NET Core CLI, free port 5001 (or edit Compose file locally to change port)
  - <i>Usage</i>:  <br><code>.\ges-up [-noDbBuild] [-noServiceBuild] [-dev]</code> for launch
  <br>Use the <code>-noDbBuild</code> flag if the Docker image for the initialized database has already been built and there have been no changes to the data model or data seeding. It's recommended to use this whenever possible since building the database image slows down the launch. 
  <br>Use the <code>-noServiceBuild</code> flag if the service Docker images have already been built and there have been no changes.
  <br>Use the <code>-dev</code> flag to launch the Development environment, otherwise the Test environment will be used. Using the Test environment is recommended, since the only difference is in the database they use and the Postgres container launches significantly faster.
  <br><code>.\ges-down [-rmi]</code> for shutdown
  <br>Use the <code>-rmi</code> flag to remove the service Docker images during shutdown.
  <br>The script will remove both the Test and Development environment. There is no need to use the ges-down script if the server is going to be launched again immediately afterwards (for example during development), since the ges-up script will clean up the existing containers before restarting.
- <b>Docker Compose file</b>
  <br>If the PowerShell scripts are inconvenient, use the Compose files located in the <i>compose/ges</i> folder directly.
  - <i>Prerequisites:</i> Docker, Docker Compose, free port 5001 (or edit Compose file locally to change port)
  - <i>Usage</i>: See the PowerShell scripts for an example of usage. In order for the Compose files to work correctly, the solution needs to be published with the Release configuration, and the database Docker image needs to be pre built as:
<br>(<i>HealthcareSystem/Backend/Dockerfile.postgre</i>) with the name <i>seeded-postgre</i> for the Test environment
<br>(<i>HealthcareSystem/Backend/Dockerfile.mysql</i>) with the name <i>seeded-mysql</i> for the Development environment.
## IntegrationAdapters