<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>CONTRATO DE PRÉSTAMO PREMIUM</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
<style>
:root{--verde:#0a9c4a; --oro:#d4af37; --gris:#1a1a1a}
body{font-family:'Poppins',sans-serif;background:linear-gradient(135deg,#0a9c4a 0%,#064e2d 100%);padding:20px;margin:0;min-height:100vh}
.box{max-width:850px;margin:20px auto;background:white;border-radius:20px;box-shadow:0 20px 60px rgba(0,0,0,0.3);overflow:hidden;border:3px solid var(--oro)}
.header{background:linear-gradient(135deg,var(--verde),#0d6e3a);color:white;padding:35px;text-align:center}
.header h1{font-family:'Playfair Display',serif;font-size:28px;margin:0;letter-spacing:1px}
.header p{opacity:0.9;margin:8px 0 0;font-size:13px}
.contenido{padding:35px}
h2{color:var(--verde);font-family:'Playfair Display',serif;font-size:18px;border-left:4px solid var(--oro);padding-left:12px;margin:25px 0 15px}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:18px}
input{width:100%;padding:13px;border:1.5px solid #ddd;border-radius:10px;font-size:14px;transition:0.3s}
input:focus{border-color:var(--verde);box-shadow:0 0 0 3px rgba(10,156,74,0.1);outline:none}
.contrato{background:#f8f9fa;border:1.5px solid #e0e0e0;padding:25px;border-radius:12px;font-size:14px;line-height:1.8;text-align:justify}
.contrato b{color:var(--verde)}
.firmas{display:grid;grid-template-columns:1fr 1fr 1fr;gap:20px;margin-top:25px}
.firma-card{background:#fdfdfd;border:2px solid #eee;border-radius:14px;padding:20px;text-align:center;transition:0.3s}
.firma-card:hover{border-color:var(--verde);transform:translateY(-3px)}
.firma-card .titulo{font-weight:600;color:var(--gris);font-size:13px;margin-bottom:8px}
.sello{border:2px dashed var(--oro);color:var(--oro);font-weight:bold;padding:10px;border-radius:10px;margin-top:12px;font-size:12px;background:rgba(212,175,55,0.05)}
canvas{border:2px dashed var(--verde);border-radius:10px;width:100%;height:140px;background:white;cursor:crosshair}
.btn{background:linear-gradient(135deg,var(--verde),#0d6e3a);color:white;padding:16px;width:100%;border:none;border-radius:12px;font-size:16px;font-weight:600;cursor:pointer;margin-top:25px;box-shadow:0 8px 20px rgba(10,156,74,0.3);transition:0.3s}
.btn:hover{transform:translateY(-2px);box-shadow:0 12px 30px rgba(10,156,74,0.4)}
.footer{font-size:11px;color:#777;text-align:center;margin-top:20px}
@media(max-width:750px){.form-grid,.firmas{grid-template-columns:1fr}}
</style>
</head>
<body>
<div class="box">
  <div class="header">
    <h1>CONTRATO DE PRÉSTAMO PERSONAL</h1>
    <p>Documento con Firma Electrónica Certificada</p>
  </div>

  <div class="contenido">
    <h2>DATOS DEL PRÉSTAMO</h2>
    <div class="form-grid">
      <div><label>Nombre Completo del Cliente</label><input id="nom" placeholder="JUAN PEREZ GARCIA"></div>
      <div><label>Correo Electrónico</label><input id="email" placeholder="cliente@gmail.com"></div>
      <div><label>Monto del Préstamo</label><input id="montant" placeholder="1.000.000 XAF"></div>
      <div><label>Tasa de Interés</label><input id="taux" placeholder="5% Anual"></div>
      <div><label>Plazo de Devolución</label><input id="duree" placeholder="12 Meses"></div>
      <div><label>Fecha</label><input id="fecha" readonly></div>
    </div>

    <h2>CLÁUSULAS DEL CONTRATO</h2>
    <div class="contrato" id="texto-contrato">
      Entre las partes: <b>EMILIO BOTÍN GARCIA</b>, en calidad de PRESTAMISTA, y <b><span id="c_nom">_________________</span></b>, en calidad de PRESTATARIO.<br><br>
      Por el presente contrato, el PRESTAMISTA otorga al PRESTATARIO la cantidad de <b><span id="c_montant">___________</span></b> con una tasa de interés del <b><span id="c_taux">_____</span></b> a devolver en un plazo de <b><span id="c_duree">_____</span></b>.<br><br>
      Ambas partes acuerdan los términos y condiciones aquí expuestos. La firma electrónica del PRESTATARIO tiene validez como aceptación total del contrato.<br><br>
      <b>Fecha de Emisión:</b> <span id="c_fecha"></span>
    </div>

    <h2>FIRMAS Y AUTENTICACIÓN</h2>
    <div class="firmas">
      <div class="firma-card">
        <div class="titulo">PRESTAMISTA</div>
        <div style="font-weight:600">Emilio Botín Garcia</div>
        <div class="sello">SELLO OFICIAL</div>
      </div>
      <div class="firma-card">
        <div class="titulo">NOTARIO CERTIFICADOR</div>
        <div style="font-weight:600">Gonzalez Maëva</div>
        <div class="sello">SELLO + TIMBRE NOTARIAL</div>
      </div>
      <div class="firma-card">
        <div class="titulo">PRESTATARIO - FIRMA ELECTRÓNICA</div>
        <canvas id="signature-pad"></canvas>
        <button type="button" onclick="clearSignature()" style="background:none;border:none;color:var(--verde);font-size:12px;margin-top:6px;cursor:pointer">Limpiar firma</button>
      </div>
    </div>

    <button class="btn" onclick="enviar()">✨ Generar Contrato y Enviar</button>
    <p class="footer">Este documento genera un registro con fecha y hora. Válido como comprobante de acuerdo.</p>
  </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/signature_pad@4.1.7/dist/signature_pad.umd.min.js"></script>
<script>
const canvas = document.getElementById('signature-pad');
const signaturePad = new SignaturePad(canvas, {penColor: '#0a9c4a', backgroundColor: 'rgb(255,255,255)'});
document.getElementById("fecha").value = new Date().toLocaleDateString("es-ES");
document.getElementById("c_fecha").innerText = new Date().toLocaleDateString("es-ES");

function clearSignature(){ signaturePad.clear(); }

function actualizarTexto(){
  document.getElementById("c_nom").innerText = document.getElementById("nom").value.toUpperCase() || "_________________";
  document.getElementById("c_montant").innerText = document.getElementById("montant").value || "___________";
  document.getElementById("c_taux").innerText = document.getElementById("taux").value || "_____";
  document.getElementById("c_duree").innerText = document.getElementById("duree").value || "_____";
}
["nom","montant","taux","duree"].forEach(id => document.getElementById(id).addEventListener('input', actualizarTexto));

function enviar(){
  if(signaturePad.isEmpty()){ alert("El cliente debe firmar en la zona designada"); return; }
  actualizarTexto();
  let signatureData = signaturePad.toDataURL("image/png");
  let mensaje = `*CONTRATO PREMIUM FIRMADO*\n\nCliente: ${document.getElementById("nom").value}\nMonto: ${document.getElementById("montant").value}\nPrestamista: Emilio Botin Garcia\nNotario: Gonzalez Maevea\n\nFirma electronica adjunta.`;
  window.open(`https://wa.me/?text=${encodeURIComponent(mensaje)}`);
  alert("Contrato generado con éxito. Se abrió WhatsApp para enviar el comprobante.");
}
</script>
</body>
</html>
