# Placa con QR de Fito's Cafetería (demo)

Página que abre el QR de la placa: https://faustocordobes.github.io/placa-fitos-DEMO/

- Copia el alias y abre Mercado Pago
- Lleva a dejar una reseña en Google
- Lleva al Instagram @fitos.cafeteria

Para que Mercado Pago se abra con el destinatario ya cargado, pegar el enlace de la cuenta en `MP_LINK`, al final de `index.html`.

## Seguridad

- La página solo ejecuta su propio script, que está sellado: si se le cambia algo o se le agrega código, el navegador no lo corre.
- `vercel.json` impide que otra web la muestre metida adentro de la suya.
- GitHub revisa el alias, los enlaces y el código en cada cambio y una vez por día. Si algo no coincide con `.github/datos.json`, la revisión falla y GitHub avisa por correo.

Para hacer un cambio propio: editar `index.html`, actualizar `.github/datos.json` si cambió el alias o un enlace, y correr `python .github/control.py --sellar`.

Hecho por [F-C Web Studio](https://f-cwebstudio.vercel.app/).
