<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TechNudgeR</title>
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap" rel="stylesheet">
    <style>
        /* General Styles */
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Roboto', sans-serif; }
        body { line-height: 1.6; background-color: #f9f9f9; color: #333; }

        /* Header */
        header { background-color: #1a73e8; color: #fff; padding: 1rem 2rem; display: flex; justify-content: space-between; align-items: center; }
        header h1 { font-size: 1.8rem; }
        nav a { color: #fff; text-decoration: none; margin-left: 1.5rem; font-weight: 500; }
        nav a:hover { text-decoration: underline; }

        /* Hero Section */
        .hero { background: url('https://via.placeholder.com/1500x500') no-repeat center center/cover; height: 500px; display: flex; justify-content: center; align-items: center; color: #fff; text-align: center; }
        .hero h2 { font-size: 2.5rem; background-color: rgba(0,0,0,0.5); padding: 1rem 2rem; border-radius: 10px; }

        /* Services */
        .services { display: flex; flex-wrap: wrap; justify-content: center; padding: 4rem 2rem; gap: 2rem; }
        .service-card { background: #fff; padding: 2rem; border-radius: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); flex: 1 1 250px; max-width: 300px; text-align: center; transition: transform 0.3s; }
        .service-card:hover { transform: translateY(-10px); }
        .service-card h3 { margin-bottom: 1rem; color: #1a73e8; }

        /* Footer */
        footer { background-color: #222; color: #fff; text-align: center; padding: 2rem; margin-top: 2rem; }
        footer a { color: #1a73e8; text-decoration: none; }
        footer a:hover { text-decoration: underline; }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <h1>TechNudgeR</h1>
        <nav>
            <a href="#services">Services</a>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <h2>Your Go-To Tech Upgrade & Accessories Store</h2>
    </section>

    <!-- Services Section -->
    <section id="services" class="services">
        <div class="service-card">
            <h3>PC Upgrades</h3>
            <p>Boost your computer's performance with our premium upgrade services.</p>
        </div>
        <div class="service-card">
            <h3>Tech Accessories</h3>
            <p>Find the latest gadgets and accessories for all your tech needs.</p>
        </div>
        <div class="service-card">
            <h3>Repairs & Support</h3>
            <p>Fast and reliable repairs to keep your devices running smoothly.</p>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2025 TechNudgeR. All rights reserved.</p>
        <p><a href="mailto:info@technudger.com">info@technudger.com</a></p>
    </footer>

    <!-- Smooth scrolling -->
    <script>
        document.querySelectorAll('nav a').forEach(anchor => {
            anchor.addEventListener('click', function(e){
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({ behavior: 'smooth' });
            });
        });
    </script>
</body>
</html> Techy
