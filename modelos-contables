# Modulo-Modelos-contables-
Simulardor educativo universitario interactivo

<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Simulador de Modelos Contables — Contabilidad Superior</title>
  <style>
    :root {
      --bg: #f4f6f9;
      --surface: #ffffff;
      --primary: #1e3a5f;
      --primary-light: #e8eef5;
      --accent: #2b6cb0;
      --text: #1f2937;
      --text-muted: #5a6577;
      --border: #d1d9e6;
      --pos: #15803d;
      --pos-bg: #dcfce7;
      --neg: #b91c1c;
      --neg-bg: #fee2e2;
      --neutral: #92400e;
      --neutral-bg: #fef3c7;
      --radius: 10px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding: 20px;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
    }

    header {
      background: var(--primary);
      color: #ffffff;
      padding: 22px 28px;
      border-radius: var(--radius);
      margin-bottom: 20px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
    }

    header h1 {
      font-size: 1.5rem;
      font-weight: 700;
      margin-bottom: 4px;
    }

    header p {
      font-size: 0.92rem;
      opacity: 0.9;
    }

    .context-bar {
      background: var(--surface);
      border: 1px solid var(--border);
      border-left: 5px solid var(--accent);
      border-radius: var(--radius);
      padding: 16px 20px;
      margin-bottom: 20px;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 12px;
      font-size: 0.9rem;
    }

    .context-item strong {
      display: block;
      color: var(--primary);
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.03em;
    }

    .grid-main {
      display: grid;
      grid-template-columns: 340px 1fr;
      gap: 20px;
      align-items: start;
    }

    @media (max-width: 860px) {
      .grid-main {
        grid-template-columns: 1fr;
      }
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 20px;
      box-shadow: 0 1px 4px rgba(0, 0, 0, 0.04);
    }

    .card h2 {
      font-size: 1.08rem;
      color: var(--primary);
      margin-bottom: 14px;
      padding-bottom: 8px;
      border-bottom: 1px solid var(--border);
    }

    .control-group {
      margin-bottom: 18px;
    }

    .control-group label {
      display: block;
      font-weight: 600;
      font-size: 0.92rem;
      margin-bottom: 8px;
      color: var(--primary);
    }

    .segmented {
      display: grid;
      grid-template-columns: 1fr 1fr;
      background: var(--bg);
      padding: 4px;
      border-radius: 8px;
      border: 1px solid var(--border);
      gap: 4px;
    }

    .segmented button {
      border: none;
      background: transparent;
      padding: 9px 10px;
      font-size: 0.86rem;
      font-weight: 600;
      color: var(--text-muted);
      border-radius: 6px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .segmented button.active {
      background: var(--primary);
      color: #ffffff;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.15);
    }

    .segmented button:hover:not(.active) {
      background: var(--primary-light);
      color: var(--primary);
    }

    .model-badge {
      background: var(--primary-light);
      border: 1px solid #c3d4ea;
      border-radius: 8px;
      padding: 12px;
      margin-top: 10px;
      font-size: 0.88rem;
    }

    .model-badge span {
      display: block;
      font-weight: 700;
      color: var(--primary);
      margin-bottom: 3px;
    }

    .results-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      margin-bottom: 20px;
    }

    @media (max-width: 640px) {
      .results-grid {
        grid-template-columns: 1fr;
      }
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.9rem;
    }

    th, td {
      padding: 8px 6px;
      border-bottom: 1px solid #edf2f7;
    }

    th {
      text-align: left;
      color: var(--text-muted);
      font-weight: 600;
      font-size: 0.8rem;
      text-transform: uppercase;
    }

    td.num {
      text-align: right;
      font-variant-numeric: tabular-nums;
      font-weight: 500;
    }

    tr.subtotal td {
      font-weight: 700;
      border-top: 1px solid var(--border);
      background: #f8fafc;
    }

    tr.total td {
      font-weight: 700;
      color: var(--primary);
      border-top: 2px solid var(--primary);
      border-bottom: 2px solid var(--primary);
      background: var(--primary-light);
    }

    .pill {
      display: inline-block;
      padding: 3px 10px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.92rem;
    }

    .pill.pos { background: var(--pos-bg); color: var(--pos); }
    .pill.neg { background: var(--neg-bg); color: var(--neg); }
    .pill.zero { background: var(--neutral-bg); color: var(--neutral); }

    .chart-box {
      margin-top: 10px;
      text-align: center;
    }

    svg {
      width: 100%;
      max-width: 680px;
      height: auto;
      display: block;
      margin: 0 auto;
    }

    .explanation-box {
      margin-top: 16px;
      padding: 14px;
      background: #f8fafc;
      border-radius: 8px;
      border: 1px solid var(--border);
      font-size: 0.9rem;
    }

    .limits-wrapper {
      margin-top: 20px;
    }

    .limits-btn {
      width: 100%;
      text-align: left;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 14px 18px;
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--primary);
      cursor: pointer;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .limits-btn:hover {
      background: var(--primary-light);
    }

    .limits-content {
      display: none;
      background: var(--surface);
      border: 1px solid var(--border);
      border-top: none;
      border-radius: 0 0 var(--radius) var(--radius);
      padding: 18px 20px;
      font-size: 0.9rem;
      color: var(--text);
    }

    .limits-content.open {
      display: block;
    }

    .limits-content ul {
      margin-left: 20px;
      margin-top: 8px;
    }

    .limits-content li {
      margin-bottom: 8px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Simulador de Modelos Contables</h1>
      <p>Asignatura: Contabilidad Superior (3.º Año — Contador Público) | Módulo 2: Parámetros del Modelo Contable</p>
    </header>

    <!-- Datos fijos del caso testigo -->
    <section class="context-bar" aria-label="Datos fijos del caso patrimonial testigo">
      <div class="context-item">
        <strong>Patrimonio Inicial (t₀)</strong>
        Caja: $40.000 | Mercaderías: $60.000 (100 u. a $600)<br />
        Capital Social Inicial: <b>$100.000</b>
      </div>
      <div class="context-item">
        <strong>Contexto Económico Fijo</strong>
        Inflación del período (&pi;): <b>50%</b> (Coef. 1,50)<br />
        Variación específica Mercaderías (v): <b>80%</b> ($1.080/u.)
      </div>
      <div class="context-item">
        <strong>Supuesto Operativo</strong>
        Sin operaciones de compra/venta en el período.<br />
        Las 100 unidades permanecen en existencia al cierre (t₁).
      </div>
    </section>

    <div class="grid-main">
      <!-- Panel de Control: 3 Variables del Modelo -->
      <aside class="card">
        <h2>1. Parámetros del Modelo</h2>

        <div class="control-group">
          <label>1. Unidad de Medida</label>
          <div class="segmented" role="group" aria-label="Unidad de Medida">
            <button type="button" id="btn-um-het" class="active" onclick="setParam('unidad', 'heterogenea')">Heterogénea</button>
            <button type="button" id="btn-um-hom" onclick="setParam('unidad', 'homogenea')">Homogénea</button>
          </div>
        </div>

        <div class="control-group">
          <label>2. Criterio de Medición al Cierre</label>
          <div class="segmented" role="group" aria-label="Criterio de Medición">
            <button type="button" id="btn-cm-his" class="active" onclick="setParam('medicion', 'historico')">Costo Histórico</button>
            <button type="button" id="btn-cm-cor" onclick="setParam('medicion', 'corrientes')">Valores Corrientes</button>
          </div>
        </div>

        <div class="control-group">
          <label>3. Capital a Mantener</label>
          <div class="segmented" role="group" aria-label="Capital a Mantener">
            <button type="button" id="btn-cap-fin" class="active" onclick="setParam('capital', 'financiero')">Financiero</button>
            <button type="button" id="btn-cap-fis" onclick="setParam('capital', 'fisico')">Físico</button>
          </div>
        </div>

        <div class="model-badge" id="model-summary">
          <span>Modelo Seleccionado:</span>
          Contabilidad Tradicional (Moneda Heterogénea, Costo Histórico, Capital Financiero).
        </div>
      </aside>

      <!-- Panel de Resultados Contables -->
      <main class="card">
        <h2>2. Impacto en los Estados Contables al Cierre (t₁)</h2>

        <div class="results-grid">
          <!-- Estado de Situación Patrimonial -->
          <div>
            <table>
              <thead>
                <tr>
                  <th colspan="2">Estado de Situación Patrimonial</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>Caja (Rubro monetario)</td>
                  <td class="num" id="val-caja">$40.000</td>
                </tr>
                <tr>
                  <td>Bienes de Cambio (100 u.)</td>
                  <td class="num" id="val-bienes">$60.000</td>
                </tr>
                <tr class="total">
                  <td>TOTAL ACTIVO</td>
                  <td class="num" id="val-activo">$100.000</td>
                </tr>
                <tr>
                  <td>Capital Social Nominal</td>
                  <td class="num">$100.000</td>
                </tr>
                <tr>
                  <td>Ajuste de Capital (Reexpresión)</td>
                  <td class="num" id="val-ajuste-cap">$0</td>
                </tr>
                <tr>
                  <td>Reserva Mant. Capital Físico</td>
                  <td class="num" id="val-reserva-fis">$0</td>
                </tr>
                <tr>
                  <td>Resultado del Ejercicio</td>
                  <td class="num" id="val-res-pn">$0</td>
                </tr>
                <tr class="total">
                  <td>TOTAL PATRIMONIO NETO</td>
                  <td class="num" id="val-pn-total">$100.000</td>
                </tr>
              </tbody>
            </table>
          </div>

          <!-- Estado de Resultados -->
          <div>
            <table>
              <thead>
                <tr>
                  <th colspan="2">Estado de Resultados del Período</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td>Ventas / Costo de Ventas</td>
                  <td class="num">$0</td>
                </tr>
                <tr>
                  <td>Resultado por Tenencia (RxT)</td>
                  <td class="num" id="val-rxt">$0</td>
                </tr>
                <tr>
                  <td>RECPAM (Exposición a la inflación)</td>
                  <td class="num" id="val-recpam">$0</td>
                </tr>
                <tr class="subtotal">
                  <td>Resultado Neto del Ejercicio</td>
                  <td class="num"><span id="pill-resultado" class="pill zero">$0</span></td>
                </tr>
              </tbody>
            </table>

            <div class="explanation-box" id="pedagogical-note">
              <!-- Nota dinámica explicativa -->
            </div>
          </div>
        </div>

        <!-- Gráfico SVG Comparativo de Composición del PN -->
        <h2>3. Estructura Comparativa del Patrimonio Neto al Cierre</h2>
        <div class="chart-box">
          <svg id="chart-svg" viewBox="0 0 640 220" role="img" aria-label="Gráfico de barras de composición del Patrimonio Neto"></svg>
        </div>
      </main>
    </div>

    <!-- Transparencia Epistemológica: Límites del Modelo -->
    <section class="limits-wrapper">
      <button type="button" class="limits-btn" id="toggle-limits" aria-expanded="false">
        <span>Límites del Modelo (Transparencia Epistemológica y Normativa)</span>
        <span id="limits-arrow">▼ Mostrar</span>
      </button>
      <div class="limits-content" id="limits-panel">
        <p>Este simulador constituye una simplificación didáctica diseñada para aislar el comportamiento teórico de las tres variables de un modelo contable. En la práctica profesional vigente en Argentina, deben considerarse las siguientes limitaciones:</p>
        <ul>
          <li><strong>Valor límite o valor recuperable de los activos (RT N° 54 - NUA):</strong> El simulador aplica directamente el criterio de medición seleccionado (costo histórico o costo de reposición) sin efectuar la comparación obligatoria al cierre con el <em>valor recuperable</em> del activo (el mayor entre su valor neto de realización y su valor de uso), tal como exige la Resolución Técnica N° 54 (Norma Unificada Argentina) y las normas contables profesionales vigentes.</li>
          <li><strong>Impuesto a las ganancias diferido:</strong> No se contempla el reconocimiento de activos o pasivos por impuesto diferido derivados de las diferencias temporarias entre la medición contable (por ejemplo, al aplicar valores corrientes o ajuste por inflación) y la valuación impositiva de los bienes de cambio.</li>
          <li><strong>Simplificación patrimonial y operativa:</strong> Se abstrae la existencia de pasivos monetarios o en especie, tenencia de moneda extranjera y operaciones transaccionales (compras y ventas durante el ejercicio) para focalizar exclusivamente en los resultados por exposición al cambio en el poder adquisitivo de la moneda (RECPAM) y los resultados por tenencia (RxT).</li>
        </ul>
      </div>
    </section>
  </div>

  <script>
    // Constantes fijas del caso testigo
    const CAJA_INICIAL = 40000;
    const BIENES_INICIAL = 60000;
    const CAPITAL_INICIAL = 100000;
    const INFLACION = 0.50;      // 50%
    const VAR_ESPECIFICA = 0.80; // 80%

    // Estado actual de los 3 parámetros del modelo
    const state = {
      unidad: 'heterogenea',   // 'heterogenea' | 'homogenea'
      medicion: 'historico',   // 'historico' | 'corrientes'
      capital: 'financiero'    // 'financiero' | 'fisico'
    };

    function formatCurrency(value) {
      const sign = value < 0 ? '-' : '';
      const absVal = Math.round(Math.abs(value));
      return sign + '$' + absVal.toLocaleString('es-AR');
    }

    function setParam(key, value) {
      state[key] = value;
      updateButtons();
      calculateAndRender();
    }

    function updateButtons() {
      document.getElementById('btn-um-het').classList.toggle('active', state.unidad === 'heterogenea');
      document.getElementById('btn-um-hom').classList.toggle('active', state.unidad === 'homogenea');

      document.getElementById('btn-cm-his').classList.toggle('active', state.medicion === 'historico');
      document.getElementById('btn-cm-cor').classList.toggle('active', state.medicion === 'corrientes');

      document.getElementById('btn-cap-fin').classList.toggle('active', state.capital === 'financiero');
      document.getElementById('btn-cap-fis').classList.toggle('active', state.capital === 'fisico');
    }

    function calculateAndRender() {
      // 1. Medición de Activos al Cierre
      const cajaCierre = CAJA_INICIAL; // Rubro monetario: siempre conserva su valor nominal

      let bienesCierre = BIENES_INICIAL;
      if (state.medicion === 'corrientes') {
        bienesCierre = BIENES_INICIAL * (1 + VAR_ESPECIFICA); // 60.000 * 1.80 = 108.000
      } else if (state.unidad === 'homogenea') {
        bienesCierre = BIENES_INICIAL * (1 + INFLACION);      // 60.000 * 1.50 = 90.000
      }

      const activoTotal = cajaCierre + bienesCierre;

      // 2. Mantenimiento de Capital (Componentes del PN excluyendo resultados)
      const ajusteCapital = (state.unidad === 'homogenea') ? CAPITAL_INICIAL * INFLACION : 0;

      // Reserva por mantenimiento del capital físico (mayor valor específico del bien necesario para reponer capacidad operativa)
      let reservaCapitalFisico = 0;
      if (state.capital === 'fisico') {
        const costoReposicion = BIENES_INICIAL * (1 + VAR_ESPECIFICA); // 108.000
        const baseComparacion = (state.unidad === 'homogenea')
          ? BIENES_INICIAL * (1 + INFLACION) // 90.000
          : BIENES_INICIAL;                  // 60.000

        // Solo se constituye reserva si el bien se mide a valores corrientes (o absorbe la revalorización física)
        if (state.medicion === 'corrientes') {
          reservaCapitalFisico = costoReposicion - baseComparacion;
        }
      }

      // 3. Resultados del Ejercicio
      const recpam = (state.unidad === 'homogenea') ? -(CAJA_INICIAL * INFLACION) : 0;

      let rxt = 0;
      if (state.medicion === 'corrientes' && state.capital === 'financiero') {
        if (state.unidad === 'homogenea') {
          rxt = BIENES_INICIAL * (VAR_ESPECIFICA - INFLACION); // 60.000 * (0.80 - 0.50) = 18.000
        } else {
          rxt = BIENES_INICIAL * VAR_ESPECIFICA;               // 60.000 * 0.80 = 48.000
        }
      }

      const resultadoTotal = recpam + rxt;
      const pnTotal = CAPITAL_INICIAL + ajusteCapital + reservaCapitalFisico + resultadoTotal;

      // Renderizado numérico en tablas
      document.getElementById('val-caja').textContent = formatCurrency(cajaCierre);
      document.getElementById('val-bienes').textContent = formatCurrency(bienesCierre);
      document.getElementById('val-activo').textContent = formatCurrency(activoTotal);

      document.getElementById('val-ajuste-cap').textContent = formatCurrency(ajusteCapital);
      document.getElementById('val-reserva-fis').textContent = formatCurrency(reservaCapitalFisico);
      document.getElementById('val-res-pn').textContent = formatCurrency(resultadoTotal);
      document.getElementById('val-pn-total').textContent = formatCurrency(pnTotal);

      document.getElementById('val-rxt').textContent = formatCurrency(rxt);
      document.getElementById('val-recpam').textContent = formatCurrency(recpam);

      const pill = document.getElementById('pill-resultado');
      pill.textContent = formatCurrency(resultadoTotal);
      pill.className = 'pill ' + (resultadoTotal > 0 ? 'pos' : (resultadoTotal < 0 ? 'neg' : 'zero'));

      renderNarrative();
      renderChart(CAPITAL_INICIAL, ajusteCapital, reservaCapitalFisico, resultadoTotal);
    }

    function renderNarrative() {
      const umTxt = state.unidad === 'homogenea' ? 'Moneda Homogénea' : 'Moneda Heterogénea';
      const cmTxt = state.medicion === 'corrientes' ? 'Valores Corrientes' : 'Costo Histórico';
      const capTxt = state.capital === 'fisico' ? 'Capital Físico' : 'Capital Financiero';

      let badgeLabel = `${umTxt} + ${cmTxt} + ${capTxt}`;
      if (state.unidad === 'homogenea' && state.medicion === 'corrientes' && state.capital === 'financiero') {
        badgeLabel += ' (Modelo Vigente NCP / RT 54)';
      } else if (state.unidad === 'heterogenea' && state.medicion === 'historico' && state.capital === 'financiero') {
        badgeLabel += ' (Contabilidad Tradicional)';
      }

      document.getElementById('model-summary').innerHTML = `<span>Combinación Activa:</span>${badgeLabel}`;

      let note = '';
      if (state.capital === 'fisico' && state.medicion === 'historico') {
        note = '<strong>Observación teórica:</strong> El mantenimiento de Capital Físico requiere medir los bienes operativos a Valores Corrientes (costo de reposición). Al mantener Costo Histórico, no se reconoce la revalorización física de las mercaderías.';
      } else if (state.unidad === 'homogenea' && state.medicion === 'corrientes' && state.capital === 'financiero') {
        note = '<strong>Análisis del modelo vigente:</strong> Se reconoce el RECPAM negativo (-$20.000) por mantener efectivo expuesto a la inflación y un Resultado por Tenencia real positivo (+$18.000) porque el precio específico del bien (+80%) superó a la inflación (+50%).';
      } else if (state.unidad === 'heterogenea' && state.medicion === 'corrientes' && state.capital === 'financiero') {
        note = '<strong>Distorsión por moneda nominal:</strong> Al no ajustar por inflación, se omite la pérdida por tenencia de efectivo (RECPAM) y se sobreestima la ganancia por tenencia (+$48.000) mezclando inflación con variación específica.';
      } else if (state.unidad === 'homogenea' && state.medicion === 'historico' && state.capital === 'financiero') {
        note = '<strong>Costo histórico reexpresado:</strong> Las mercaderías se ajustan por inflación ($90.000) sin generar RxT, pero se reconoce la pérdida real de poder adquisitivo de la caja (-$20.000 de RECPAM).';
      } else if (state.capital === 'fisico' && state.medicion === 'corrientes') {
        note = '<strong>Efecto del Capital Físico:</strong> El mayor valor de las mercaderías por encima del capital mantenido no se considera ganancia distribuible, sino una <em>Reserva por Mantenimiento de Capital Físico</em> dentro del Patrimonio Neto.';
      } else {
        note = '<strong>Contabilidad Tradicional:</strong> Bajo el principio de costo histórico en moneda nominal y sin transacciones, el patrimonio permanece inalterado en $100.000, ocultando tanto el deterioro monetario como la valorización de los bienes.';
      }

      document.getElementById('pedagogical-note').innerHTML = note;
    }

    function renderChart(capNom, ajCap, resFis, resEj) {
      const svg = document.getElementById('chart-svg');
      const items = [
        { label: 'Capital Nominal', val: capNom, color: '#1e3a5f' },
        { label: 'Ajuste Capital', val: ajCap, color: '#3b82f6' },
        { label: 'Reserva Cap. Físico', val: resFis, color: '#0d9488' },
        { label: 'Resultado Ejercicio', val: resEj, color: resEj >= 0 ? '#16a34a' : '#dc2626' }
      ];

      const maxAbs = 110000;
      const zeroY = 145;
      const scale = 115 / maxAbs;
      const barWidth = 90;
      const gap = 55;
      const startX = 65;

      let html = `
        <line x1="35" y1="${zeroY}" x2="610" y2="${zeroY}" stroke="#94a3b8" stroke-width="1.5" />
        <text x="30" y="${zeroY + 4}" font-size="11" fill="#64748b" text-anchor="end">$0</text>
      `;

      items.forEach((item, idx) => {
        const x = startX + idx * (barWidth + gap);
        const h = Math.abs(item.val) * scale;
        const y = item.val >= 0 ? zeroY - h : zeroY;
        const labelY = item.val >= 0 ? y - 6 : y + h + 14;

        html += `
          <rect x="${x}" y="${y}" width="${barWidth}" height="${Math.max(h, 2)}" fill="${item.color}" rx="4" />
          <text x="${x + barWidth / 2}" y="${labelY}" font-size="12" font-weight="700" fill="#1e293b" text-anchor="middle">
            ${formatCurrency(item.val)}
          </text>
          <text x="${x + barWidth / 2}" y="205" font-size="11.5" font-weight="600" fill="#475569" text-anchor="middle">
            ${item.label}
          </text>
        `;
      });

      svg.innerHTML = html;
    }

    // Desplegable Límites del Modelo
    document.getElementById('toggle-limits').addEventListener('click', function () {
      const panel = document.getElementById('limits-panel');
      const arrow = document.getElementById('limits-arrow');
      const isOpen = panel.classList.toggle('open');
      this.setAttribute('aria-expanded', isOpen);
      arrow.textContent = isOpen ? '▲ Ocultar' : '▼ Mostrar';
    });

    // Inicialización
    calculateAndRender();
  </script>
</body>
</html>
