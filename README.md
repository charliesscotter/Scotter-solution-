# Scotter-solution-<!DOCTYPE html>
<html lang="sw">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Scotter Solution | Digital Agency</title>

<style>
    :root {
        --primary: #38bdf8;
        --bg-dark: #020617;
        --card-bg: #0f172a;
        --text-gray: #94a3b8;
    }

    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
        font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    }

    html {
        scroll-behavior: smooth;
    }

    body {
        background: var(--bg-dark);
        color: white;
        line-height: 1.6;
    }

    /* NAVBAR */
    header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 20px 5%;
        background: rgba(2, 6, 23, 0.9);
        backdrop-filter: blur(10px);
        position: sticky;
        top: 0;
        z-index: 1000;
        border-bottom: 1px solid #1e293b;
    }

    header h1 {
        color: var(--primary);
        font-size: 1.5rem;
        letter-spacing: 1px;
    }

    nav a {
        color: white;
        margin-left: 20px;
        text-decoration: none;
        font-size: 0.9rem;
        transition: 0.3s;
    }

    nav a:hover {
        color: var(--primary);
    }

    /* HERO SECTION */
    .hero {
        height: 85vh;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        background: radial-gradient(circle at center, #1e293b 0%, #020617 100%);
        text-align: center;
        padding: 0 20px;
    }

    .hero h2 {
        font-size: clamp(2rem, 5vw, 4rem);
        margin-bottom: 10px;
    }

    .hero span {
        color: var(--primary);
        text-shadow: 0 0 20px rgba(56, 189, 248, 0.3);
    }

    .hero p {
        color: var(--text-gray);
        max-width: 600px;
        margin-bottom: 30px;
    }

    .btn {
        padding: 12px 30px;
        background: var(--primary);
        color: #000;
        border-radius: 50px;
        text-decoration: none;
        font-weight: bold;
        transition: 0.3s;
        border: none;
        cursor: pointer;
        display: inline-block;
    }

    .btn:hover {
        transform: translateY(-3px);
        box-shadow: 0 10px 20px rgba(56, 189, 248, 0.3);
    }

    /* SERVICES */
    .services {
        padding: 80px 5%;
        text-align: center;
    }

    .section-title {
        margin-bottom: 40px;
        font-size: 2rem;
    }

    .cards {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
        gap: 25px;
        max-width: 1200px;
        margin: 0 auto;
    }

    .card {
        background: var(--card-bg);
        padding: 40px 30px;
        border-radius: 20px;
        border: 1px solid #1e293b;
        transition: 0.4s;
    }

    .card:hover {
        border-color: var(--primary);
        transform: translateY(-10px);
    }

    .card h3 {
        margin-bottom: 15px;
        color: var(--primary);
    }

    /* PRICING */
    .pricing {
        padding: 80px 5%;
        background: #070f22;
        text-align: center;
    }

    .price-box {
        background: var(--card-bg);
        width: 300px;
        margin: 15px;
        padding: 40px;
        border-radius: 20px;
        display: inline-block;
        vertical-align: top;
        border: 1px solid #1e293b;
    }

    .price-box.featured {
        border: 2px solid var(--primary);
        transform: scale(1.05);
    }

    .price-box h3 { color: var(--primary); margin-bottom: 10px; }
    .price-box .cost { font-size: 2.5rem; font-weight: bold; margin-bottom: 20px; }
    
    .pay-btn {
        width: 100%;
        margin-top: 20px;
        padding: 10px;
        border-radius: 5px;
        background: transparent;
        color: var(--primary);
        border: 1px solid var(--primary);
        cursor: pointer;
        transition: 0.3s;
    }

    .pay-btn:hover {
        background: var(--primary);
        color: black;
    }

    /* CONTACT */
    .contact {
        padding: 80px 5%;
        text-align: center;
    }

    .contact form {
        max-width: 500px;
        margin: 0 auto;
    }

    input, textarea {
        width: 100%;
        padding: 15px;
        margin-bottom: 15px;
        background: #0f172a;
        border: 1px solid #1e293b;
        color: white;
        border-radius: 8px;
    }

    input:focus, textarea:focus {
        outline: 1px solid var(--primary);
    }

    /* FOOTER */
    footer {
        padding: 40px;
        border-top: 1px solid #1e293b;
        text-align: center;
        color: var(--text-gray);
        font-size: 0.9rem;
    }

    /* MOBILE NAV */
    @media (max-width: 600px) {
        header { padding: 15px 20px; flex-direction: column; }
        nav { margin-top: 15px; }
        nav a { margin: 0 10px; font-size: 0.8rem; }
        .price-box { width: 100%; margin: 10px 0; }
    }
</style>
</head>

<body>

<header>
    <h1>Scotter Solution</h1>
    <nav>
        <a href="#">Home</a>
        <a href="#services">Huduma</a>
        <a href="#pricing">Bei</a>
        <a href="#contact">Mawasiliano</a>
    </nav>
</header>

<section class="hero">
    <h2>Tunajenga <span>Future ya Tech</span></h2>
    <p>Tunaandaa mifumo ya kidijitali, Apps na Website za kisasa zinazokuza biashara yako duniani kote.</p>
    <a href="#pricing" class="btn">Anza Project Leo</a>
</section>

<section id="services" class="services">
    <h2 class="section-title">Huduma Zetu</h2>
    <div class="cards">
        <div class="card">
            <h3>Website Development</h3>
            <p>Tunatengeneza website zenye kasi na zinazovutia kwa ajili ya biashara na kampuni.</p>
        </div>

        <div class="card">
            <h3>App Development</h3>
            <p>Suluhisho la mifumo ya Android na iOS inayorahisisha utendaji wa kazi zako.</p>
        </div>

        <div class="card">
            <h3>UI/UX Design</h3>
            <p>Mionekano ya kipekee inayompa mtumiaji urahisi na furaha anapotumia mfumo wako.</p>
        </div>
    </div>
</section>

<section id="pricing" class="pricing">
    <h2 class="section-title">Chagua Package Yako</h2>

    <div class="price-box">
        <h3>Basic</h3>
        <div class="cost">$50</div>
        <p>• One Page Website</p>
        <p>• Mobile Responsive</p>
        <p>• Support ya Mwezi 1</p>
        <button class="pay-btn" onclick="pay()">Chagua Hii</button>
    </div>

    <div class="price-box featured">
        <h3>Pro</h3>
        <div class="cost">$150</div>
        <p>• Full Website (Pages 5+)</p>
        <p>• SEO Optimization</p>
        <p>• Dashboard ya Admin</p>
        <button class="pay-btn" onclick="pay()" style="background:var(--primary); color:black;">Chagua Hii</button>
    </div>

    <div class="price-box">
        <h3>Premium</h3>
        <div class="cost">$300</div>
        <p>• E-commerce System</p>
        <p>• Mobile App (Android)</p>
        <p>• Custom Features</p>
        <button class="pay-btn" onclick="pay()">Chagua Hii</button>
    </div>
</section>

<section id="contact" class="contact">
    <h2 class="section-title">Wasiliana Nasi</h2>
    <form>
        <input type="text" placeholder="Jina lako kamili" required>
        <input type="email" placeholder="Barua Pepe (Email)" required>
        <textarea rows="5" placeholder="Elezea kidogo kuhusu project yako..." required></textarea>
        <button type="submit" class="btn">Tuma Ujumbe</button>
    </form>
</section>

<footer>
    <p>© 2026 Scotter Solution | Founder: Charles Bezarely</p>
    <p style="font-size: 12px; margin-top: 10px;">Designed with excellence in Tanzania</p>
</footer>

<script>
function pay() {
    alert("Asante kwa kuchagua Scotter Solution! Mifumo ya malipo (M-Pesa, Stripe) itaunganishwa hivi punde.");
}
</script>

</body>
</html>
