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

<h3 id="future">Майбутній час</h3>

<table class="esTbl">
  <tr>
    <th></th>
    <th>hablar</th>
    <th>comer</th>
    <th>vivir</th>
  </tr>
  <tr>
    <td><span class="esGray">yo</span></td>
    <td>hablar<span class="esRed">é</span></td>
    <td>comer<span class="esRed">é</span></td>
    <td>vivir<span class="esRed">é</span></td>
  </tr>
  <tr>
    <td><span class="esGray">tú</span></td>
    <td>hablar<span class="esRed">ás</span></td>
    <td>comer<span class="esRed">ás</span></td>
    <td>vivir<span class="esRed">ás</span></td>
  </tr>
  <tr>
    <td><span class="esGray">él, ella</span></td>
    <td>hablar<span class="esRed">á</span></td>
    <td>comer<span class="esRed">á</span></td>
    <td>vivir<span class="esRed">á</span></td>
  </tr>
  <tr>
    <td><span class="esGray">nosotros</span></td>
    <td>hablar<span class="esRed">emos</span></td>
    <td>comer<span class="esRed">emos</span></td>
    <td>vivir<span class="esRed">emos</span></td>
  </tr>
  <tr>
    <td><span class="esGray">ellos, ellas</span></td>
    <td>hablar<span class="esRed">án</span></td>
    <td>comer<span class="esRed">án</span></td>
    <td>vivir<span class="esRed">án</span></td>
  </tr>
</table>

<p>Ціле дієслово + закінчення. Вони однакові для всіх дієслів.</p>

<h3 id="future-stems">Майбутній час: інша основа</h3>

<table class="esTbl">
  <tr>
    <td>tener, sostener</td>
    <td><span class="esRed">tendr</span>é, <span class="esRed">sostendr</span>é</td>
  </tr>
  <tr>
    <td>venir</td>
    <td><span class="esRed">vendr</span>é</td>
  </tr>
  <tr>
    <td>poner</td>
    <td><span class="esRed">pondr</span>é</td>
  </tr>
  <tr>
    <td>salir</td>
    <td><span class="esRed">saldr</span>é</td>
  </tr>
  <tr>
    <td>poder</td>
    <td><span class="esRed">podr</span>é</td>
  </tr>
  <tr>
    <td>saber</td>
    <td><span class="esRed">sabr</span>é</td>
  </tr>
  <tr>
    <td>querer</td>
    <td><span class="esRed">querr</span>é</td>
  </tr>
  <tr>
    <td>haber</td>
    <td><span class="esRed">habr</span>é</td>
  </tr>
  <tr>
    <td>hacer</td>
    <td><span class="esRed">har</span>é</td>
  </tr>
  <tr>
    <td>decir</td>
    <td><span class="esRed">dir</span>é</td>
  </tr>
</table>

<p>Закінчення звичайні: -é, -ás, -á, -emos, -án</p>

<h3 id="present">Теперішній час</h3>

<table class="esTbl">
  <tr>
    <th></th>
    <th>hablar</th>
    <th>comer</th>
    <th>vivir</th>
  </tr>
  <tr>
    <td><span class="esGray">yo</span></td>
    <td>habl<span class="esRed">o</span></td>
    <td>com<span class="esRed">o</span></td>
    <td>viv<span class="esRed">o</span></td>
  </tr>
  <tr>
    <td><span class="esGray">tú</span></td>
    <td>habl<span class="esRed">as</span></td>
    <td>com<span class="esRed">es</span></td>
    <td>viv<span class="esRed">es</span></td>
  </tr>
  <tr>
    <td><span class="esGray">él, ella</span></td>
    <td>habl<span class="esRed">a</span></td>
    <td>com<span class="esRed">e</span></td>
    <td>viv<span class="esRed">e</span></td>
  </tr>
  <tr>
    <td><span class="esGray">nosotros</span></td>
    <td>habl<span class="esRed">amos</span></td>
    <td>com<span class="esRed">emos</span></td>
    <td>viv<span class="esRed">imos</span></td>
  </tr>
  <tr>
    <td><span class="esGray">ellos, ellas</span></td>
    <td>habl<span class="esRed">an</span></td>
    <td>com<span class="esRed">en</span></td>
    <td>viv<span class="esRed">en</span></td>
  </tr>
