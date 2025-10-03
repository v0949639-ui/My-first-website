<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sports HQ47 - Official Channel Hub</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load Inter Font -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
    <style>
        /* Custom CSS for the attractive background */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0d1117; /* Dark background */
            /* Subtle dark gradient/texture for attractiveness */
            background-image: radial-gradient(at 0% 0%, #1a202c 0%, transparent 50%),
                              radial-gradient(at 100% 100%, #1a202c 0%, transparent 50%);
            color: #f3f4f6;
        }
        .accent-color {
            color: #10b981; /* Emerald green for a sporty feel */
        }
        .shorts-container {
            /* Ensures proper aspect ratio for vertical shorts (9:16) */
            position: relative;
            width: 100%;
            padding-top: 177.77%; 
            border-radius: 0.75rem;
            overflow: hidden;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.5), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s ease;
        }
        .shorts-container:hover {
            transform: translateY(-4px) scale(1.02);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.7), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        .shorts-container iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }
    </style>
</head>
<body class="min-h-screen">

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">

        <!-- Header Section -->
        <header class="text-center mb-16 bg-gray-800 p-8 rounded-xl shadow-2xl">
            <h1 class="text-5xl sm:text-7xl font-extrabold tracking-tight">
                <span class="accent-color">SPORTS</span> <span class="text-white">HQ47</span>
            </h1>
            <p class="mt-3 text-xl text-gray-400">Your hub for the best sports shorts and highlights.</p>
            <a href="https://youtube.com/@sportshq47" target="_blank" class="mt-4 inline-block bg-red-600 hover:bg-red-700 text-white font-bold py-2 px-6 rounded-lg transition duration-300 shadow-md">
                Visit the YouTube Channel
            </a>
        </header>

        <!-- Popular Shorts Section -->
        <section class="mb-20">
            <h2 class="text-4xl font-bold mb-8 text-center border-b-4 border-gray-700 pb-3">
                <span class="accent-color">Top 5</span> Popular Shorts
            </h2>

            <!-- Grid for 5 Shorts -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-8">
                
                <!-- Short 1: HE ALMOST HAD IT! -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <!-- Note: The 'shorts/' URL structure is replaced with 'embed/' for the iframe source -->
                        <iframe 
                            src="https://www.youtube.com/embed/0MXKuCts5N4?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">Unreal Fielding Effort!</p>
                </div>

                <!-- Short 2 -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <iframe 
                            src="https://www.youtube.com/embed/YTgxfijnFUM?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">Popular Short Video 2</p>
                </div>

                <!-- Short 3 -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <iframe 
                            src="https://www.youtube.com/embed/sBu88U4YOlY?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">Popular Short Video 3</p>
                </div>

                <!-- Short 4 -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <iframe 
                            src="https://www.youtube.com/embed/19q218JqGFQ?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">Popular Short Video 4</p>
                </div>

                <!-- Short 5 -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <iframe 
                            src="https://www.youtube.com/embed/x4Az6kbnetk?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">Popular Short Video 5</p>
                </div>

            </div>
        </section>

        <!-- Contact Details Section (Using Emojis instead of SVGs) -->
        <section class="bg-gray-800 p-8 rounded-xl shadow-2xl">
            <h2 class="text-3xl font-bold mb-6 text-center border-b border-gray-600 pb-3">
                <span class="accent-color">Connect</span> With Me
            </h2>
            <div class="flex flex-col sm:flex-row justify-around items-center space-y-6 sm:space-y-0 text-lg">
                
                <!-- Mobile -->
                <div class="flex items-center space-x-3">
                    <span class="text-3xl">📞</span> <!-- Phone Emoji -->
                    <span class="font-medium">Mobile:</span> 
                    <a href="tel:8935048394" class="text-white hover:accent-color transition duration-300">8935048394</a>
                </div>

                <!-- Email -->
                <div class="flex items-center space-x-3">
                    <span class="text-3xl">📧</span> <!-- Email Emoji -->
                    <span class="font-medium">Email:</span> 
                    <a href="mailto:v0949639@gmail.com" class="text-white hover:accent-color transition duration-300">v0949639@gmail.com</a>
                </div>

                <!-- Telegram -->
                <div class="flex items-center space-x-3">
                    <span class="text-3xl">✈️</span> <!-- Airplane Emoji (often used for Telegram) -->
                    <span class="font-medium">Telegram:</span> 
                    <a href="https://t.me/SavramClasses" target="_blank" class="text-white hover:accent-color transition duration-300">SavramClasses</a>
                </div>

            </div>
        </section>
        
        <!-- Footer -->
        <footer class="mt-16 text-center text-gray-500 text-sm">
            <p>&copy; 2025 Sports HQ47. All rights reserved.</p>
        </footer>

    </div>

