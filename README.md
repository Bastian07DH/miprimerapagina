<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Infografía Interactiva</title>

<style>

/* =======================
   RESET Y BASE
======================= */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, Helvetica, sans-serif;
  background: #f5f7fa;
  color: #333;
}

/* =======================
   CONTENEDOR
======================= */
.infografia {
  padding: 2rem 1.2rem;
  max-width: 900px;
  margin: auto;
}

.infografia h1 {
  text-align: center;
  margin-bottom: 1rem;
}

/* INTRODUCCIÓN */
.intro {
  text-align: center;
  font-size: 0.95rem;
  color: #555;
  margin-bottom: 2rem;
  line-height: 1.5;
}

/* =======================
   LISTA
======================= */
.lista {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

/* =======================
   ITEM
======================= */
.item {
  display: flex;
  align-items: center;
  gap: 1.2rem;
  padding: 1.2rem;
  background: white;
  border-radius: 12px;
  transition: all 0.4s ease-in-out;
  cursor: pointer;
}

.item:hover {
  transform: translateY(-5px);
}

/* =======================
   ICONO INTERACTIVO
======================= */
.icono {
  position: relative;
  width: 60px;
  height: 60px;
  min-width: 60px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  border-radius: 50%;
  color: white;
  overflow: hidden;
  z-index: 1;
}

.icono::before,
.icono::after {
  content: "";
  position: absolute;
  width: 100%;
  height: 100%;
  background: #6C63FF;
  border-radius: 50%;
  transition: all 0.4s ease-in-out;
}

.icono::before {
  clip-path: inset(0 50% 0 0);
}

.icono::after {
  clip-path: inset(0 0 0 50%);
  transform: rotate(-180deg);
}

.item:hover .icono::after {
  transform: rotate(0deg);
}

/* =======================
   CONTENIDO
======================= */
.contenido h2 {
  font-size: 1.1rem;
  margin-bottom: 0.3rem;
  position: relative;
}

/* LÍNEA ONDULADA */
.contenido h2::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: -5px;
  width: 100%;
  height: 6px;

  /* 🔵 Puedes cambiar este SVG */
  background-image: url("data:image/svg+xml;base64,PHN2ZyB3aWR0aD0nMTAwJyBoZWlnaHQ9JzYnIHhtbG5zPSdodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2Zyc+PHBhdGggZD0nTTAgMyBRNSA2IDEwIDMgVCAyMCAzIFQzMCAzIFQ0MCAzIFQ1MCAzIFQ2MCAzIFQ3MCAzIFQ4MCAzIFQ5MCAzIFQxMDAgMycgZmlsbD0nbm9uZScgc3Ryb2tlPSIjNkM2M0ZGIiBzdHJva2Utd2lkdGg9JzInLz48L3N2Zz4=");
  
  background-repeat: repeat-x;
  background-size: contain;
  opacity: 0;
}

@keyframes onda {
  from { background-position: 0 0; }
  to { background-position: 100px 0; }
}

.item:hover h2::after {
  opacity: 1;
  animation: onda 2s linear infinite;
}

.contenido p {
  font-size: 0.9rem;
  color: #555;
}

/* =======================
   CRÉDITOS
======================= */
.creditos {
  text-align: center;
  margin-top: 3rem;
  padding-top: 1rem;
  font-size: 0.85rem;
  color: #777;
  border-top: 1px solid #ddd;
}

/* =======================
   RESPONSIVE
======================= */
@media (min-width: 768px) {
  .contenido h2 {
    font-size: 1.3rem;
  }

  .contenido p {
    font-size: 1rem;
  }
}

</style>
</head>

<body>

<section class="infografia">
  <h1>Top 5 Hallazgos del Aprendizaje</h1>

  <p class="intro">
    Este estudio analiza cómo los diferentes estilos de aprendizaje influyen en el rendimiento académico de estudiantes de ciencias de la salud. Los resultados evidencian que la combinación de enfoques prácticos, colaborativos e intuitivos permite optimizar la comprensión y mejorar significativamente las ganancias de aprendizaje.
  </p>

  <ol class="lista">
    
    <li class="item">
      <div class="icono">1</div>
      <div class="contenido">
        <h2>Aprender haciendo</h2>
        <p>El aprendizaje kinestésico mejora la comprensión y retención.</p>
      </div>
    </li>

    <li class="item">
      <div class="icono">2</div>
      <div class="contenido">
        <h2>Estilo multimodal</h2>
        <p>Combinar varios estilos potencia el rendimiento académico.</p>
      </div>
    </li>

    <li class="item">
      <div class="icono">3</div>
      <div class="contenido">
        <h2>Aprendizaje activo</h2>
        <p>Participar y colaborar genera mejores resultados.</p>
      </div>
    </li>

    <li class="item">
      <div class="icono">4</div>
      <div class="contenido">
        <h2>Pensamiento intuitivo</h2>
        <p>La creatividad y lo abstracto favorecen el aprendizaje.</p>
      </div>
    </li>

    <li class="item">
      <div class="icono">5</div>
      <div class="contenido">
        <h2>Evitar exceso de reflexión</h2>
        <p>Demasiado análisis sin acción reduce el rendimiento.</p>
      </div>
    </li>

  </ol>

  <div class="creditos">
    Diseñado por Sebastian Mauricio Castillo Huaman
  </div>

</section>

</body>
</html>