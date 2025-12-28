# PROYECTO WASIGO – ARQUITECTURA DEVOPS (AKS)
## Contexto, Objetivo, Límites y Herramientas Utilizadas  
**Versión Consolidada: V0.1.3**

---

## Contexto General del Proyecto

El proyecto **WasiGo** se desarrolla en un **entorno académico bajo el programa Azure for Students**, el cual provee un **crédito limitado (100 USD)** para el diseño, implementación y demostración de soluciones cloud-native.

Si bien el crédito puede ser administrado de forma eficiente para evitar su agotamiento prematuro, **el proyecto se encuentra explícitamente restringido a planes, SKUs y servicios compatibles con el plan estudiantil**, excluyendo soluciones empresariales o de alto costo que no aplican a este modelo.

Este contexto define **decisiones técnicas no negociables**, orientadas a:

- Optimización estricta de costos  
- Uso responsable de recursos cloud  
- Reproducibilidad completa desde cero  
- Evitar dependencias PaaS costosas o irreversibles  

---

## Objetivo del Proyecto

Levantar una **infraestructura cloud-native soberana, segura y optimizada en costos sobre Azure**, utilizando **Kubernetes como plano de control principal** y un **enfoque GitOps**, con el objetivo de demostrar una arquitectura **production-ready a nivel académico**, trazable y alineada a buenas prácticas DevOps para la aplicación **WasiGo**.

El diseño busca:

- Mantener **un único clúster Kubernetes**
- Operar bajo un modelo **single-node optimizado en costos**
- Garantizar **replicabilidad total** mediante Infraestructura como Código
- Ajustarse estrictamente a los **límites del plan Azure for Students**

---

## Límites y Restricciones del Entorno Académico

El proyecto reconoce y asume las siguientes limitaciones explícitas:

- Crédito total disponible limitado (Azure for Students).
- Imposibilidad de contratar planes empresariales o SKUs avanzados.
- Uso obligatorio de servicios compatibles con el plan estudiantil.
- Restricción a clústeres Kubernetes de bajo costo (single-node).
- Alta disponibilidad física no implementada por restricción académica.
- Enfoque en arquitectura y operación, no en carga real de producción.

Estas limitaciones **no son vistas como desventajas**, sino como **criterios de diseño conscientes** que refuerzan la disciplina DevOps, la optimización de recursos y la claridad arquitectónica.

---

## Criterios de Selección de Recursos Azure

Las decisiones de infraestructura se rigen por los siguientes principios:

- **Costo mínimo viable** sin sacrificar buenas prácticas.
- **Compatibilidad total con Azure for Students**.
- **Capacidad suficiente para pruebas funcionales y demostración técnica**.
- **Facilidad de destrucción y recreación completa** mediante Terraform.

Ejemplos de decisiones justificadas:

- Uso de **Azure Container Registry – SKU Basic**.
- Uso de **VMs tipo B-series** para AKS.
- Uso de **discos Standard SSD LRS**.
- Exclusión de servicios PaaS premium (Azure SQL, Cosmos DB, etc.).

---

## Infraestructura Cloud (Definida con Terraform)

La infraestructura cloud se define y gestiona exclusivamente mediante **Terraform**, actuando como **fuente única de verdad** para Azure.

Los recursos contemplados incluyen:

- **Azure Resource Group**  
  Contenedor lógico de todos los recursos del proyecto, etiquetado para trazabilidad académica.

- **Azure Kubernetes Service (AKS)**  
  Clúster Kubernetes administrado con:
  - Un único nodo de bajo costo.
  - Tamaño de máquina compatible con el plan estudiantil.
  - Disco del sistema optimizado para costos.
  - Identidad administrada para integración segura con otros servicios.

- **Azure Container Registry (ACR – Basic)**  
  Registro privado de imágenes Docker con:
  - SKU Basic compatible con créditos estudiantiles.
  - Autenticación basada en identidad (sin credenciales administrativas).

- **IP Pública Estática (Azure)**  
  Utilizada como punto de entrada estable para el Ingress Controller.

- **Asignaciones RBAC mínimas necesarias**  
  Permiten al clúster consumir imágenes del ACR sin exponer privilegios innecesarios.

Esta infraestructura está diseñada para ser **destruida y recreada completamente** sin pérdida de información arquitectónica.

---

## Enfoque de Replicabilidad

Dado que el proyecto está diseñado como **ejercicio académico y de portafolio**, se asume que:

- La infraestructura existente puede ser eliminada sin impacto.
- Terraform permite recrear el entorno de forma idéntica.
- El clúster se levanta únicamente cuando es necesario.
- Los costos se controlan mediante destrucción consciente de recursos.

La **replicación limpia desde Terraform** forma parte central del valor técnico del proyecto.

---

## Herramientas Utilizadas (Resumen)

Todas las herramientas seleccionadas cumplen con:

- Compatibilidad con el plan estudiantil.
- Bajo costo o uso gratuito.
- Alineación con prácticas DevOps modernas.

Incluyen:

- Terraform  
- Azure CLI  
- Azure Kubernetes Service (AKS)  
- Azure Container Registry (Basic)  
- Docker Desktop  
- Kubernetes  
- ArgoCD  
- PostgreSQL (single instance, self-managed en Kubernetes)  
- Persistent Volumes / PVC  
- MinIO  
- Redis  
- NGINX Ingress Controller  
- Cert-Manager  
- Sealed Secrets  
- Kubernetes Secrets y ConfigMaps  
- RBAC y Network Policies  
- Trivy (escaneo en CI)  
- Lens / K9s  
- DBeaver / pgAdmin  
- Ansible  

---

## Consideración Final

Este proyecto **no busca maximizar recursos**, sino **maximizar criterio técnico** dentro de un entorno limitado y realista.  
El respeto estricto al plan estudiantil forma parte del diseño, la evaluación académica y la ética profesional del proyecto.

---

**Proyecto académico y de portafolio – Equipo de Infraestructura WasiGo – 2024/2025**