</body>
</html>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sports HQ47 - Official Channel Hub</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load Inter Font -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap" rel="stylesheet">
    <style>
        /* Custom CSS for the attractive background */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0d1117; /* Dark background */
            /* Subtle dark gradient/texture for attractiveness */
            background-image: radial-gradient(at 0% 0%, #1a202c 0%, transparent 50%),
                              radial-gradient(at 100% 100%, #1a202c 0%, transparent 50%);
            color: #f3f4f6;
        }
        .accent-color {
            color: #10b981; /* Emerald green for a sporty feel */
        }
        .shorts-container {
            /* Ensures proper aspect ratio for vertical shorts (9:16) */
            position: relative;
            width: 100%;
            padding-top: 177.77%; 
            border-radius: 0.75rem;
            overflow: hidden;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.5), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s ease;
        }
        .shorts-container:hover {
            transform: translateY(-4px) scale(1.02);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.7), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        .shorts-container iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }
    </style>
</head>
<body class="min-h-screen">

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">

        <!-- Header Section -->
        <header class="text-center mb-16 bg-gray-800 p-8 rounded-xl shadow-2xl">
            <h1 class="text-5xl sm:text-7xl font-extrabold tracking-tight">
                <span class="accent-color">SPORTS</span> <span class="text-white">HQ47</span>
            </h1>
            <p class="mt-3 text-xl text-gray-400">Your hub for the best sports shorts and highlights.</p>
            <a href="https://youtube.com/@sportshq47" target="_blank" class="mt-4 inline-block bg-red-600 hover:bg-red-700 text-white font-bold py-2 px-6 rounded-lg transition duration-300 shadow-md">
                Visit the YouTube Channel
            </a>
        </header>

        <!-- Popular Shorts Section -->
        <section class="mb-20">
            <h2 class="text-4xl font-bold mb-8 text-center border-b-4 border-gray-700 pb-3">
                <span class="accent-color">Top 5</span> Popular Shorts
            </h2>

            <!-- Grid for 5 Shorts -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-8">
                
                <!-- Short 1: HE ALMOST HAD IT! -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <!-- Note: The 'shorts/' URL structure is replaced with 'embed/' for the iframe source -->
                        <iframe 
                            src="https://www.youtube.com/embed/0MXKuCts5N4?controls=0&modestbranding=1" 
doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>sports hq47 - official channel hub</title>
    <!-- load tailwind css -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- load inter font -->
    <link href="https://fonts.googleapis.com/css2?family=inter:wght@400;600;800&display=swap" rel="stylesheet">
    <style>
        /* custom css for the attractive background */
        body {
            font-family: 'inter', sans-serif;
            background-color: #0d1117; /* dark background */
            /* subtle dark gradient/texture for attractiveness */
            background-image: radial-gradient(at 0% 0%, #1a202c 0%, transparent 50%),
                              radial-gradient(at 100% 100%, #1a202c 0%, transparent 50%);
            color: #f3f4f6;
        }
        .accent-color {
            color: #10b981; /* emerald green for a sporty feel */
        }
        .shorts-container {
            /* ensures proper aspect ratio for vertical shorts (9:16) */
            position: relative;
            width: 100%;
            padding-top: 177.77%; 
            border-radius: 0.75rem;
            overflow: hidden;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.5), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s ease;
        }
        .shorts-container:hover {
            transform: translatey(-4px) scale(1.02);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.7), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        .shorts-container iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }
    </style>
