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

<h3 id="when">Коли?</h3>

<table class="esTbl">
  <tr>
    <td>день</td>
    <td><span class="esRed">el</span> sábado<br><span class="esRed">los</span> sábados</td>
    <td>у суботу<br>щосуботи</td>
  </tr>
  <tr>
    <td>місяць, пора</td>
    <td><span class="esRed">en</span> mayo<br><span class="esRed">en</span> invierno</td>
    <td>у травні<br>взимку</td>
  </tr>
  <tr>
    <td>частина дня</td>
    <td><span class="esRed">por la</span> tarde<br><span class="esRed">de la</span> tarde</td>
    <td>вдень<br>… дня <span class="esGray">(з годиною)</span></td>
  </tr>
  <tr>
    <td>година</td>
    <td><span class="esRed">a la</span> una<br><span class="esRed">a las</span> tres</td>
    <td>о першій<br>о третій</td>
  </tr>
  <tr>
    <td>проміжок</td>
    <td><span class="esRed">de</span> 3 <span class="esRed">a</span> 4</td>
    <td>з 3 до 4</td>
  </tr>
  <tr>
    <td>через</td>
    <td><span class="esRed">dentro de</span> un año</td>
    <td>через рік</td>
  </tr>
  <tr>
    <td>минулий<br>наступний<br>кожен</td>
    <td>el año <span class="esRed">pasado</span><br>el <span class="esRed">próximo</span> año<br><span class="esRed">cada</span> año</td>
    <td>торік<br>наступного року<br>щороку</td>
  </tr>
</table>

<p>Без прийменника: hoy, ayer, mañana, ahora, este año</p>

<h3 id="ago">Скільки часу тому</h3>

<table class="esTbl">
  <tr>
    <td><span class="esRed">hace</span> + час</td>
    <td>hace un año</td>
    <td>рік тому</td>
  </tr>
</table>

<p>Дієслово в минулому часі: canté hace un año</p>

<h3 id="ordinals">Дати й порядок</h3>

<table class="esTbl">
  <tr>
    <td>1</td>
    <td>primero</td>
    <td><span class="esRed">el primer</span> año</td>
    <td><span class="esRed">la primera</span> vez</td>
  </tr>
  <tr>
    <td>2</td>
    <td>segundo</td>
    <td>el segundo año</td>
    <td>la segunda vez</td>
  </tr>
  <tr>
    <td>3</td>
    <td>tercero</td>
    <td><span class="esRed">el tercer</span> año</td>
    <td>la tercera vez</td>
  </tr>
  <tr>
    <td>…</td>
    <td>último</td>
    <td>el último año</td>
    <td>la última vez</td>
  </tr>
</table>

<ul>
  <li>дата: <span class="esRed">el</span> 5 <span class="esRed">de</span> marzo, звичайне число</li>
  <li>перед чоловічим родом <span class="esRed">primer</span>, <span class="esRed">tercer</span> без -o</li>
</ul>
