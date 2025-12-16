
# 📘 Configuration Variables Documentation

This document describes the system configuration variables, grouped by category.  
Each variable includes its **name**, **data type**, and **functional description**.

Example
```json
{
  "id": 1,
  "name_key": "PRIORITIZATION_MODEL_SEVERITY",
  "value": "True",
  "category": "MODEL_PRIORIZATION",
  "data_type": "BOOLEAN",
  "description": "Enable prioritization model based on severity",
  "status": true,
  "created": "2025-12-15T14:56:59.376342-05:00",
  "updated": "2025-12-15T16:55:36.343784-05:00"
}
```

All configuration variables follow the structure shown below:

## 📦 JSON Structure Example

## 🔧 MODEL_PRIORIZATION

### PRIORITIZATION_MODEL_SEVERITY
- **Tipo:** BOOLEAN  
- **Descripción:** Habilita el modelo de priorización basado en severidad.

### PRIORITIZATION_MODEL_PRIORITY
- **Tipo:** BOOLEAN  
- **Descripción:** Habilita el modelo de priorización basado en prioridad.

---

## 🤖 IA_RECOMMENDATION

### TAGS_IA_RECOMMENDATION
- **Tipo:** LIST  
- **Descripción:** Productos habilitados para el flujo de recomendaciones por IA.

### REPOSITORY_IA_RECOMMENDATION
- **Tipo:** LIST  
- **Descripción:** Repositorios permitidos para mostrar el flujo de recomendaciones de IA.

### PRODUCT_NAMES_IA_RECOMMENDATION
- **Tipo:** LIST  
- **Descripción:** Productos habilitados para el flujo de recomendaciones por IA.

### PRODUCT_EXCLUDE_IA_RECOMMENDATION
- **Tipo:** LIST  
- **Descripción:** Excluye los productos definidos. Esta regla se inhabilita si el producto se encuentra en `PRODUCT_NAMES_IA_RECOMMENDATION`.

### PRODUCT_TYPES_IA_RECOMMENDATION
- **Tipo:** LIST  
- **Descripción:** Tipos de producto permitidos para mostrar recomendaciones de IA.

### CVE_IA_RECOMMENDATION
- **Tipo:** STRING  
- **Descripción:** Expresión regular para validar CVEs permitidos en el flujo de IA.

### HOST_LOGIN_IA_RECOMMENDATION
- **Tipo:** STRING  
- **Descripción:** Host de login para obtener el token de Marvin.

### HOST_IA_RECOMMENDATION
- **Tipo:** STRING  
- **Descripción:** Host del endpoint de Marvin para generación de token.

### HOST_IA_RECOMMENDATION_CORE
- **Tipo:** STRING  
- **Descripción:** Host del endpoint core de Marvin para generar hilos de IA.

### IA_MESSAGE
- **Tipo:** STRING  
- **Descripción:** Mensaje enviado a la IA para analizar el finding.

### ia_agent_id
- **Tipo:** STRING  
- **Descripción:** Identificador del agente de IA (Marvin).

---

## 🚩 FEATURE_FLAG

### NEW_DASBOARD
- **Tipo:** BOOLEAN  
- **Descripción:** Habilita el nuevo dashboard.

### ENABLE_CORRELATED_FINDING
- **Tipo:** BOOLEAN  
- **Descripción:** Habilita o deshabilita el flujo automático de aceptación de findings correlacionados.

### ENABLE_CORRELATED_FINDING_REIMPORT_SCAN
- **Tipo:** BOOLEAN  
- **Descripción:** Habilita la aceptación automática de findings correlacionados en reimport scan.

### ENABLE_ASYNCHRONOUS_REPORT_GENERATION
- **Tipo:** BOOLEAN  
- **Descripción:** Habilita la generación asíncrona de reportes y el envío del link por correo.

### ENABLE_SECURITY_POSTURE
- **Tipo:** BOOLEAN  
- **Descripción:** Habilita el flujo de postura de seguridad.

### DISABLE_OLD_METRICS
- **Tipo:** BOOLEAN  
- **Descripción:** Deshabilita métricas antiguas de DefectDojo.

### USERS_PERMISSION_VIEW_FINDINGS
- **Tipo:** LIST  
- **Descripción:** Usuarios habilitados para ver todos los findings (`all` habilita a todos).

### ENABLE_VS_INTEGRATIONS
- **Tipo:** BOOLEAN  
- **Descripción:** Habilita la integración con VulSolver.

### ENABLE_RATE_LIMITER_VIEW
- **Tipo:** BOOLEAN  
- **Descripción:** Habilita el rate limit a nivel de vistas de Django.

### ENABLE_PERMISSIONS_API
- **Tipo:** BOOLEAN  
- **Descripción:** Habilita la respuesta de permisos a nivel de API.

### GROUPS_TO_RECLASSIFY_ORPHANS
- **Tipo:** LIST  
- **Descripción:** Grupos autorizados para usar el módulo de reclasificación de huérfanos.

### ENABLE_UPDATE_PRIORITY_EPSS_KEV_ON_IMPORT_SCAN
- **Tipo:** BOOLEAN  
- **Descripción:** Habilita la actualización automática de prioridad, EPSS y KEV durante el import scan.

---

## 📊 DISPLAY STATUS

Define cómo se presentan visualmente los estados finales de los findings.

**Formato del valor:**


