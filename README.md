Клинч — экипировка борцов

Учебный сайт-каталог экипировки для борьбы на HTML и CSS: шапка с меню, баннер, блок "О зале", каталог из карточек товаров (трико, борцовки, шлемы, щитки, бинты), контакты и подвал. Страница адаптивная, работает офлайн после открытия index.html.

Что внутри
[index1.html](https://github.com/user-attachments/files/35970011/index1.html) — разметка страницы: структура сайта, тексты, цены, карточки товаров, ссылки-якоря по разделам.
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Клинч — экипировка борцов</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:"Segoe UI",Tahoma,Geneva,Verdana,sans-serif;color:#e8e6e1;background:#14161a;line-height:1.5}
header{display:flex;justify-content:space-between;align-items:center;padding:18px 48px;background:#1d2128;border-bottom:3px solid #d9a441;position:sticky;top:0;z-index:20}
.logo{font-size:24px;font-weight:700;letter-spacing:2px;color:#f4c96d}
.logo span{color:#d9a441}
nav a{color:#cfd2d6;text-decoration:none;margin-left:26px;font-size:15px;font-weight:500;letter-spacing:.5px;transition:color .15s}
nav a:hover{color:#f4c96d}
.banner{background:linear-gradient(120deg,#1a1d23 0%,#232833 60%,#1d2128 100%);border-bottom:2px solid #3a3f4a;padding:74px 48px;text-align:center;position:relative;overflow:hidden}
.banner::after{content:"";position:absolute;inset:0;background:radial-gradient(circle at 70% 20%,rgba(217,164,65,.18),transparent 55%);pointer-events:none}
.banner svg{position:absolute;right:48px;top:50%;transform:translateY(-50%);opacity:.25;pointer-events:none}
.banner h1{font-size:46px;font-weight:800;letter-spacing:3px;color:#f4c96d;position:relative}
.banner p{font-size:18px;opacity:.85;margin-top:14px;max-width:640px;margin-left:auto;margin-right:auto;position:relative}
.about{padding:56px 48px;max-width:1080px;margin:0 auto;display:grid;grid-template-columns:1.2fr 1fr;gap:44px;align-items:center}
.about h2{font-size:28px;font-weight:700;letter-spacing:2px;color:#f4c96d;margin-bottom:18px}
.about p{opacity:.9;font-size:16px;margin-bottom:14px}
.badge{display:inline-block;background:#2a2f38;border:1px solid #d9a441;color:#f4c96d;font-size:13px;font-weight:600;padding:5px 14px;border-radius:30px;letter-spacing:1px;margin-bottom:20px}
.menu{padding:48px 48px 80px;background:#1d2128}
.menu .wrap{max-width:1080px;margin:0 auto}
.menu h2{font-size:28px;font-weight:700;letter-spacing:2px;color:#f4c96d;margin-bottom:8px}
.menu .sub{opacity:.7;font-size:15px;margin-bottom:34px}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
.card{background:#232833;border:1px solid #333944;border-radius:10px;overflow:hidden;transition:transform .18s,border-color .18s,box-shadow .18s}
.card:hover{transform:translateY(-4px);border-color:#d9a441;box-shadow:0 12px 28px rgba(0,0,0,.45)}
.card .thumb{width:100%;height:150px;background:#1c2028;display:flex;align-items:center;justify-content:center;border-bottom:1px solid #2b3039}
.card .thumb svg{width:92px;height:92px;opacity:.92}
.card .body{padding:20px 24px 24px}
.card .tag{font-size:12px;font-weight:700;letter-spacing:1px;color:#d9a441;text-transform:uppercase;margin-bottom:10px}
.card h3{font-size:19px;font-weight:700;margin-bottom:8px}
.card p{font-size:14px;opacity:.82;margin-bottom:16px}
.card .price{font-size:20px;font-weight:800;color:#f4c96d;letter-spacing:1px}
.card .price small{font-size:13px;color:#8a8f98;font-weight:400}
.contacts{padding:56px 48px;max-width:1080px;margin:0 auto;display:grid;grid-template-columns:1fr 1fr;gap:44px;border-top:2px solid #3a3f4a}
.contacts h2{font-size:26px;font-weight:700;color:#f4c96d;letter-spacing:1px;margin-bottom:18px}
.box p{margin-bottom:12px;font-size:15px;opacity:.9}
.box b{color:#f4c96d}
.hours li{list-style:none;display:flex;justify-content:space-between;padding:7px 0;border-bottom:1px solid #2b3039;font-size:15px}
.hours li span{opacity:.75}
footer{padding:26px 48px;background:#14161a;border-top:2px solid #2a2f38;text-align:center;font-size:14px;opacity:.7;letter-spacing:1px}
@media(max-width:860px){.about,.contacts{grid-template-columns:1fr}.grid{grid-template-columns:repeat(2,1fr)}header,.banner,.about,.menu,.contacts,.wrap{padding-left:24px;padding-right:24px}.banner h1{font-size:34px}.banner svg{display:none}}
</style>
</head>
<body>

<header>
  <div class="logo">КЛИНЧ <span>//</span> экипировка</div>
  <nav>
    <a href="#about">О зале</a>
    <a href="#menu">Экипировка</a>
    <a href="#contacts">Контакты</a>
  </nav>
</header>

<section class="banner">
  <svg viewBox="0 0 220 120" aria-hidden="true"><g fill="none" stroke="#d9a441" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M30 95 L70 60 L110 90 L150 50 L190 85"/><path d="M70 60 L60 30"/><path d="M110 90 L100 55"/><path d="M150 50 L140 20"/></g></svg>
  <h1>ЭКИПИРОВКА ДЛЯ БОРЬБЫ</h1>
  <p>Трико, борцовки, шлемы и защита — подбираем под вес, стиль и ковёр. Всё, что нужно на тренировку, в одном месте.</p>
</section>

<section class="about" id="about">
  <div>
    <span class="badge">с 2016 года · зал «Клинч»</span>
    <h2>Снаряжение, которое держит захват</h2>
    <p>Мы сами боремся — вольная, греко-римская, дзюдо, самбо. Поэтому в каталоге только то, что прошло ковёр: не скользит в захвате, не рвётся на срыве и не натирает на пятой минуте.</p>
    <p>Трико шьём из плотного нейлона с усиленными швами на плече и пройме. Борцовки — с жёстким задником и цепкой подошвой, которую хватает на сезон ковра, а не на месяц.</p>
    <p>Подбираем по весовой категории и уровню: новичку не продаём соревновательный шлем за 12 тысяч, а разряднику — не предлагаем «просто трико» из стока.</p>
  </div>
  <div>
    <div class="card" style="border-color:#d9a441">
      <div class="thumb" aria-hidden="true"><svg viewBox="0 0 120 120"><g fill="none" stroke="#d9a441" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><rect x="22" y="28" width="76" height="64" rx="6"/><path d="M22 44 L60 22 L98 44"/><path d="M44 92 L60 76 L76 92"/></g></svg></div>
      <div class="body">
        <div class="tag">Клинч · склад</div>
        <h3>Как устроен подбор</h3>
        <p>Называешь вес, стиль и сколько раз в неделю ковёр — собираем комплект под тебя: трико + борцовки + защита. Остаток размера проверяем по таблице, а не на глаз.</p>
      </div>
    </div>
    <div class="card" style="margin-top:18px">
      <div class="thumb" aria-hidden="true"><svg viewBox="0 0 120 120"><g fill="none" stroke="#8a8f98" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><rect x="24" y="30" width="72" height="62" rx="6"/><path d="M24 46 L60 26 L96 46"/><path d="M46 92 L60 78 L74 92"/></g></svg></div>
      <div class="body">
        <div class="tag">Клинч · обмен</div>
        <h3>Не подошло — поменяли</h3>
        <p>Трико село не так, борцовка жмёт в подъёме — приносишь в зал, меняем размер в тот же день. Без чека, без «срок вышел».</p>
      </div>
    </div>
  </div>
</section>

<section class="menu" id="menu">
  <div class="wrap">
    <h2>Каталог</h2>
    <div class="sub">восемь позиций · цены под сезон и поставку</div>
    <div class="grid">

      <div class="card">
        <div class="thumb" aria-hidden="true"><svg viewBox="0 0 120 120"><g fill="none" stroke="#e91e63" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><path d="M28 30 L60 16 L92 30"/><path d="M28 40 L60 26 L92 40"/><path d="M22 60 Q22 98 60 98 Q98 98 98 60"/><path d="M44 60 L44 96 M76 60 L76 96"/></g></svg></div>
        <div class="body">
          <div class="tag">Трико</div>
          <h3>Тренировочное трико</h3>
          <p>Нейлон 240 г/м², усиленные швы на плече и пройме. Не тянется в захвате, не просвечивает на срыве. Два кроя: вольная и греко-римская.</p>
          <div class="price">3 900 ₽ <small>· цвета: синий, красный, белый</small></div>
        </div>
      </div>

      <div class="card">
        <div class="thumb" aria-hidden="true"><svg viewBox="0 0 120 120"><g fill="none" stroke="#ff7043" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><path d="M26 70 L44 44 L62 70"/><path d="M58 70 L76 44 L94 70"/><path d="M44 44 Q44 28 60 28 Q76 28 76 44"/><path d="M44 58 L76 58"/></g></svg></div>
        <div class="body">
          <div class="tag">Борцовки</div>
          <h3>Борцовки «Клинч»</h3>
          <p>Жёсткий задник, цепкая резиновая подошва, фиксация голеностопа. Не скользят на ковре, держат срыв в сторону.</p>
          <div class="price">5 400 ₽ <small>· размеры 36–47</small></div>
        </div>
      </div>

      <div class="card">
        <div class="thumb" aria-hidden="true"><svg viewBox="0 0 120 120"><g fill="none" stroke="#4caf50" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><circle cx="60" cy="46" r="26"/><path d="M38 86 Q38 104 60 104 Q82 104 82 86"/><path d="M46 62 L46 78 M60 62 L60 72 M74 62 L74 78"/></g></svg></div>
        <div class="body">
          <div class="tag">Защита</div>
          <h3>Шлем тренировочный</h3>
          <p>Пенополиуретан, съёмная подкладка, застёжка на подбородке. Гасит удар в висок и затылок, не мешает дышать.</p>
          <div class="price">2 800 ₽ <small>· S / M / L / XL</small></div>
        </div>
      </div>

      <div class="card">
        <div class="thumb" aria-hidden="true"><svg viewBox="0 0 120 120"><g fill="none" stroke="#26a69a" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><rect x="34" y="26" width="52" height="72" rx="8"/><path d="M34 50 L86 50"/><path d="M60 26 L60 42"/><path d="M44 98 L52 92 M68 98 L76 92"/></g></svg></div>
        <div class="body">
          <div class="tag">Защита</div>
          <h3>Щитки на голень</h3>
          <p>Пена высокой плотности, фиксация двумя резинками. Не крутятся на проходе в ноги, не давят на подъём.</p>
          <div class="price">1 600 ₽ <small>· пара</small></div>
        </div>
      </div>

      <div class="card">
        <div class="thumb" aria-hidden="true"><svg viewBox="0 0 120 120"><g fill="none" stroke="#ab47bc" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><path d="M40 34 L60 22 L80 34"/><path d="M36 44 L60 32 L84 44"/><path d="M30 56 Q30 100 60 100 Q90 100 90 56"/><path d="M48 64 L48 96 M72 64 L72 96"/></g></svg></div>
        <div class="body">
          <div class="tag">Аксессуар</div>
          <h3>Бинты кистевые</h3>
          <p>Хлопок с эластаном, 4,5 м. Фиксируют запястье на бросках и захватах, не пережимают на разминке.</p>
          <div class="price">750 ₽ <small>· пара · чёрный, белый</small></div>
        </div>
      </div>

      <div class="card">
        <div class="thumb" aria-hidden="true"><svg viewBox="0 0 120 120"><g fill="none" stroke="#42a5f5" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><path d="M30 30 L60 16 L90 30"/><path d="M30 40 L60 26 L90 40"/><path d="M24 60 Q24 96 60 96 Q96 96 96 60"/><path d="M42 62 L42 94 M78 62 L78 94"/><path d="M60 60 L60 94"/></g></svg></div>
        <div class="body">
          <div class="tag">Трико</div>
          <h3>Соревновательное трико</h3>
          <p>Облегчённый нейлон 190 г/м², допуск UWW. Для ковра на разряд и выше — не для ежедневной стирки в машинке.</p>
          <div class="price">7 200 ₽ <small>· под заказ, 5 дней</small></div>
        </div>
      </div>

      <div class="card">
        <div class="thumb" aria-hidden="true"><svg viewBox="0 0 120 120"><g fill="none" stroke="#d9a441" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><path d="M28 72 L46 48 L64 72"/><path d="M56 72 L74 48 L92 72"/><path d="M46 48 Q46 32 60 32 Q74 32 74 48"/><path d="M40 60 L80 60"/><path d="M46 84 L46 96 M74 84 L74 96"/></g></svg></div>
        <div class="body">
          <div class="tag">Борцовки</div>
          <h3>Борцовки «Соревнование»</h3>
          <p>Тонкая подошва на разметку ковра, усиленный носок. Для тех, кто уже знает свой размер — берём без примерки.</p>
          <div class="price">8 900 ₽ <small>· размеры 38–46</small></div>
        </div>
      </div>

      <div class="card">
        <div class="thumb" aria-hidden="true"><svg viewBox="0 0 120 120"><g fill="none" stroke="#d4e157" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"><rect x="36" y="26" width="48" height="72" rx="6"/><path d="M36 44 L84 44"/><path d="M60 26 L60 40"/><path d="M50 98 L60 88 L70 98"/></g></svg></div>
        <div class="body">
          <div class="tag">Уход</div>
          <h3>Стирка и ковёр</h3>
          <p>Средство для трико и борцовок: не разъедает нейлон, убирает запах ковра, не вымывает цвет. 1 л на 30 стирок.</p>
          <div class="price">950 ₽ <small>· 1 л</small></div>
        </div>
      </div>

    </div>
  </div>
</section>

<section class="contacts" id="contacts">
  <div class="box">
    <h2>Где взять</h2>
    <p><b>Зал «Клинч»</b> — г. Ваш город, ул. Ковровая, 14, вход со стороны ковра №2.</p>
    <p><b>Телефон:</b> +7 (000) 000-00-00 — звони до тренировки, после ковра не слышим.</p>
    <p><b>Почта:</b> klinch@primer.ru — пиши размеры и стиль, соберём комплект к тренировке.</p>
    <p>Примерка — в зале, до и после ковра. По вторникам и четвергам с 18:00 до 20:00 — стоим у ковра №2, можно подойти без звонка.</p>
  </div>
  <div class="box">
    <h2>Часы работы</h2>
    <ul class="hours">
      <li><span>Пн–Пт</span><span>10:00 – 21:00</span></li>
      <li><span>Сб</span><span>11:00 – 19:00</span></li>
      <li><span>Вс</span><span>выходной</span></li>
      <li><span>Примерка у ковра</span><span>Вт, Чт 18:00 – 20:00</span></li>
    </ul>
    <p style="margin-top:20px;font-size:14px;opacity:.75">Каталог может меняться: цены и размеры зависят от поставки и сезона. Остаток по своему размеру уточняй по телефону.</p>
  </div>
</section>

<footer>
  КЛИНЧ · экипировка борцов · учебный сайт-каталог на HTML и CSS
</footer>

</body>
</html>

Стили прописаны прямо в <style> внутри index.html (тёмная тема зала, акцент цвета разметки ковра, адаптив под мобильные).

Как открыть локально

Откройте файл index.html в любом браузере двойным кликом или через меню "Файл → Открыть". Сайт сразу заработает без сервера.