</table>

<h3 id="stem-change">Голосна в корені змінюється</h3>

<table class="esTbl">
  <tr>
    <th></th>
    <th>e – ie<br>querer</th>
    <th>o – ue<br>poder</th>
    <th>e – i<br>rendirse</th>
  </tr>
  <tr>
    <td><span class="esGray">yo</span></td>
    <td>qu<span class="esRed">ie</span>ro</td>
    <td>p<span class="esRed">ue</span>do</td>
    <td>me r<span class="esRed">i</span>ndo</td>
  </tr>
  <tr>
    <td><span class="esGray">tú</span></td>
    <td>qu<span class="esRed">ie</span>res</td>
    <td>p<span class="esRed">ue</span>des</td>
    <td>te r<span class="esRed">i</span>ndes</td>
  </tr>
  <tr>
    <td><span class="esGray">él, ella</span></td>
    <td>qu<span class="esRed">ie</span>re</td>
    <td>p<span class="esRed">ue</span>de</td>
    <td>se r<span class="esRed">i</span>nde</td>
  </tr>
  <tr>
    <td><span class="esGray">nosotros</span></td>
    <td>queremos</td>
    <td>podemos</td>
    <td>nos rendimos</td>
  </tr>
  <tr>
    <td><span class="esGray">ellos, ellas</span></td>
    <td>qu<span class="esRed">ie</span>ren</td>
    <td>p<span class="esRed">ue</span>den</td>
    <td>se r<span class="esRed">i</span>nden</td>
  </tr>
</table>

<ul>
  <li><span class="esRed">ie</span>: pensar, cerrar, empezar, entender, perder, sentir, encender, tener, venir</li>
  <li><span class="esRed">ue</span>: volver, dormir, encontrar, contar, mostrar, volar, aprobar; jugar – juego</li>
  <li>з nosotros корінь не змінюється</li>
  <li>лише наголос: enviar – env<span class="esRed">í</span>o, continuar – contin<span class="esRed">ú</span>o, actuar – act<span class="esRed">ú</span>o</li>
</ul>

<h3 id="first-person">Yo: особлива форма</h3>

<table class="esTbl">
  <tr>
    <td>-go</td>
    <td>tener – ten<span class="esRed">go</span><br>venir – ven<span class="esRed">go</span><br>poner – pon<span class="esRed">go</span><br>salir – sal<span class="esRed">go</span><br>hacer – ha<span class="esRed">go</span><br>decir – di<span class="esRed">go</span><br>traer – trai<span class="esRed">go</span><br>oír – oi<span class="esRed">go</span></td>
  </tr>
  <tr>
    <td>-zco</td>
    <td>conocer – cono<span class="esRed">zco</span><br>crecer – cre<span class="esRed">zco</span></td>
  </tr>
  <tr>
    <td>-oy</td>
    <td>ser – s<span class="esRed">oy</span><br>estar – est<span class="esRed">oy</span><br>ir – v<span class="esRed">oy</span><br>dar – d<span class="esRed">oy</span></td>
  </tr>
  <tr>
    <td>інші</td>
    <td>saber – <span class="esRed">sé</span><br>ver – <span class="esRed">veo</span></td>
  </tr>
</table>

<p>Решта осіб без -go і -zco: pones, conoces</p>

<h3 id="ir">Ir: іти, їхати</h3>

<table class="esTbl">
  <tr>
    <th></th>
    <th>Майбутнє</th>
    <th>Теперішнє</th>
    <th>Минуле</th>
  </tr>
  <tr>
    <td><span class="esGray">yo</span></td>
    <td>iré</td>
    <td><span class="esRed">voy</span></td>
    <td><span class="esRed">fui</span></td>
  </tr>
  <tr>
    <td><span class="esGray">tú</span></td>
    <td>irás</td>
    <td><span class="esRed">vas</span></td>
    <td><span class="esRed">fuiste</span></td>
  </tr>
  <tr>
    <td><span class="esGray">él, ella</span></td>
    <td>irá</td>
    <td><span class="esRed">va</span></td>
    <td><span class="esRed">fue</span></td>
  </tr>
  <tr>
    <td><span class="esGray">nosotros</span></td>
    <td>iremos</td>
    <td><span class="esRed">vamos</span></td>
    <td><span class="esRed">fuimos</span></td>
  </tr>
  <tr>
    <td><span class="esGray">ellos, ellas</span></td>
    <td>irán</td>
    <td><span class="esRed">van</span></td>
    <td><span class="esRed">fueron</span></td>
  </tr>
