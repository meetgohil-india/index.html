<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dev | Portfolio</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;600&family=Inter:wght@400;800&display=swap" rel="stylesheet">
</head>
<body>
    <div class="background-blur"></div>
    
    <nav>
        <div class="nav-container">
            <span class="console-text">guest@dev:~$ <span class="cursor">_</span></span>
            <div class="links">
                <a href="#work">.projects()</a>
                <a href="#contact">.connect()</a>
            </div>
        </div>
    </nav>

    <main>
        <section class="hero">
            <div class="badge">Available for Projects</div>
            <h1>Building logic into <span class="gradient-text">Digital Art.</span></h1>
            <p class="typewriter">Full-stack solutions & elegant architecture.</p>
            <div class="cta-group">
                <a href="#work" class="primary-btn">View Repository</a>
                <button id="system-check" class="secondary-btn">System Check</button>
            </div>
        </section>

        <section id="work">
            <h2 class="section-title">// Selected Repositories</h2>
            <div class="grid">
                <div class="card">
                    <div class="card-header"><span></span><span></span><span></span></div>
                    <h3>Project_Alpha.js</h3>
                    <p>High-performance data visualization engine built with React.</p>
                    <div class="tags"><span>React</span><span>D3.js</span></div>
                </div>
                <div class="card">
                    <div class="card-header"><span></span><span></span><span></span></div>
                    <h3>Neural_Interface.py</h3>
                    <p>Machine learning model optimized for edge computing latency.</p>
                    <div class="tags"><span>Python</span><span>TensorFlow</span></div>
                </div>
            </div>
        </section>

        <section id="contact">
            <div class="form-container">
                <h2>Initialize Contact</h2>
                <form action="https://formspree.io/f/your-id" method="POST">
                    <input type="email" name="email" placeholder="Email Address" required>
                    <textarea name="message" placeholder="Define project requirements..." required></textarea>
                    <button type="submit" class="primary-btn">Execute Send</button>
                </form>
            </div>
        </section>
    </main>

    <script src="script.js"></script>
</body>
</html>
