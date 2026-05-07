---
name: mi-skill
description: Flujo rápido para revisar logs y detectar errores comunes.
version: 1.0.0
author: Tu Nombre
license: MIT
---

# Cuándo usar esta skill
Úsala cuando quieras diagnosticar fallos de una app local rápidamente.

# Pasos
1. Verificar estado del servicio:
   - `systemctl --user status mi-servicio --no-pager`
2. Revisar últimos errores:
   - `journalctl --user -u mi-servicio -n 100 --no-pager | grep -i "error\|fail\|exception"`
3. Probar conectividad local:
   - `curl -I http://localhost:8080`
4. Si falla, reiniciar servicio:
   - `systemctl --user restart mi-servicio`
5. Validar recuperación:
   - `systemctl --user is-active mi-servicio`

# Pitfalls (errores comunes)
- Si `systemctl --user` no encuentra la unidad, revisa nombre exacto del servicio.
- Si `curl` da conexión rechazada, confirma el puerto correcto.

# Verificación final
- El servicio queda en estado `active`.
- No aparecen errores críticos en los últimos logs.
- El endpoint responde HTTP 200/301/302.