</table>

<h3 id="past">Минулий час</h3>

<table class="esTbl">
  <tr>
    <th></th>
    <th>hablar</th>
    <th>comer</th>
    <th>vivir</th>
  </tr>
  <tr>
    <td><span class="esGray">yo</span></td>
    <td>habl<span class="esRed">é</span></td>
    <td>com<span class="esRed">í</span></td>
    <td>viv<span class="esRed">í</span></td>
  </tr>
  <tr>
    <td><span class="esGray">tú</span></td>
    <td>habl<span class="esRed">aste</span></td>
    <td>com<span class="esRed">iste</span></td>
    <td>viv<span class="esRed">iste</span></td>
  </tr>
  <tr>
    <td><span class="esGray">él, ella</span></td>
    <td>habl<span class="esRed">ó</span></td>
    <td>com<span class="esRed">ió</span></td>
    <td>viv<span class="esRed">ió</span></td>
  </tr>
  <tr>
    <td><span class="esGray">nosotros</span></td>
    <td>habl<span class="esRed">amos</span></td>
    <td>com<span class="esRed">imos</span></td>
    <td>viv<span class="esRed">imos</span></td>
  </tr>
  <tr>
    <td><span class="esGray">ellos, ellas</span></td>
    <td>habl<span class="esRed">aron</span></td>
    <td>com<span class="esRed">ieron</span></td>
    <td>viv<span class="esRed">ieron</span></td>
  </tr>
</table>

<p>Дія сталася й закінчилася.</p>

<h3 id="past-stems">Минулий час: інша основа</h3>

<table class="esTbl">
  <tr>
    <td>tener<br>sostener</td>
    <td><span class="esRed">tuv</span>-<br><span class="esRed">sostuv</span>-</td>
    <td>estar</td>
    <td><span class="esRed">estuv</span>-</td>
  </tr>
  <tr>
    <td>poder</td>
    <td><span class="esRed">pud</span>-</td>
    <td>poner</td>
    <td><span class="esRed">pus</span>-</td>
  </tr>
  <tr>
    <td>saber</td>
    <td><span class="esRed">sup</span>-</td>
    <td>haber</td>
    <td><span class="esRed">hub</span>-</td>
  </tr>
  <tr>
    <td>venir</td>
    <td><span class="esRed">vin</span>-</td>
    <td>querer</td>
    <td><span class="esRed">quis</span>-</td>
  </tr>
  <tr>
    <td>hacer</td>
    <td><span class="esRed">hic</span>-</td>
    <td>decir</td>
    <td><span class="esRed">dij</span>-</td>
  </tr>
  <tr>
    <td>traer</td>
    <td><span class="esRed">traj</span>-</td>
    <td></td>
    <td></td>
  </tr>
</table>

<table class="esTbl">
  <tr>
    <td><span class="esGray">yo</span></td>
    <td>-e</td>
  </tr>
  <tr>
    <td><span class="esGray">tú</span></td>
    <td>-iste</td>
  </tr>
  <tr>
    <td><span class="esGray">él, ella</span></td>
    <td>-o</td>
  </tr>
  <tr>
    <td><span class="esGray">nosotros</span></td>
    <td>-imos</td>
  </tr>
  <tr>
    <td><span class="esGray">ellos, ellas</span></td>
    <td>-ieron</td>
  </tr>
</table>

<ul>
  <li>hacer: él hi<span class="esRed">z</span>o</li>
  <li>decir, traer: ellos dij<span class="esRed">eron</span>, traj<span class="esRed">eron</span></li>
  <li>без наголосів: tuve, tuvo</li>
  <li>dar – di, diste, dio; ver – vi, viste, vio</li>
</ul>

<h3 id="past-spelling">Минулий час: зміни в написанні</h3>

