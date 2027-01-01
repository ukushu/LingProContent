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

<h3 id="gustar">Gustar: подобатися</h3>

<table class="esTbl">
  <tr>
    <td>мені</td>
    <td>A mí <span class="esRed">me</span></td>
  </tr>
  <tr>
    <td>тобі</td>
    <td>A ti <span class="esRed">te</span></td>
  </tr>
  <tr>
    <td>йому, їй</td>
    <td>A él, a ella <span class="esRed">le</span></td>
  </tr>
  <tr>
    <td>нам</td>
    <td>A nosotros <span class="esRed">nos</span></td>
  </tr>
  <tr>
    <td>їм</td>
    <td>A ellos, a ellas <span class="esRed">les</span></td>
  </tr>
</table>

<table class="esTbl" data-cell="">
  <tr>
    <td class="t1">Майбутнє</td>
    <td class="t1">gustará</td>
  </tr>
  <tr>
    <td class="t2">Теперішнє</td>
    <td class="t2">gusta</td>
  </tr>
  <tr>
    <td class="t3">Минуле</td>
    <td class="t3">gustaba <span class="esGray">або</span> gustó</td>
  </tr>
</table>

<ul>
  <li>з дієсловом завжди однина: me gusta cantar</li>
  <li>кілька предметів: me gusta<span class="esRed">n</span> las rosas</li>
  <li>a mí, a ti можна не казати</li>
</ul>

<h3 id="would">Хотілося б</h3>

<table class="esTbl">
  <tr>
    <td>мені</td>
    <td><span class="esRed">me gustaría</span></td>
  </tr>
  <tr>
    <td>тобі</td>
    <td><span class="esRed">te gustaría</span></td>
  </tr>
  <tr>
    <td>йому, їй</td>
    <td><span class="esRed">le gustaría</span></td>
  </tr>
  <tr>
    <td>нам</td>
    <td><span class="esRed">nos gustaría</span></td>
  </tr>
  <tr>
    <td>їм</td>
    <td><span class="esRed">les gustaría</span></td>
  </tr>
</table>

<p>Далі предмет або інфінітив: me gustaría cantar</p>
