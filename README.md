 <!DOCTYPE html>

<html lang="ru">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>JAILBREAK HUB</title>

<style>

*{box-sizing:border-box;margin:0;padding:0}

body{

 background:#080808;color:#eee;

 font-family:Arial,sans-serif;

}

header{

 padding:22px 7%;

 display:flex;justify-content:space-between;

 align-items:center;border-bottom:1px solid #222;

 position:sticky;top:0;background:#090909;

 z-index:10;

}

.logo{font-size:23px;font-weight:900;letter-spacing:2px}

.logo span{color:#a855f7}

nav a{color:#aaa;text-decoration:none;margin-left:20px;font-size:13px}

nav a:hover{color:#bd79ff}

.hero{

 text-align:center;padding:100px 20px 85px;

 background:radial-gradient(ellipse at center,#28103e 0%,#080808 65%);

}

.tag{

 display:inline-block;border:1px solid #923cff;

 color:#c58aff;padding:8px 15px;

 border-radius:30px;font-size:11px;letter-spacing:2px;

}

h1{font-size:clamp(38px,8vw,76px);margin:24px 0 15px}

h1 span{color:#ad63ff}

.hero p{color:#999;line-height:1.7;max-width:520px;margin:auto}

.btn{

 display:inline-block;background:#9b4de8;

 color:white;padding:14px 24px;border-radius:9px;

 text-decoration:none;font-weight:bold;margin:25px 8px 0;

 transition:.2s;

}

.btn:hover{background:#b879ff;transform:translateY(-2px)}

.btn.secondary{background:#19151f;border:1px solid #59317c}

section{padding:65px 7%}

.heading{font-size:30px;margin-bottom:12px}

.sub{color:#888;margin-bottom:28px}

.search{

 width:100%;padding:16px;background:#111;

 border:1px solid #292929;border-radius:10px;

 color:white;margin-bottom:25px;outline:none;

}

.search:focus{border-color:#a855f7}

.grid{

 display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));

 gap:17px;

}

.card{

 background:#101010;border:1px solid #242424;

 border-radius:13px;padding:24px;transition:.2s;

}

.card:hover{border-color:#8541bc;transform:translateY(-3px)}

.icon{font-size:28px;margin-bottom:17px}

.card h3{margin-bottom:12px;font-size:18px}

.card p{color:#999;font-size:13px;line-height:1.7}

.card button{

 background:#21142b;border:1px solid #63378a;

 color:#d5a5ff;padding:11px 15px;border-radius:7px;

 margin-top:18px;cursor:pointer;

}

.card button:hover{background:#382044}

.label{font-size:10px;color:#bd7bff;letter-spacing:1px;margin-bottom:10px}

.guide{

 display:none;background:#111;border:1px solid #573174;

 border-radius:12px;padding:25px;margin-top:22px;

 line-height:1.8;color:#bbb;

}

.guide h3{color:white;margin-bottom:12px}

.guide ul{padding-left:22px}

.guide li{margin:8px 0}

.warning{

 background:#211b10;border:1px solid #59451e;

 color:#e7c78c;padding:15px;border-radius:9px;

 margin-top:17px;font-size:13px;

}

.faq-item{

 border-bottom:1px solid #292929;padding:20px 0;

}

.faq-item summary{cursor:pointer;font-weight:bold}

.faq-item p{color:#999;margin-top:12px;line-height:1.7}

.support{

 text-align:center;

 background:radial-gradient(ellipse at center,#251139,#080808 70%);

 padding:80px 20px;

}

footer{

 text-align:center;padding:25px;

 border-top:1px solid #222;color:#666;font-size:12px;

}

@media(max-width:600px){

 nav{display:none}

 section{padding:45px 5%}

 .hero{padding:75px 15px}

}

</style>

</head>

<body>

<header>

 <div class="logo">JAILBREAK<span> HUB</span></div>

 <nav>

  <a href="#home">Главная</a>

  <a href="#guides">Туториалы</a>

  <a href="#faq">FAQ</a>

  <a href="#support">Поддержка</a>

 </nav>

</header>

<div class="hero" id="home">

 <span class="tag">APPLE CUSTOMIZATION COMMUNITY</span>

 <h1>YOUR DEVICE.<br><span>YOUR RULES.</span></h1>

 <p>Информационный центр по Jailbreak. Разбирайся в инструментах, совместимости iOS и настройке своего устройства.</p>

 <a href="#guides" class="btn">Открыть туториалы ↗</a>

 <a href="#support" class="btn secondary">Поддержка</a>

</div>

<section id="guides">

 <h2 class="heading">Библиотека туториалов</h2>

 <p class="sub">Гайды и полезные материалы для пользователей Apple.</p>

 <input class="search" id="search" placeholder="🔎 Найти туториал..." oninput="filterCards()">

 <div class="grid" id="cards">

  <div class="card" data-name="подготовка iphone резервная копия">

   <div class="icon">📱</div>

   <div class="label">НАЧАЛО</div>

   <h3>Подготовка iPhone</h3>

   <p>Что проверить перед изучением Jailbreak: резервные копии, свободное место и состояние устройства.</p>

   <button onclick="showGuide('prep')">Читать гайд →</button>

  </div>

  <div class="card" data-name="совместимость ios версии">

   <div class="icon">🔍</div>

   <div class="label">ВАЖНО</div>

   <h3>Совместимость iOS</h3>

   <p>Как определить модель iPhone, версию системы и проверить совместимость инструментов.</p>

   <button onclick="showGuide('compat')">Читать гайд →</button>

  </div>

  <div class="card" data-name="что такое jailbreak">

   <div class="icon">🔓</div>

   <div class="label">ОСНОВЫ</div>

   <h3>Что такое Jailbreak?</h3>

   <p>Принцип работы, возможности, ограничения и основные разновидности.</p>

   <button onclick="showGuide('what')">Читать гайд →</button>

  </div>

  <div class="card" data-name="rootless rootful">

   <div class="icon">⚙️</div>

   <div class="label">ТЕХНОЛОГИИ</div>

   <h3>Rootless и Rootful</h3>

   <p>Разница между двумя архитектурами и почему это важно для совместимости.</p>

   <button onclick="showGuide('root')">Читать гайд →</button>

  </div>

  <div class="card" data-name="tweaks твики">

   <div class="icon">🎨</div>

   <div class="label">КАСТОМИЗАЦИЯ</div>

   <h3>Что такое Tweaks?</h3>

   <p>Как работают твики и какие возможности кастомизации они предоставляют.</p>

   <button onclick="showGuide('tweaks')">Читать гайд →</button>

  </div>

  <div class="card" data-name="безопасность риски">

   <div class="icon">🛡️</div>

   <div class="label">БЕЗОПАСНОСТЬ</div>

   <h3>Безопасность</h3>

   <p>Как не устанавливать подозрительные пакеты и защищать личные данные.</p>

   <button onclick="showGuide('security')">Читать гайд →</button>

  </div>

  <div class="card" data-name="ошибки проблемы">

   <div class="icon">🧰</div>

   <div class="label">ПОМОЩЬ</div>

   <h3>Частые ошибки</h3>

   <p>Что делать при сбоях, нехватке памяти и проблемах с приложениями.</p>

   <button onclick="showGuide('errors')">Читать гайд →</button>

  </div>

  <div class="card" data-name="удаление jailbreak восстановление">

   <div class="icon">♻️</div>

   <div class="label">ВОССТАНОВЛЕНИЕ</div>

   <h3>Удаление Jailbreak</h3>

   <p>Общие принципы возвращения устройства к стандартной системе iOS.</p>

   <button onclick="showGuide('remove')">Читать гайд →</button>

  </div>

 </div>

 <div class="guide" id="guide">

  <h3 id="guideTitle"></h3>

  <div id="guideText"></div>

  <button onclick="closeGuide()" style="cursor:pointer;margin-top:20px;padding:10px 15px;background:#29202f;color:white;border:0;border-radius:7px">Закрыть</button>

 </div>

</section>

<section id="faq">

 <h2 class="heading">Частые вопросы</h2>

 <p class="sub">Ответы на популярные вопросы сообщества.</p>

 <details class="faq-item">

  <summary>Jailbreak безопасен?</summary>

  <p>Он может снижать уровень защиты устройства, вызывать нестабильность и создавать риски для данных. Всё зависит от метода и условий использования.</p>

 </details>

 <details class="faq-item">

  <summary>Можно ли потерять данные?</summary>

  <p>Да, при сбоях возможна потеря данных. Перед любыми изменениями сделай резервную копию.</p>

 </details>

 <details class="faq-item">

  <summary>Подходит ли один метод всем iPhone?</summary>

  <p>Нет. Совместимость зависит от модели устройства, версии iOS и конкретного инструмента.</p>

 </details>

 <details class="faq-item">

  <summary>Можно ли вернуть стандартную iOS?</summary>

  <p>Обычно устройство можно восстановить официальными средствами Apple. Возможности восстановления зависят от ситуации.</p>

 </details>

</section>

<div class="support" id="support">

 <span class="tag">24/7 COMMUNITY SUPPORT</span>

 <h2 class="heading" style="margin-top:22px">Нужна помощь?</h2>

 <p class="sub">Возникли вопросы? Напиши в Telegram.</p>

 <a class="btn" href="https://t.me/durow20067" target="_blank">✈ Написать в поддержку</a>

</div>

<footer>

 JAILBREAK HUB © 2026<br><br>

 Неофициальный информационный проект. Не связан с Apple Inc.

</footer>

<script>

const guides={

prep:["Подготовка iPhone",`

<ul>

<li>Определи точную модель iPhone в настройках.</li>

<li>Проверь установленную версию iOS.</li>

<li>Создай резервную копию через iCloud или компьютер.</li>

<li>Убедись, что помнишь пароль Apple Account.</li>

<li>Проверь свободное место и состояние аккумулятора.</li>

</ul>

<div class="warning">⚠ Не начинай эксперименты без резервной копии.</div>`],

compat:["Совместимость iOS",`

<ul>

<li>Открой Настройки → Основные → Об этом устройстве.</li>

<li>Запиши модель и версию iOS.</li>

<li>Изучи официальную документацию выбранного проекта.</li>

<li>Проверяй совместимость именно с твоей моделью.</li>

<li>Не доверяй сайтам, обещающим универсальный Jailbreak.</li>

</ul>`],

what:["Что такое Jailbreak?",`

Jailbreak — изменение стандартных ограничений iOS, позволяющее получить дополнительные возможности настройки системы.

<ul>

<li>Установка дополнительных модификаций.</li>

<li>Изменение интерфейса.</li>

<li>Дополнительные системные функции.</li>

<li>Использование сторонних компонентов.</li>

</ul>

<div class="warning">Важно: Jailbreak может ослабить защиту устройства.</div>`],

root:["Rootless и Rootful",`

<strong>Rootless:</strong> модификации размещаются вне обычной системной области.</p>

<p><strong>Rootful:</strong> архитектура предполагает более широкий доступ к системным областям.</p>

<p>Совместимость твиков зависит от архитектуры и версии iOS.`],

tweaks:["Что такое Tweaks?",`

Tweaks — дополнительные модификации интерфейса или поведения системы.

<ul>

<li>Изменение внешнего вида.</li>

<li>Настройка элементов интерфейса.</li>

<li>Дополнительные функции.</li>

<li>Изменение поведения отдельных компонентов.</li>

</ul>

Используй только проверенные и совместимые пакеты.`],

security:["Безопасность",`

<ul>

<li>Не устанавливай неизвестные профили конфигурации.</li>

<li>Не вводи Apple Account на подозрительных страницах.</li>

<li>Проверяй разработчика и источник программ.</li>

<li>Не отключай защиту ради неизвестных файлов.</li>

<li>Делай резервные копии.</li>

</ul>`],

errors:["Частые ошибки",`

<ul>

<li>Проверь свободное место.</li>

<li>Перезагрузи устройство при обычном системном сбое.</li>

<li>Проверь официальную документацию инструмента.</li>

<li>Не устанавливай несовместимые пакеты повторно.</li>

<li>При серьёзных проблемах обратись к официальной поддержке Apple.</li>

</ul>`],

remove:["Удаление Jailbreak",`

<ul>

<li>Сохрани важные фотографии и документы.</li>

<li>Изучи способ удаления в документации конкретного инструмента.</li>

<li>Если требуется полное восстановление, используй официальные средства Apple.</li>

<li>Не прерывай процесс восстановления.</li>

</ul>

<div class="warning">⚠ Восстановление может удалить данные. Сначала сделай резервную копию.</div>`]

};

function showGuide(id){

 const g=guides[id];

 document.getElementById('guideTitle').textContent=g[0];

 document.getElementById('guideText').innerHTML=g[1];

 document.getElementById('guide').style.display='block';

 document.getElementById('guide').scrollIntoView({behavior:'smooth'});

}

function closeGuide(){

 document.getElementById('guide').style.display='none';

}

function filterCards(){

 const q=document.getElementById('search').value.toLowerCase();

 document.querySelectorAll('.card').forEach(c=>{

});

}

</script>

</body>

</html>

