<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Keerthana P S - BCA Student</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&family=Playfair+Display:wght@400;500;600;700&display=swap');
        
        * {
            font-family: 'Poppins', sans-serif;
        }
        
        .hero-section {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            position: relative;
            overflow: hidden;
        }
        
        .hero-section::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, rgba(255,255,255,0) 70%);
            transform: rotate(30deg);
        }
        
        .floating {
            animation: float 6s ease-in-out infinite;
        }
        
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
        }
        
        .skill-bar {
            height: 10px;
            border-radius: 5px;
            background: rgba(255,255,255,0.2);
            overflow: hidden;
        }
        
        .skill-fill {
            height: 100%;
            border-radius: 5px;
            background: linear-gradient(90deg, #4facfe 0%, #00f2fe 100%);
            animation: fill 2s ease-in-out;
        }
        
        @keyframes fill {
            from { width: 0%; }
            to { width: var(--skill-percent); }
        }
        
        .card-hover {
            transition: all 0.3s ease;
            transform: translateY(0);
        }
        
        .card-hover:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }
        
        .social-icon {
            transition: all 0.3s ease;
        }
        
        .social-icon:hover {
            transform: translateY(-5px) scale(1.1);
        }
        
        .section-bg {
            background: linear-gradient(180deg, #f8f9fa 0%, #ffffff 100%);
        }
    </style>
</head>
<body class="bg-white">
    <!-- Hero Section -->
    <section class="hero-section flex items-center justify-center">
        <div class="container mx-auto px-4 py-20 relative z-10">
            <div class="max-w-3xl mx-auto text-center text-white">
                <div class="floating inline-block mb-6">
                    <div class="w-32 h-32 rounded-full bg-gradient-to-br from-pink-400 to-yellow-400 mx-auto mb-4 flex items-center justify-center text-4xl font-bold">
                        KP
                    </div>
                </div>
                <h1 class="text-5xl md:text-6xl font-bold mb-4">Hi, I'm <span class="text-transparent bg-clip-text bg-gradient-to-r from-pink-300 to-yellow-300">Keerthana P S</span></h1>
                <p class="text-xl md:text-2xl mb-6 opacity-90">BCA Student | Quick Learner | Future Tech Enthusiast</p>
                <div class="flex flex-wrap justify-center gap-4 mb-8">
                    <span class="px-4 py-2 bg-white bg-opacity-20 rounded-full text-sm font-medium">Bachelor of Computer Applications</span>
                    <span class="px-4 py-2 bg-white bg-opacity-20 rounded-full text-sm font-medium">Quick Learner</span>
                    <span class="px-4 py-2 bg-white bg-opacity-20 rounded-full text-sm font-medium">Seeking Career Opportunities</span>
                </div>
                <div class="flex justify-center space-x-6">
                    <a href="#about" class="px-8 py-3 bg-white text-purple-700 rounded-full font-semibold hover:bg-gray-100 transition">Learn More</a>
                    <a href="#contact" class="px-8 py-3 border border-white rounded-full font-semibold hover:bg-white hover:text-purple-700 transition">Contact Me</a>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 section-bg">
        <div class="container mx-auto px-4">
            <div class="max-w-4xl mx-auto">
                <div class="text-center mb-16">
                    <h2 class="text-4xl font-bold text-gray-800 mb-4">About Me</h2>
                    <div class="w-24 h-1 bg-gradient-to-r from-purple-500 to-pink-500 mx-auto"></div>
                </div>
                <div class="grid md:grid-cols-2 gap-12 items-center">
                    <div class="floating">
                        <img src="https://images.unsplash.com/photo-1507003211169-0a17e1bcb73b?w=500&h=500&fit=crop&crop=face" alt="Keerthana" class="w-full rounded-2xl shadow-2xl">
                    </div>
                    <div>
                        <h3 class="text-2xl font-bold text-gray-800 mb-4">Who I Am</h3>
                        <p class="text-gray-600 mb-6 leading-relaxed">
                            I am Keerthana P S, currently pursuing my Bachelor's degree in Computer Applications (BCA). 
                            I am a passionate and quick learner with a strong foundation in computer applications 
                            and programming. I love exploring new technologies and applying them to solve real-world problems.
                        </p>
                        <p class="text-gray-600 mb-6 leading-relaxed">
                            As a proactive learner, I am actively seeking career opportunities where I can 
                            contribute my skills, learn new technologies, and grow professionally in the field 
                            of computer applications and information technology.
                        </p>
                        <div class="grid grid-cols-2 gap-4">
                            <div class="bg-white p-4 rounded-lg shadow-md card-hover">
                                <i class="fas fa-graduation-cap text-3xl text-purple-600 mb-2"></i>
                                <h4 class="font-bold text-gray-800">Education</h4>
                                <p class="text-gray-600 text-sm">BCA Graduate</p>
                            </div>
                            <div class="bg-white p-4 rounded-lg shadow-md card-hover">
                                <i class="fas fa-lightbulb text-3xl text-yellow-500 mb-2"></i>
                                <h4 class="font-bold text-gray-800">Learning</h4>
                                <p class="text-gray-600 text-sm">Fast Learner</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section class="py-20 bg-gray-50">
        <div class="container mx-auto px-4">
            <div class="max-w-4xl mx-auto">
                <div class="text-center mb-16">
                    <h2 class="text-4xl font-bold text-gray-800 mb-4">My Skills</h2>
                    <div class="w-24 h-1 bg-gradient-to-r from-purple-500 to-pink-500 mx-auto"></div>
                </div>
                <div class="grid md:grid-cols-2 gap-8">
                    <div class="bg-white p-6 rounded-xl shadow-lg card-hover">
                        <h3 class="text-xl font-bold text-gray-800 mb-6">Technical Skills</h3>
                        <div class="space-y-4">
                            <div>
                                <div class="flex justify-between mb-2">
                                    <span class="font-medium text-gray-700">HTML/CSS</span>
                                    <span class="text-purple-600 font-semibold">90%</span>
                                </div>
                                <div class="skill-bar">
                                    <div class="skill-fill" style="--skill-percent: 90%"></div>
                                </div>
                            </div>
                            <div>
                                <div class="flex justify-between mb-2">
                                    <span class="font-medium text-gray-700">JavaScript</span>
                                    <span class="text-purple-600 font-semibold">85%</span>
                                </div>
                                <div class="skill-bar">
                                    <div class="skill-fill" style="--skill-percent: 85%"></div>
                                </div>
                            </div>
                            <div>
                                <div class="flex justify-between mb-2">
                                    <span class="font-medium text-gray-700">Python</span>
                                    <span class="text-purple-600 font-semibold">80%</span>
                                </div>
                                <div class="skill-bar">
                                    <div class="skill-fill" style="--skill-percent: 80%"></div>
                                </div>
                            </div>
                            <div>
                                <div class="flex justify-between mb-2">
                                    <span class="font-medium text-gray-700">Tailwind CSS</span>
                                    <span class="text-purple-600 font-semibold">95%</span>
                                </div>
                                <div class="skill-bar">
                                    <div class="skill-fill" style="--skill-percent: 95%"></div>
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-lg card-hover">
                        <h3 class="text-xl font-bold text-gray-800 mb-6">Soft Skills</h3>
                        <div class="space-y-4">
                            <div>
                                <div class="flex justify-between mb-2">
                                    <span class="font-medium text-gray-700">Problem Solving</span>
                                    <span class="text-purple-600 font-semibold">95%</span>
                                </div>
                                <div class="skill-bar">
                                    <div class="skill-fill" style="--skill-percent: 95%"></div>
                                </div>
                            </div>
                            <div>
                                <div class="flex justify-between mb-2">
                                    <span class="font-medium text-gray-700">Communication</span>
                                    <span class="text-purple-600 font-semibold">88%</span>
                                </div>
                                <div class="skill-bar">
                                    <div class="skill-fill" style="--skill-percent: 88%"></div>
                                </div>
                            </div>
                            <div>
                                <div class="flex justify-between mb-2">
                                    <span class="font-medium text-gray-700">Teamwork</span>
                                    <span class="text-purple-600 font-semibold">92%</span>
                                </div>
                                <div class="skill-bar">
                                    <div class="skill-fill" style="--skill-percent: 92%"></div>
                                </div>
                            </div>
                            <div>
                                <div class="flex justify-between mb-2">
                                    <span class="font-medium text-gray-700">Adaptability</span>
                                    <span class="text-purple-600 font-semibold">98%</span>
                                </div>
                                <div class="skill-bar">
                                    <div class="skill-fill" style="--skill-percent: 98%"></div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Experience/Career Section -->
    <section class="py-20 section-bg">
        <div class="container mx-auto px-4">
            <div class="max-w-4xl mx-auto">
                <div class="text-center mb-16">
                    <h2 class="text-4xl font-bold text-gray-800 mb-4">Career Goals & Opportunities</h2>
                    <div class="w-24 h-1 bg-gradient-to-r from-purple-500 to-pink-500 mx-auto"></div>
                </div>
                <div class="grid md:grid-cols-3 gap-8">
                    <div class="bg-white p-6 rounded-xl shadow-lg card-hover text-center">
                        <div class="w-16 h-16 bg-purple-100 rounded-full flex items-center justify-center mx-auto mb-4">
                            <i class="fas fa-bullseye text-2xl text-purple-600"></i>
                        </div>
                        <h3 class="text-xl font-bold text-gray-800 mb-3">My Goal</h3>
                        <p class="text-gray-600">
                            To secure a challenging position in a progressive organization where I can 
                            utilize my technical skills and contribute to innovative projects.
                        </p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-lg card-hover text-center">
                        <div class="w-16 h-16 bg-pink-100 rounded-full flex items-center justify-center mx-auto mb-4">
                            <i class="fas fa-search text-2xl text-pink-600"></i>
                        </div>
                        <h3 class="text-xl font-bold text-gray-800 mb-3">Opportunity Areas</h3>
                        <p class="text-gray-600">
                            Exploring roles in web development, software applications, and IT services 
                            where I can apply my BCA knowledge practically.
                        </p>
                    </div>
                    <div class="bg-white p-6 rounded-xl shadow-lg card-hover text-center">
                        <div class="w-16 h-16 bg-yellow-100 rounded-full flex items-center justify-center mx-auto mb-4">
                            <i class="fas fa-rocket text-2xl text-yellow-600"></i>
                        </div>
                        <h3 class="text-xl font-bold text-gray-800 mb-3">Growth Path</h3>
                        <p class="text-gray-600">
                            Building expertise in emerging technologies while contributing to team success 
                            and organizational objectives.
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Education Timeline -->
    <section class="py-20 bg-gray-50">
        <div class="container mx-auto px-4">
            <div class="max-w-4xl mx-auto">
                <div class="text-center mb-16">
                    <h2 class="text-4xl font-bold text-gray-800 mb-4">Education Journey</h2>
                    <div class="w-24 h-1 bg-gradient-to-r from-purple-500 to-pink-500 mx-auto"></div>
                </div>
                <div class="relative">
                    <div class="absolute left-1/2 transform -translate-x-1/2 w-1 h-full bg-gradient-to-y from-purple-500 to-pink-500"></div>
                    <div class="space-y-8">
                        <div class="flex items-center">
                            <div class="w-12 h-12 bg-purple-600 rounded-full flex items-center justify-center text-white font-bold z-10">1</div>
                            <div class="bg-white p-6 rounded-lg shadow-md card-hover ml-6">
                                <h3 class="text-xl font-bold text-gray-800">Bachelor of Computer Applications</h3>
                                <p class="text-purple-600 mb-2">2021 - 2024</p>
                                <p class="text-gray-600">Completed BCA degree with focus on programming, database management, and web technologies.</p>
                            </div>
                        </div>
                        <div class="flex items-center">
                            <div class="w-12 h-12 bg-purple-600 rounded-full flex items-center justify-center text-white font-bold z-10">2</div>
                            <div class="bg-white p-6 rounded-lg shadow-md card-hover ml-6">
                                <h3 class="text-xl font-bold text-gray-800">Core Subjects</h3>
                                <p class="text-purple-600 mb-2">Specializations</p>
                                <p class="text-gray-600">Programming Languages, Database Management, Web Development, Software Engineering Principles.</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-20 bg-gradient-to-br from-purple-600 to-pink-600">
        <div class="container mx-auto px-4">
            <div class="max-w-4xl mx-auto text-center">
                <div class="mb-12">
                    <h2 class="text-4xl font-bold text-white mb-4">Let's Connect</h2>
                    <p class="text-white text-opacity-90 text-lg">
                        Ready to discuss opportunities and collaborations
                    </p>
                </div>
                <div class="grid md:grid-cols-3 gap-8 mb-12">
                    <div class="bg-white bg-opacity-10 p-6 rounded-xl card-hover">
                        <i class="fas fa-envelope text-3xl text-white mb-4"></i>
                        <h3 class="text-white font-bold mb-2">Email</h3>
                        <p class="text-white text-opacity-80">keerthana.ps@example.com</p>
                    </div>
                    <div class="bg-white bg-opacity-10 p-6 rounded-xl card-hover">
                        <i class="fas fa-phone text-3xl text-white mb-4"></i>
                        <h3 class="text-white font-bold mb-2">Phone</h3>
                        <p class="text-white text-opacity-80">+91 XXXXXXXXXX</p>
                    </div>
                    <div class="bg-white bg-opacity-10 p-6 rounded-xl card-hover">
                        <i class="fas fa-map-marker-alt text-3xl text-white mb-4"></i>
                        <h3 class="text-white font-bold mb-2">Location</h3>
                        <p class="text-white text-opacity-80">Kerala, India</p>
                    </div>
                </div>
                <div class="flex justify-center space-x-6">
                    <a href="#" class="social-icon w-12 h-12 bg-white rounded-full flex items-center justify-center text-purple-600 hover:bg-gray-100">
                        <i class="fab fa-linkedin-in text-xl"></i>
                    </a>
                    <a href="#" class="social-icon w-12 h-12 bg-white rounded-full flex items-center justify-center text-purple-600 hover:bg-gray-100">
                        <i class="fab fa-github text-xl"></i>
                    </a>
                    <a href="#" class="social-icon w-12 h-12 bg-white rounded-full flex items-center justify-center text-purple-600 hover:bg-gray-100">
                        <i class="fab fa-twitter text-xl"></i>
                    </a>
                    <a href="#" class="social-icon w-12 h-12 bg-white rounded-full flex items-center justify-center text-purple-600 hover:bg-gray-100">
                        <i class="fas fa-envelope text-xl"></i>
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-8">
        <div class="container mx-auto px-4 text-center">
            <p class="text-gray-400">
                © 2024 Keerthana P S. All rights reserved. | BCA Student | Quick Learner
            </p>
        </div>
    </footer>

    <script>
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Add scroll animation for skill bars
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.animationPlayState = 'running';
                }
            });
        }, observerOptions);

        document.querySelectorAll('.skill-fill').forEach(el => {
            el.style.animationPlayState = 'paused';
            observer.observe(el);
        });
    </script>
</body
