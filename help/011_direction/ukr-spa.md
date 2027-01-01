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

<h3>Куди? Звідки?</h3>

<table class="esTbl">
  <tr>
    <td><span class="esRed">a</span></td>
    <td>до, в, на</td>
    <td>ir a la playa</td>
  </tr>
  <tr>
    <td><span class="esRed">de</span></td>
    <td>з, від</td>
    <td>venir de la playa</td>
  </tr>
  <tr>
    <td><span class="esRed">desde</span></td>
    <td>від <span class="esGray">(початок шляху)</span></td>
    <td>correr desde la playa</td>
  </tr>
  <tr>
    <td><span class="esRed">en</span></td>
    <td>всередину</td>
    <td>entrar en el túnel</td>
  </tr>
  <tr>
    <td><span class="esRed">de</span></td>
    <td>назовні</td>
    <td>salir del túnel</td>
  </tr>
</table>

<ul>
  <li>a + el = <span class="esRed">al</span>, de + el = <span class="esRed">del</span></li>
  <li>як саме: ir <span class="esRed">a pie</span>, salir <span class="esRed">corriendo</span>, irse <span class="esRed">volando</span></li>
  <li><span class="esRed">a la</span> izquierda, <span class="esRed">a la</span> derecha, <span class="esRed">al</span> norte</li>
  <li>додому: <span class="esRed">a casa</span></li>
</ul>
