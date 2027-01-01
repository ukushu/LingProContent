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

<h3>До того як: antes de que</h3>

<table class="esTbl">
  <tr>
    <th></th>
    <th>-ar</th>
    <th>-er, -ir</th>
  </tr>
  <tr>
    <td><span class="esGray">yo</span></td>
    <td>cant<span class="esRed">ara</span></td>
    <td>sal<span class="esRed">iera</span></td>
  </tr>
  <tr>
    <td><span class="esGray">tú</span></td>
    <td>cant<span class="esRed">aras</span></td>
    <td>sal<span class="esRed">ieras</span></td>
  </tr>
  <tr>
    <td><span class="esGray">él, ella</span></td>
    <td>cant<span class="esRed">ara</span></td>
    <td>sal<span class="esRed">iera</span></td>
  </tr>
  <tr>
    <td><span class="esGray">ellos, ellas</span></td>
    <td>cant<span class="esRed">aran</span></td>
    <td>sal<span class="esRed">ieran</span></td>
  </tr>
</table>

<ul>
  <li>та сама особа: <span class="esRed">antes de</span> + інфінітив</li>
  <li>основа як у минулому часі: tuvieron – tuv<span class="esRed">iera</span></li>
</ul>
