<img src="https://portal.reekhav.com/assets/reekhav-logo.png" alt="Reekhav Engineers" width="120" />

# Reekhav Engineers

**Transmission Line Engineering & Software Infrastructure** · Ahmedabad, Gujarat, India  
**Website:** [www.reekhav.com](https://www.reekhav.com)

Reekhav Engineers is a transmission line engineering and infrastructure firm building specialized engineering software, internal operations tooling, and self-hosted cloud infrastructure.

---

## Ongoing Engineering Developments

### 1. LineDesign Studio — Sag & Tension (`designer-backend-node`, `designer-frontend`)
Enterprise calculation engine and interactive workbook for overhead transmission line **sag-tension analysis**, catenary physics, conductor/wire libraries, and tower clearance verification.
- **Production:** [designer.reekhav.com](https://designer.reekhav.com) · API: [backend.designer.reekhav.com/swagger](https://backend.designer.reekhav.com/swagger)
- **UAT:** [uat.designer.reekhav.com](https://uat.designer.reekhav.com) · API: [uat-api.designer.reekhav.com/swagger](https://uat-api.designer.reekhav.com/swagger)
- **Database UI:** [database.designer.reekhav.com](https://database.designer.reekhav.com) (Prod) · [database.uat.designer.reekhav.com](https://database.uat.designer.reekhav.com) (UAT)
- **PR Previews:** Automated per-PR environments (`<PR#>.pr.uat.designer.reekhav.com`, `database.<PR#>.pr.uat.designer.reekhav.com`) with isolated MongoDB replicas seeded from `designerReekhav_uat`.

### 2. Reekhav Engineers Operations Portal (`portal-backend`, `portal-frontend`)
Internal operations and project management platform covering timesheets, leave management, project tracking, approvals, billing, invoices, and Microsoft 365 SSO/OneDrive integration.
- **Production (`1.0 Beta`):** [portal.reekhav.com](https://portal.reekhav.com) · API: [backend.portal.reekhav.com/swagger](https://backend.portal.reekhav.com/swagger)
- **UAT:** [uat.portal.reekhav.com](https://uat.portal.reekhav.com) · API: [uat-api.portal.reekhav.com/swagger](https://uat-api.portal.reekhav.com/swagger)

### 3. Self-Hosted TrueNAS & GitOps Infrastructure
- **CI/CD:** Gitea Actions (`main` -> UAT, published Gitea Releases -> Production, pull requests -> isolated PR previews).
- **Databases & Storage:** Persistent TrueNAS MongoDB (`designerReekhav`, `designerReekhav_uat`, `portalReekhav`, `portalReekhav_uat`), Nginx Proxy Manager with Let's Encrypt SSL, and automated DNS/tunnel sync.