</head>
<body class="min-h-screen">

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">

        <!-- header section -->
        <header class="text-center mb-16 bg-gray-800 p-8 rounded-xl shadow-2xl">
            <h1 class="text-5xl sm:text-7xl font-extrabold tracking-tight">
                <span class="accent-color">sports</span> <span class="text-white">hq47</span>
            </h1>
            <p class="mt-3 text-xl text-gray-400">your hub for the best sports shorts and highlights.</p>
            <a href="https://youtube.com/@sportshq47" target="_blank" class="mt-4 inline-block bg-red-600 hover:bg-red-700 text-white font-bold py-2 px-6 rounded-lg transition duration-300 shadow-md">
                visit the youtube channel
            </a>
        </header>

        <!-- popular shorts section -->
        <section class="mb-20">
            <h2 class="text-4xl font-bold mb-8 text-center border-b-4 border-gray-700 pb-3">
                <span class="accent-color">top 5</span> popular shorts
            </h2>

            <!-- grid for 5 shorts -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-8">
                
                <!-- short 1: he almost had it! -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <!-- note: the 'shorts/' url structure is replaced with 'embed/' for the iframe source -->
                        <iframe 
                            src="https://www.youtube.com/embed/0mxkucts5n4?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">unreal fielding effort!</p>
                </div>

                <!-- short 2 -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <iframe 
                            src="https://www.youtube.com/embed/ytgxfijnfum?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">popular short video 2</p>
                </div>

                <!-- short 3 -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <iframe 
                            src="https://www.youtube.com/embed/sbu88u4yoly?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">popular short video 3</p>
                </div>

                <!-- short 4 -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <iframe 
                            src="https://www.youtube.com/embed/19q218jqgfq?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">popular short video 4</p>
                </div>

                <!-- short 5 -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <iframe 
                            src="https://www.youtube.com/embed/x4az6kbnetk?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">popular short video 5</p>
                </div>

            </div>
        </section>

        <!-- contact details section (using emojis instead of svgs) -->
        <section class="bg-gray-800 p-8 rounded-xl shadow-2xl">
            <h2 class="text-3xl font-bold mb-6 text-center border-b border-gray-600 pb-3">
                <span class="accent-color">connect</span> with me
            </h2>
            <div class="flex flex-col sm:flex-row justify-around items-center space-y-6 sm:space-y-0 text-lg">
                
                <!-- mobile -->
                <div class="flex items-center space-x-3">
                    <span class="text-3xl">📞</span> <!-- phone emoji -->
                    <span class="font-medium">mobile:</span> 
                    <a href="tel:8935048394" class="text-white hover:accent-color transition duration-300">8935048394</a>
                </div>

                <!-- email -->
                <div class="flex items-center space-x-3">
                    <span class="text-3xl">📧</span> <!-- email emoji -->
                    <span class="font-medium">email:</span> 
                    <a href="mailto:v0949639@gmail.com" class="text-white hover:accent-color transition duration-300">v0949639@gmail.com</a>
                </div>

                <!-- telegram -->
                <div class="flex items-center space-x-3">
                    <span class="text-3xl">✈️</span> <!-- airplane emoji (often used for telegram) -->
                    <span class="font-medium">telegram:</span> 
                    <a href="https://t.me/savramclasses" target="_blank" class="text-white hover:accent-color transition duration-300">savramclasses</a>
                </div>

            </div>
        </section>
        
        <!-- footer -->
        <footer class="mt-16 text-center text-gray-500 text-sm">
            <p>&copy; 2025 sports hq47. all rights reserved.</p>
        </footer>

    </div>

</body>
</html>
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>sports hq47 - official channel hub</title>
    <!-- load tailwind css -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- load inter font -->
    <link href="https://fonts.googleapis.com/css2?family=inter:wght@400;600;800&display=swap" rel="stylesheet">
    <style>
        /* custom css for the attractive background */
        body {
            font-family: 'inter', sans-serif;
            background-color: #0d1117; /* dark background */
            /* subtle dark gradient/texture for attractiveness */
            background-image: radial-gradient(at 0% 0%, #1a202c 0%, transparent 50%),
                              radial-gradient(at 100% 100%, #1a202c 0%, transparent 50%);
            color: #f3f4f6;
        }
        .accent-color {
            color: #10b981; /* emerald green for a sporty feel */
        }
        .shorts-container {
            /* ensures proper aspect ratio for vertical shorts (9:16) */
            position: relative;
            width: 100%;
            padding-top: 177.77%; 
            border-radius: 0.75rem;
            overflow: hidden;
            box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.5), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s ease;
        }
        .shorts-container:hover {
            transform: translatey(-4px) scale(1.02);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.7), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }
        .shorts-container iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }
    </style>
