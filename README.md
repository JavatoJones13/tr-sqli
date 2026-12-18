# OWASP Top 10 y vulnerabilidades web: SQL Injection

Trabajo de investigación (Bachillerato) sobre **pentesting ético** centrado en la **inyección SQL (SQLi)**, una de las vulnerabilidades más críticas del OWASP Top 10.

📄 **Documento completo (en catalán):** [`docs/TR_OWASP_SQLi.pdf`](docs/TR_OWASP_SQLi.pdf)

---

## 🎯 Pregunta de investigación

> ¿Hasta qué punto una aplicación web con un sistema de autenticación mal implementado permite a un atacante escalar desde un acceso de usuario normal hasta privilegios de administrador mediante inyección SQL?

**Hipótesis:** sin sanitizar los inputs y sin separar la lógica de autenticación por rol, es posible comprometer por completo la base de datos y escalar privilegios explotando solo esta vulnerabilidad. **Resultado: hipótesis confirmada.**

## 🧪 Laboratorio: "NovaBank"

Para practicar de forma legal monté un **banco ficticio vulnerable** en local:

| Componente | Tecnología |
|---|---|
| Sistema atacante | Parrot OS en VMware (bspwm, polybar, kitty, zsh + p10k, NvChad) |
| Web | PHP + Apache (`php:apache`) en Docker |
| Base de datos | MariaDB + phpMyAdmin |
| Análisis | Burp Suite (Proxy + Repeater), Nmap |

Base de datos con dos tablas (`users` y `payments`) y la consulta de login construida **concatenando directamente** el input del usuario.

## ⛓️ Cadena de ataque

1. **Reconocimiento:** interceptar el login con Burp Suite → petición `POST` con `username` y `password`.
2. **Bypass de autenticación (usuarios normales):**
   ```
   username=jperez'-- -&password=
   ```
   → `302 Found` hacia `dashboard.php` sin conocer la contraseña.
3. **Defensa extra del admin:** el rol `admin` compara la contraseña literal, así que el bypass no basta.
4. **Pivotaje: segundo punto de inyección** en el buscador de pagos:
   - Enumeración de columnas con `UNION SELECT NULL,NULL,NULL,NULL-- -` (4 columnas).
   - Volcado de credenciales:
     ```sql
     ') UNION SELECT NULL, GROUP_CONCAT(username,':',password SEPARATOR ' | '), NULL, NULL FROM users-- -
     ```
5. **Acceso final como administrador** con la contraseña real obtenida → escalada de privilegios completa.

## 🛡️ Corrección (código seguro)

Consultas preparadas en lugar de concatenación:

```php
$stmt = $conn->prepare("SELECT * FROM users WHERE username = ? AND password = ?");
$stmt->bind_param("ss", $username, $password);
$stmt->execute();
```

Además, las contraseñas deben guardarse con hash (`password_hash()` / `password_verify()`) y no en texto plano.

## 📚 Contenido del documento

- Fundamentos: IPv4/IPv6, MAC, TCP/UDP y three-way handshake, subnetting
- El proyecto OWASP y el Top 10
- Tipos de SQLi: in-band (error / union), blind (boolean / time), out-of-band
- Metodología: reconocimiento, enumeración, explotación y escalada
- Despliegue del entorno vulnerable con Docker
- CTF completo del entorno y conclusiones

## ⚠️ Aviso legal

Todo el trabajo práctico se ha hecho **en un entorno propio, local y controlado**. Los usuarios, contraseñas y datos que aparecen son **ficticios**. No utilices estas técnicas contra sistemas sin autorización explícita.

## 🔗 Referencias

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [PortSwigger Web Security Academy: SQL injection](https://portswigger.net/web-security/sql-injection)
- [Nmap](https://nmap.org)
