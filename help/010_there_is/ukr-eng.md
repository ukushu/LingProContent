<style>
  table {
    border-collapse: collapse;
  }

  table.thereTbl th {
    padding: 5px;
    vertical-align: middle;
  }

  table.thereTbl td {
    border: 1px solid white;
    padding: 5px 8px;
    vertical-align: middle;
  }

  .thereRed {
    color: #C85050;
    font-weight: bold;
  }

  .thereGray {
    color: #AAAAAA;
  }

  /* сайт вписує в data-cell клітинку часу фрази */
  table.thereTbl[data-cell="11"] .c11,
  table.thereTbl[data-cell="12"] .c12,
  table.thereTbl[data-cell="13"] .c13,
  table.thereTbl[data-cell="21"] .c21,
  table.thereTbl[data-cell="22"] .c22,
  table.thereTbl[data-cell="23"] .c23,
  table.thereTbl[data-cell="31"] .c31,
  table.thereTbl[data-cell="32"] .c32,
  table.thereTbl[data-cell="33"] .c33 {
    background: rgba(0, 140, 0, 0.3);
  }

  /* телефон: щоб таблиця влізла без прокрутки вбік */
  @media (max-width: 500px) {
    table.thereTbl {
      font-size: 12px;
    }

    table.thereTbl th, table.thereTbl td {
      padding: 4px 3px;
    }

    table.thereTbl th, table.thereTbl[data-cell] td:first-child {
      font-size: 10px;
    }
  }
</style>

<!-- Кожна тема починається з <h3 id="…">. Сайт показує лише ті теми, що стосуються фрази. -->

<h3 id="there-is">There is / There are</h3>

<table class="thereTbl" data-cell="">
  <tr>
    <th></th>
    <th>Запитання</th>
    <th>Ствердження</th>
    <th>Заперечення</th>
  </tr>
  <tr>
    <td>Майбутнє</td>
    <td class="c11"><span class="thereRed">Will there be</span> a ball?<br><span class="thereRed">Will there be</span> balls?</td>
    <td class="c12"><span class="thereRed">There will be</span> a ball<br><span class="thereRed">There will be</span> balls</td>
    <td class="c13"><span class="thereRed">There won't be</span> a ball<br><span class="thereRed">There won't be</span> any balls</td>
  </tr>
  <tr>
    <td>Теперішнє</td>
    <td class="c21"><span class="thereRed">Is there</span> a ball?<br><span class="thereRed">Are there</span> balls?</td>
    <td class="c22"><span class="thereRed">There is</span> a ball<br><span class="thereRed">There are</span> balls</td>
    <td class="c23"><span class="thereRed">There isn't</span> a ball<br><span class="thereRed">There aren't</span> any balls</td>
  </tr>
  <tr>
    <td>Минуле</td>
    <td class="c31"><span class="thereRed">Was there</span> a ball?<br><span class="thereRed">Were there</span> balls?</td>
    <td class="c32"><span class="thereRed">There was</span> a ball<br><span class="thereRed">There were</span> balls</td>
    <td class="c33"><span class="thereRed">There wasn't</span> a ball<br><span class="thereRed">There weren't</span> any balls</td>
  </tr>
</table>

<ul>
  <li><b>There is a</b> book on the table = на столі (є, лежить) книга</li>
  <li><b>The</b> book <b>is</b> on the table = книга на столі <span class="thereGray">(та сама книга)</span></li>
</ul>

<h3 id="place">Прийменники</h3>

<table class="thereTbl">
  <tr>
    <td><span class="thereRed">on</span></td>
    <td>на</td>
    <td>on the sofa</td>
    <td class="thereGray">на дивані</td>
  </tr>
  <tr>
    <td><span class="thereRed">in</span></td>
    <td>в</td>
    <td>in the room</td>
    <td class="thereGray">в кімнаті</td>
  </tr>
  <tr>
    <td><span class="thereRed">under</span></td>
    <td>під</td>
    <td>under the sofa</td>
    <td class="thereGray">під диваном</td>
  </tr>
  <tr>
    <td><span class="thereRed">near</span></td>
    <td>біля, поряд</td>
    <td>near the school</td>
    <td class="thereGray">біля школи</td>
  </tr>
  <tr>
    <td><span class="thereRed">behind</span></td>
    <td>за, позаду</td>
    <td>behind the sofa</td>
    <td class="thereGray">за диваном</td>
  </tr>
  <tr>
    <td><span class="thereRed">for</span></td>
    <td>для</td>
    <td>for John</td>
    <td class="thereGray">для Джона</td>
  </tr>
  <tr>
    <td><span class="thereRed">with</span></td>
    <td>з</td>
    <td>with milk</td>
    <td class="thereGray">з молоком</td>
  </tr>
</table>
