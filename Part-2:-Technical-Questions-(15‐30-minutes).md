

### **1. System Integration**

To integrate data from both cloud-based SaaS systems (like Dynamics 365) and on-premise legacy databases into an Azure-based data warehouse, I would take a service-oriented approach using **Azure Functions** for orchestration. For Dynamics 365, integration can be handled via their REST APIs using scheduled or event-driven Azure Functions. On the legacy side, data can be pulled through secure VPN or **Hybrid Connections**, assuming we have some access from Azure to the internal network.

After retrieving data, each Azure Function can be responsible for a specific task: fetching, transforming, and persisting. For storage, **Azure SQL Database** or **Azure Blob Storage** can act as intermediate storage or feed directly into a data warehouse. This keeps the architecture modular, scalable, and maintainable—especially when full-scale tools like Data Factory or Synapse aren't available.

This approach is effective in environments where access to enterprise-grade tools is limited. It keeps cloud costs under control, leverages serverless compute, and provides a clean path to scale or automate integrations over time.

---

### **2. Security**

To secure an API handling personally identifiable information (PII), I would implement **token-based authentication**, typically using **Azure Active Directory (AD)** or **Azure AD B2C** depending on whether it's internal or public-facing. This ensures all incoming API requests are authenticated, and users or services are properly validated.

All traffic would be served over **HTTPS**, and secrets or sensitive environment variables would be securely stored in **Azure Key Vault**. Additionally, all input would be validated and sanitized to protect against injection attacks or malformed data. The API should also follow **least privilege principles**, only allowing necessary access to downstream systems.

Monitoring and audit trails are essential. I’d integrate **Application Insights** to log requests and exceptions, helping detect unauthorized access or unexpected behavior. These measures together ensure that the system is secure, maintainable, and compliant with data protection policies.

---

### **3. Data Transformation**

When merging user data from multiple sources in a digital identity context, the main challenge lies in inconsistency. Different systems may have varying data formats, naming conventions, or may store partial or conflicting information. For example, one system might have a user's full name, while another splits it into fields or contains outdated info.

To manage this, I would first normalize all data—ensuring consistent casing, formats, and schemas. Then, I’d assign **source priority** to determine which system is the most authoritative in case of conflicts. In more complex cases, data reconciliation logic can be added, or records flagged for manual review when they can't be automatically merged.

Data quality checks are also crucial. Any incomplete or invalid entries should either be rejected or flagged for correction. Having clear logging and traceability around transformation decisions helps ensure transparency and maintain trust in the resulting data set.

---
