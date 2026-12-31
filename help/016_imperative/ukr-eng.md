<style>
  table {
    border-collapse: collapse;
  }

  table.orderTbl th {
    padding: 5px;
  }

  table.orderTbl td {
    border: 1px solid white;
    padding: 5px 8px;
    vertical-align: middle;
  }

  .orderRed {
    color: #C85050;
    font-weight: bold;
  }

  .orderGray {
    color: #AAAAAA;
  }

  /* телефон: щоб таблиця влізла без прокрутки вбік */
  @media (max-width: 500px) {
    table.orderTbl {
      font-size: 13px;
    }

    table.orderTbl th, table.orderTbl td {
      padding: 4px;
    }
  }
</style>

<h3>Наказовий спосіб</h3>

<table class="orderTbl">
  <tr>
    <th></th>
    <th>Ствердження</th>
    <th>Заперечення</th>
  </tr>
  <tr>
    <td><span class="orderGray">іди</span></td>
    <td><span class="orderRed">Go</span></td>
    <td><span class="orderRed">Do not</span> go</td>
  </tr>
  <tr>
    <td><span class="orderGray">нехай він іде,<br>дозволь йому йти</span></td>
    <td><span class="orderRed">Let him</span> go</td>
    <td><span class="orderRed">Do not let him</span> go</td>
  </tr>
  <tr>
    <td><span class="orderGray">давай підемо</span></td>
    <td><span class="orderRed">Let's</span> go</td>
    <td><span class="orderRed">Let's not</span> go</td>
  </tr>
</table>

<ul>
  <li>після let: me, him, her, us, them</li>
  <li>дієслово без <b>to</b> і без <b>-s</b></li>
  <li>let's = let us</li>
</ul>
