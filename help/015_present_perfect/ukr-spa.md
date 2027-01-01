<style>
  table {
    border-collapse: collapse;
  }

  table.esTbl th {
    padding: 5px;
    vertical-align: middle;
  }

  table.esTbl td {
    border: 1px solid white;
    padding: 5px 8px;
    vertical-align: middle;
  }

  .esRed {
    color: #C85050;
    font-weight: bold;
  }

  .esGray {
    color: #AAAAAA;
  }

  /* сайт вписує в data-cell клітинку часу фрази: перша цифра час, друга вид (запитання, ствердження, заперечення) */
  table.esTbl[data-cell^="1"] .t1,
  table.esTbl[data-cell^="2"] .t2,
  table.esTbl[data-cell^="3"] .t3,
  table.esTbl[data-cell$="1"] .k1,
  table.esTbl[data-cell$="2"] .k2,
  table.esTbl[data-cell$="3"] .k3 {
    background: rgba(0, 140, 0, 0.3);
  }

  /* телефон: щоб таблиця влізла без прокрутки вбік */
  @media (max-width: 500px) {
    table.esTbl {
      font-size: 13px;
    }

    table.esTbl th, table.esTbl td {
      padding: 4px;
    }
  }
</style>

<!-- Кожна тема починається з <h3 id="…">. Сайт показує лише ті теми, що стосуються фрази. -->

<h3 id="perfect">Вже зроблено: haber + -do</h3>

<table class="esTbl">
  <tr>
    <td><span class="esGray">yo</span></td>
    <td><span class="esRed">he</span></td>
  </tr>
  <tr>
    <td><span class="esGray">tú</span></td>
    <td><span class="esRed">has</span></td>
  </tr>
  <tr>
    <td><span class="esGray">él, ella</span></td>
    <td><span class="esRed">ha</span></td>
  </tr>
  <tr>
    <td><span class="esGray">nosotros</span></td>
    <td><span class="esRed">hemos</span></td>
  </tr>
  <tr>
    <td><span class="esGray">ellos, ellas</span></td>
    <td><span class="esRed">han</span></td>
  </tr>
</table>

<ul>
  <li>-ar: cant<span class="esRed">ado</span></li>
  <li>-er, -ir: cos<span class="esRed">ido</span>, sal<span class="esRed">ido</span></li>
  <li>вже – <span class="esRed">ya</span>, ще не – <span class="esRed">todavía no</span>: todavía no he cantado</li>
  <li>між he та -do нічого не стоїть: <span class="esRed">lo</span> he cantado</li>
  <li>-do не змінюється</li>
</ul>

<h3 id="participles">Особливі форми на -do</h3>

<table class="esTbl">
  <tr>
    <td>hacer</td>
    <td><span class="esRed">hecho</span></td>
    <td>ver</td>
    <td><span class="esRed">visto</span></td>
  </tr>
  <tr>
    <td>escribir</td>
    <td><span class="esRed">escrito</span></td>
    <td>poner</td>
    <td><span class="esRed">puesto</span></td>
  </tr>
  <tr>
    <td>abrir</td>
    <td><span class="esRed">abierto</span></td>
    <td>decir</td>
    <td><span class="esRed">dicho</span></td>
  </tr>
  <tr>
    <td>volver</td>
    <td><span class="esRed">vuelto</span></td>
    <td>romper</td>
    <td><span class="esRed">roto</span></td>
  </tr>
</table>

<p>Між голосними наголос: caer – ca<span class="esRed">í</span>do</p>
