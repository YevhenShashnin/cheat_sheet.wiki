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

`if(microTasks.length > 0) {`
  `do(microTasks)`
`} else {`
 `do(makroTasks[0]`
`}`
`repeat`
</div>
</details>

## В чем разница между null и undefined?

<details>
<summary>В чем разница между null и undefined?</summary>
<div>
<p>null и undefined являются особыми типами данных в JS. Оба значения ложные.</p>
<p>undefined это значение по умолчанию:</p>
<ul>
 <li>переменная которая была объявлена, но не было присвоено значение</li>
 <li>функция которая ничего не возвращает. Без return</li>
 <li>несуществующие свойство объекта</li>
</ul>
<p>null это отсутствие значения. Оно присваивается явно.</p>
</div>
</details>

## Для чего используется оператор "&&"?

<details>
<summary>&&</summary>
<div>
<p>&& находит и возвращает первое ложное значение, либо последний операнд</p>
</div>
</details>

## Д Для чего используется оператор "||"?

<details>
<summary>||</summary>
<div>
<p>|| находит и возвращает первое истинное значение</p>
</div>
</details>

## Что такое DOM??

<details>
<summary>DOM - </summary>
<div>
<p>|| находит и возвращает первое истинное значение</p>
</div>
</details>


