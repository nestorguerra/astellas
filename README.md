# BladderDx Pro 🏥

**Herramienta de Soporte de Decisión Clínica para Cáncer de Vejiga**

Aplicación web móvil basada en las guías NCCN v1.2024 para el diagnóstico y manejo del cáncer de vejiga. Diseñada para oncólogos y urólogos.

![NCCN Guidelines v1.2024](https://img.shields.io/badge/NCCN-v1.2024-0F4C5C)
![License](https://img.shields.io/badge/license-MIT-green)
![Mobile Ready](https://img.shields.io/badge/mobile-ready-blue)

## 🚀 Demo en Vivo

**[Abrir BladderDx Pro](https://TU_USUARIO.github.io/bladderdx-pro/)**

> Sustituye `TU_USUARIO` por tu nombre de usuario de GitHub tras activar GitHub Pages.

## 📱 Características

### 1. Evaluación Inicial
- Estadificación TNM completa (Ta → T4b, N0-N3, M0-M1b)
- Clasificación automática por estadio AJCC
- Recomendaciones de tratamiento según guías NCCN

### 2. Estratificación de Riesgo NMIBC
- Clasificación AUA (Bajo/Intermedio/Alto riesgo)
- Factores de muy alto riesgo (LVI, BCG unresponsive, histología variante)
- Manejo diferenciado según grupo de riesgo

### 3. Elegibilidad para Cisplatino
- Evaluación de GFR y ECOG
- Detección de contraindicaciones
- Alternativas terapéuticas para pacientes no elegibles

### 4. Referencia Rápida
- Tabla de estadificación TNM (AJCC 8th Ed)
- Regímenes de quimioterapia sistémica
- Protocolos de terapia intravesical BCG
- Algoritmo de tratamiento MIBC

## 🛠️ Instalación Local

```bash
# Clonar repositorio
git clone https://github.com/TU_USUARIO/bladderdx-pro.git

# Abrir en navegador
open index.html
# o simplemente arrastra el archivo a tu navegador
```

## 📦 Despliegue en GitHub Pages

1. **Fork** este repositorio o súbelo a tu cuenta
2. Ve a **Settings** → **Pages**
3. En "Source", selecciona **Deploy from a branch**
4. Selecciona la rama `main` y carpeta `/ (root)`
5. Guarda y espera ~2 minutos
6. Tu app estará disponible en `https://TU_USUARIO.github.io/bladderdx-pro/`

## 📋 Basado en

- **NCCN Clinical Practice Guidelines in Oncology**
- Bladder Cancer Version 1.2024 — January 30, 2024
- AUA/SUO Guidelines for Non-Muscle Invasive Bladder Cancer

## ⚠️ Disclaimer

Esta herramienta es únicamente un **apoyo a la decisión clínica**. No sustituye el juicio médico profesional. Cada caso debe individualizarse según las características específicas del paciente.

Las recomendaciones se basan en las guías NCCN vigentes a la fecha de desarrollo. Consulte siempre la versión más actualizada de las guías clínicas.

## 🧑‍⚕️ Uso Previsto

- Oncólogos médicos
- Urólogos
- Residentes en formación
- Equipos multidisciplinares de tumores urológicos

## 📄 Licencia

MIT License - Ver [LICENSE](LICENSE) para más detalles.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor:

1. Fork el repositorio
2. Crea una rama (`git checkout -b feature/nueva-funcionalidad`)
3. Commit tus cambios (`git commit -m 'Añadir nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

---

**Desarrollado con ❤️ para la comunidad oncológica**
