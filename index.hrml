<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>OLFU CyberGuard - Neural Horizon Security</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --olfu-green: #006633;
            --olfu-green-light: #008844;
            --olfu-green-dark: #004422;
            --neon-cyan: #00ffcc;
            --neon-blue: #0099ff;
            --dark-bg: #0a0a0f;
            --darker-bg: #050508;
            --glass-bg: rgba(0, 102, 51, 0.1);
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Inter', sans-serif;
            background: var(--dark-bg);
            color: #fff;
            overflow-x: hidden;
        }

        /* Navigation */
        .navbar {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            background: rgba(0, 0, 0, 0.8);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(0, 255, 204, 0.1);
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 1rem;
            font-family: 'Orbitron', sans-serif;
            font-weight: 700;
            font-size: 1.2rem;
            color: var(--neon-cyan);
        }

        .logo img {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            border: 2px solid var(--olfu-green);
            object-fit: contain;
            background: white;
        }

        .burger-menu {
            width: 40px;
            height: 40px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            gap: 6px;
            cursor: pointer;
            z-index: 1001;
            padding: 8px;
            background: rgba(0, 102, 51, 0.2);
            border-radius: 8px;
            border: 1px solid var(--olfu-green);
            transition: all 0.3s ease;
        }

        .burger-menu:hover {
            background: var(--olfu-green);
            box-shadow: 0 0 20px rgba(0, 255, 204, 0.3);
        }

        .burger-menu span {
            width: 100%;
            height: 2px;
            background: var(--neon-cyan);
            transition: all 0.3s ease;
        }

        .burger-menu.active span:nth-child(1) {
            transform: rotate(45deg) translate(5px, 5px);
        }

        .burger-menu.active span:nth-child(2) {
            opacity: 0;
        }

        .burger-menu.active span:nth-child(3) {
            transform: rotate(-45deg) translate(5px, -5px);
        }

        .nav-overlay {
            position: fixed;
            top: 0;
            right: -100%;
            width: 100%;
            height: 100vh;
            background: rgba(0, 0, 0, 0.95);
            backdrop-filter: blur(20px);
            z-index: 999;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            gap: 2rem;
            transition: right 0.5s ease;
        }

        .nav-overlay.active {
            right: 0;
        }

        .nav-overlay a {
            font-family: 'Orbitron', sans-serif;
            font-size: 2rem;
            color: #fff;
            text-decoration: none;
            padding: 1rem 2rem;
            border: 2px solid transparent;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .nav-overlay a::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(0, 255, 204, 0.2), transparent);
            transition: left 0.5s ease;
        }

        .nav-overlay a:hover::before {
            left: 100%;
        }

        .nav-overlay a:hover {
            color: var(--neon-cyan);
            border-color: var(--olfu-green);
            text-shadow: 0 0 20px var(--neon-cyan);
        }

        /* Hero Section - Neural Horizon */
        .hero {
            min-height: 100vh;
            position: relative;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            background: radial-gradient(ellipse at center, rgba(0, 102, 51, 0.3) 0%, transparent 70%);
        }

        #particles-canvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
        }

        .hero-content {
            position: relative;
            z-index: 2;
            text-align: center;
            padding: 2rem;
            max-width: 900px;
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.5rem 1.5rem;
            background: rgba(0, 102, 51, 0.2);
            border: 1px solid var(--olfu-green);
            border-radius: 50px;
            font-size: 0.9rem;
            color: var(--neon-cyan);
            margin-bottom: 2rem;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { box-shadow: 0 0 20px rgba(0, 255, 204, 0.2); }
            50% { box-shadow: 0 0 40px rgba(0, 255, 204, 0.4); }
        }

        .hero h1 {
            font-family: 'Orbitron', sans-serif;
            font-size: clamp(2.5rem, 8vw, 5rem);
            font-weight: 900;
            margin-bottom: 1rem;
            background: linear-gradient(135deg, #fff 0%, var(--neon-cyan) 50%, var(--olfu-green-light) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: 0 0 40px rgba(0, 255, 204, 0.3);
            letter-spacing: -2px;
        }

        .hero p {
            font-size: clamp(1rem, 2vw, 1.3rem);
            color: rgba(255, 255, 255, 0.8);
            margin-bottom: 2rem;
            line-height: 1.6;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }

        .hero-stats {
            display: flex;
            gap: 3rem;
            justify-content: center;
            margin-bottom: 2rem;
            flex-wrap: wrap;
        }

        .stat {
            text-align: center;
        }

        .stat-number {
            font-family: 'Orbitron', sans-serif;
            font-size: 2.5rem;
            color: var(--neon-cyan);
            display: block;
        }

        .stat-label {
            font-size: 0.9rem;
            color: rgba(255, 255, 255, 0.6);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .hero-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 1rem 2.5rem;
            border: none;
            border-radius: 50px;
            font-family: 'Orbitron', sans-serif;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            font-size: 0.95rem;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--olfu-green) 0%, var(--olfu-green-light) 100%);
            color: #fff;
            box-shadow: 0 0 30px rgba(0, 102, 51, 0.4);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 40px rgba(0, 255, 204, 0.4);
        }

        .btn-secondary {
            background: transparent;
            color: var(--neon-cyan);
            border: 2px solid var(--olfu-green);
        }

        .btn-secondary:hover {
            background: rgba(0, 102, 51, 0.2);
            box-shadow: 0 0 30px rgba(0, 255, 204, 0.2);
        }

        .scroll-indicator {
            position: absolute;
            bottom: 2rem;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 0.5rem;
            color: rgba(255, 255, 255, 0.5);
            font-size: 0.8rem;
            animation: bounce 2s infinite;
            z-index: 2;
        }

        @keyframes bounce {
            0%, 100% { transform: translateX(-50%) translateY(0); }
            50% { transform: translateX(-50%) translateY(-10px); }
        }

        /* About Section - 3D Carousel */
        .about-section {
            padding: 6rem 5%;
            background: var(--darker-bg);
            position: relative;
        }

        .section-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-header h2 {
            font-family: 'Orbitron', sans-serif;
            font-size: clamp(2rem, 5vw, 3rem);
            margin-bottom: 1rem;
            color: var(--neon-cyan);
        }

        .section-header p {
            color: rgba(255, 255, 255, 0.7);
            max-width: 600px;
            margin: 0 auto;
        }

        /* 3D Carousel Container */
        .carousel-container {
            perspective: 1000px;
            width: 100%;
            max-width: 400px;
            margin: 0 auto;
            height: 500px;
            position: relative;
        }

        .carousel {
            width: 100%;
            height: 100%;
            position: relative;
            transform-style: preserve-3d;
            transition: transform 0.5s ease;
        }

        .carousel-card {
            position: absolute;
            width: 280px;
            height: 380px;
            left: 50%;
            top: 50%;
            margin-left: -140px;
            margin-top: -190px;
            border-radius: 20px;
            background: rgba(0, 0, 0, 0.8);
            border: 2px solid var(--olfu-green);
            padding: 2rem;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
            /* Electric Border Effect */
            box-shadow: 
                0 0 20px rgba(0, 255, 204, 0.3),
                inset 0 0 20px rgba(0, 102, 51, 0.2);
            animation: electricBorder 2s infinite alternate;
        }

        @keyframes electricBorder {
            0% {
                box-shadow: 
                    0 0 20px rgba(0, 255, 204, 0.3),
                    inset 0 0 20px rgba(0, 102, 51, 0.2),
                    0 0 40px rgba(0, 255, 204, 0.1);
            }
            100% {
                box-shadow: 
                    0 0 40px rgba(0, 255, 204, 0.6),
                    inset 0 0 30px rgba(0, 102, 51, 0.4),
                    0 0 60px rgba(0, 255, 204, 0.3);
            }
        }

        .carousel-card::before {
            content: '';
            position: absolute;
            top: -2px;
            left: -2px;
            right: -2px;
            bottom: -2px;
            background: linear-gradient(45deg, var(--olfu-green), var(--neon-cyan), var(--olfu-green));
            border-radius: 20px;
            z-index: -1;
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .carousel-card:hover::before {
            opacity: 1;
        }

        .carousel-card.active {
            transform: scale(1.1);
            z-index: 10;
        }

        .carousel-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .carousel-card h3 {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.3rem;
            color: var(--neon-cyan);
            margin-bottom: 1rem;
        }

        .carousel-card p {
            font-size: 0.9rem;
            color: rgba(255, 255, 255, 0.7);
            line-height: 1.6;
        }

        .carousel-nav {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-top: 2rem;
        }

        .carousel-btn {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            border: 2px solid var(--olfu-green);
            background: transparent;
            color: var(--neon-cyan);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: all 0.3s ease;
            font-size: 1.2rem;
        }

        .carousel-btn:hover {
            background: var(--olfu-green);
            box-shadow: 0 0 30px rgba(0, 255, 204, 0.4);
        }

        .carousel-dots {
            display: flex;
            justify-content: center;
            gap: 0.5rem;
            margin-top: 1.5rem;
        }

        .dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background: rgba(255, 255, 255, 0.3);
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .dot.active {
            background: var(--neon-cyan);
            box-shadow: 0 0 10px var(--neon-cyan);
        }

        /* Card positioning for 3D effect */
        .carousel-card:nth-child(1) { transform: rotateY(0deg) translateZ(300px); }
        .carousel-card:nth-child(2) { transform: rotateY(72deg) translateZ(300px); }
        .carousel-card:nth-child(3) { transform: rotateY(144deg) translateZ(300px); }
        .carousel-card:nth-child(4) { transform: rotateY(216deg) translateZ(300px); }
        .carousel-card:nth-child(5) { transform: rotateY(288deg) translateZ(300px); }

        /* Login CTA */
        .login-cta {
            text-align: center;
            margin-top: 3rem;
            padding: 2rem;
            background: rgba(0, 102, 51, 0.1);
            border-radius: 20px;
            border: 1px solid rgba(0, 255, 204, 0.2);
        }

        .login-cta p {
            color: rgba(255, 255, 255, 0.8);
            margin-bottom: 1rem;
        }

        .login-cta .btn-primary {
            background: linear-gradient(135deg, var(--neon-cyan) 0%, var(--olfu-green) 100%);
        }

        /* Footer */
        footer {
            padding: 3rem 5%;
            background: var(--darker-bg);
            border-top: 1px solid rgba(0, 102, 51, 0.3);
            text-align: center;
        }

        .footer-content {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 1rem;
        }

        .footer-logo {
            display: flex;
            align-items: center;
            gap: 1rem;
            font-family: 'Orbitron', sans-serif;
            color: var(--neon-cyan);
        }

        .footer-logo img {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: white;
            padding: 3px;
        }

        footer p {
            color: rgba(255, 255, 255, 0.5);
            font-size: 0.9rem;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .navbar {
                padding: 1rem 3%;
            }

            .hero-stats {
                gap: 1.5rem;
            }

            .stat-number {
                font-size: 1.8rem;
            }

            .carousel-container {
                height: 400px;
            }

            .carousel-card {
                width: 240px;
                height: 320px;
                margin-left: -120px;
                margin-top: -160px;
                padding: 1.5rem;
            }

            .carousel-card:nth-child(1) { transform: rotateY(0deg) translateZ(200px); }
            .carousel-card:nth-child(2) { transform: rotateY(72deg) translateZ(200px); }
            .carousel-card:nth-child(3) { transform: rotateY(144deg) translateZ(200px); }
            .carousel-card:nth-child(4) { transform: rotateY(216deg) translateZ(200px); }
            .carousel-card:nth-child(5) { transform: rotateY(288deg) translateZ(200px); }

            .nav-overlay a {
                font-size: 1.5rem;
            }
        }

        @media (max-width: 480px) {
            .hero h1 {
                font-size: 2rem;
            }

            .btn {
                padding: 0.8rem 1.5rem;
                font-size: 0.85rem;
            }

            .carousel-card {
                width: 200px;
                height: 280px;
                margin-left: -100px;
                margin-top: -140px;
            }

            .carousel-card h3 {
                font-size: 1.1rem;
            }

            .carousel-card p {
                font-size: 0.8rem;
            }
        }

        /* Loading animation */
        .loader {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: var(--dark-bg);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 9999;
            transition: opacity 0.5s ease;
        }

        .loader.hidden {
            opacity: 0;
            pointer-events: none;
        }

        .loader-circle {
            width: 80px;
            height: 80px;
            border: 4px solid rgba(0, 102, 51, 0.3);
            border-top-color: var(--neon-cyan);
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }
    </style>
</head>
<body>
    <!-- Loader -->
    <div class="loader" id="loader">
        <div class="loader-circle"></div>
    </div>

    <!-- Navigation -->
    <nav class="navbar">
        <div class="logo">
            <img src="https://upload.wikimedia.org/wikipedia/en/thumb/4/4f/Our_Lady_of_Fatima_University_seal.svg/1200px-Our_Lady_of_Fatima_University_seal.svg.png" alt="OLFU Logo" onerror="this.src='data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><circle cx=%2250%22 cy=%2250%22 r=%2245%22 fill=%22%23006633%22/><text x=%2250%22 y=%2255%22 text-anchor=%22middle%22 fill=%22white%22 font-size=%2220%22>OLFU</text></svg>'">
            <span>OLFU CyberGuard</span>
        </div>
        <div class="burger-menu" id="burgerMenu">
            <span></span>
            <span></span>
            <span></span>
        </div>
    </nav>

    <!-- Navigation Overlay -->
    <div class="nav-overlay" id="navOverlay">
        <a href="index.html">Home</a>
        <a href="#about">About</a>
        <a href="login.html">Login</a>
        <a href="login.html?signup=true">Sign Up</a>
    </div>

    <!-- Hero Section -->
    <section class="hero">
        <canvas id="particles-canvas"></canvas>
        <div class="hero-content">
            <div class="hero-badge">
                <span>🔒</span>
                <span>Exclusive for OLFU Students</span>
            </div>
            <h1>Neural Horizon</h1>
            <p>Embark on a journey to unveil the future of intelligent cybersecurity systems. Protecting the digital frontier of Our Lady of Fatima University.</p>
            <div class="hero-stats">
                <div class="stat">
                    <span class="stat-number" id="stat1">0</span>
                 
