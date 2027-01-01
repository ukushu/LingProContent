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

<h3 id="adjectives">Прикметники</h3>

<table class="esTbl">
  <tr>
    <th></th>
    <th>Він</th>
    <th>Вона</th>
    <th>Вони</th>
  </tr>
  <tr>
    <td>-o</td>
    <td>blanc<span class="esRed">o</span></td>
    <td>blanc<span class="esRed">a</span></td>
    <td>blanc<span class="esRed">os</span>, blanc<span class="esRed">as</span></td>
  </tr>
  <tr>
    <td>-e</td>
    <td>dulc<span class="esRed">e</span></td>
    <td>dulc<span class="esRed">e</span></td>
    <td>dulc<span class="esRed">es</span></td>
  </tr>
  <tr>
    <td>приголосна</td>
    <td>fácil</td>
    <td>fácil</td>
    <td>fácil<span class="esRed">es</span></td>
  </tr>
</table>

<ul>
  <li>зазвичай після іменника: la casa <span class="esRed">blanca</span></li>
  <li>з ser і estar теж узгоджуються: ellas son <span class="esRed">altas</span></li>
</ul>

<h3 id="comparative">Порівняння: більший за</h3>

<table class="esTbl">
  <tr>
    <td>більш</td>
    <td><span class="esRed">más</span> rico <span class="esRed">que</span> él</td>
  </tr>
  <tr>
    <td>менш</td>
    <td><span class="esRed">menos</span> rico <span class="esRed">que</span> él</td>
  </tr>
  <tr>
    <td>такий самий</td>
    <td><span class="esRed">tan</span> rico <span class="esRed">como</span> él</td>
  </tr>
</table>

<ul>
  <li>bueno – <span class="esRed">mejor</span>, malo – <span class="esRed">peor</span></li>
  <li>про вік: <span class="esRed">mayor</span> – старший, <span class="esRed">menor</span> – молодший</li>
  <li>mejor і peor без más, у множині mejor<span class="esRed">es</span>, peor<span class="esRed">es</span></li>
</ul>

<h3 id="superlative">Найбільший</h3>

<table class="esTbl">
  <tr>
    <td><span class="esGray">він</span></td>
    <td><span class="esRed">el más</span> rico</td>
    <td><span class="esRed">el mejor</span></td>
  </tr>
  <tr>
    <td><span class="esGray">вона</span></td>
    <td><span class="esRed">la más</span> rica</td>
    <td><span class="esRed">la mejor</span></td>
  </tr>
  <tr>
    <td><span class="esGray">вони</span></td>
    <td><span class="esRed">los más</span> ricos<br><span class="esRed">las más</span> ricas</td>
    <td><span class="esRed">los mejores</span><br><span class="esRed">las mejores</span></td>
  </tr>
</table>

<p>Від порівняння відрізняється артиклем: más rico – багатший, <span class="esRed">el</span> más rico – найбагатший</p>
