# PROYECTO WASIGO – ARQUITECTURA DEVOPS (AKS)
## Documento de Herramientas y Componentes Utilizados  
**Versión Consolidada: V0.1.3**

Este documento define de manera formal y verificable el conjunto de herramientas, plataformas y componentes utilizados para el levantamiento, operación y demostración de la arquitectura DevOps del proyecto WasiGo, ajustada a las restricciones del entorno académico **Azure for Students**.

Su objetivo es asegurar coherencia arquitectónica, reproducibilidad completa, control de costos y alineación con buenas prácticas DevOps aplicables a un clúster Kubernetes de recursos limitados.

---

## 1. Gestión de Infraestructura en la Nube (IaC)

### Terraform
Herramienta principal de Infraestructura como Código (IaC).  
Utilizada para definir, versionar y reproducir de forma declarativa todos los recursos en Azure, incluyendo:

- Azure Resource Group  
- Azure Kubernetes Service (AKS)  
- Azure Container Registry (ACR – Basic)  
- IP pública estática  
- Discos administrados (Standard SSD)

Terraform actúa como **fuente única de verdad de la infraestructura cloud**.

### Azure CLI
Interfaz de línea de comandos utilizada para validaciones operativas, autenticación y tareas administrativas complementarias.

---

## 2. Plataforma de Orquestación

### Azure Kubernetes Service (AKS)
Clúster Kubernetes administrado utilizado como plano de control principal.  
Configurado como **clúster único single-node**, optimizado para costos y compatible con el plan Azure for Students.

### Kubernetes (Core)
Plataforma base de orquestación de contenedores.  
Responsable de la gestión de workloads, networking interno, almacenamiento persistente y control del estado deseado.

---

## 3. Gestión de Contenedores

### Docker Desktop
Utilizado para la construcción local de imágenes Docker multi-stage del backend WasiGo y validación previa a su publicación.

### Azure Container Registry (ACR – Basic)
Registro privado de imágenes Docker.  
Almacena las imágenes utilizadas por el clúster, consumidas mediante autenticación basada en identidad y RBAC mínimo.

---

## 4. GitOps y Gestión de Despliegues

### ArgoCD
Herramienta central de GitOps.  
Responsable de sincronizar el estado deseado definido en Git con el estado real del clúster Kubernetes.

### Git (Repositorio)
Sistema de control de versiones que actúa como **fuente única de verdad** para aplicaciones, servicios y configuraciones declarativas.  
Garantiza trazabilidad, auditoría y reproducibilidad.

---

## 5. Servicios de Datos y Persistencia (Self-Managed)

### PostgreSQL
Sistema de base de datos relacional desplegado como **single instance** dentro del clúster Kubernetes.  
Gestionado como workload estándar mediante GitOps (ArgoCD), sin operadores de alta disponibilidad.

### Persistent Volumes & Persistent Volume Claims (PVC)
Mecanismo de almacenamiento persistente utilizado por PostgreSQL y MinIO, respaldado por discos administrados de Azure (Standard SSD).

### MinIO (S3 Compatible)
Servicio de almacenamiento de objetos auto-gestionado dentro del clúster.  
Utilizado para almacenamiento de recursos de la aplicación y pruebas funcionales de object storage.

### Redis
Servicio de caché y gestión de sesiones.  
Implementado para mejorar rendimiento y desacoplar cargas transitorias del backend.

---

## 6. Red, Exposición y Seguridad de Tráfico

### NGINX Ingress Controller
Controlador de ingreso encargado de la exposición HTTP/HTTPS de los servicios internos del clúster.

### Cert-Manager
Automatiza la emisión y renovación de certificados TLS para la exposición segura de servicios.

### IP Pública Estática (Azure)
Punto de entrada estable asociado al Ingress Controller, garantizando accesibilidad consistente durante demostraciones académicas.

---

## 7. Gestión de Secretos y Configuración

### Kubernetes Secrets
Almacenamiento nativo de credenciales y datos sensibles dentro del clúster.

### Sealed Secrets
Permite versionar secretos cifrados en repositorios Git sin exponer información sensible, manteniendo compatibilidad con GitOps.

### ConfigMaps
Gestión de configuración no sensible para aplicaciones y servicios.

---

## 8. Seguridad, Control de Accesos y Aislamiento

### RBAC (Role-Based Access Control)
Control de permisos dentro del clúster bajo el principio de menor privilegio.

### Service Accounts
Identidades de servicio utilizadas por aplicaciones y componentes internos.

### Network Policies
Aislamiento del tráfico entre Pods y namespaces mediante reglas explícitas.

---

## 9. Observabilidad y Registro de Logs

### Logs de Aplicación
Las aplicaciones exponen logs a `stdout` y `stderr`, accesibles mediante herramientas nativas de Kubernetes (`kubectl logs`).

La observabilidad avanzada no se despliega dentro del clúster para preservar estabilidad y consumo de recursos en un entorno single-node académico.

---

## 10. Seguridad Operacional y Análisis

### Trivy (CI/CD)
Escaneo de vulnerabilidades ejecutado en el pipeline de integración continua sobre imágenes Docker antes de su publicación en ACR.

---

## 11. Operación y Automatización Complementaria

### Ansible
Utilizado para automatización puntual de tareas operativas y validaciones externas al clúster.

### Lens / K9s
Herramientas locales para inspección operativa del estado del clúster Kubernetes.

### DBeaver / pgAdmin
Herramientas de gestión y validación de bases de datos PostgreSQL.

---

## 12. Consideraciones de Costos y Uso Académico

- Uso de un único clúster Kubernetes single-node.  
- Selección de SKUs compatibles con Azure for Students.  
- Eliminación de dependencias PaaS externas de alto costo.  
- Enfoque en operación funcional y demostración arquitectónica, no en carga real de producción.  
- Infraestructura completamente reproducible mediante Terraform y GitOps.

---

**Proyecto académico y de portafolio – Equipo de Infraestructura WasiGo – 2024/2025**
