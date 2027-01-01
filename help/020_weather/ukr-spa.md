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

<h3>Погода</h3>

<table class="esTbl">
  <tr>
    <td><span class="esRed">hace</span></td>
    <td>calor, frío, sol, viento</td>
  </tr>
  <tr>
    <td><span class="esRed">está</span></td>
    <td>nublado, lluvioso, oscuro</td>
  </tr>
  <tr>
    <td><span class="esRed">hay</span></td>
    <td>niebla, mucha luz</td>
  </tr>
  <tr>
    <td>без них</td>
    <td>hiela, llueve, nieva</td>
  </tr>
</table>

<table class="esTbl" data-cell="">
  <tr>
    <td class="t1">Майбутнє</td>
    <td class="t1">hará</td>
    <td class="t1">estará</td>
    <td class="t1">habrá</td>
  </tr>
  <tr>
    <td class="t2">Теперішнє</td>
    <td class="t2">hace</td>
    <td class="t2">está</td>
    <td class="t2">hay</td>
  </tr>
  <tr>
    <td class="t3">Минуле</td>
    <td class="t3">hacía, hizo</td>
    <td class="t3">estaba, estuvo</td>
    <td class="t3">había, hubo</td>
  </tr>
</table>

<p>Підмета немає. Дуже: hace <span class="esRed">mucho</span> calor, está <span class="esRed">muy</span> nublado</p>
