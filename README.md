# ETL Pipeline for Healthcare Data Integration with FHIR APIs

## 1. Introduction
Healthcare systems often face challenges in exchanging and processing patient data across platforms.  
This project was developed to design and implement an **ETL (Extract, Transform, Load) pipeline** that integrates healthcare data using **FHIR (Fast Healthcare Interoperability Resources) APIs**.  

The solution focuses on:  
- Extracting patient data from a public FHIR server (OpenEMR).  
- Transforming it using **SNOMED CT terminology** for consistency.  
- Loading it into a **Primary Care EHR FHIR server** for interoperability.  

---

## 2. Objectives
The main goals of this project were:  
1. Build an automated ETL pipeline to handle FHIR-based healthcare data.  
2. Standardize extracted data using clinical terminologies (SNOMED CT).  
3. Ensure error handling, token refresh, and secure API communication.  
4. Provide insights into challenges and opportunities in healthcare interoperability.  

---

## 3. System Architecture
The pipeline follows a standard ETL flow adapted to healthcare APIs:  

1. **Extract**  
   - Patient and clinical data retrieved from the OpenEMR FHIR server using RESTful API calls.  
   - OAuth2.0 authentication implemented for secure access.  

2. **Transform**  
   - Data mapped to **SNOMED CT codes** for standardized terminology.  
   - Validation and error-handling mechanisms added.  

3. **Load**  
   - Transformed data posted into a Primary Care EHR FHIR server.  
   - Data stored in a format ready for analytics and downstream use.  

---

## 4. Implementation Details
- **Programming Language**: Python  
- **Libraries/Tools**: `requests`, `pandas`, `json`, `pytest` for validation  
- **Data Standards**: FHIR R4, SNOMED CT  
- **Workflow**:  
  - API calls tested with Postman.  
  - Python scripts automated the full ETL cycle.  
  - Scripts modularized for reusability.  

---

## 5. Results
- Successfully implemented a working ETL pipeline that integrates FHIR-based healthcare data.  
- Automated **token refresh** improved reliability of long-running sessions.  
- Error handling reduced API call failures and ensured stable data flow.  
- Final data aligned to SNOMED CT and stored in a new FHIR server, ready for clinical decision support or analytics.  

---

## 6. Deliverables
- **ETL Pipeline Code** (`/src` folder)  
- **Documentation** (detailed explanation of APIs, SNOMED mappings, and workflow)  
- **Insights Report** (key findings and challenges)  
- **Website** (project showcase)  

---

## 7. Conclusion
This project demonstrates the feasibility of building **interoperable healthcare systems** using ETL pipelines powered by **FHIR APIs and SNOMED CT terminologies**.  
The approach provides a foundation for healthcare data exchange, integration, and analytics in real-world clinical environments.  

---

## 9. Skills Demonstrated
- ETL Workflow Development  
- FHIR Standards & API Integration  
- Clinical Terminology Mapping (SNOMED CT)  
- Python Scripting & Automation  
- Healthcare Data Interoperability  

---

The project website can be accessed using the below link:

[Project Website](https://pages.github.iu.edu/kjanagam/Project_Group_1/)

