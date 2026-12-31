<style>
  table {
    border-collapse: collapse;
  }

  table.modalTbl th {
    padding: 5px;
  }

  table.modalTbl td {
    border: 1px solid white;
    padding: 5px 8px;
    vertical-align: middle;
  }

  .modalRed {
    color: #C85050;
    font-weight: bold;
  }

  .modalGray {
    color: #AAAAAA;
  }

  /* сайт вписує в data-cell клітинку часу фрази: 21 запитання, 22 ствердження, 23 заперечення */
  table.modalTbl[data-cell="21"] .c21,
  table.modalTbl[data-cell="22"] .c22,
  table.modalTbl[data-cell="23"] .c23 {
    background: rgba(0, 140, 0, 0.3);
  }

  /* телефон: щоб таблиця влізла без прокрутки вбік */
  @media (max-width: 500px) {
    table.modalTbl {
      font-size: 12px;
    }

    table.modalTbl th, table.modalTbl td {
      padding: 4px 3px;
    }

    table.modalTbl th {
      font-size: 10px;
    }
  }
</style>

<h3>Модальні дієслова</h3>

<table class="modalTbl" data-cell="">
  <tr>
    <th></th>
    <th>Запитання</th>
    <th>Ствердження</th>
    <th>Заперечення</th>
  </tr>
  <tr>
    <td><span class="modalRed">can</span><br><span class="modalGray">могти, вміти</span></td>
    <td class="c21"><span class="modalRed">Can</span> he help?</td>
    <td class="c22">He <span class="modalRed">can</span> help</td>
    <td class="c23">He <span class="modalRed">cannot</span> help<br><span class="modalGray">не може</span></td>
  </tr>
  <tr>
    <td><span class="modalRed">must</span><br><span class="modalGray">бути повинним</span></td>
    <td class="c21"><span class="modalRed">Must</span> he help?</td>
    <td class="c22">He <span class="modalRed">must</span> help</td>
    <td class="c23">He <span class="modalRed">must not</span> help<br><span class="modalGray">не можна</span></td>
  </tr>
  <tr>
    <td><span class="modalRed">should</span><br><span class="modalGray">потрібно, слід</span></td>
    <td class="c21"><span class="modalRed">Should</span> he help?</td>
    <td class="c22">He <span class="modalRed">should</span> help</td>
    <td class="c23">He <span class="modalRed">should not</span> help<br><span class="modalGray">не слід</span></td>
  </tr>
</table>

<p>Без <b>to</b>, без <b>do</b>, без <b>-s</b>.</p>
<ul>
  <li>cannot = can not = can't</li>
  <li>про майбутнє так само: I <b>can</b> help tomorrow <span class="modalGray">я зможу допомогти завтра</span></li>
</ul>
