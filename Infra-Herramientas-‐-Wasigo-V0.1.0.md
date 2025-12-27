# PROYECTO WASIGO – ARQUITECTURA DEVOPS (AKS)
## Documento de Herramientas y Componentes Utilizados
**Versión Consolidada: V0.1.1 – V0.1.2**

Este documento define de manera formal y verificable el conjunto de herramientas, plataformas y componentes que serán utilizados para el levantamiento, operación y demostración de la arquitectura DevOps del proyecto WasiGo.  
Su objetivo es servir como referencia previa a la ejecución, asegurando coherencia arquitectónica, reproducibilidad y control de costos.

---

## 1. Gestión de Infraestructura en la Nube (IaC)

- [ ] **Terraform**  
  Herramienta principal de Infraestructura como Código (IaC).  
  Utilizada para definir, versionar y reproducir de forma declarativa todos los recursos en Azure (AKS, ACR, red, almacenamiento y RBAC).  
  Actúa como fuente de verdad de la infraestructura cloud.

- [ ] **Azure CLI**  
  Interfaz de línea de comandos para la interacción administrativa con Azure.  
  Utilizada como complemento operativo para validación y control del entorno.

---

## 2. Plataforma de Orquestación

- [ ] **Azure Kubernetes Service (AKS)**  
  Clúster Kubernetes administrado utilizado como plano de control principal de la arquitectura.  
  Diseñado bajo un modelo de clúster único con modos de operación diferenciados (Desarrollo y Producción Académica).

- [ ] **Kubernetes (Core)**  
  Plataforma base de orquestación de contenedores.  
  Responsable de la gestión de workloads, redes internas, almacenamiento persistente y control de estado deseado.

---

## 3. Gestión de Contenedores

- [ ] **Docker Desktop**  
  Utilizado para la construcción local de imágenes Docker multi-stage del backend.  
  Permite validación previa a la publicación en el registro de contenedores.

- [ ] **Azure Container Registry (ACR)**  
  Registro privado de imágenes Docker.  
  Almacena las imágenes del backend y servicios auxiliares utilizados por el clúster.

---

## 4. GitOps y Gestión de Despliegues

- [ ] **ArgoCD**  
  Herramienta central de GitOps.  
  Responsable de sincronizar el estado deseado definido en Git con el estado real del clúster Kubernetes.  
  El repositorio Git actúa como fuente única de verdad para aplicaciones y servicios gestionados.

- [ ] **Git (Repositorio)**  
  Sistema de control de versiones que almacena manifiestos, definiciones de despliegue y configuraciones declarativas.  
  Garantiza trazabilidad, auditoría y reproducibilidad.

---

## 5. Servicios de Datos y Persistencia (Self-Managed)

- [ ] **PostgreSQL (CloudNativePG)**  
  Sistema de base de datos relacional gestionado mediante operador Kubernetes.  
  Proporciona persistencia duradera, separación de roles (aplicación y migraciones) y diseño replicable.

- [ ] **Persistent Volumes & Persistent Volume Claims (PVC)**  
  Mecanismo de almacenamiento persistente dentro de Kubernetes.  
  Utilizado para PostgreSQL y MinIO con discos administrados de Azure.

- [ ] **MinIO (S3 Compatible)**  
  Servicio de almacenamiento de objetos auto-gestionado dentro del clúster.  
  Utilizado para recursos de la aplicación y pruebas de almacenamiento distribuido.

- [ ] **Redis**  
  Servicio de caché y gestión de sesiones.  
  Implementado para mejorar el rendimiento y desacoplar cargas transitorias.

---

## 6. Red, Exposición y Seguridad de Tráfico

- [ ] **NGINX Ingress Controller**  
  Controlador de ingreso encargado de la exposición HTTP/HTTPS de los servicios.  
  Gestiona el enrutamiento del tráfico entrante hacia los servicios internos.

- [ ] **Cert-Manager**  
  Automatiza la emisión y renovación de certificados TLS.  
  Permite la exposición segura de servicios mediante HTTPS.

- [ ] **IP Pública Estática (Azure)**  
  Punto de entrada estable para el Ingress Controller.  
  Garantiza accesibilidad consistente durante demostraciones académicas.

---

## 7. Gestión de Secretos y Configuración

- [ ] **Kubernetes Secrets**  
  Almacenamiento nativo de credenciales y datos sensibles dentro del clúster.

- [ ] **Sealed Secrets**  
  Extensión de seguridad que permite versionar secretos cifrados en repositorios Git públicos o privados.  
  Garantiza confidencialidad sin sacrificar GitOps.

- [ ] **ConfigMaps**  
  Gestión de configuración no sensible para aplicaciones y servicios.

---

## 8. Seguridad, Control de Accesos y Aislamiento

- [ ] **RBAC (Role-Based Access Control)**  
  Control de permisos dentro del clúster Kubernetes.  
  Implementado bajo el principio de menor privilegio.

- [ ] **Service Accounts**  
  Identidades de servicio utilizadas por aplicaciones y operadores.

- [ ] **Network Policies**  
  Aislamiento de tráfico entre Pods y namespaces.  
  Modelo de seguridad deny-all con reglas explícitas.

---

## 9. Observabilidad y Trazabilidad

- [ ] **Grafana Agent (Flow Mode)**  
  Recolección unificada de métricas, logs y trazas.  
  Facilita la observabilidad integral del sistema.

- [ ] **OpenTelemetry**  
  Instrumentación del backend para trazabilidad distribuida end-to-end.

- [ ] **Grafana**  
  Visualización de métricas, logs y trazas.  
  Utilizado para monitoreo operativo y demostración.

---

## 10. Seguridad Operacional y Análisis

- [ ] **Trivy Operator**  
  Escaneo continuo de vulnerabilidades en imágenes y workloads Kubernetes.

- [ ] **Falco (Roadmap)**  
  Detección de comportamientos anómalos en tiempo de ejecución.  
  Considerado como mejora futura.

---

## 11. Operación y Automatización Complementaria

- [ ] **Ansible**  
  Automatización post-provisión y tareas operativas day-2.  
  Utilizado para validaciones, mantenimiento y flujos auxiliares.

- [ ] **Lens / K9s**  
  Herramientas de observabilidad operativa local para inspección del estado del clúster en tiempo real.

- [ ] **DBeaver / pgAdmin**  
  Herramientas de gestión y validación de bases de datos PostgreSQL.

---

## 12. Consideraciones de Costos y Uso Académico

- [ ] Uso de un único clúster Kubernetes.
- [ ] Optimización de recursos mediante nodos de bajo costo.
- [ ] Eliminación de dependencias PaaS externas.
- [ ] Enfoque en diseño productivo sin carga real.
- [ ] Arquitectura reproducible para defensa académica y portafolio.

---

**Proyecto académico y de portafolio – Equipo de Infraestructura WasiGo – 2024/2025**

