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

<h3 id="modal">Могти, мусити, хотіти</h3>

<table class="esTbl">
  <tr>
    <td><span class="esRed">poder</span></td>
    <td>могти, вміти</td>
    <td>puedo cantar</td>
  </tr>
  <tr>
    <td><span class="esRed">deber</span></td>
    <td>бути повинним</td>
    <td>debo cantar</td>
  </tr>
  <tr>
    <td><span class="esRed">debería</span></td>
    <td>слід, варто</td>
    <td>debería cantar</td>
  </tr>
  <tr>
    <td><span class="esRed">querer</span></td>
    <td>хотіти</td>
    <td>quiero cantar</td>
  </tr>
  <tr>
    <td><span class="esRed">necesitar</span></td>
    <td>потребувати</td>
    <td>necesito cantar</td>
  </tr>
</table>

<ul>
  <li>після них інфінітив, нічого між ними</li>
  <li>заперечення на початку: <span class="esRed">no</span> puedo cantar</li>
  <li>займенник: <span class="esRed">lo</span> puedo cantar = puedo cantar<span class="esRed">lo</span></li>
</ul>

<h3 id="should">Debería: слід</h3>

<table class="esTbl">
  <tr>
    <td><span class="esGray">yo</span></td>
    <td>deber<span class="esRed">ía</span></td>
  </tr>
  <tr>
    <td><span class="esGray">tú</span></td>
    <td>deber<span class="esRed">ías</span></td>
  </tr>
  <tr>
    <td><span class="esGray">él, ella</span></td>
    <td>deber<span class="esRed">ía</span></td>
  </tr>
  <tr>
    <td><span class="esGray">nosotros</span></td>
    <td>deber<span class="esRed">íamos</span></td>
  </tr>
  <tr>
    <td><span class="esGray">ellos, ellas</span></td>
    <td>deber<span class="esRed">ían</span></td>
  </tr>
</table>
