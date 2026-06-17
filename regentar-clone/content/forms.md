# Forms — regentar.com.py

## Contact Form (on #contacto)

**Form title:** Contacto
**Form purpose:** Lead capture — visitor requests a callback/contact from Regentar

**Card heading above form:**
"Complete sus datos"

**Card subheading:**
"en caso que quieras que nos pongamos en contacto con usted"

---

### Fields (in order)

| # | Label | Placeholder | Type | Required |
|---|-------|-------------|------|----------|
| 1 | Nombre | "Nombre *" | text | YES |
| 2 | Email | "Email *" | email | YES |
| 3 | Teléfono | "Teléfono *" | text | NO |
| 4 | Consulta o Mensaje | "Consulta o Mensaje" | textarea | NO |

**Notes on labels:** All labels are set to `hidden` — only the placeholder text is visible to the user. The asterisk (*) in placeholder text is cosmetic, not tied to the actual required setting (Teléfono shows * in placeholder but is not marked required in the form config).

---

### Submit Button

**Button label:** "Contactar ahora"
**Processing state label:** "Procesando"

---

### Validation Messages (Spanish)

- Required field: "Esto es un campo obligatorio."
- Invalid email: "Introduce una dirección de correo electrónico válida."
- Form-level error: "Corrige los errores antes de enviar este formulario."
- Required fields note: "Los campos marcados con * son obligatorios"

---

### No Other Forms

There are no newsletter signup forms, quote calculators, or multi-step forms on the site.
