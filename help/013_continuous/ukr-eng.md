<style>
  table {
    border-collapse: collapse;
  }

  table.contTbl th {
    padding: 5px;
  }

  table.contTbl td {
    border: 1px solid white;
    padding: 5px 8px;
    vertical-align: middle;
  }

  .contRed {
    color: #C85050;
    font-weight: bold;
  }

  .contGray {
    color: #AAAAAA;
  }

  /* сайт вписує в data-cell клітинку часу фрази */
  table.contTbl[data-cell="11"] .c11,
  table.contTbl[data-cell="12"] .c12,
  table.contTbl[data-cell="13"] .c13,
  table.contTbl[data-cell="21"] .c21,
  table.contTbl[data-cell="22"] .c22,
  table.contTbl[data-cell="23"] .c23,
  table.contTbl[data-cell="31"] .c31,
  table.contTbl[data-cell="32"] .c32,
  table.contTbl[data-cell="33"] .c33 {
    background: rgba(0, 140, 0, 0.3);
  }

  /* телефон: щоб таблиця влізла без прокрутки вбік */
  @media (max-width: 500px) {
    table.contTbl {
      font-size: 12px;
    }

    table.contTbl th, table.contTbl td {
      padding: 4px 3px;
    }

    table.contTbl th, table.contTbl[data-cell] td:first-child {
      font-size: 10px;
    }
  }
</style>

<h3>Continuous: to be + -ing</h3>

<table class="contTbl" data-cell="">
  <tr>
    <th></th>
    <th>Запитання</th>
    <th>Ствердження</th>
    <th>Заперечення</th>
  </tr>
  <tr>
    <td>Майбутнє</td>
    <td class="c11"><span class="contRed">Will</span> he <span class="contRed">be</span> go<span class="contRed">ing</span>?</td>
    <td class="c12">He <span class="contRed">will be</span> go<span class="contRed">ing</span></td>
    <td class="c13">He <span class="contRed">will not be</span> go<span class="contRed">ing</span></td>
  </tr>
  <tr>
    <td>Теперішнє</td>
    <td class="c21"><span class="contRed">Am</span> I go<span class="contRed">ing</span>?<br><span class="contRed">Is</span> he go<span class="contRed">ing</span>?<br><span class="contRed">Are</span> they go<span class="contRed">ing</span>?</td>
    <td class="c22">I <span class="contRed">am</span> go<span class="contRed">ing</span><br>He <span class="contRed">is</span> go<span class="contRed">ing</span><br>They <span class="contRed">are</span> go<span class="contRed">ing</span></td>
    <td class="c23">I <span class="contRed">am not</span> go<span class="contRed">ing</span><br>He <span class="contRed">is not</span> go<span class="contRed">ing</span><br>They <span class="contRed">are not</span> go<span class="contRed">ing</span></td>
  </tr>
  <tr>
    <td>Минуле</td>
    <td class="c31"><span class="contRed">Was</span> he go<span class="contRed">ing</span>?<br><span class="contRed">Were</span> they go<span class="contRed">ing</span>?</td>
    <td class="c32">He <span class="contRed">was</span> go<span class="contRed">ing</span><br>They <span class="contRed">were</span> go<span class="contRed">ing</span></td>
    <td class="c33">He <span class="contRed">was not</span> go<span class="contRed">ing</span><br>They <span class="contRed">were not</span> go<span class="contRed">ing</span></td>
  </tr>
</table>

<p>Дія <b>триває</b>:</p>
<ul>
  <li>зараз: now, at the moment</li>
  <li>у точний час: at 3 o'clock, from 5 to 7, this time tomorrow</li>
  <li>коли сталося щось інше: I was working when she came <span class="contGray">я працював, коли вона прийшла</span></li>
</ul>
