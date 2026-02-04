### FASE 1 — DEFINISI & KEJELASAN (NO CODE)

#### 1️⃣ Business & System Analysis (BSA)

**Output wajib (tidak boleh lompat):**

- Business objectives
    
- Stakeholder map
    
- Business process high-level
    
- Data requirement per divisi
    
- Non-functional requirements (security, scalability, compliance)


📦 Artefak:

- Business Requirement Document (BRD)
- System Requirement Specification (SRS)

➡️ **Tanpa ini, semua divisi lain tidak boleh jalan.**

---

#### 2️⃣ Data Architecture & Governance (DAG)

**Tugas utama:**

- Normalisasi data
    
- Penentuan _data ownership_
    
- Data classification (public / internal / restricted)
    
- Master data vs transactional data


📦 Artefak:

- ERD
    
- Data Dictionary
    
- Data Access Matrix (divisi vs data)


➡️ Ini **mengunci kebingungan data antar divisi**.

---

#### 3️⃣ System Design & Process Engineering (SDPE)

**Mengikat logika sistem**

- Flow bisnis
    
- Flow data
    
- Sequence diagram
    
- API contract draft
    
- Permission flow


📦 Artefak:

- System Architecture Diagram
    
- BPMN
    
- API Blueprint


➡️ Backend & Frontend **wajib patuh ke ini**.

---

### FASE 2 — PEMBAGIAN SCOPE & WAKTU

#### 4️⃣ Project Management Office (PMO)

**Ini inti dari pertanyaanmu.**

PMO membuat:

##### a. Scope Partializator

- Feature Breakdown Structure (FBS)
    
- Task decomposition per divisi
    
- Dependency map
    
- Conflict prevention (siapa _tidak boleh_ mengerjakan apa)


##### b. Bobot & Effort

Gunakan **weighted scoring**:

- Complexity
    
- Risk
    
- Dependency
    
- Impact


📦 Artefak:

- RACI Matrix
    
- Work Breakdown Structure (WBS)
    
- Dependency Graph


➡️ **Tidak ada task tanpa owner dan bobot.**

---

#### 5️⃣ Knowledge & Resource Management (KRM)

**Menghemat 30–40% waktu tim**

Isi:

- Tech stack decision
    
- Coding guideline
    
- API reference
    
- Design system
    
- FAQ lintas divisi


📦 Artefak:

- Internal Wiki / Notion / Confluence


➡️ Kalau masih sering “nanya-nanya”, berarti KRM gagal.

---

### FASE 3 — DELIVERY

#### 6️⃣ Product Planning & Delivery (PPD)

Menyusun:

- Sprint plan
    
- Feature priority
    
- Release milestone


📦 Artefak:

- Product roadmap
    
- Sprint backlog


---

#### 7️⃣ UI/UX & Product Design (UX)

**Jalan paralel dengan backend awal**

- Wireframe
    
- Design system
    
- User flow
    
- Prototype


📦 Artefak:

- Figma + Design Spec


➡️ UX **tidak boleh** mendesain fitur yang belum disetujui BSA + SDPE.

---

#### 8️⃣ Backend Engineering (BE)

- API implementation
    
- Auth & authorization
    
- Business logic
    
- Data validation


📦 Artefak:

- API Docs (OpenAPI)
    
- Unit test


---

#### 9️⃣ Frontend Engineering (FE)

- Component slicing
    
- State management
    
- Integration API
    
- Modularization


📦 Artefak:

- Component library
    
- Feature modules


---

### FASE 4 — VALIDASI & RELEASE

#### 🔟 Quality Control & Assurance (QA/QC)

- Test case
    
- Regression test
    
- Security testing
    
- UAT support


📦 Artefak:

- Test report
    
- Bug list dengan severity


---

#### 1️⃣1️⃣ DevOps & Platform Engineering (DPE)

- CI/CD
    
- Environment
    
- Third-party service
    
- Monitoring
    
- Rollback strategy


📦 Artefak:

- Deployment pipeline
    
- Infrastructure diagram