# 🚗 Car2data - Deliverables y Vision Board

## 🎯 Vision Board

### **Visión del Producto**
> "Es un servicio para ciudadanos y tramitadores que tienen que realizar procesos administrativos relacionados con vehículos de forma eficiente. Se llama Car2data y es una aplicación web que automatiza la extracción de datos de los PDF de titularidad de vehículos, rellena formularios digitales y reduce los errores, los tiempos de espera y la carga de trabajo manual. A diferencia de los procesos manuales tradicionales, nuestro servicio utiliza la IA para modernizar y agilizar el proceso, mejorando la precisión y la experiencia del usuario."

### **Misión**
Democratizar el acceso a trámites vehiculares eficientes a través de tecnología de inteligencia artificial, beneficiando tanto a ciudadanos como a profesionales del sector.

### **Valores Fundamentales**
- 🎯 **Eficiencia**: Maximizar productividad y minimizar tiempo
- ✅ **Precisión**: Cero tolerancia a errores en documentos legales  
- 🔒 **Seguridad**: Protección absoluta de datos personales
- 🤝 **Accesibilidad**: Solución para usuarios de todas las edades
- 💡 **Innovación**: Liderazgo tecnológico en el sector

### **Link del Vision Board Interactivo**
🔗 **[[Acceder al Vision Board Completo](https://eafit-my.sharepoint.com/:x:/g/personal/efcortesr_eafit_edu_co/EZLPgMveN2ZErjuHN1-DI-8BkY7o87PdOLxhl_4caIIWHQ?e=gsRWFx)]**

---

# 📋 DELIVERABLE 1: Problem, Requirements, High-Level Architecture, Proof of Concept

## 🔍 Análisis del Problema

### **Contexto Actual**
Los trámites vehiculares en Colombia enfrentan desafíos críticos que afectan a millones de ciudadanos:

#### Problemas Principales:
1. **⏰ Tiempo Excesivo**
   - Promedio de 4-6 horas por trámite
   - Múltiples visitas a oficinas (2-3 en promedio)
   - Filas de espera superiores a 2 horas

2. **❌ Errores Frecuentes**
   - 35% de formularios requieren correcciones
   - Información inconsistente entre documentos
   - Pérdida de documentos físicos (12% de casos)

3. **💸 Costos Adicionales**
   - Gastos de transporte múltiples
   - Días laborales perdidos
   - Multas por documentos vencidos

4. **🚫 Barreras de Acceso**
   - Complejidad para adultos mayores
   - Horarios laborales restrictivos
   - Ubicación geográfica limitante

### **Impacto Cuantificado**
- **4.2 millones** de vehículos registrados en Colombia
- **$850 millones COP** perdidos anualmente en productividad
- **68%** de insatisfacción ciudadana con trámites actuales
- **2.3 horas promedio** de tiempo perdido por trámite

## 📋 Requerimientos del Sistema

### **Requerimientos Funcionales**

#### RF-01: Gestión de Usuarios
- Registro y autenticación de ciudadanos y tramitadores
- Perfiles diferenciados con permisos específicos
- Recuperación de contraseñas y verificación 2FA
- Gestión de datos personales y preferencias

#### RF-02: Procesamiento de Documentos
- Carga de PDFs de tarjetas de propiedad (máx. 10MB)
- Extracción automática de datos con IA Gemini
- Validación cruzada de información vehicular
- Corrección manual de datos extraídos

#### RF-03: Generación de Formularios
- Contrato de mandato auto-completado
- Formulario único de trámites vehiculares
- Contrato de compraventa personalizable
- Exportación

#### RF-04: Seguimiento de Procesos

- Historial completo de documentos



### **Requerimientos No Funcionales**

#### RNF-01: Rendimiento
- Extracción de datos < 30 segundos
- Tiempo de respuesta web < 2 segundos
- Disponibilidad 99.9% (SLA)
- Soporte para 1000 usuarios concurrentes

#### RNF-02: Seguridad
- Encriptación SSL/TLS en todas las comunicaciones
- Cumplimiento GDPR y Ley de Protección de Datos
- Backup automático cada 6 horas
- Auditoría completa de acciones

#### RNF-03: Usabilidad
- Interfaz responsive (desktop)
- Soporte para usuarios con discapacidades
- Tiempo de aprendizaje < 15 minutos
- Disponible en español e inglés

#### RNF-04: Escalabilidad
- Arquitectura de microservicios
- Auto-scaling en la nube
- Load balancing automático
- Capacidad para 100K usuarios/mes

## 🏗️ Arquitectura de Alto Nivel

### **Diagrama de Arquitectura**

```
┌─────────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                           │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   Web Client    │   Mobile App    │      Admin Panel           │
│   (Bootstrap)   │   (React N.)    │      (Django Admin)        │
└─────────────────┴─────────────────┴─────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    API GATEWAY LAYER                            │
├─────────────────────────────────────────────────────────────────┤
│               Django REST Framework API                         │
│            (Authentication, Rate Limiting, CORS)               │
└─────────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    BUSINESS LOGIC LAYER                         │
├──────────────┬──────────────┬──────────────┬──────────────────┤
│   User Mgmt  │   Document   │   Vehicle    │   Payment        │
│   Service    │   Processor  │   Registry   │   Service        │
└──────────────┴──────────────┴──────────────┴──────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    INTEGRATION LAYER                            │
├──────────────┬──────────────┬──────────────┬──────────────────┤
│  Gemini AI   │   Payment    │   Email      │   File Storage   │
│   Service    │   Gateway    │   Service    │   (AWS S3)       │
└──────────────┴──────────────┴──────────────┴──────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                      DATA LAYER                                 │
├──────────────┬──────────────┬──────────────┬──────────────────┤
│ PostgreSQL   │    Redis     │   File       │   Logs & Analytics│
│ (Primary DB) │   (Cache)    │   Storage    │   (ELK Stack)    │
└──────────────┴──────────────┴──────────────┴──────────────────┘
```

### **Componentes Principales**

#### 1. **Frontend Layer**
- **Tecnología**: HTML5, CSS3, JavaScript ES6+, Bootstrap 5
- **Responsabilidades**: Interfaz de usuario, validación del lado cliente
- **Características**: Responsive, Progressive Web App (PWA)

#### 2. **API Gateway**
- **Tecnología**: Django REST Framework
- **Responsabilidades**: Routing, autenticación, rate limiting
- **Seguridad**: JWT tokens, CORS, input validation

#### 3. **Business Services**
- **User Management**: Registro, autenticación, perfiles
- **Document Processor**: Extracción IA, validación, generación
- **Vehicle Registry**: Gestión de información vehicular
- **Payment Service**: Procesamiento de pagos y facturación

#### 4. **External Integrations**
- **Gemini AI**: Procesamiento inteligente de documentos
- **Payment Gateways**: PSE, Mercado Pago, Stripe
- **Notification Services**: SendGrid, Firebase Cloud Messaging

#### 5. **Data Persistence**
- **PostgreSQL**: Base de datos principal transaccional
- **Redis**: Cache, sesiones, colas de procesamiento
- **AWS S3**: Almacenamiento de archivos PDF e imágenes

## 🧪 Proof of Concept

### **Objetivos del PoC**
1. Validar la viabilidad técnica de extracción de datos con Gemini AI
2. Demostrar la generación automática de formularios
3. Verificar la experiencia de usuario básica
4. Probar integración con base de datos

### **Alcance del PoC**
- ✅ Carga de un PDF de tarjeta de propiedad
- ✅ Extracción de 5 campos principales (placa, marca, modelo, año, propietario)
- ✅ Generación de contrato de mandato básico
- ✅ Interfaz web minimalista funcional
- ✅ Base de datos PostgreSQL conectada

### **Resultados Esperados**
- **Precisión de extracción**: >95% en campos estructurados
- **Tiempo de procesamiento**: <45 segundos por documento
- **Tasa de éxito**: >90% de documentos procesados correctamente
- **Satisfacción usuario**: >8/10 en pruebas de usabilidad

---