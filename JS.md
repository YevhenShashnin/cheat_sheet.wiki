## Какие типы данных существуют в JavaScript?
<details>
<summary>В Js 8 типов данных</summary>
<div>
  <ul>
    <li>
       <b>number</b> typeOf number. Целые и дробные.
    </li>
    <li>
      <b>bigint</b> typeOf bigint. Целые большие числа.
    </li>
    <li>
       <b>boolean</b> typeOf boolean.
    </li>
    <li>
       <b>string</b> typeOf string.
    </li>
    <li>
       <b>null</b> typeOf null. Неизвестное значение.
    </li>
    <li>
       <b>undefined</b> typeOf undefined. Не присвоенное значение.
    </li>
    <li>
       <b>object</b> typeOf object. Сложные структуры данных.
    </li>
    <li>
       <b>symblol</b> typeOf symblol. Для уникальных идентификаторов.
    </li>
  </ul>
</div>
</details>

## Eventloop Call stack Callback Queue WEB API 

<details>
<summary>Eventloop Call stack Callback Queue WEB API</summary>
<div>
<img src="https://raw.githubusercontent.com/YevhenShashnin/cheat_sheet/main/eventloopjs.png">
<p>Вначале выполняется весь синхронный код. В Callback Queue попадают события из WEB API. Из Callback Queue в Call stack попадают события, только если Call stack пустой. Eventloop все время находится в ожидании событий </p>
<p><b>memory heap</b>куча в которой хранятся объекты и функции</p>
<p><b>Call stack</b> first in - last out</p>
<p><b>Callback queue</b> first in - first out</p>
<p><b>WEB API</b> браузерные события</p>
 
</div>
</details>

##  Micro macro tasks

<details>
<summary>Micro macro tasks</summary>
<div>
 <p>Micro tascks - promises</p>
 <p>Macro tasks -  setTimeout, setInterval, setImmediate, requestAnimationFrame, I/O, UI rendering</p>
 <p>Сначала Event loop выполеняет все микро таски.После берет задачу из очереди макро и выполняет. После смотрит в микро и выполняет их если они там есть и так по кругу</p>

<div>`if(microTasks.length > 0) {`</div>
<div>  `do(microTasks)`</div>
<div>`} else {`</div>
<div> `do(makroTasks[0]`</div>
<div>`}`</div>
</div>
</details>