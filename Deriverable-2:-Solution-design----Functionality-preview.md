# Deliverable 2: Solution design + Functionality preview ✨

Create a GitHub Wiki entry (NOT an attachment) with the items requested in this template

All notes containing explanations and examples for filling out the template should be deleted and replaced by the project information.

____________________________________________________________

## 1. Architecture & Data 🏗️

### 1.1. Deployment Diagram  
Car2Data es una aplicación web monolítica cliente-servidor diseñada para extraer información de tarjetas de propiedad vehicular colombianas mediante un modelo de IA (Google Gemini), permitir la edición manual de los datos extraídos y generar documentos legales (Formulario, Contrato de Compraventa y Contrato de Mandato).  
El diagrama de despliegue muestra los nodos, los artefactos software desplegados, las rutas de comunicación y los protocolos empleados.

---

## 2. Mapa de nodos y artefactos 🌐

### 2.1 Usuario (Cliente)  
**Nodo:** Usuario (PC / Laptop / Tablet).  
**Artefacto:** Navegador Web (Google Chrome, Microsoft Edge, Mozilla Firefox).  
**Rol:**  
- Subir la imagen de la tarjeta de propiedad.  
- Revisar y editar datos extraídos.  
- Iniciar la generación y descarga de documentos PDF.  
**Comunicación:** HTTPS (puerto 443) hacia el Servidor Web/App.

---

### 2.2 Servidor Web/App  
**Nodo:** Servidor Web/App.  
**Sistema operativo:** Ubuntu 22.04 LTS | Python 3.13.  
**Artefactos:**  
- Django 5.2.4 (Framework Backend, Gunicorn / Django Dev Server).  
- Módulo Gemini API Client (google-generativeai).  
- ReportLab 3.x (generador de PDF).  
- Pillow (procesamiento de imágenes).  
- Car2Data Application (sistema principal: extracción de datos, edición/validación, generación de documentos, gestión de usuarios, procesamiento en memoria).  
**Comunicación:**  
- HTTPS hacia Google Gemini API (puerto 443).  
- HTTPS hacia/desde el cliente (puerto 443).

---

### 2.3 Google Gemini API (servicio externo) 🤖  
**Nodo:** Google Gemini API (Google Cloud Platform).  
**Artefacto:** gemini-1.5-flash (AI Model).  
**Rol:**  
- Autenticación con API Key.  
- Análisis de imágenes.  
- Extracción de texto.  
**Comunicación:** HTTPS (puerto 443) con el servidor.

---

## 3. Protocolos, puertos y tipos de comunicación 🔒
- **HTTPS:** Secure HTTP, puerto 443.  
- **REST API:** Servicios RESTful.  
- **Request/Response:** Flechas de comunicación entre nodos.

---

## 4. Flujo de Datos del Sistema 🔄

**Carga de Tarjeta de Propiedad:**  
Cliente → HTTPS → Servidor Django → Procesa imagen con Pillow.

**Extracción de Datos IA:**  
Servidor Django → HTTPS → Gemini API → Análisis de imagen → Retorno de datos.

**Generación de Documentos:**  
ReportLab → PDF (Formulario, Contrato Compraventa, Contrato Mandato).

---

## 5. Información del Sistema Car2Data 📚

**Arquitectura:**  
- Sistema Web Monolítico Cliente-Servidor.  
- Backend centralizado en Django 5.2.4.  
- Sin base de datos (procesamiento en memoria).

**Funcionalidades principales:**  
- Extracción de datos de tarjeta de propiedad vehicular colombiana.  
- Edición y validación de datos extraídos.  
- Generación automática de documentos legales en PDF.  
- Interfaz web responsive para múltiples dispositivos.

**Seguridad:**  
- HTTPS/TLS para todas las comunicaciones.

---

### 1.2. Component Diagram 🧩
*(Componente / diagrama de clases / módulos — pendiente adjuntar imagen/plantilla en Lucidchart o Mermaid en el Wiki)*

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

### 4. Video:

### 5: Documento de la entrega completo: