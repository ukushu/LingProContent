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

<h3>Tener: у мене є</h3>

<table class="esTbl" data-cell="">
  <tr>
    <td class="t1">Майбутнє</td>
    <td class="t1">tendré, tendrás, tendrá, tendremos, tendrán</td>
  </tr>
  <tr>
    <td class="t2">Теперішнє</td>
    <td class="t2"><span class="esRed">tengo</span>, tienes, tiene, tenemos, tienen</td>
  </tr>
  <tr>
    <td class="t3">Минуле</td>
    <td class="t3">tenía, tenías, tenía, teníamos, tenían<br><span class="esGray">або</span> tuve, tuviste, tuvo, tuvimos, tuvieron</td>
  </tr>
</table>

<ul>
  <li>частини тіла з артиклем: tiene <span class="esRed">la</span> cara redonda</li>
  <li>хотіти їсти, пити: tener <span class="esRed">hambre</span>, tener <span class="esRed">sed</span></li>
</ul>
