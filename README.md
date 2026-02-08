# Alke Wallet 💳

Sistema de gestión de transacciones entre usuarios desarrollado como proyecto del módulo #5 - ABP.

## 📋 Descripción

**Alke Wallet** es una aplicación que permite a los usuarios realizar transacciones monetarias entre sí, utilizando diferentes monedas. El sistema incluye:

- Gestión de usuarios con saldo
- Sistema de monedas/divisas
- Registro completo de transacciones
- Consultas y reportes de transacciones

## 🗄️ Estructura de la Base de Datos

### Tablas principales:

#### **usuario**
- `user_id` (INT, PRIMARY KEY, AUTO_INCREMENT)
- `nombre` (VARCHAR(100), NOT NULL)
- `email` (VARCHAR(100), NOT NULL)
- `password` (VARCHAR(255), NOT NULL)
- `saldo` (DECIMAL(10,2), NOT NULL)

#### **moneda**
- `currency_id` (INT, PRIMARY KEY, AUTO_INCREMENT)
- `currency_name` (VARCHAR(50), NOT NULL)
- `currency_symbol` (VARCHAR(10), NOT NULL)

#### **transaccion**
- `transaction_id` (INT, PRIMARY KEY, AUTO_INCREMENT)
- `sender_user_id` (INT, FOREIGN KEY)
- `receiver_user_id` (INT, FOREIGN KEY)
- `currency_id` (INT, FOREIGN KEY)
- `importe` (DECIMAL(10,2), NOT NULL)
- `transaction_date` (DATETIME, NOT NULL)

## 🔗 Relaciones

- Un **usuario** puede enviar y recibir múltiples **transacciones**
- Cada **transacción** utiliza una **moneda**

## 📁 Archivos del Proyecto

- `alke_wallet_database.sql` - Script completo de base de datos con DDL y DML
- `alke_wallet_diagrama.drawio` - Diagrama entidad-relación en draw.io

## 🚀 Instalación

1. Descargar o clonar el repositorio
2. Abrir MySQL Workbench o similar
3. Ejecutar el archivo `alke_wallet_database.sql`
4. La base de datos se creará con datos de ejemplo

## 📊 Operaciones Incluidas

- ✅ Creación de tablas
- ✅ Inserciones de datos de ejemplo
- ✅ Consultas con JOINs
- ✅ Transacciones ACID
- ✅ Actualizaciones de registros

## 👤 Autor

Proyecto desarrollado como parte del programa ABP de Alke.

## 📄 Licencia

Uso educativo - 2026
