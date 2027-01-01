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

<h3>Наказовий спосіб</h3>

<table class="esTbl">
  <tr>
    <th></th>
    <th>-ar</th>
    <th>-er, -ir</th>
  </tr>
  <tr>
    <td><span class="esGray">ти</span></td>
    <td>cant<span class="esRed">a</span><br>no cant<span class="esRed">es</span></td>
    <td>cos<span class="esRed">e</span><br>no cos<span class="esRed">as</span></td>
  </tr>
  <tr>
    <td><span class="esGray">нехай він</span></td>
    <td>que cant<span class="esRed">e</span></td>
    <td>que cos<span class="esRed">a</span></td>
  </tr>
  <tr>
    <td><span class="esGray">нехай вони</span></td>
    <td>que cant<span class="esRed">en</span></td>
    <td>que cos<span class="esRed">an</span></td>
  </tr>
  <tr>
    <td><span class="esGray">давай</span></td>
    <td>cant<span class="esRed">emos</span></td>
    <td>cos<span class="esRed">amos</span></td>
  </tr>
  <tr>
    <td><span class="esGray">дозволь мені</span></td>
    <td><span class="esRed">déjame</span> cantar<br><span class="esRed">no me dejes</span> cantar</td>
    <td><span class="esRed">déjame</span> coser<br><span class="esRed">no me dejes</span> coser</td>
  </tr>
</table>

<ul>
  <li>займенник після наказу разом, після no окремо: cánta<span class="esRed">lo</span> – no <span class="esRed">lo</span> cantes</li>
  <li>з se: láva<span class="esRed">te</span> – no <span class="esRed">te</span> laves</li>
  <li>poner – <span class="esRed">pon</span>, no <span class="esRed">pongas</span>; traer – trae, no <span class="esRed">traigas</span></li>
</ul>
