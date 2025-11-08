<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Download Anything - Download Videos from Any Platform</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #4361ee;
            --secondary: #3a0ca3;
            --accent: #f72585;
            --light: #f8f9fa;
            --dark: #212529;
            --success: #4cc9f0;
            --warning: #f8961e;
        }

        body {
            background-color: #f5f7fa;
            color: #333;
            line-height: 1.6;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }

        /* Header Styles */
        header {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 1rem 0;
            box-shadow: 0 2px 15px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            font-size: 1.8rem;
            font-weight: 800;
        }

        .logo i {
            margin-right: 10px;
            color: var(--accent);
            font-size: 2rem;
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin-left: 1.8rem;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
            padding: 5px 10px;
            border-radius: 5px;
        }

        .nav-links a:hover {
            color: var(--accent);
            background: rgba(255, 255, 255, 0.1);
        }

        .menu-toggle {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            padding: 6rem 0 4rem;
            text-align: center;
            background: linear-gradient(rgba(67, 97, 238, 0.9), rgba(58, 12, 163, 0.9)), url('https://images.unsplash.com/photo-1611162617213-7d7a39e9b1d7?ixlib=rb-4.0.3&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            clip-path: polygon(0 0, 100% 0, 100% 90%, 0 100%);
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1.5rem;
            text-shadow: 2px 2px 5px rgba(0, 0, 0, 0.3);
        }

        .hero p {
            font-size: 1.3rem;
            max-width: 700px;
            margin: 0 auto 2.5rem;
            opacity: 0.9;
        }

        .highlight {
            color: var(--accent);
            font-weight: 700;
        }

        /* Download Section */
        .download-section {
            padding: 5rem 0;
            background-color: white;
        }

        .download-container {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            padding: 3rem;
            position: relative;
            top: -50px;
        }

        .download-container h2 {
            text-align: center;
            margin-bottom: 2rem;
            color: var(--dark);
            font-size: 2.2rem;
        }

        .input-group {
            display: flex;
            margin-bottom: 1.5rem;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
        }

        .url-input {
            flex: 1;
            padding: 1.2rem;
            border: none;
            font-size: 1.1rem;
            outline: none;
            background: var(--light);
        }

        .download-btn {
            background: var(--primary);
            color: white;
            border: none;
            padding: 0 2.5rem;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s;
            font-size: 1.1rem;
        }

        .download-btn:hover {
            background: var(--secondary);
        }

        .download-btn:active {
            transform: scale(0.98);
        }

        .supported-platforms {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 1.5rem;
            margin-top: 2.5rem;
        }

        .platform {
            display: flex;
            align-items: center;
            background: var(--light);
            padding: 0.8rem 1.5rem;
            border-radius: 50px;
            font-weight: 600;
            transition: all 0.3s;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.08);
        }

        .platform:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 15px rgba(0, 0, 0, 0.1);
        }

        .platform i {
            margin-right: 10px;
            font-size: 1.3rem;
        }

        .youtube { color: #FF0000; }
        .facebook { color: #1877F2; }
        .instagram { color: #E4405F; }
        .twitter { color: #1DA1F2; }
        .tiktok { color: #000000; }
        .vimeo { color: #1AB7EA; }
        .dailymotion { color: #0066DC; }

        /* Features Section */
        .features {
            padding: 4rem 0;
            background-color: var(--light);
        }

        .section-title {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-title h2 {
            font-size: 2.8rem;
            color: var(--dark);
            margin-bottom: 1.2rem;
        }

        .section-title p {
            color: #6c757d;
            max-width: 700px;
            margin: 0 auto;
            font-size: 1.2rem;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 2.5rem;
        }

        .feature-card {
            background: white;
            padding: 2.5rem 2rem;
            border-radius: 15px;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.06);
            text-align: center;
            transition: all 0.4s;
            position: relative;
            overflow: hidden;
        }

        .feature-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background: linear-gradient(to right, var(--primary), var(--accent));
        }

        .feature-card:hover {
            transform: translateY(-15px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
        }

        .feature-icon {
            font-size: 3rem;
            margin-bottom: 1.8rem;
            background: linear-gradient(135deg, var(--primary), var(--accent));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .feature-card h3 {
            font-size: 1.6rem;
            margin-bottom: 1.2rem;
            color: var(--dark);
        }

        .feature-card p {
            color: #6c757d;
            line-height: 1.7;
        }

        /* How It Works */
        .how-it-works {
            padding: 5rem 0;
            background-color: white;
        }

        .steps {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            margin-top: 3rem;
            position: relative;
        }

        .steps::before {
            content: '';
            position: absolute;
            top: 60px;
            left: 10%;
            width: 80%;
            height: 5px;
            background: linear-gradient(to right, var(--primary), var(--accent));
            z-index: 1;
        }

        .step {
            flex: 1;
            min-width: 250px;
            text-align: center;
            padding: 0 1.5rem;
            margin-bottom: 2rem;
            position: relative;
            z-index: 2;
        }

        .step-number {
            width: 70px;
            height: 70px;
            background: white;
            color: var(--primary);
            border: 5px solid var(--primary);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            font-weight: 800;
            margin: 0 auto 1.8rem;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        .step h3 {
            margin-bottom: 1.2rem;
            color: var(--dark);
            font-size: 1.5rem;
        }

        .step p {
            color: #6c757d;
        }

        /* FAQ Section */
        .faq {
            padding: 5rem 0;
            background-color: var(--light);
        }

        .faq-container {
            max-width: 800px;
            margin: 0 auto;
        }

        .faq-item {
            margin-bottom: 1.2rem;
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: all 0.3s;
        }

        .faq-item:hover {
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
        }

        .faq-question {
            padding: 1.8rem;
            font-weight: 700;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 1.1rem;
            color: var(--dark);
        }

        .faq-question i {
            transition: transform 0.3s;
        }

        .faq-answer {
            padding: 0 1.8rem;
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.3s, padding 0.3s;
            color: #6c757d;
            line-height: 1.7;
        }

        .faq-answer.active {
            padding: 0 1.8rem 1.8rem;
            max-height: 500px;
        }

        .faq-item.active .faq-question i {
            transform: rotate(180deg);
        }

        /* Footer */
        footer {
            background: var(--dark);
            color: white;
            padding: 4rem 0 2rem;
        }

        .footer-content {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            margin-bottom: 3rem;
        }

        .footer-column {
            flex: 1;
            min-width: 250px;
            margin-bottom: 2.5rem;
        }

        .footer-column h3 {
            font-size: 1.4rem;
            margin-bottom: 1.8rem;
            position: relative;
            padding-bottom: 12px;
        }

        .footer-column h3::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 50px;
            height: 3px;
            background: var(--accent);
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 1rem;
        }

        .footer-links a {
            color: #adb5bd;
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-links a:hover {
            color: white;
            padding-left: 5px;
        }

        .social-links {
            display: flex;
            gap: 1.2rem;
            margin-top: 1.5rem;
        }

        .social-links a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 45px;
            height: 45px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            color: white;
            transition: all 0.3s;
            font-size: 1.2rem;
        }

        .social-links a:hover {
            background: var(--primary);
            transform: translateY(-5px);
        }

        .copyright {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #adb5bd;
            font-size: 0.9rem;
        }

        /* Download Options Modal */
        .download-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.7);
            z-index: 2000;
            align-items: center;
            justify-content: center;
        }

        .modal-content {
            background: white;
            border-radius: 15px;
            width: 90%;
            max-width: 600px;
            padding: 2.5rem;
            box-shadow: 0 15px 40px rgba(0, 0, 0, 0.2);
            position: relative;
            animation: modalAppear 0.4s;
        }

        @keyframes modalAppear {
            from { opacity: 0; transform: translateY(-50px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .close-modal {
            position: absolute;
            top: 20px;
            right: 20px;
            font-size: 1.5rem;
            cursor: pointer;
            color: #6c757d;
            transition: color 0.3s;
        }

        .close-modal:hover {
            color: var(--accent);
        }

        .format-options {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            gap: 1rem;
            margin: 1.5rem 0;
        }

        .format-option {
            background: var(--light);
            padding: 1.2rem;
            border-radius: 10px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s;
            border: 2px solid transparent;
        }

        .format-option:hover {
            background: white;
            border-color: var(--primary);
            transform: translateY(-5px);
        }

        .format-option.selected {
            background: white;
            border-color: var(--primary);
            box-shadow: 0 5px 15px rgba(67, 97, 238, 0.2);
        }

        .download-format-btn {
            width: 100%;
            padding: 1.2rem;
            background: var(--primary);
            color: white;
            border: none;
            border-radius: 10px;
            font-weight: 700;
            font-size: 1.1rem;
            cursor: pointer;
            transition: all 0.3s;
            margin-top: 1.5rem;
        }

        .download-format-btn:hover {
            background: var(--secondary);
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .menu-toggle {
                display: block;
            }

            .nav-links {
                position: fixed;
                top: 70px;
                left: 0;
                width: 100%;
                background: var(--secondary);
                flex-direction: column;
                align-items: center;
                padding: 2rem 0;
                transform: translateY(-100%);
                opacity: 0;
                transition: all 0.3s;
                z-index: 100;
                box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            }

            .nav-links.active {
                transform: translateY(0);
                opacity: 1;
            }

            .nav-links li {
                margin: 1rem 0;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .hero p {
                font-size: 1.1rem;
            }

            .input-group {
                flex-direction: column;
            }

            .url-input {
                border-radius: 10px 10px 0 0;
                margin-bottom: 0;
            }

            .download-btn {
                border-radius: 0 0 10px 10px;
                padding: 1.2rem;
            }

            .steps::before {
                display: none;
            }

            .download-container {
                padding: 2rem 1.5rem;
            }
        }

        /* Animation for download button */
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        .pulse {
            animation: pulse 1.5s infinite;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <nav class="navbar">
                <div class="logo">
                    <i class="fas fa-cloud-download-alt"></i>
                    <span>Download Anything</span>
                </div>
                <div class="menu-toggle" id="menuToggle">
                    <i class="fas fa-bars"></i>
                </div>
                <ul class="nav-links" id="navLinks">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#download">Download</a></li>
                    <li><a href="#features">Features</a></li>
                    <li><a href="#how-it-works">How It Works</a></li>
                    <li><a href="#faq">FAQ</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <h1>Download Videos from <span class="highlight">Any Platform</span></h1>
            <p>Fast, free, and easy video downloader for YouTube, Facebook, Instagram, TikTok, and many more platforms. No registration required.</p>
            <a href="#download" class="download-btn" style="display: inline-block; margin-top: 1.5rem; padding: 1rem 2.5rem; border-radius: 50px; text-decoration: none;" class="pulse">Start Downloading Now</a>
        </div>
    </section>

    <!-- Download Section -->
    <section class="download-section" id="download">
        <div class="container">
            <div class="download-container">
                <h2>Download Videos in Seconds</h2>
                <div class="input-group">
                    <input type="text" class="url-input" placeholder="Paste video link here (YouTube, Facebook, Instagram, TikTok, etc.)">
                    <button class="download-btn" id="downloadBtn">Download <i class="fas fa-download"></i></button>
                </div>
                <p style="text-align: center; color: #6c757d; margin-top: 1.5rem;">Supported platforms:</p>
                <div class="supported-platforms">
                    <div class="platform"><i class="fab fa-youtube youtube"></i> YouTube</div>
                    <div class="platform"><i class="fab fa-facebook facebook"></i> Facebook</div>
                    <div class="platform"><i class="fab fa-instagram instagram"></i> Instagram</div>
                    <div class="platform"><i class="fab fa-twitter twitter"></i> Twitter</div>
                    <div class="platform"><i class="fab fa-tiktok tiktok"></i> TikTok</div>
                    <div class="platform"><i class="fab fa-vimeo vimeo"></i> Vimeo</div>
                    <div class="platform"><i class="fas fa-video dailymotion"></i> Dailymotion</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section class="features" id="features">
        <div class="container">
            <div class="section-title">
                <h2>Why Choose Download Anything?</h2>
                <p>Our video downloader offers the best features for all your downloading needs</p>
            </div>
            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-bolt"></i>
                    </div>
                    <h3>Lightning Fast</h3>
                    <p>Download videos at the highest possible speed with our optimized servers and advanced technology.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-shield-alt"></i>
                    </div>
                    <h3>100% Safe & Secure</h3>
                    <p>Your privacy is our priority. We don't store any of your personal data or downloaded content.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-file-video"></i>
                    </div>
                    <h3>Multiple Formats</h3>
                    <p>Download videos in MP4, WEBM, 3GP, MKV and other popular formats with various quality options.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-mobile-alt"></i>
                    </div>
                    <h3>Mobile Friendly</h3>
                    <p>Works perfectly on all devices - desktop, tablet, and mobile. No app installation required.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-infinity"></i>
                    </div>
                    <h3>Unlimited Downloads</h3>
                    <p>No restrictions on the number of videos you can download. Download as much as you want.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">
                        <i class="fas fa-comment-dollar"></i>
                    </div>
                    <h3>Completely Free</h3>
                    <p>No hidden charges, watermarks, or subscription fees. Download as much as you want for free.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- How It Works -->
    <section class="how-it-works" id="how-it-works">
        <div class="container">
            <div class="section-title">
                <h2>How It Works</h2>
                <p>Downloading videos has never been easier. Just follow these simple steps</p>
            </div>
            <div class="steps">
                <div class="step">
                    <div class="step-number">1</div>
                    <h3>Copy Video URL</h3>
                    <p>Copy the link of the video you want to download from any supported platform.</p>
                </div>
                <div class="step">
                    <div class="step-number">2</div>
                    <h3>Paste URL</h3>
                    <p>Paste the copied URL into the input field on our website.</p>
                </div>
                <div class="step">
                    <div class="step-number">3</div>
                    <h3>Choose Format</h3>
                    <p>Select your preferred video format and quality from the available options.</p>
                </div>
                <div class="step">
                    <div class="step-number">4</div>
                    <h3>Download</h3>
                    <p>Click the download button and save the video to your device.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- FAQ Section -->
    <section class="faq" id="faq">
        <div class="container">
            <div class="section-title">
                <h2>Frequently Asked Questions</h2>
                <p>Find answers to common questions about our video downloader</p>
            </div>
            <div class="faq-container">
                <div class="faq-item">
                    <div class="faq-question">
                        <span>Is Download Anything really free to use?</span>
                        <i class="fas fa-chevron-down"></i>
                    </div>
                    <div class="faq-answer">
                        <p>Yes, Download Anything is completely free to use. There are no hidden charges, subscription fees, or limitations on the number of videos you can download. We believe in providing a free service to everyone.</p>
                    </div>
                </div>
                <div class="faq-item">
                    <div class="faq-question">
                        <span>Which platforms are supported?</span>
                        <i class="fas fa-chevron-down"></i>
                    </div>
                    <div class="faq-answer">
                        <p>We support a wide range of platforms including YouTube, Facebook, Instagram, Twitter, TikTok, Vimeo, Dailymotion, and many more. If you encounter a platform that isn't working, please contact us and we'll try to add support for it.</p>
                    </div>
                </div>
                <div class="faq-item">
                    <div class="faq-question">
                        <span>What video formats are available?</span>
                        <i class="fas fa-chevron-down"></i>
                    </div>
                    <div class="faq-answer">
                        <p>You can download videos in various formats including MP4, WEBM, 3GP, and MKV. We also offer different quality options from 144p to 4K, depending on the original video quality and platform restrictions.</p>
                    </div>
                </div>
                <div class="faq-item">
                    <div class="faq-question">
                        <span>Is it legal to download videos?</span>
                        <i class="fas fa-chevron-down"></i>
                    </div>
                    <div class="faq-answer">
                        <p>Downloading videos for personal use is generally acceptable, but distributing copyrighted content without permission is illegal. Please respect copyright laws and only download videos you have the right to access.</p>
                    </div>
                </div>
                <div class="faq-item">
                    <div class="faq-question">
                        <span>Do you store my data or downloaded videos?</span>
                        <i class="fas fa-chevron-down"></i>
                    </div>
                    <div class="faq-answer">
                        <p>No, we value your privacy. We don't store any personal data, downloaded videos, or your download history. All processing happens in real-time and files are delivered directly to you.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>Download Anything</h3>
                    <p>The fastest and easiest way to download videos from any platform. Free, secure, and unlimited.</p>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
                <div class="footer-column">
                    <h3>Quick Links</h3>
                    <ul class="footer-links">
                        <li><a href="#home">Home</a></li>
                        <li><a href="#download">Download</a></li>
                        <li><a href="#features">Features</a></li>
                        <li><a href="#how-it-works">How It Works</a></li>
                        <li><a href="#faq">FAQ</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Supported Platforms</h3>
                    <ul class="footer-links">
                        <li><a href="#">YouTube</a></li>
                        <li><a href="#">Facebook</a></li>
                        <li><a href="#">Instagram</a></li>
                        <li><a href="#">TikTok</a></li>
                        <li><a href="#">Twitter</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Legal</h3>
                    <ul class="footer-links">
                        <li><a href="#">Privacy Policy</a></li>
                        <li><a href="#">Terms of Service</a></li>
                        <li><a href="#">Cookie Policy</a></li>
                        <li><a href="#">DMCA</a></li>
                    </ul>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 Download Anything. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <!-- Download Options Modal -->
    <div class="download-modal" id="downloadModal">
        <div class="modal-content">
            <span class="close-modal" id="closeModal">&times;</span>
            <h2>Select Download Format</h2>
            <p>Choose your preferred video format and quality</p>
            <div class="format-options">
                <div class="format-option selected" data-format="mp4" data-quality="1080p">
                    <h4>MP4</h4>
                    <p>1080p HD</p>
                </div>
                <div class="format-option" data-format="mp4" data-quality="720p">
                    <h4>MP4</h4>
                    <p>720p HD</p>
                </div>
                <div class="format-option" data-format="mp4" data-quality="480p">
                    <h4>MP4</h4>
                    <p>480p</p>
                </div>
                <div class="format-option" data-format="webm" data-quality="720p">
                    <h4>WEBM</h4>
                    <p>720p HD</p>
                </div>
                <div class="format-option" data-format="mp3" data-quality="128kbps">
                    <h4>MP3</h4>
                    <p>Audio Only</p>
                </div>
                <div class="format-option" data-format="mp4" data-quality="360p">
                    <h4>MP4</h4>
                    <p>360p</p>
                </div>
            </div>
            <button class="download-format-btn" id="downloadFormatBtn">
                Download Now <i class="fas fa-download"></i>
            </button>
        </div>
    </div>

    <script>
        // Mobile menu toggle
        const menuToggle = document.getElementById('menuToggle');
        const navLinks = document.getElementById('navLinks');
        
        menuToggle.addEventListener('click', () => {
            navLinks.classList.toggle('active');
        });

        // Close mobile menu when clicking on a link
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                navLinks.classList.remove('active');
            });
        });

        // FAQ accordion
        document.querySelectorAll('.faq-question').forEach(question => {
            question.addEventListener('click', () => {
                const faqItem = question.parentElement;
                const answer = faqItem.querySelector('.faq-answer');
                
                // Close all other FAQ items
                document.querySelectorAll('.faq-item').forEach(item => {
                    if (item !== faqItem) {
                        item.classList.remove('active');
                        item.querySelector('.faq-answer').classList.remove('active');
                    }
                });
                
                // Toggle current FAQ item
                faqItem.classList.toggle('active');
                answer.classList.toggle('active');
            });
        });

        // Download modal functionality
        const downloadBtn = document.getElementById('downloadBtn');
        const downloadModal = document.getElementById('downloadModal');
        const closeModal = document.getElementById('closeModal');
        const formatOptions = document.querySelectorAll('.format-option');
        const downloadFormatBtn = document.getElementById('downloadFormatBtn');

        downloadBtn.addEventListener('click', () => {
            const urlInput = document.querySelector('.url-input');
            if (urlInput.value.trim() === '') {
                alert('Please enter a video URL');
                return;
            }
            
            // Simple URL validation
            if (!isValidUrl(urlInput.value)) {
                alert('Please enter a valid URL');
                return;
            }
            
            downloadModal.style.display = 'flex';
        });

        closeModal.addEventListener('click', () => {
            downloadModal.style.display = 'none';
        });

        // Close modal when clicking outside
        window.addEventListener('click', (e) => {
            if (e.target === downloadModal) {
                downloadModal.style.display = 'none';
            }
        });

        // Format selection
        formatOptions.forEach(option => {
            option.addEventListener('click', () => {
                formatOptions.forEach(opt => opt.classList.remove('selected'));
                option.classList.add('selected');
            });
        });

        // Final download button
        downloadFormatBtn.addEventListener('click', () => {
            const selectedOption = document.querySelector('.format-option.selected');
            const format = selectedOption.getAttribute('data-format');
            const quality = selectedOption.getAttribute('data-quality');
            
            // In a real application, this would trigger the actual download
            // For this demo, we'll just show a success message
            alert(`Your video is being downloaded in ${format.toUpperCase()} format with ${quality} quality. In a real application, the download would start now.`);
            
            downloadModal.style.display = 'none';
            
            // Reset the URL input
            document.querySelector('.url-input').value = '';
        });

        // Simple URL validation
        function isValidUrl(string) {
            try {
                new URL(string);
                return true;
            } catch (_) {
                return false;
            }
        }

        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if (targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
    </script>
</body>
</html>
