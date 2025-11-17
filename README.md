<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Abdul Rehman | Developer Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        // Configure Tailwind to use 'dark' class for dark mode
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        'primary-dark': '#1e293b',
                        'secondary-dark': '#334155',
                        'text-dark': '#f8fafc',
                        'accent': '#3b82f6', // Blue accent color
                    }
                }
            }
        }
    </script>
    <style>
        /* Optional: Smooth scroll for navigation */
        html {
            scroll-behavior: smooth;
        }
    </style>
</head>

<body class="bg-white text-gray-800 dark:bg-primary-dark dark:text-text-dark transition-colors duration-500">

    <header class="sticky top-0 z-50 shadow-md dark:shadow-lg bg-white/95 dark:bg-primary-dark/95 backdrop-blur-sm">
        <nav class="container mx-auto px-6 py-4 flex justify-between items-center">
            <a href="#" class="text-2xl font-bold text-accent">Abdul Rehman</a>
            <div class="space-x-4 hidden md:flex">
                <a href="#about" class="hover:text-accent transition-colors">About</a>
                <a href="#skills" class="hover:text-accent transition-colors">Skills</a>
                <a href="#projects" class="hover:text-accent transition-colors">Projects</a>
                <a href="#contact" class="hover:text-accent transition-colors">Contact</a>
            </div>
            
            <button id="theme-toggle" class="p-2 rounded-full bg-gray-100 dark:bg-secondary-dark hover:bg-gray-200 dark:hover:bg-gray-700 transition-colors duration-300">
                <svg id="sun-icon" class="w-6 h-6 text-yellow-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" style="display:none;">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707"></path>
                </svg>
                <svg id="moon-icon" class="w-6 h-6 text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path>
                </svg>
            </button>
        </nav>
    </header>

    <main>
        <section id="hero" class="py-20 md:py-32 flex items-center min-h-screen">
            <div class="container mx-auto px-6 text-center">
                <h1 class="text-5xl md:text-7xl font-extrabold mb-4">
                    Hi, I'm <span class="text-accent">Abdul Rehman</span>
                </h1>
                <p class="text-xl md:text-3xl font-light mb-8 text-gray-600 dark:text-gray-300">
                    A passionate developer focused on building modern and responsive web applications.
                </p>
                <a href="#projects" class="inline-block px-8 py-3 text-lg font-semibold text-white bg-accent rounded-full hover:bg-blue-600 transition-transform duration-300 transform hover:scale-105 shadow-lg">
                    View My Work
                </a>
            </div>
        </section>

        <section id="about" class="py-20 bg-gray-50 dark:bg-secondary-dark">
            <div class="container mx-auto px-6">
                <h2 class="text-4xl font-bold text-center mb-12">About Me</h2>
                <div class="max-w-4xl mx-auto text-lg text-center leading-relaxed">
                    <p class="mb-4">
                        I am Abdul Rehman, a dedicated web developer with a strong focus on **HTML, CSS, and JavaScript**. I love turning ideas into reality, paying close attention to clean code and user-friendly interfaces.
                    </p>
                    <p>
                        My journey in development is fueled by curiosity and a commitment to continuous learning. I'm always exploring new tools and frameworks to deliver high-quality, scalable solutions.
                    </p>
                </div>
            </div>
        </section>

        <section id="skills" class="py-20">
            <div class="container mx-auto px-6">
                <h2 class="text-4xl font-bold text-center mb-12">Technical Skills</h2>
                <div class="flex flex-wrap justify-center gap-6">

                    <div class="p-6 w-full sm:w-1/2 lg:w-1/4 bg-white dark:bg-secondary-dark rounded-xl shadow-lg border-t-4 border-orange-500 hover:shadow-xl transition-shadow duration-300">
                        <h3 class="text-2xl font-semibold mb-2 text-orange-500">HTML</h3>
                        <p class="text-gray-600 dark:text-gray-400">Expert in semantic markup and accessibility standards for building robust website structures.</p>
                    </div>

                    <div class="p-6 w-full sm:w-1/2 lg:w-1/4 bg-white dark:bg-secondary-dark rounded-xl shadow-lg border-t-4 border-blue-500 hover:shadow-xl transition-shadow duration-300">
                        <h3 class="text-2xl font-semibold mb-2 text-blue-500">CSS & Tailwind</h3>
                        <p class="text-gray-600 dark:text-gray-400">Proficient in modern CSS, responsive design, and utility-first frameworks like Tailwind CSS.</p>
                    </div>

                    <div class="p-6 w-full sm:w-1/2 lg:w-1/4 bg-white dark:bg-secondary-dark rounded-xl shadow-lg border-t-4 border-yellow-500 hover:shadow-xl transition-shadow duration-300">
                        <h3 class="text-2xl font-semibold mb-2 text-yellow-500">JavaScript</h3>
                        <p class="text-gray-600 dark:text-gray-400">Experienced in DOM manipulation, asynchronous programming, and building dynamic user interfaces.</p>
                    </div>

                    <div class="p-6 w-full sm:w-1/2 lg:w-1/4 bg-white dark:bg-secondary-dark rounded-xl shadow-lg border-t-4 border-green-500 hover:shadow-xl transition-shadow duration-300">
                        <h3 class="text-2xl font-semibold mb-2 text-green-500">Other Tools</h3>
                        <p class="text-gray-600 dark:text-gray-400">Knowledgeable in version control (Git), basic backend concepts, and modern development workflows.</p>
                    </div>

                </div>
            </div>
        </section>

        <section id="projects" class="py-20 bg-gray-50 dark:bg-secondary-dark">
            <div class="container mx-auto px-6">
                <h2 class="text-4xl font-bold text-center mb-12">My Projects</h2>
                
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-10">

                    <div class="bg-white dark:bg-primary-dark rounded-xl shadow-lg overflow-hidden transition-transform duration-300 hover:scale-[1.02]">
                        <div class="p-6">
                            <h3 class="text-2xl font-semibold mb-2 text-accent">Responsive Landing Page</h3>
                            <p class="text-gray-600 dark:text-gray-400 mb-4">A fully responsive, modern landing page built using HTML5 and Tailwind CSS.</p>
                            <span class="inline-block bg-blue-100 text-blue-800 text-xs font-medium mr-2 px-2.5 py-0.5 rounded dark:bg-blue-900 dark:text-blue-300">HTML</span>
                            <span class="inline-block bg-blue-100 text-blue-800 text-xs font-medium px-2.5 py-0.5 rounded dark:bg-blue-900 dark:text-blue-300">Tailwind CSS</span>
                            <div class="mt-4 flex space-x-4">
                                <a href="#" class="text-sm font-medium text-accent hover:text-blue-600">View Live</a>
                                <a href="#" class="text-sm font-medium text-gray-500 hover:text-gray-700 dark:text-gray-400 dark:hover:text-gray-300">Code (Github)</a>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white dark:bg-primary-dark rounded-xl shadow-lg overflow-hidden transition-transform duration-300 hover:scale-[1.02]">
                        <div class="p-6">
                            <h3 class="text-2xl font-semibold mb-2 text-accent">Interactive Quiz App</h3>
                            <p class="text-gray-600 dark:text-gray-400 mb-4">A front-end application with scoring and dynamic content management.</p>
                            <span class="inline-block bg-yellow-100 text-yellow-800 text-xs font-medium mr-2 px-2.5 py-0.5 rounded dark:bg-yellow-900 dark:text-yellow-300">JavaScript</span>
                            <span class="inline-block bg-yellow-100 text-yellow-800 text-xs font-medium px-2.5 py-0.5 rounded dark:bg-yellow-900 dark:text-yellow-300">CSS</span>
                            <div class="mt-4 flex space-x-4">
                                <a href="#" class="text-sm font-medium text-accent hover:text-blue-600">View Live</a>
                                <a href="#" class="text-sm font-medium text-gray-500 hover:text-gray-700 dark:text-gray-400 dark:hover:text-gray-300">Code (Github)</a>
                            </div>
                        </div>
                    </div>

                    <div class="bg-white dark:bg-primary-dark rounded-xl shadow-lg overflow-hidden transition-transform duration-300 hover:scale-[1.02]">
                        <div class="p-6">
                            <h3 class="text-2xl font-semibold mb-2 text-accent">Personal Portfolio Site</h3>
                            <p class="text-gray-600 dark:text-gray-400 mb-4">A simple, effective, and customizable portfolio template for developers.</p>
                            <span class="inline-block bg-green-100 text-green-800 text-xs font-medium mr-2 px-2.5 py-0.5 rounded dark:bg-green-900 dark:text-green-300">HTML</span>
                            <span class="inline-block bg-green-100 text-green-800 text-xs font-medium px-2.5 py-0.5 rounded dark:bg-green-900 dark:text-green-300">CSS</span>
                            <div class="mt-4 flex space-x-4">
                                <a href="#" class="text-sm font-medium text-accent hover:text-blue-600">View Live</a>
                                <a href="#" class="text-sm font-medium text-gray-500 hover:text-gray-700 dark:text-gray-400 dark:hover:text-gray-300">Code (Github)</a>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <section id="contact" class="py-20">
            <div class="container mx-auto px-6 text-center">
                <h2 class="text-4xl font-bold mb-4">Get In Touch</h2>
                <p class="text-xl mb-8 text-gray-600 dark:text-gray-300">
                    Ready to start a project? Send me a message!
                </p>
                <a href="mailto:your_email@example.com" class="inline-block px-10 py-3 text-lg font-semibold text-white bg-green-500 rounded-full hover:bg-green-600 transition-transform duration-300 transform hover:scale-105 shadow-lg">
                    Email Me (your_email@example.com)
                </a>
                <div class="mt-8 space-x-6 text-2xl">
                    <a href="https://github.com/yourusername" target="_blank" class="hover:text-accent transition-colors">GitHub</a>
                    <a href="https://linkedin.com/in/yourusername" target="_blank" class="hover:text-accent transition-colors">LinkedIn</a>
                </div>
            </div>
        </section>

    </main>

    <footer class="py-6 border-t border-gray-200 dark:border-gray-700 text-center text-sm text-gray-500 dark:text-gray-400">
        &copy; 2025 Abdul Rehman. All rights reserved. Built with HTML and Tailwind CSS.
    </footer>

    <script>
        const themeToggle = document.getElementById('theme-toggle');
        const sunIcon = document.getElementById('sun-icon');
        const moonIcon = document.getElementById('moon-icon');

        // Check for saved theme preference or system preference
        if (localStorage.getItem('theme') === 'dark' || (!('theme' in localStorage) && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
            document.documentElement.classList.add('dark');
            sunIcon.style.display = 'inline-block';
            moonIcon.style.display = 'none';
        } else {
            sunIcon.style.display = 'none';
            moonIcon.style.display = 'inline-block';
        }

        themeToggle.addEventListener('click', () => {
            if (document.documentElement.classList.contains('dark')) {
                document.documentElement.classList.remove('dark');
                localStorage.setItem('theme', 'light');
                sunIcon.style.display = 'none';
                moonIcon.style.display = 'inline-block';
            } else {
                document.documentElement.classList.add('dark');
                localStorage.setItem('theme', 'dark');
                sunIcon.style.display = 'inline-block';
                moonIcon.style.display = 'none';
            }
        });
    </script>

</body>
</html>
