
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


# 📦 Configuration Variables (Extracted from JSON)

Below is the list of configuration variables with their **name**, **type**, **value**, **category**, and **description**.

---

## 🔧 MODEL_PRIORIZATION


## 📊 PRIORITIZATION_MODEL

### PRIORITIZATION_MODEL_SEVERITY
- **Type:** BOOLEAN  
- **Value:** True  
- **Description:** Enables prioritization model based on severity.  

#### **Example en JSON**
```json
{
    "name_key": "PRIORITIZATION_MODEL_SEVERITY",
    "data_type": "BOOLEAN",
    "value": true,
    "description": "Enables prioritization model based on severity."
}
```
---

## 📊 DISPLAY STATUS

### Active, Verified, Risk Pending
- **Type:** LIST  
- **Value:** Risk Pending, view_risk, Red  
- **Description:** Final status of findings.

### Under Review, Active, Risk Pending
- **Type:** LIST  
- **Value:** Under Review, view_review, Red  
- **Description:** Final status of findings.

### Inactive, Verified, Mitigated, Risk Pending
- **Type:** LIST  
- **Value:** Closed, view_transfer, Green  
- **Description:** Final status of findings.

*(...and so on for all display status entries...)*

---

## 🤖 IA_RECOMMENDATION

### TAGS_IA_RECOMMENDATION
- **Type:** LIST  
- **Value:** engine_iac, engine_secret, engine_container, engine_dependencies, fluidattacks, c2c, sonarqube, 7way, prisma, images, lambdas  
- **Description:** Products enabled for AI recommendation flow.

### REPOSITORY_IA_RECOMMENDATION
- **Type:** LIST  
- **Value:** Azure DevOps, GitHub  
- **Description:** Repositories allowed for AI recommendation flow.

### PRODUCT_NAMES_IA_RECOMMENDATION
- **Type:** LIST  
- **Value:** *(empty)*  
- **Description:** Products enabled for AI recommendation flow.

### PRODUCT_EXCLUDE_IA_RECOMMENDATION
- **Type:** LIST  
- **Value:** *(empty)*  
- **Description:** Excludes defined products. Disabled if product is in PRODUCT_NAMES_IA_RECOMMENDATION.

### PRODUCT_TYPES_IA_RECOMMENDATION
- **Type:** LIST  
- **Value:** CDE-INGENIERIA-DE-TI-DEVEXP  
- **Description:** Allowed product types for AI recommendation flow.

### CVE_IA_RECOMMENDATION
- **Type:** STRING  
- **Value:** .*  
- **Description:** Regex validation for allowed CVEs in AI flow.

### HOST_LOGIN_IA_RECOMMENDATION
- **Type:** STRING  
- **Value:** https://5124fb7b-9e1e-4c66-81d3-b1975ffc2cce.mock.pstmn.io  
- **Description:** Login host to obtain Marvin token.

### HOST_IA_RECOMMENDATION
- **Type:** STRING  
- **Value:** https://5124fb7b-9e1e-4c66-81d3-b1975ffc2cce.mock.pstmn.io  
- **Description:** Marvin endpoint host for token generation.

### HOST_IA_RECOMMENDATION_CORE
- **Type:** STRING  
- **Value:** https://5124fb7b-9e1e-4c66-81d3-b1975ffc2cce.mock.pstmn.io  
- **Description:** Marvin core endpoint host for AI thread generation.

### IA_MESSAGE
- **Type:** STRING  
- **Value:** Analiza el finding  
- **Description:** Message sent to AI for finding analysis.

### ia_agent_id
- **Type:** STRING  
- **Value:** marvin_ia_recommendation_agent  
- **Description:** AI agent identifier (Marvin).

---

## 🚩 FEATURE_FLAG

### NEW_DASHBOARD
- **Type:** BOOLEAN  
- **Value:** True  
- **Description:** Enables the new dashboard.

### ENABLE_CORRELATED_FINDING
- **Type:** BOOLEAN  
- **Value:** False  
- **Description:** Enables/disables automatic acceptance of correlated findings.

### ENABLE_CORRELATED_FINDING_REIMPORT_SCAN
- **Type:** BOOLEAN  
- **Value:** False  
- **Description:** Enables automatic acceptance of correlated findings during reimport scan.

### ENABLE_ASYNCHRONOUS_REPORT_GENERATION
- **Type:** BOOLEAN  
- **Value:** True  
- **Description:** Enables asynchronous report generation and email link delivery.

### ENABLE_SECURITY_POSTURE
- **Type:** BOOLEAN  
- **Value:** True  
- **Description:** Enables security posture flow.

