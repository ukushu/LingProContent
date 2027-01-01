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

<h3 id="pronouns">Займенники</h3>

<table class="esTbl">
  <tr>
    <th>Хто?</th>
    <th>Кого?</th>
    <th>Кому?</th>
    <th>para, a, sin…</th>
  </tr>
  <tr>
    <td>yo</td>
    <td><span class="esRed">me</span></td>
    <td><span class="esRed">me</span></td>
    <td>mí</td>
  </tr>
  <tr>
    <td>tú</td>
    <td><span class="esRed">te</span></td>
    <td><span class="esRed">te</span></td>
    <td>ti</td>
  </tr>
  <tr>
    <td>él</td>
    <td><span class="esRed">lo</span></td>
    <td><span class="esRed">le</span></td>
    <td>él</td>
  </tr>
  <tr>
    <td>ella</td>
    <td><span class="esRed">la</span></td>
    <td><span class="esRed">le</span></td>
    <td>ella</td>
  </tr>
  <tr>
    <td>nosotros</td>
    <td><span class="esRed">nos</span></td>
    <td><span class="esRed">nos</span></td>
    <td>nosotros</td>
  </tr>
  <tr>
    <td>ellos</td>
    <td><span class="esRed">los</span></td>
    <td><span class="esRed">les</span></td>
    <td>ellos</td>
  </tr>
  <tr>
    <td>ellas</td>
    <td><span class="esRed">las</span></td>
    <td><span class="esRed">les</span></td>
    <td>ellas</td>
  </tr>
</table>

<ul>
  <li>перед дієсловом: ella <span class="esRed">me</span> espera, no <span class="esRed">lo</span> veo</li>
  <li>після інфінітива разом: esperar<span class="esRed">me</span></li>
  <li>з + я, ти: <span class="esRed">conmigo</span>, <span class="esRed">contigo</span></li>
</ul>

<h3 id="reflexive">Дієслова з se</h3>

<table class="esTbl">
  <tr>
    <td><span class="esGray">yo</span></td>
    <td><span class="esRed">me</span> lavo</td>
  </tr>
  <tr>
    <td><span class="esGray">tú</span></td>
    <td><span class="esRed">te</span> lavas</td>
  </tr>
  <tr>
    <td><span class="esGray">él, ella</span></td>
    <td><span class="esRed">se</span> lava</td>
  </tr>
  <tr>
    <td><span class="esGray">nosotros</span></td>
    <td><span class="esRed">nos</span> lavamos</td>
  </tr>
  <tr>
    <td><span class="esGray">ellos, ellas</span></td>
    <td><span class="esRed">se</span> lavan</td>
  </tr>
</table>

<ul>
  <li>як «-ся»: lavarse – митися</li>
  <li>інше значення: ir – іти, ir<span class="esRed">se</span> – піти геть; comer – їсти, comer<span class="esRed">se</span> – з'їсти все</li>
  <li>після інфінітива разом: quiero lavar<span class="esRed">me</span></li>
</ul>

<h3 id="possessive">Мій, твій, його</h3>

<table class="esTbl">
  <tr>
    <th></th>
    <th>Один</th>
    <th>Багато</th>
  </tr>
  <tr>
    <td>мій</td>
    <td><span class="esRed">mi</span></td>
    <td><span class="esRed">mis</span></td>
  </tr>
  <tr>
    <td>твій</td>
    <td><span class="esRed">tu</span></td>
    <td><span class="esRed">tus</span></td>
  </tr>
  <tr>
    <td>його, її, їхній</td>
    <td><span class="esRed">su</span></td>
    <td><span class="esRed">sus</span></td>
  </tr>
  <tr>
    <td>наш</td>
    <td><span class="esRed">nuestro</span>, <span class="esRed">nuestra</span></td>
    <td><span class="esRed">nuestros</span>, <span class="esRed">nuestras</span></td>
  </tr>
</table>

<p>Узгоджується з предметом, а не з власником: su perro, sus perros</p>
