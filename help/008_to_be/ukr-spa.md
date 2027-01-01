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

<h3>Бути: ser чи estar</h3>

<table class="esTbl">
  <tr>
    <td><span class="esRed">ser</span></td>
    <td>хто, який<br><span class="esGray">професія, риса, чия річ</span></td>
    <td>Ana <span class="esRed">es</span> cocinera</td>
  </tr>
  <tr>
    <td><span class="esRed">estar</span></td>
    <td>де, в якому стані<br><span class="esGray">місце, самопочуття</span></td>
    <td>Ana <span class="esRed">está</span> cansada</td>
  </tr>
</table>

<table class="esTbl" data-cell="">
  <tr>
    <th></th>
    <th>ser</th>
    <th>estar</th>
  </tr>
  <tr>
    <td class="t1">Майбутнє</td>
    <td class="t1">seré, serás, será, seremos, serán</td>
    <td class="t1">estaré, estarás, estará, estaremos, estarán</td>
  </tr>
  <tr>
    <td class="t2">Теперішнє</td>
    <td class="t2">soy, eres, es, somos, son</td>
    <td class="t2">estoy, estás, está, estamos, están</td>
  </tr>
  <tr>
    <td class="t3">Минуле</td>
    <td class="t3">era, eras, era, éramos, eran</td>
    <td class="t3">estaba, estabas, estaba, estábamos, estaban<br><span class="esGray">або</span> estuve, estuviste, estuvo, estuvimos, estuvieron</td>
  </tr>
</table>

<p><span class="esGray">Особи по черзі: yo, tú, él, nosotros, ellos</span></p>
