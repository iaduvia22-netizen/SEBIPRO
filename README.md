# 🎓 SEBI PRO

### Sistema Educativo Backoffice Integral PRO

> Ecosistema educativo cloud-native que unifica la gestión académica (SIS), aprendizaje digital (LMS) y administración financiera (ERP) en una única plataforma.

---

## 🚀 Stack Tecnológico

| Categoría    | Tecnología                                     |
| ------------ | ---------------------------------------------- |
| **Frontend** | React 18 · TypeScript · Vite · TailwindCSS     |
| **Backend**  | Firebase (Auth, Firestore, Functions, Storage) |
| **Estado**   | Zustand · TanStack Query                       |
| **Testing**  | Vitest · Playwright                            |
| **CI/CD**    | GitHub Actions · Firebase Hosting              |

## 📦 Módulos Principales

- **SIS** — Sistema de Información Estudiantil
- **LMS** — Gestión del Aprendizaje
- **ERP** — Facturación, Pagos y Nómina
- **Analytics** — Dashboards y Reportes

## 🛠️ Instalación

```bash
# Clonar repositorio
git clone https://github.com/TU_USUARIO/sebi-pro.git
cd sebi-pro

# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env.local

# Ejecutar en desarrollo
npm run dev
```

## 📁 Estructura del Proyecto

```
src/
├── app/          # Configuración de aplicación
├── core/         # Auth, API, hooks globales
├── modules/      # SIS, LMS, ERP, Analytics
├── shared/       # Componentes reutilizables
└── styles/       # CSS y tokens de diseño
```

## 📚 Documentación

- [📘 BLUEPRINT.md](./BLUEPRINT.md) — Arquitectura y decisiones técnicas
- [📓 DEV_LOG.md](./DEV_LOG.md) — Bitácora de desarrollo

## 🤝 Contribuir

1. Fork el repositorio
2. Crea tu feature branch (`git checkout -b feature/amazing-feature`)
3. Commit tus cambios (`git commit -m 'feat: add amazing feature'`)
4. Push a la branch (`git push origin feature/amazing-feature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto es privado y propietario.

---

**Desarrollado con 💜 para transformar la educación**
