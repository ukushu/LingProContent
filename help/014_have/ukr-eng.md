<style>
  table {
    border-collapse: collapse;
  }

  table.haveTbl th {
    padding: 5px;
    vertical-align: middle;
  }

  table.haveTbl td {
    border: 1px solid white;
    padding: 5px 8px;
    vertical-align: middle;
  }

  .haveRed {
    color: #C85050;
    font-weight: bold;
  }

  .haveGray {
    color: #AAAAAA;
  }

  /* сайт вписує в data-cell клітинку часу фрази */
  table.haveTbl[data-cell="11"] .c11,
  table.haveTbl[data-cell="12"] .c12,
  table.haveTbl[data-cell="13"] .c13,
  table.haveTbl[data-cell="21"] .c21,
  table.haveTbl[data-cell="22"] .c22,
  table.haveTbl[data-cell="23"] .c23,
  table.haveTbl[data-cell="31"] .c31,
  table.haveTbl[data-cell="32"] .c32,
  table.haveTbl[data-cell="33"] .c33 {
    background: rgba(0, 140, 0, 0.3);
  }

  /* телефон: щоб таблиця влізла без прокрутки вбік */
  @media (max-width: 500px) {
    table.haveTbl {
      font-size: 12px;
    }

    table.haveTbl th, table.haveTbl td {
      padding: 4px 3px;
    }

    table.haveTbl th, table.haveTbl td:first-child {
      font-size: 10px;
    }
  }
</style>

<h3>У мене, в тебе, в неї…</h3>

<p>Англійською кажуть «я маю», «вона має»:</p>
<ul>
  <li>She <b>has</b> long hair = у неї довге волосся</li>
</ul>

<table class="haveTbl" data-cell="">
  <tr>
    <th></th>
    <th>Запитання</th>
    <th>Ствердження</th>
    <th>Заперечення</th>
  </tr>
  <tr>
    <td>Майбутнє</td>
    <td class="c11"><span class="haveRed">Will</span> <span class="haveGray">I, you…</span> <span class="haveRed">have</span>?</td>
    <td class="c12"><span class="haveGray">I, you…</span> <span class="haveRed">will have</span></td>
    <td class="c13"><span class="haveGray">I, you…</span> <span class="haveRed">will not have</span></td>
  </tr>
  <tr>
    <td>Теперішнє</td>
    <td class="c21"><span class="haveRed">Do</span> <span class="haveGray">I, you, we, they</span> <span class="haveRed">have</span>?<br><span class="haveRed">Does</span> <span class="haveGray">he, she, it</span> <span class="haveRed">have</span>?</td>
    <td class="c22"><span class="haveGray">I, you, we, they</span> <span class="haveRed">have</span><br><span class="haveGray">he, she, it</span> <span class="haveRed">has</span></td>
    <td class="c23"><span class="haveGray">I, you, we, they</span> <span class="haveRed">do not have</span><br><span class="haveGray">he, she, it</span> <span class="haveRed">does not have</span></td>
  </tr>
  <tr>
    <td>Минуле</td>
    <td class="c31"><span class="haveRed">Did</span> <span class="haveGray">I, you…</span> <span class="haveRed">have</span>?</td>
    <td class="c32"><span class="haveGray">I, you…</span> <span class="haveRed">had</span></td>
    <td class="c33"><span class="haveGray">I, you…</span> <span class="haveRed">did not have</span></td>
  </tr>
</table>
