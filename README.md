<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ваш проект — Готовый одностраничник</title>
    <style>
        :root {
            --accent: #6e8efb;
            --bg: #ffffff;
            --text: #1f2937;
            --muted: #6b7280;
            --card-bg: #f9fafb;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', system-ui, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.6;
            padding: 0;
            margin: 0;
        }

        section {
            max-width: 1200px;
            margin: 0 auto;
            padding: 60px 20px;
        }

        .hero {
            display: flex;
            flex-wrap: wrap;
            gap: 40px;
            align-items: center;
        }

        .hero > div {
            flex: 1;
            min-width: 300px;
        }

        h1 {
            font-size: 2.5rem;
            margin-bottom: 20px;
            line-height: 1.2;
        }

        p {
            margin-bottom: 24px;
            font-size: 1.1rem;
        }

        .buttons {
            display: flex;
            gap: 16px;
            flex-wrap: wrap;
        }

        .btn {
            padding: 12px 24px;
            border: none;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s;
        }

        .btn.primary {
            background: var(--accent);
            color: white;
        }

        .btn.primary:hover {
            filter: brightness(1.1);
        }

        .btn.ghost {
            background: transparent;
            border: 2px solid var(--accent);
            color: var(--accent);
        }

        .btn.ghost:hover {
            background: rgba(110, 142, 251, 0.1);
        }

        .card {
            background: var(--card-bg);
            padding: 24px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        }

        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 16px;
            margin-top: 24px;
        }

        .gallery img {
            width: 100%;
            height: 160px;
            object-fit: cover;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }

        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 24px;
        }

        .feature {
            padding: 24px;
            border-radius: 12px;
        }

        .contact {
            display: grid;
            grid-template-columns: 1fr 300px;
            gap: 40px;
        }

        .contact form {
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        input, textarea {
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-family: inherit;
        }

        textarea {
            min-height: 120px;
            resize: vertical;
        }

        footer {
            text-align: center;
            padding: 30px 20px;
            background: #f1f5f9;
            color: var(--muted);
            font-size: 0.9rem;
        }

        @media (max-width: 768px) {
            .hero, .contact {
                flex-direction: column;
            }
            h1 {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>

<section class="hero">
  <div>
    <h1>Яркий одностраничный сайт для вашего проекта</h1>
    <p>Современный, адаптивный и готовый к использованию шаблон одностраничника. Отлично подойдёт для стартапа, продукта или портфолио.</p>
    <div class="buttons">
      <button class="btn primary" onclick="scrollToSection('contact')">Начать проект</button>
      <button class="btn ghost" onclick="scrollToSection('features')">Узнать больше</button>
    </div>

    <div class="card" style="margin-top:20px;">
      <div style="display:flex;justify-content:space-between;align-items:center">
        <div>
          <div style="font-size:13px;color:var(--muted)">Готовый пакет</div>
          <div style="font-weight:800;font-size:18px">От 199€</div>
        </div>
        <div style="font-size:12px;color:var(--muted)">Доставка: 2–3 недели</div>
      </div>
    </div>
  </div>

  <aside class="card">
    <h3 style="margin-top:0">Быстрый превью</h3>
    <p class="small">Ниже — пример того, как будет выглядеть небольшая галерея и карточки услуг.</p>
    <div class="gallery" style="margin-top:12px">
      <img src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="img1">
      <img src="https://images.unsplash.com/photo-1504384308090-c894fdcc538d?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="img2">
      <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="img3">
    </div>
  </aside>
</section>

<section id="features">
  <div class="features">
    <div class="feature card">
      <div style="display:flex;align-items:center;gap:12px">
        <div style="width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#3b82f6);display:flex;align-items:center;justify-content:center;font-weight:700;color:white">UI</div>
        <div>
          <h3>Дизайн интерфейса</h3>
          <p>Чистые макеты, адаптивная типографика и удобная навигация — всё что нужно для конверсии.</p>
        </div>
      </div>
    </div>

    <div class="feature card">
      <div style="display:flex;align-items:center;gap:12px">
        <div style="width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,#06b6d4,#3b82f6);display:flex;align-items:center;justify-content:center;font-weight:700;color:white">WS</div>
        <div>
          <h3>Разработка</h3>
          <p>Оптимизированный код, быстрая загрузка и SEO‑готовность — сайт будет работать как часы.</p>
        </div>
      </div>
    </div>

    <div class="feature card">
      <div style="display:flex;align-items:center;gap:12px">
        <div style="width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,#f97316,#f43f5e);display:flex;align-items:center;justify-content:center;font-weight:700;color:white">SV</div>
        <div>
          <h3>Поддержка</h3>
          <p>Техническая поддержка и хостинг — опционально, по запросу.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="gallery" style="margin-top:26px">
  <h2>Портфолио</h2>
  <div class="gallery">
    <img src="https://images.unsplash.com/photo-1515378791036-0648a3ef77b2?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="p1">
    <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="p2">
    <img src="https://images.unsplash.com/photo-1506765515384-028b60a970df?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="p3">
  </div>
</section>

<section id="contact">
  <div class="contact">
    <div>
      <h2>Свяжитесь с нами</h2>
      <p class="small">Оставьте заявку — мы ответим в течение 1 рабочего дня.</p>
      <form onsubmit="handleSubmit(event)">
        <input type="text" id="name" placeholder="Имя" required>
        <input type="email" id="email" placeholder="Email" required>
        <input type="text" id="subject" placeholder="Тема">
        <textarea id="message" placeholder="Сообщение" required></textarea>
        <div style="display:flex;gap:12px">
          <button class="btn primary" type="submit">Отправить</button>
          <button class="btn ghost" type="button" onclick="fillExample()">Заполнить пример</button>
        </div>
      </form>
    </div>

    <aside class="card">
      <h3>Контакты</h3>
      <p class="small">Email: hello@pxstudio.example</p>
      <p class="small">Телефон: +371 2 123 4567</p>
      <div style="margin-top:12px">
        <strong>Адрес</strong>
        <div class="small">Riga, Latvia</div>
      </div>
    </aside>
  </div>
</section>

<footer>
  <div>© <span id="year"></span> PX Studio</div>
  <div style="display:flex;gap:12px">
    <a href="#">Политика конфиденциальности</a>
    <a href="#">Условия</a>
  </div>
</footer>

<!-- 👇👇👇 СКРИПТ ВИДЖЕТА ЧАТА — ВСТАВЛЕН ЗДЕСЬ 👇👇👇 -->
<script src="https://admin.chatme.ai/widget/common.js" async data-widget-id="ee57bf66c856ad70feb98144d7efea4a"></script>

<!-- Скрипты для работы кнопок (если нужно) -->
<script>
    function scrollToSection(id) {
        document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
    }

    function handleSubmit(event) {
        event.preventDefault();
        alert('Форма отправлена! (В демо-режиме)');
    }

    function fillExample() {
        document.getElementById('name').value = 'Иван Иванов';
        document.getElementById('email').value = 'example@mail.com';
        document.getElementById('subject').value = 'Запрос на разработку';
        document.getElementById('message').value = 'Здравствуйте! Меня интересует разработка одностраничного сайта под ключ.';
    }

    // Установим текущий год в футере
    document.getElementById('year').textContent = new Date().getFullYear();
</script>

</body>
</html>
