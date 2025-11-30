```mermaid
erDiagram
     COMPANY {
         int id PK
         string name
     }
     EMPLOYEE {
         int id PK
         int company_id FK
         string name
         string email
         string role
         boolean is_active
     }
     POSITION {
         int id PK
         int company_id FK
         int interview_flow_id FK
         string title
         text description
         string status
         boolean is_visible
         string location
         text job_description
         text requirements
         text responsibilities
         numeric salary_min
         numeric salary_max
         string employment_type
         text benefits
         text company_description
         date application_deadline
         string contact_info
     }
     INTERVIEW_FLOW {
         int id PK
         string description
     }
     INTERVIEW_STEP {
         int id PK
         int interview_flow_id FK
         int interview_type_id FK
         string name
         int order_index
     }
     INTERVIEW_TYPE {
         int id PK
         string name
         text description
     }
     CANDIDATE {
         int id PK
         string firstName
         string lastName
         string email
         string phone
         string address
     }
     APPLICATION {
         int id PK
         int position_id FK
         int candidate_id FK
         date application_date
         string status
         text notes
     }
     INTERVIEW {
         int id PK
         int application_id FK
         int interview_step_id FK
         int employee_id FK
         date interview_date
         string result
         int score
         text notes
     }

     COMPANY ||--o{ EMPLOYEE : employs
     COMPANY ||--o{ POSITION : offers
     POSITION ||--|| INTERVIEW_FLOW : assigns
     INTERVIEW_FLOW ||--o{ INTERVIEW_STEP : contains
     INTERVIEW_STEP ||--|| INTERVIEW_TYPE : uses
     POSITION ||--o{ APPLICATION : receives
     CANDIDATE ||--o{ APPLICATION : submits
     APPLICATION ||--o{ INTERVIEW : has
     INTERVIEW ||--|| INTERVIEW_STEP : consists_of
     EMPLOYEE ||--o{ INTERVIEW : conducts
```

## Script SQL para PostgreSQL

```sql
-- Creación de tablas basadas en el ERD

-- Tabla COMPANY
CREATE TABLE COMPANY (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL
);

-- Tabla INTERVIEW_FLOW
CREATE TABLE INTERVIEW_FLOW (
    id SERIAL PRIMARY KEY,
    description VARCHAR(255) NOT NULL
);

-- Tabla INTERVIEW_TYPE
CREATE TABLE INTERVIEW_TYPE (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT
);

-- Tabla EMPLOYEE
CREATE TABLE EMPLOYEE (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    role VARCHAR(255) NOT NULL,
    is_active BOOLEAN NOT NULL,
    FOREIGN KEY (company_id) REFERENCES COMPANY(id) ON DELETE CASCADE ON UPDATE CASCADE
);

-- Tabla POSITION
CREATE TABLE POSITION (
    id SERIAL PRIMARY KEY,
    company_id INTEGER NOT NULL,
    interview_flow_id INTEGER NOT NULL,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    status VARCHAR(255) NOT NULL,
    is_visible BOOLEAN NOT NULL,
    location VARCHAR(255),
    job_description TEXT,
    requirements TEXT,
    responsibilities TEXT,
    salary_min NUMERIC(10,2),
    salary_max NUMERIC(10,2),
    employment_type VARCHAR(255),
    benefits TEXT,
    company_description TEXT,
    application_deadline DATE,
    contact_info VARCHAR(255),
    FOREIGN KEY (company_id) REFERENCES COMPANY(id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (interview_flow_id) REFERENCES INTERVIEW_FLOW(id) ON DELETE RESTRICT ON UPDATE CASCADE,
    CHECK (salary_min IS NULL OR salary_max IS NULL OR salary_min <= salary_max)
);

-- Tabla INTERVIEW_STEP
CREATE TABLE INTERVIEW_STEP (
    id SERIAL PRIMARY KEY,
    interview_flow_id INTEGER NOT NULL,
    interview_type_id INTEGER NOT NULL,
    name VARCHAR(255) NOT NULL,
    order_index INTEGER NOT NULL,
    FOREIGN KEY (interview_flow_id) REFERENCES INTERVIEW_FLOW(id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (interview_type_id) REFERENCES INTERVIEW_TYPE(id) ON DELETE RESTRICT ON UPDATE CASCADE
);

-- Tabla CANDIDATE
CREATE TABLE CANDIDATE (
    id SERIAL PRIMARY KEY,
    firstName VARCHAR(255) NOT NULL,
    lastName VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    phone VARCHAR(255),
    address VARCHAR(255)
);

-- Tabla APPLICATION
CREATE TABLE APPLICATION (
    id SERIAL PRIMARY KEY,
    position_id INTEGER NOT NULL,
    candidate_id INTEGER NOT NULL,
    application_date DATE NOT NULL,
    status VARCHAR(255) NOT NULL,
    notes TEXT,
    FOREIGN KEY (position_id) REFERENCES POSITION(id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (candidate_id) REFERENCES CANDIDATE(id) ON DELETE CASCADE ON UPDATE CASCADE
);

-- Tabla INTERVIEW
CREATE TABLE INTERVIEW (
    id SERIAL PRIMARY KEY,
    application_id INTEGER NOT NULL,
    interview_step_id INTEGER NOT NULL,
    employee_id INTEGER NOT NULL,
    interview_date DATE NOT NULL,
    result VARCHAR(255),
    score INTEGER,
    notes TEXT,
    FOREIGN KEY (application_id) REFERENCES APPLICATION(id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (interview_step_id) REFERENCES INTERVIEW_STEP(id) ON DELETE RESTRICT ON UPDATE CASCADE,
    FOREIGN KEY (employee_id) REFERENCES EMPLOYEE(id) ON DELETE RESTRICT ON UPDATE CASCADE
);
```