</head>
<body class="min-h-screen">

    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">

        <!-- header section -->
        <header class="text-center mb-16 bg-gray-800 p-8 rounded-xl shadow-2xl">
            <h1 class="text-5xl sm:text-7xl font-extrabold tracking-tight">
                <span class="accent-color">sports</span> <span class="text-white">hq47</span>
            </h1>
            <p class="mt-3 text-xl text-gray-400">your hub for the best sports shorts and highlights.</p>
            <a href="https://youtube.com/@sportshq47" target="_blank" class="mt-4 inline-block bg-red-600 hover:bg-red-700 text-white font-bold py-2 px-6 rounded-lg transition duration-300 shadow-md">
                visit the youtube channel
            </a>
        </header>

        <!-- popular shorts section -->
        <section class="mb-20">
            <h2 class="text-4xl font-bold mb-8 text-center border-b-4 border-gray-700 pb-3">
                <span class="accent-color">top 5</span> popular shorts
            </h2>

            <!-- grid for 5 shorts -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-8">
                
                <!-- short 1: he almost had it! -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <!-- note: the 'shorts/' url structure is replaced with 'embed/' for the iframe source -->
                        <iframe 
                            src="https://www.youtube.com/embed/0mxkucts5n4?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">unreal fielding effort!</p>
                </div>

                <!-- short 2 -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <iframe 
                            src="https://www.youtube.com/embed/ytgxfijnfum?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">popular short video 2</p>
                </div>

                <!-- short 3 -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <iframe 
                            src="https://www.youtube.com/embed/sbu88u4yoly?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">popular short video 3</p>
                </div>

                <!-- short 4 -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <iframe 
                            src="https://www.youtube.com/embed/19q218jqgfq?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">popular short video 4</p>
                </div>

                <!-- short 5 -->
                <div class="flex flex-col items-center">
                    <div class="shorts-container">
                        <iframe 
                            src="https://www.youtube.com/embed/x4az6kbnetk?controls=0&modestbranding=1" 
                            frameborder="0" 
                            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" 
                            allowfullscreen>
                        </iframe>
                    </div>
                    <p class="mt-3 text-center text-sm font-semibold text-gray-300">popular short video 5</p>
                </div>

            </div>
        </section>

        <!-- contact details section (using emojis instead of svgs) -->
        <section class="bg-gray-800 p-8 rounded-xl shadow-2xl">
            <h2 class="text-3xl font-bold mb-6 text-center border-b border-gray-600 pb-3">
                <span class="accent-color">connect</span> with me
            </h2>
            <div class="flex flex-col sm:flex-row justify-around items-center space-y-6 sm:space-y-0 text-lg">
                
                <!-- mobile -->
                <div class="flex items-center space-x-3">
                    <span class="text-3xl">📞</span> <!-- phone emoji -->
                    <span class="font-medium">mobile:</span> 
                    <a href="tel:8935048394" class="text-white hover:accent-color transition duration-300">8935048394</a>
                </div>

                <!-- email -->
                <div class="flex items-center space-x-3">
                    <span class="text-3xl">📧</span> <!-- email emoji -->
                    <span class="font-medium">email:</span> 
                    <a href="mailto:v0949639@gmail.com" class="text-white hover:accent-color transition duration-300">v0949639@gmail.com</a>
                </div>

                <!-- telegram -->
                <div class="flex items-center space-x-3">
                    <span class="text-3xl">✈️</span> <!-- airplane emoji (often used for telegram) -->
                    <span class="font-medium">telegram:</span> 
                    <a href="https://t.me/savramclasses" target="_blank" class="text-white hover:accent-color transition duration-300">savramclasses</a>
                </div>

            </div>
        </section>
        
        <!-- footer -->
        <footer class="mt-16 text-center text-gray-500 text-sm">
            <p>&copy; 2025 sports hq47. all rights reserved.</p>
        </footer>

    </div>

</body>
</ht            </div>

            </div>
        </section>
        
        <!-- Footer -->
        <footer class="mt-16 text-center text-gray-500 text-sm">
            <p>&copy; 2025 Sports HQ47. All rights reserved.</p>
        </footer>

    </div>

</body>
</html
