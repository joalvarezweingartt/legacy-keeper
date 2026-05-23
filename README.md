# LegacyKeeper 🏚️➡️✨

**Toolkit para mantener, modernizar y testear código PHP legacy.**

¿Tienes una codebase de PHP 5.6 con 15 años de parches? Este toolkit te ayuda a sobrevivir mientras migras.

## 🚀 Características

- 🔍 **Detector de código muerto** — encuentra funciones, clases y archivos sin usar
- 🔄 **Migrador automático** — `mysql_*` → PDO, `ereg` → `preg_match`, `$_SERVER` depr.
- 🛡️ **Wrapper de seguridad** — para vulnerabilidades conocidas en código antiguo
- 📊 **Reporte de calidad** — PHPStan + Rector en un solo comando
- 🐳 **Docker ready** — entorno legacy aislado

## ⚡ Uso rápido

```bash
# Analizar proyecto legacy
php bin/legacy-keeper analyze /ruta/del/proyecto

# Migrar mysql_* a PDO
php bin/legacy-keeper migrate:mysql2pdo /ruta/del/proyecto

# Generar reporte
php bin/legacy-keeper report /ruta/del/proyecto
```

## 🎯 ¿Para quién?

Para developers que heredan proyectos PHP antiguos y necesitan mantenerlos vivos mientras migran a versiones modernas. Sin reescrituras completas, sin meses de trabajo.

## 📦 Requisitos

- PHP 8.0+
- Composer
- Docker (opcional)

## 📄 Licencia

MIT
