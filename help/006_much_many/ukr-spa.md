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

<h3>Багато, мало</h3>

<table class="esTbl">
  <tr>
    <th></th>
    <th>Багато</th>
    <th>Мало</th>
  </tr>
  <tr>
    <td><span class="esGray">він</span></td>
    <td><span class="esRed">mucho</span> pan</td>
    <td><span class="esRed">poco</span> pan</td>
  </tr>
  <tr>
    <td><span class="esGray">вона</span></td>
    <td><span class="esRed">mucha</span> sal</td>
    <td><span class="esRed">poca</span> sal</td>
  </tr>
  <tr>
    <td><span class="esGray">вони</span></td>
    <td><span class="esRed">muchos</span> platos<br><span class="esRed">muchas</span> sillas</td>
    <td><span class="esRed">pocos</span> platos<br><span class="esRed">pocas</span> sillas</td>
  </tr>
</table>

<ul>
  <li>з дієсловом не змінюється: canto <span class="esRed">mucho</span></li>
  <li>однина: la gente, la comida, el dinero</li>
  <li>багато новин – muchas noticias</li>
  <li>un poco de – трохи</li>
</ul>
