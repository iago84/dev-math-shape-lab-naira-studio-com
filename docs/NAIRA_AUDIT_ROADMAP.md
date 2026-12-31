# Math Shape Lab Web ERP — auditoría, checklist y roadmap
Fecha: 2026-12-31. Rama: audit/2026-12-31-roadmap.

## Diagnóstico provisional
Este repositorio no parece ser el producto Fourier desktop MATH-SHAPE-LAB. Su README lo describe como módulo SaaS ERP Django para recompensas/crowdfunding, licencias y gestión empresarial. Debe tratarse como proyecto separado hasta confirmar su relación comercial y de marca. El README presenta problemas de codificación de caracteres; validar encoding y documentación.

## Checklist P0 — identidad y arquitectura
- [ ] Confirmar nombre de producto, dominio, propósito y relación con MATH-SHAPE-LAB desktop.
- [ ] Inventariar apps Django, modelos, APIs, permisos y migraciones.
- [ ] Ejecutar tests y comprobar gate anti-red.
- [ ] Auditar autenticación, autorización por objeto, CSRF, sesiones, CORS y secretos.
- [ ] Verificar integración criptográfica con license.naira-studio.com: firma, expiración, replay y rotación de claves.
- [ ] Revisar facturación, inventario, clientes, proveedores y contabilidad: no afirmar módulos que no existan.
- [ ] Comprobar PostgreSQL, backups, migraciones y despliegue systemd/nginx.

## Checklist P1 — SaaS / ERP
- [ ] Definir tenant isolation y permisos multiempresa.
- [ ] Definir modelo de datos y trazabilidad contable; revisar requisitos legales antes de usarlo como contabilidad oficial.
- [ ] Añadir auditoría de cambios y exportaciones.
- [ ] Probar onboarding, licencias, expiración, renovación y modo offline.
- [ ] Definir monitorización, alertas, recuperación y SLA realista.

## Roadmap
P0 identidad y seguridad → P1 integridad multi-tenant y licencias → P2 módulos ERP verificables → P3 beta privada → P4 comercialización.

## Criterio de salida
No venderlo como ERP completo hasta validar flujos de negocio, seguridad multi-tenant, integridad de datos y cumplimiento aplicable.