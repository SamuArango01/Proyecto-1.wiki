____________________________________________________________

## 1. Architecture & Data 🏗️

### 1.1. Deployment Diagram
Car2Data is a client-server monolithic web application designed to extract information from Colombian vehicle registration cards using an AI model (Google Gemini), allow manual editing of the extracted data, and generate legal documents (Form, Purchase Agreement, and Mandate Agreement).
The deployment diagram shows the nodes, the deployed software artifacts, communication routes, and protocols used.

---

## 2. Node and Artifact Map 🌐

### 2.1 User (Client)
**Node:** User (PC / Laptop / Tablet).
**Artifact:** Web Browser (Google Chrome, Microsoft Edge, Mozilla Firefox).
**Role:**
- Upload the image of the vehicle registration card.
- Review and edit extracted data.
- Initiate the generation and download of PDF documents.
**Communication:** HTTPS (port 443) to the Web/App Server.

---

### 2.2 Web/App Server
**Node:** Web/App Server.
**Operating System:** Ubuntu 22.04 LTS | Python 3.13.
**Artifacts:**
- Django 5.2.4 (Backend Framework, Gunicorn / Django Dev Server).
- Gemini API Client Module (google-generativeai).
- ReportLab 3.x (PDF generator).
- Pillow (image processing).
- Car2Data Application (main system: data extraction, editing/validation, document generation, user management, in-memory processing).
**Communication:**
- HTTPS to Google Gemini API (port 443).
- HTTPS to/from the client (port 443).

---

### 2.3 Google Gemini API (external service) 🤖
**Node:** Google Gemini API (Google Cloud Platform).
**Artifact:** gemini-1.5-flash (AI Model).
**Role:**
- Authentication with API Key.
- Image analysis.
- Text extraction.
**Communication:** HTTPS (port 443) with the server.

---

## 3. Protocols, Ports, and Communication Types 🔒
- **HTTPS:** Secure HTTP, port 443.
- **REST API:** RESTful Services.
- **Request/Response:** Communication arrows between nodes.

---

## 4. System Data Flow 🔄

**Upload of Vehicle Registration Card:**
Client → HTTPS → Django Server → Processes image with Pillow.

**AI Data Extraction:**
Django Server → HTTPS → Gemini API → Image analysis → Data return.

**Document Generation:**
ReportLab → PDF (Form, Purchase Agreement, Mandate Agreement).

---

## 5. Car2Data System Information 📚

**Architecture:**
- Client-Server Monolithic Web System.
- Backend centralized in Django 5.2.4.
- No database (in-memory processing).

**Main functionalities:**
- Data extraction from Colombian vehicle registration cards.
- Editing and validation of extracted data.
- Automatic generation of legal documents in PDF.
- Responsive web interface for multiple devices.

**Security:**
- HTTPS/TLS for all communications.

---

### 1.2. Component Diagram 🧩
*(Component / class diagram / modules — pending attaching image/template in Lucidchart or Mermaid in the Wiki)*

---

### 1.3. Data Model 🗄️

```sql
CREATE DATABASE car2data;
USE car2data;

CREATE USER 'car2data_admin'@'localhost' IDENTIFIED BY 'Car2Data2025!';
GRANT ALL PRIVILEGES ON car2data.* TO 'car2data_admin'@'localhost';
FLUSH PRIVILEGES;

CREATE TABLE vehiculo (
    id_vehiculo INT AUTO_INCREMENT PRIMARY KEY,
    placa VARCHAR(10) UNIQUE NOT NULL,
    marca VARCHAR(50),
    linea VARCHAR(50),
    modelo INT,
    color VARCHAR(30),
    numero_motor VARCHAR(50),
    numero_chasis VARCHAR(50),
    numero_vin VARCHAR(50),
    numero_serie VARCHAR(50),
    cilindraje INT,
    clase_vehiculo VARCHAR(50),
    carroceria VARCHAR(50),
    tipo_combustible VARCHAR(30),
    potencia_hp INT,
    capacidad VARCHAR(30),
    ciudad_matricula VARCHAR(50)
);

CREATE TABLE persona (
    id_persona INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    tipo_documento VARCHAR(10),
    numero_documento VARCHAR(20) UNIQUE NOT NULL,
    direccion VARCHAR(100),
    ciudad VARCHAR(50),
    telefono VARCHAR(20)
);

CREATE TABLE contrato_compraventa (
    id_contrato INT AUTO_INCREMENT PRIMARY KEY,
    id_vehiculo INT,
    id_vendedor INT,
    id_comprador INT,
    valor_venta DECIMAL(15,2),
    valor_venta_letras TEXT,
    forma_pago TEXT,
    ciudad_contrato VARCHAR(50),
    fecha_contrato DATE,
    FOREIGN KEY (id_vehiculo) REFERENCES vehiculo(id_vehiculo),
    FOREIGN KEY (id_vendedor) REFERENCES persona(id_persona),
    FOREIGN KEY (id_comprador) REFERENCES persona(id_persona)
);

CREATE TABLE contrato_mandato (
    id_contrato INT AUTO_INCREMENT PRIMARY KEY,
    id_vehiculo INT,
    id_mandante INT,
    id_mandatario INT,
    tramites_autorizados TEXT,
    organismo_transito VARCHAR(100),
    ciudad_contrato VARCHAR(50),
    fecha_contrato DATE,
    FOREIGN KEY (id_vehiculo) REFERENCES vehiculo(id_vehiculo),
    FOREIGN KEY (id_mandante) REFERENCES persona(id_persona),
    FOREIGN KEY (id_mandatario) REFERENCES persona(id_persona)
);

CREATE TABLE formulario_tramite (
    id_formulario INT AUTO_INCREMENT PRIMARY KEY,
    id_vehiculo INT,
    id_propietario INT,
    id_comprador INT,
    tipo_servicio VARCHAR(30),
    fecha_tramite DATE,
    FOREIGN KEY (id_vehiculo) REFERENCES vehiculo(id_vehiculo),
    FOREIGN KEY (id_propietario) REFERENCES persona(id_persona),
    FOREIGN KEY (id_comprador) REFERENCES persona(id_persona)
);
```

### 4. Video:
https://youtu.be/fcoE9I17sWE

### 5: Complete delivery document:
https://docs.google.com/document/d/1Q-P7CsrclbGtkkbCmI8eFSeZTwTPvKe2/edit?usp=sharing&ouid=106501886619489575242&rtpof=true&sd=true