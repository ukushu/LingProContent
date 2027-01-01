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

<h3 id="indefinite">Хтось, щось, ніхто, нічого</h3>

<table class="esTbl">
  <tr>
    <th></th>
    <th>Якийсь</th>
    <th>Жоден</th>
    <th>Усі</th>
  </tr>
  <tr>
    <td>хто</td>
    <td><span class="esRed">alguien</span></td>
    <td><span class="esRed">nadie</span></td>
    <td><span class="esRed">todos</span></td>
  </tr>
  <tr>
    <td>що</td>
    <td><span class="esRed">algo</span></td>
    <td><span class="esRed">nada</span></td>
    <td><span class="esRed">todo</span></td>
  </tr>
  <tr>
    <td>де</td>
    <td><span class="esRed">en algún lugar</span></td>
    <td><span class="esRed">en ningún lugar</span></td>
    <td><span class="esRed">en todas partes</span></td>
  </tr>
</table>

<ul>
  <li>перед чоловічим родом: <span class="esRed">algún</span>, <span class="esRed">ningún</span>, перед жіночим: <span class="esRed">alguna</span>, <span class="esRed">ninguna</span></li>
  <li>todo узгоджується: <span class="esRed">todos</span> los días, <span class="esRed">toda</span> la casa</li>
</ul>

<h3 id="negation">Подвійне заперечення</h3>

<table class="esTbl">
  <tr>
    <td>після дієслова</td>
    <td><span class="esRed">no</span> canto <span class="esRed">nada</span><br><span class="esRed">no</span> llama <span class="esRed">nadie</span></td>
  </tr>
  <tr>
    <td>перед дієсловом</td>
    <td><span class="esRed">nada</span> cambia<br><span class="esRed">nadie</span> llama</td>
  </tr>
</table>

<p>Перед дієсловом no не потрібне.</p>

<h3 id="frequency">Завжди, іноді, ніколи</h3>

<table class="esTbl">
  <tr>
    <td><span class="esRed">siempre</span></td>
    <td>завжди</td>
    <td>siempre canta</td>
  </tr>
  <tr>
    <td><span class="esRed">a menudo</span></td>
    <td>часто</td>
    <td>canta a menudo</td>
  </tr>
  <tr>
    <td><span class="esRed">a veces</span></td>
    <td>іноді</td>
    <td>a veces canta</td>
  </tr>
  <tr>
    <td><span class="esRed">nunca</span></td>
    <td>ніколи</td>
    <td>nunca canta<br>no canta nunca</td>
  </tr>
</table>