<table class="esTbl">
  <tr>
    <td><span class="esGray">yo</span></td>
    <td>-car: c – <span class="esRed">qu</span><br>-gar: g – <span class="esRed">gu</span><br>-zar: z – <span class="esRed">c</span></td>
    <td>sacar – sa<span class="esRed">qu</span>é<br>llegar – lle<span class="esRed">gu</span>é<br>cruzar – cru<span class="esRed">c</span>é</td>
  </tr>
  <tr>
    <td><span class="esGray">él, ella</span><br><span class="esGray">ellos, ellas</span></td>
    <td>між голосними i – <span class="esRed">y</span></td>
    <td>caer – ca<span class="esRed">y</span>ó, ca<span class="esRed">y</span>eron</td>
  </tr>
  <tr>
    <td><span class="esGray">él, ella</span><br><span class="esGray">ellos, ellas</span></td>
    <td>-ir: o – <span class="esRed">u</span>, e – <span class="esRed">i</span></td>
    <td>morir – m<span class="esRed">u</span>rió, m<span class="esRed">u</span>rieron<br>pedir – p<span class="esRed">i</span>dió, p<span class="esRed">i</span>dieron</td>
  </tr>
</table>

<h3 id="imperfect">Минулий час: було, бувало</h3>

<table class="esTbl">
  <tr>
    <th></th>
    <th>hablar</th>
    <th>comer, vivir</th>
  </tr>
  <tr>
    <td><span class="esGray">yo</span></td>
    <td>habl<span class="esRed">aba</span></td>
    <td>com<span class="esRed">ía</span></td>
  </tr>
  <tr>
    <td><span class="esGray">tú</span></td>
    <td>habl<span class="esRed">abas</span></td>
    <td>com<span class="esRed">ías</span></td>
  </tr>
  <tr>
    <td><span class="esGray">él, ella</span></td>
    <td>habl<span class="esRed">aba</span></td>
    <td>com<span class="esRed">ía</span></td>
  </tr>
  <tr>
    <td><span class="esGray">nosotros</span></td>
    <td>habl<span class="esRed">ábamos</span></td>
    <td>com<span class="esRed">íamos</span></td>
  </tr>
  <tr>
    <td><span class="esGray">ellos, ellas</span></td>
    <td>habl<span class="esRed">aban</span></td>
    <td>com<span class="esRed">ían</span></td>
  </tr>
</table>

<ul>
  <li>стан або звичка: quería, sabía, tenía</li>
  <li>одна закінчена дія має інший час: hablé</li>
  <li>ser – era, ir – iba, ver – veía</li>
</ul>

<h3 id="question">Запитання й заперечення</h3>

<table class="esTbl" data-cell="">
  <tr>
    <th>Запитання</th>
    <th>Ствердження</th>
    <th>Заперечення</th>
  </tr>
  <tr>
    <td class="k1"><span class="esRed">¿</span>Ellos cantan<span class="esRed">?</span></td>
    <td class="k2">Ellos cantan</td>
    <td class="k3">Ellos <span class="esRed">no</span> cantan</td>
  </tr>
</table>

<ul>
  <li>допоміжних слів немає, дієслово не змінюється</li>
  <li><span class="esRed">no</span> стоїть перед дієсловом</li>
  <li>yo, tú, él можна не казати: закінчення вже показує особу</li>
</ul>

<h3 id="question-words">Питальні слова</h3>

<table class="esTbl">
  <tr>
    <td><span class="esRed">qué</span></td>
    <td>що</td>
  </tr>
  <tr>
    <td><span class="esRed">quién</span></td>
    <td>хто</td>
  </tr>
  <tr>
    <td><span class="esRed">dónde</span></td>
    <td>де</td>
  </tr>
  <tr>
    <td><span class="esRed">adónde</span></td>
    <td>куди</td>
  </tr>
  <tr>
    <td><span class="esRed">cuándo</span></td>
    <td>коли</td>
  </tr>
  <tr>
    <td><span class="esRed">cómo</span></td>
    <td>як</td>
  </tr>
  <tr>
    <td><span class="esRed">por qué</span></td>
    <td>чому</td>
  </tr>
</table>

<ul>
  <li>порядок: слово, дієслово, особа: ¿Cuándo canta ella?</li>
  <li>у запитанні завжди з наголосом</li>
  <li>por qué – чому, porque – тому що</li>
</ul>
