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

<h3 id="hay">Hay: є, лежить, стоїть</h3>

<table class="esTbl" data-cell="">
  <tr>
    <td class="t1">Майбутнє</td>
    <td class="t1"><span class="esRed">habrá</span></td>
  </tr>
  <tr>
    <td class="t2">Теперішнє</td>
    <td class="t2"><span class="esRed">hay</span></td>
  </tr>
  <tr>
    <td class="t3">Минуле</td>
    <td class="t3"><span class="esRed">había</span> <span class="esGray">або</span> <span class="esRed">hubo</span></td>
  </tr>
</table>

<ul>
  <li>одна форма для одного й багатьох: hay un gato, hay gatos</li>
  <li>після hay: un, una або нічого, без el, la</li>
  <li>немає: no hay gatos, no hay <span class="esRed">ningún</span> gato</li>
  <li>відомий предмет: el gato <span class="esRed">está</span> en casa</li>
</ul>

<h3 id="place">Де?</h3>

<table class="esTbl">
  <tr>
    <td><span class="esRed">en</span></td>
    <td>в, на</td>
    <td>en el patio</td>
  </tr>
  <tr>
    <td><span class="esRed">sobre</span></td>
    <td>на <span class="esGray">(зверху)</span></td>
    <td>sobre el piano</td>
  </tr>
  <tr>
    <td><span class="esRed">debajo de</span></td>
    <td>під</td>
    <td>debajo del piano</td>
  </tr>
  <tr>
    <td><span class="esRed">cerca de</span></td>
    <td>біля</td>
    <td>cerca del piano</td>
  </tr>
  <tr>
    <td><span class="esRed">detrás de</span></td>
    <td>за</td>
    <td>detrás del piano</td>
  </tr>
  <tr>
    <td><span class="esRed">dentro de</span></td>
    <td>всередині</td>
    <td>dentro del piano</td>
  </tr>
  <tr>
    <td><span class="esRed">para</span></td>
    <td>для</td>
    <td>para Ana</td>
  </tr>
  <tr>
    <td><span class="esRed">con</span></td>
    <td>з</td>
    <td>con azúcar</td>
  </tr>
  <tr>
    <td><span class="esRed">sin</span></td>
    <td>без</td>
    <td>sin azúcar</td>
  </tr>
</table>

<p>de + el = <span class="esRed">del</span></p>
