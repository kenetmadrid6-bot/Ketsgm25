<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Donaciones — Kenet Madrid</title>
  <style>
    body{font-family:Inter,system-ui,Arial;margin:0;background:#f4f6fb;color:#111;display:flex;min-height:100vh;align-items:center;justify-content:center}
    .card{max-width:720px;background:#fff;padding:28px;border-radius:12px;box-shadow:0 10px 30px rgba(2,6,23,0.08);text-align:center}
    h1{margin:0 0 8px;font-size:24px}
    p{color:#444;margin:0 0 18px}
    .btn{display:inline-block;padding:12px 20px;border-radius:10px;background:#0070ba;color:#fff;text-decoration:none;font-weight:700;border:0;cursor:pointer}
    .small{font-size:13px;color:#666;margin-top:12px}
  </style>
</head>
<body>
  <div class="card">
    <h1>Apóyame — Donación</h1>
    <p>Si quieres ayudarme a seguir creando contenido y manteniendo el proyecto, puedes donar con PayPal.</p>

    <!-- Opción 1: formulario de PayPal simple (usa tu email como 'business') -->
    <form action="https://www.paypal.com/donate" method="post" target="_blank" style="margin-bottom:12px">
      <!-- Reemplaza el email si lo necesitas -->
      <input type="hidden" name="business" value="kenetmadrid6@gmail.com">
      <input type="hidden" name="currency_code" value="USD">
      <button class="btn" type="submit">Donar con PayPal</button>
    </form>

    <!-- Opción 2: enlace directo a PayPal.Me (si tienes configurado) -->
    <!-- <a class="btn" href="https://www.paypal.me/tuUsuario" target="_blank">Donar con PayPal.Me</a> -->

    <div class="small">PayPal puede cobrar comisiones. Asegúrate de revisar la confirmación del pago.</div>
  </div>
</body>
</html>
