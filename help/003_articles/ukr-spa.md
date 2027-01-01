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

<h3 id="articles">Артиклі й рід</h3>

<table class="esTbl">
  <tr>
    <th></th>
    <th>Відомий</th>
    <th>Багато</th>
    <th>Якийсь один</th>
  </tr>
  <tr>
    <td>чоловічий</td>
    <td><span class="esRed">el</span> gato</td>
    <td><span class="esRed">los</span> gatos</td>
    <td><span class="esRed">un</span> gato</td>
  </tr>
  <tr>
    <td>жіночий</td>
    <td><span class="esRed">la</span> rosa</td>
    <td><span class="esRed">las</span> rosas</td>
    <td><span class="esRed">una</span> rosa</td>
  </tr>
</table>

<ul>
  <li>-o зазвичай чоловічий, -a, -ción, -dad жіночий</li>
  <li>винятки: <span class="esRed">la</span> mano, <span class="esRed">el</span> día, <span class="esRed">el</span> problema, <span class="esRed">el</span> mapa</li>
  <li>багато: голосна + s, приголосна + es: flor – flor<span class="esRed">es</span></li>
  <li>a + el = <span class="esRed">al</span>, de + el = <span class="esRed">del</span></li>
</ul>

<h3 id="professions">Професії</h3>

<table class="esTbl">
  <tr>
    <th>Він</th>
    <th>Вона</th>
    <th></th>
  </tr>
  <tr>
    <td>-o</td>
    <td>-<span class="esRed">a</span></td>
    <td>cocinero – cociner<span class="esRed">a</span></td>
  </tr>
  <tr>
    <td>-or</td>
    <td>-or<span class="esRed">a</span></td>
    <td>pintor – pintor<span class="esRed">a</span></td>
  </tr>
  <tr>
    <td>-ista, -e</td>
    <td>так само</td>
    <td>el pianista – la pianista<br>el cantante – la cantante</td>
  </tr>
</table>

<ul>
  <li>без un, una: soy <span class="esRed">cocinero</span></li>
  <li>працювати ким: trabajar <span class="esRed">como</span></li>
  <li>вчитися на кого: estudiar <span class="esRed">para ser</span></li>
</ul>
