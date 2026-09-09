# 🔧 Guía de Instalación

## 📋 Requisitos del Sistema

- **Sistema Operativo:** Windows 11 con WSL2
- **Espacio en disco:** 20 GB disponibles
- **Memoria RAM:** 8 GB mínimo (16 GB recomendado)
- **Conexión a internet:** Para descarga de paquetes

---

## 🪟 Paso 1: Instalar WSL2 en Windows

### Desde PowerShell como administrador:

```powershell
# Habilitar WSL
wsl --install

# Verificar instalación
wsl --status

# Instalar Ubuntu 24.04
wsl --install -d Ubuntu-24.04