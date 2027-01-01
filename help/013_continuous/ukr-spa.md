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

<h3>Дія триває: estar + -ndo</h3>

<table class="esTbl" data-cell="">
  <tr>
    <td class="t1">Майбутнє</td>
    <td class="t1"><span class="esRed">estaré</span>, estarás, estará, estaremos, estarán</td>
    <td class="t1">cant<span class="esRed">ando</span></td>
  </tr>
  <tr>
    <td class="t2">Теперішнє</td>
    <td class="t2"><span class="esRed">estoy</span>, estás, está, estamos, están</td>
    <td class="t2">cant<span class="esRed">ando</span></td>
  </tr>
  <tr>
    <td class="t3">Минуле</td>
    <td class="t3"><span class="esRed">estaba</span>, estabas, estaba, estábamos, estaban</td>
    <td class="t3">cant<span class="esRed">ando</span></td>
  </tr>
</table>

<ul>
  <li>-ar: cant<span class="esRed">ando</span></li>
  <li>-er, -ir: cos<span class="esRed">iendo</span>, sal<span class="esRed">iendo</span></li>
  <li>між голосними <span class="esRed">y</span>: ca<span class="esRed">y</span>endo</li>
  <li>-ir: o – u, e – i: m<span class="esRed">u</span>riendo, p<span class="esRed">i</span>diendo</li>
  <li>-ndo не змінюється</li>
</ul>
