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

<h3>Цей, той</h3>

<table class="esTbl">
  <tr>
    <th></th>
    <th>Цей</th>
    <th>Той</th>
    <th>Он той</th>
  </tr>
  <tr>
    <td><span class="esGray">він</span></td>
    <td><span class="esRed">este</span></td>
    <td><span class="esRed">ese</span></td>
    <td><span class="esRed">aquel</span></td>
  </tr>
  <tr>
    <td><span class="esGray">вона</span></td>
    <td><span class="esRed">esta</span></td>
    <td><span class="esRed">esa</span></td>
    <td><span class="esRed">aquella</span></td>
  </tr>
  <tr>
    <td><span class="esGray">вони</span></td>
    <td><span class="esRed">estos</span><br><span class="esRed">estas</span></td>
    <td><span class="esRed">esos</span><br><span class="esRed">esas</span></td>
    <td><span class="esRed">aquellos</span><br><span class="esRed">aquellas</span></td>
  </tr>
</table>

<ul>
  <li>про щось без назви: <span class="esRed">esto</span> – це, <span class="esRed">eso</span> – те</li>
  <li>можна без іменника: esta es mía – ця моя</li>
</ul>
