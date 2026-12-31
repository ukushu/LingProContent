<style>
  table {
    border-collapse: collapse;
  }

  table.toBeTbl th {
    padding: 5px;
    vertical-align: middle;
  }

  table.toBeTbl td {
    border: 1px solid white;
    padding: 5px 8px;
    vertical-align: middle;
  }

  .toBeRed {
    color: #C85050;
    font-weight: bold;
  }

  .toBeGray {
    color: #AAAAAA;
  }

  /* сайт вписує в data-cell клітинку часу фрази */
  table.toBeTbl[data-cell="11"] .c11,
  table.toBeTbl[data-cell="12"] .c12,
  table.toBeTbl[data-cell="13"] .c13,
  table.toBeTbl[data-cell="21"] .c21,
  table.toBeTbl[data-cell="22"] .c22,
  table.toBeTbl[data-cell="23"] .c23,
  table.toBeTbl[data-cell="31"] .c31,
  table.toBeTbl[data-cell="32"] .c32,
  table.toBeTbl[data-cell="33"] .c33 {
    background: rgba(0, 140, 0, 0.3);
  }

  /* телефон: щоб таблиця влізла без прокрутки вбік */
  @media (max-width: 500px) {
    table.toBeTbl {
      font-size: 12px;
    }

    table.toBeTbl th, table.toBeTbl td {
      padding: 4px 3px;
    }

    table.toBeTbl th, table.toBeTbl td:first-child {
      font-size: 10px;
    }
  }
</style>

<h3>To be: am, is, are, was, were</h3>

<p>Дієслово <b>to be</b> означає «бути». Українською в теперішньому часі його зазвичай пропускають, а англійською пропускати не можна: I <b>am</b> a doctor = я лікар.</p>

<table class="toBeTbl" data-cell="">
  <tr>
    <th></th>
    <th>Запитання</th>
    <th>Ствердження</th>
    <th>Заперечення</th>
  </tr>
  <tr>
    <td>Майбутнє</td>
    <td class="c11"><span class="toBeRed">Will</span> <span class="toBeGray">I, you…</span> <span class="toBeRed">be</span>?</td>
    <td class="c12"><span class="toBeGray">I, you…</span> <span class="toBeRed">will be</span></td>
    <td class="c13"><span class="toBeGray">I, you…</span> <span class="toBeRed">will not be</span></td>
  </tr>
  <tr>
    <td>Теперішнє</td>
    <td class="c21"><span class="toBeRed">Am</span> <span class="toBeGray">I</span>?<br><span class="toBeRed">Is</span> <span class="toBeGray">he, she, it</span>?<br><span class="toBeRed">Are</span> <span class="toBeGray">you, we, they</span>?</td>
    <td class="c22"><span class="toBeGray">I</span> <span class="toBeRed">am</span><br><span class="toBeGray">he, she, it</span> <span class="toBeRed">is</span><br><span class="toBeGray">you, we, they</span> <span class="toBeRed">are</span></td>
    <td class="c23"><span class="toBeGray">I</span> <span class="toBeRed">am not</span><br><span class="toBeGray">he, she, it</span> <span class="toBeRed">is not</span><br><span class="toBeGray">you, we, they</span> <span class="toBeRed">are not</span></td>
  </tr>
  <tr>
    <td>Минуле</td>
    <td class="c31"><span class="toBeRed">Was</span> <span class="toBeGray">I, he, she, it</span>?<br><span class="toBeRed">Were</span> <span class="toBeGray">you, we, they</span>?</td>
    <td class="c32"><span class="toBeGray">I, he, she, it</span> <span class="toBeRed">was</span><br><span class="toBeGray">you, we, they</span> <span class="toBeRed">were</span></td>
    <td class="c33"><span class="toBeGray">I, he, she, it</span> <span class="toBeRed">was not</span><br><span class="toBeGray">you, we, they</span> <span class="toBeRed">were not</span></td>
  </tr>
</table>

<p>Do, does і did з to be не потрібні. У запитанні am, is, are, was, were стають наперед, а в запереченні після них іде <b>not</b>:</p>
<ul>
  <li><b>Are</b> you a teacher? = ти вчитель?</li>
  <li>She <b>was not</b> at home = її не було вдома</li>
</ul>

<p>Короткі форми: I'm, he's, you're, isn't, aren't, wasn't, weren't, won't be.</p>
