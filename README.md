# chpu2 
<!DOCTYPE html>
<html lang="uk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Майстри ЧПУ — Професійна металообробка</title>
    <style>
        :root {
            --bg-dark: #121417;
            --bg-card: #1c2026;
            --accent: #ff6b00;
            --accent-hover: #e05e00;
            --text-main: #f0f2f5;
            --text-muted: #9aa0a6;
            --border: #2c313a;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-main);
            line-height: 1.6;
        }

        /* Навігація */
        header {
            background-color: rgba(18, 20, 23, 0.95);
            border-bottom: 1px solid var(--border);
            position: sticky;
            top: 0;
            z-index: 1000;
            padding: 15px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 800;
            letter-spacing: 1px;
            text-transform: uppercase;
        }

        .logo span {
            color: var(--accent);
        }

        nav a {
            color: var(--text-main);
            text-decoration: none;
            margin-left: 25px;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--accent);
        }

        /* Головний екран */
        .hero {
            background: linear-gradient(rgba(18, 20, 23, 0.8), rgba(18, 20, 23, 0.9)),
                        url('https://images.unsplash.com/photo-1565439398533-319263869079?auto=format&fit=crop&w=1920&q=80') center/cover;
            padding: 120px 5%;
            text-align: center;
            border-bottom: 1px solid var(--border);
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 20px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--text-muted);
            max-width: 700px;
            margin: 0 auto 30px;
        }

        .btn {
            display: inline-block;
            background-color: var(--accent);
            color: #fff;
            padding: 14px 32px;
            text-decoration: none;
            font-weight: 700;
            border-radius: 4px;
            text-transform: uppercase;
            transition: background 0.3s;
            border: none;
            cursor: pointer;
        }

        .btn:hover {
            background-color: var(--accent-hover);
        }

        /* Секції */
        section {
            padding: 80px 5%;
            max-width: 1300px;
            margin: 0 auto;
        }

        .section-title {
            font-size: 2.2rem;
            margin-bottom: 40px;
            text-align: center;
            text-transform: uppercase;
        }

        .section-title span {
            color: var(--accent);
        }

        /* Картки обладнання та послуг */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }

        .card {
            background-color: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 30px;
            transition: transform 0.3s, border-color 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
            border-color: var(--accent);
        }

        .card h3 {
            font-size: 1.4rem;
            margin-bottom: 15px;
            color: var(--accent);
        }

        .card ul {
            list-style: none;
            margin-top: 15px;
        }

        .card ul li {
            margin-bottom: 8px;
            color: var(--text-muted);
            padding-left: 18px;
            position: relative;
        }

        .card ul li::before {
            content: "▪";
            color: var(--accent);
            position: absolute;
            left: 0;
        }

        /* Таблиця технічних параметрів */
        .specs-table {
            width: 100%;
            border-collapse: collapse;
            background-color: var(--bg-card);
            border-radius: 8px;
            overflow: hidden;
        }

        .specs-table th, .specs-table td {
            padding: 15px 20px;
            text-align: left;
            border-bottom: 1px solid var(--border);
        }

        .specs-table th {
            background-color: #242931;
            color: var(--accent);
            text-transform: uppercase;
            font-size: 0.9rem;
        }

        /* Форма зворотного зв'язку */
        .contact-box {
            background-color: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 40px;
            max-width: 600px;
            margin: 0 auto;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: var(--text-muted);
        }

        .form-group input, .form-group textarea, .form-group select {
            width: 100%;
            padding: 12px;
            background-color: var(--bg-dark);
            border: 1px solid var(--border);
            color: var(--text-main);
            border-radius: 4px;
            font-size: 1rem;
        }

        .form-group input:focus, .form-group textarea:focus {
            outline: none;
            border-color: var(--accent);
        }

        /* Підвал */
        footer {
            background-color: #0d0e11;
            border-top: 1px solid var(--border);
            text-align: center;
            padding: 30px 5%;
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        @media (max-width: 768px) {
            .hero h1 { font-size: 2rem; }
            nav { display: none; }
        }
    </style>
</head>
<body>

    <!-- Шапка сайту -->
    <header>
        <div class="logo">МАЙСТРИ <span>ЧПУ</span></div>
        <nav>
            <a href="#machines">Верстати</a>
            <a href="#services">Послуги</a>
            <a href="#specs">Точність</a>
            <a href="#contact">Замовити розрахунок</a>
        </nav>
    </header>

    <!-- Головний екран -->
    <div class="hero">
        <h1>Високоточна обробка металу на верстатах з ЧПУ</h1>
        <p>Токарні, фрезерні та багатоосьові роботи за кресленнями замовника. Серійне виробництво та виготовлення одиничних деталей з допуском до 0.005 мм.</p>
        <a href="#contact" class="btn">Надіслати креслення</a>
    </div>

    <!-- Парк верстатів -->
    <section id="machines">
        <h2 class="section-title">Наш парк <span>верстатів</span></h2>
        <div class="grid">
            <div class="card">
                <h3>Токарні центри з ЧПУ</h3>
                <p>Обробка тіл обертання будь-якої складності з автоматичною подачею прутка та приводним інструментом.</p>
                <ul>
                    <li>Стійки керування: Fanuc, Siemens</li>
                    <li>Максимальний діаметр: до 450 мм</li>
                    <li>Довжина обробки: до 1000 мм</li>
                    <li>Нарізання різьби всіх стандартів</li>
                </ul>
            </div>

            <div class="card">
                <h3>Фрезерні обробні центри</h3>
                <p>3-х, 4-х та 5-ти осьова обробка корпусних деталей, прес-форм, матриць та кронштейнів.</p>
                <ul>
                    <li>Робочий стіл: 1200 × 600 × 600 мм</li>
                    <li>Швидкість шпинделя: до 15 000 об/хв</li>
                    <li>Магазин на 24 інструменти</li>
                    <li>Висока чистота поверхні (Ra 0.8)</li>
                </ul>
            </div>

            <div class="card">
                <h3>Електроерозійні та лазерні комплекси</h3>
                <p>Вирізання складних контурів, шпонкових пазів та твердих сплавів без термічної деформації.</p>
                <ul>
                    <li>Дротяно-вирізні верстати</li>
                    <li>Оптоволоконний лазер для листового металу</li>
                    <li>Обробка загартованих сталей (до 65 HRC)</li>
                    <li>Мінімальний розхід матеріалу</li>
                </ul>
            </div>
        </div>
    </section>

    <!-- Можливості та матеріали -->
    <section id="specs">
        <h2 class="section-title">Технічні <span>можливості</span></h2>
        <table class="specs-table">
            <thead>
                <tr>
                    <th>Параметр</th>
                    <th>Показник</th>
                    <th>Примітка</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Матеріали</td>
                    <td>Сталь (45, 40Х, 9ХС), нержавійка (AISI 304/316), алюміній (Д16Т, АМг6), латунь, бронза, титан, капролон</td>
                    <td>Матеріал замовника або з нашого складу</td>
                </tr>
                <tr>
                    <td>Точність позиціонування</td>
                    <td>± 0.005 мм</td>
                    <td>Контроль ВТК після кожної партії</td>
                </tr>
                <tr>
                    <td>Формати креслень</td>
                    <td>STEP, IGES, DXF, DWG, PDF, SolidWorks</td>
                    <td>Розробка 3D-моделі за ескізом або зразком</td>
                </tr>
                <tr>
                    <td>Обсяг партії</td>
                    <td>Від 1 шт. до 10 000+ шт.</td>
                    <td>Гнучке переналагодження верстатів</td>
                </tr>
            </tbody>
        </table>
    </section>

    <!-- Форма заявки -->
    <section id="contact">
        <h2 class="section-title">Розрахунок <span>вартості</span></h2>
        <div class="contact-box">
            <form id="orderForm">
                <div class="form-group">
                    <label>Ваше ім'я або компанія</label>
                    <input type="text" placeholder="Іван Петренко" required>
                </div>
                <div class="form-group">
                    <label>Телефон або Telegram</label>
                    <input type="text" placeholder="+38 (0__) ___-__-__" required>
                </div>
                <div class="form-group">
                    <label>Тип обробки</label>
                    <select>
                        <option>Токарна обробка ЧПУ</option>
                        <option>Фрезерна обробка ЧПУ</option>
                        <option>Комплексне виготовлення деталі</option>
                        <option>Розробка креслення / 3D-моделі</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>Опис завдання (матеріал, кількість, посилання на креслення)</label>
                    <textarea rows="4" placeholder="Потрібно виготовити 50 втулок зі сталі 40Х..."></textarea>
                </div>
                <button type="submit" class="btn" style="width: 100%;">Відправити заявку</button>
            </form>
        </div>
    </section>

    <!-- Підвал -->
    <footer>
        <p>© 2026 «Майстри ЧПУ». Усі права захищено. Професійна металообробка на верстатах з числовим програмним керуванням.</p>
    </footer>

    <script>
        document.getElementById('orderForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Заявку прийнято! Інженер-технолог зв’яжеться з вами найближчим часом.');
            this.reset();
        });
    </script>

</body>
</html>
