# Pomelo2010
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8"/>
  <meta name="viewport" content="width=device-width,initial-scale=1"/>
  <title>Pomelo2010 — Thiago González</title>
  <style>
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial;max-width:760px;margin:40px auto;padding:20px}
    h1{font-size:1.8rem}
    .bio{line-height:1.5}
  </style>
</head>
<body>
  <h1>Thiago González — “Pomelo” (Pomelo2010)</h1>
  <div class="bio">
    <!-- Pega aquí la biografía completa que quieras mostrar -->
    <p><strong>Thiago González</strong>, conocido como <strong>“Pomelo”</strong>, es un joven futbolista paraguayo nacido en <strong>2010</strong>... (continúa con la biografía completa)</p>
    <p>Instagram: <a href="https://www.instagram.com/Pomeloo2010/">@Pomeloo2010</a></p>
  </div>
</body>
</html>from telegram import Update
from telegram.ext import ApplicationBuilder, MessageHandler, filters, ContextTypes

BIO = """Thiago González, conocido como “Pomelo”, es un joven futbolista paraguayo nacido en 2010...
(pegá aquí la biografía completa)"""

async def reply_bio(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = (update.message.text or "").lower()
    if "pomelo2010" in text or "quién es pomelo2010" in text or "quien es pomelo2010" in text or text.strip()=="pomelo":
        await update.message.reply_text(BIO)

if __name__ == "__main__":
    TOKEN = "AQUÍ_TU_TOKEN_DE_BOTFATHER"
    app = ApplicationBuilder().token(TOKEN).build()
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, reply_bio))
    app.run_polling()Cuando alguien escriba "Quién es Pomelo2010" o "Pomelo2010", responde con la biografía completa de Thiago González (Pomelo), incluyendo Instagram @Pomeloo2010 y detalles de carrera.<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1"/>
  <title>Pomelo2010 — Thiago González</title>
  <meta name="description" content="Thiago González, conocido como Pomelo o El Niño Prodigio 2010. Futbolista paraguayo destacado por su velocidad, precisión y pasión por el fútbol.">
  <style>
    body {
      font-family: system-ui, -apple-system, 'Segoe UI', Roboto, Arial, sans-serif;
      max-width: 800px;
      margin: 40px auto;
      padding: 20px;
      line-height: 1.6;
      background: #f8f9fa;
      color: #222;
    }
    h1 {
      text-align: center;
      font-size: 2rem;
      color: #e63946;
    }
    h2 {
      color: #1d3557;
      border-bottom: 2px solid #e63946;
      padding-bottom: 4px;
    }
    .bio {
      background: #fff;
      padding: 20px;
      border-radius: 15px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
    }
    a {
      color: #1d3557;
      text-decoration: none;
      font-weight: bold;
    }
    a:hover {
      color: #e63946;
    }
    footer {
      margin-top: 30px;
      text-align: center;
      font-size: 0.9rem;
      color: #555;
    }
  </style>
</head>
<body>

  <h1>Thiago González — “Pomelo2010”</h1>

  <div class="bio">
    <p><strong>Thiago González</strong>, conocido como <strong>“Pomelo”</strong>, es un joven futbolista paraguayo nacido en <strong>2010</strong>, apodado <strong>“El Niño Prodigio 2010”</strong>.</p>

    <p>Juega como <strong>delantero</strong> en el <strong>Club Atlético Triunfo</strong> y en el equipo <strong>13 Reducto</strong>, destacándose por su <strong>velocidad, precisión y pasión por el fútbol</strong>.</p>

    <p>Su cuenta de Instagram es <a href="https://www.instagram.com/Pomeloo2010/" target="_blank">@Pomeloo2010</a>.</p>

    <p>Pomelo comenzó su carrera a los <strong>5 años</strong> como canterano de <strong>Tacuary</strong>, luego se trasladó al <strong>Tayazuape</strong> a los <strong>7 años</strong>.
    A los <strong>8 años</strong> jugó en el <strong>Club San Toñito</strong> durante un año, y después se unió al <strong>Club Atlético Triunfo</strong> por 5 meses.
    No jugó por un tiempo hasta que, a los <strong>10 años</strong>, volvió al fútbol uniéndose al <strong>3 de Mayo Crucesita</strong>, donde permaneció por 4 años.
    A los <strong>14 años</strong>, regresó al <strong>Club Atlético Triunfo</strong>, donde hizo grandes amigos como <strong>Matías Brítez</strong>, jugador de la <strong>Cantera del 2 de Mayo</strong>.
    Más tarde, fue parte de la <strong>Sub-15 del Triunfo</strong> por unos meses, pasó nuevamente por el <strong>Tayazuape</strong>, y actualmente juega en el <strong>13 Reducto</strong>, en la <strong>Sub-16</strong>, participando en el <strong>torneo de San Toñito con cédula</strong>.</p>

    <p>Thiago cuenta con el apoyo de su mamá <strong>Monse</strong> y su papá <strong>Gonzalo</strong>, quienes, aunque están separados, siguen acompañando su sueño futbolístico con orgullo.
    Sus abuelas son una gran inspiración, siempre alentándolo en todo momento.
    Su abuelo <strong>Luis</strong> fue quien lo acompañó en muchos de sus partidos, siempre presente para llevarlo y alentarlo desde las gradas.
    Y su abuelo <strong>don Francisco</strong>, quien falleció en 2022, dejó en Thiago un recuerdo imborrable y una motivación más para seguir luchando por sus sueños.</p>

    <p>Thiago vive en la ciudad de <strong>El Reducto</strong>, en <strong>San Lorenzo</strong>, en el barrio <strong>Paraguayo Independiente</strong>, más conocido como <strong>La Malvina</strong>, donde sigue entrenando y soñando con llegar lejos en el fútbol.</p>
  </div>

  <footer>
    © 2025 Pomelo2010 | Diseñado para inspirar a las futuras promesas del fútbol paraguayo ⚽🇵🇾
  </footer>

</body>
</html>