### DISABLE_OLD_METRICS
- **Type:** BOOLEAN  
- **Value:** True  
- **Description:** Disables old DefectDojo metrics.

### USERS_PERMISSION_VIEW_FINDINGS
- **Type:** LIST  
- **Value:** all  
- **Description:** Users allowed to view all findings (`all` enables everyone).

### ENABLE_VS_INTEGRATIONS
- **Type:** BOOLEAN  
- **Value:** True  
- **Description:** Enables VulSolver integration.

### ENABLE_RATE_LIMITER_VIEW
- **Type:** BOOLEAN  
- **Value:** True  
- **Description:** Enables rate limiting at Django view level.

### ENABLE_PERMISSIONS_API
- **Type:** BOOLEAN  
- **Value:** True  
- **Description:** Enables permission response at API level.

### GROUPS_TO_RECLASSIFY_ORPHANS
- **Type:** LIST  
- **Value:** Reclassify_Orphans  
- **Description:** Groups authorized for orphan reclassification module.

### ENABLE_UPDATE_PRIORITY_EPSS_KEV_ON_IMPORT_SCAN
- **Type:** BOOLEAN  
- **Value:** True  
- **Description:** Enables automatic update of priority, EPSS, and KEV during import scan.

---

## 📊 SECURITY_POSTURE

### SECURITY_POSTURE_STATUS
- **Type:** DICT  
- **Value:** {'APETITO': 3.88, 'TOLERANCIA': 7.42, 'EXCEDIDO': 7.43}  
- **Description:** Values to determine engagement posture status.

### DEVSECOPS_ADOPTION_INCLUDE_TAGS
- **Type:** LIST  
- **Value:** engine_container, engine_secret, engine_dependencies, sonarqube, engine_iac, engine_dast, fluidattacks, fluid_hacker, 7waysecurity, fluid_event, devsecops_hacker, tenable, prisma, c2c  
- **Description:** Tags included in security posture report.

### DEVSECOPS_ADOPTION_EXCLUDE_TAGS
- **Type:** LIST  
- **Value:** transferred, duplicated  
- **Description:** Tags excluded from security posture report.

### HACKING_CONTINUOUS_TAGS
- **Type:** LIST  
- **Value:** hacking_continuo, fluid_event  
- **Description:** Tags for continuous hacking practice.

### HACKING_CONTINUOUS_DAYS_TOLERANCE
- **Type:** INT  
- **Value:** 30  
- **Description:** Days tolerance for continuous hacking engagement.

### HACKING_CONTINUOUS_EVENT_TAGS
- **Type:** LIST  
- **Value:** fluid_event  
- **Description:** Tags- **Description:** Tags for hacking event findings.

---

## 📊 RATE_LIMIT

### RATE_LIMIT_WEB_USERS
- **Type:** STRING  
- **Value:** `20000/minute`  
- **Description:** Rate limit para los usuarios que interactúan bajo la interfaz web con roles diferentes al **api-importer**.   
- **Status:** ✅ Activo  

### RATE_LIMIT_SUPERUSERS
- **Type:** STRING  
- **Value:** `20000/minute`  
- **Description:** Rate limit para los super usuarios (**admin**).  


### RATE_LIMIT_API_IMPORTERS
- **Type:** STRING  
- **Value:** `20000/minute`  
- **Description:** Rate limit para los usuarios con rol **api-importer**.   

### RATE_LIMIT_API_MAINTAINERS
- **Type:** STRING  
- **Value:** `20000/minute`  
- **Description:** Rate limit para los usuarios con rol **maintainer**. 


### Copiar JSON
<div style="border:1px solid #ccc; padding:10px; border-radius:5px;">
  <pre id="json-block" style="background:#f4f4f4; padding:10px; border-radius:5px;">
{
    "id": 200,
    "name_key": "RATE_LIMIT_WEB_USERS",
    "value": "20000/minute",
    "category": "RATE_LIMIT",
    "data_type": "STRING",
    "description": "Rate limit para los usuarios que interactuan bajo la interfaz web con roles diferenes al api-importer",
    "updated": "2025-07-09T09:40:02.751895-05:00",
    "created": "2025-07-08T09:54:37.692953-05:00",
    "status": true
}
  </pre>
  <button onclick="copyJSON()" style="margin-top:10px; padding:8px 12px; background:#0078D7; color:#fff; border:none; border-radius:4px; cursor:pointer;">
    📋 Copiar JSON
  </button>
</div>

<script<script>
function copyJSON() {
    const jsonText = document.getElementById('json-block').innerText;
    navigator.clipboard.writeText(jsonText).then(() => {
        alert('✅ JSON copiado al portapapeles');
    });
}



