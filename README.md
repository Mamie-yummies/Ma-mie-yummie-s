# Ma-mie-yummie-s
Menu
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Menu Mélange Deluxe</title>
    <link rel="stylesheet" href="style.css">
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/feather-icons/dist/feather.min.js"></script>
    <script src="https://unpkg.com/feather-icons"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: '#FF6B35',
                        secondary: '#004E89',
                        accent: '#FFD166'
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-gray-50">
    <custom-navbar></custom-navbar>
    
    <main class="container mx-auto px-4 py-8">
        <div class="text-center mb-12">
            <img src="logo.png" alt="Logo" class="mx-auto h-32 mb-6">
            <h1 class="text-4xl font-bold text-primary mb-2">Menu Mélange Deluxe</h1>
            <p class="text-secondary text-lg">Découvrez nos délicieuses spécialités</p>
        </div>

        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <!-- Plats du Jour -->
            <div class="bg-white rounded-xl shadow-md overflow-hidden transition-transform hover:scale-105">
                <div class="bg-primary p-4">
                    <h2 class="text-white text-xl font-bold">Plats du Jour</h2>
                </div>
                <div class="p-4">
                    <p class="text-gray-600 mb-4">Nos spécialités du jour, changées quotidiennement pour votre plaisir.</p>
                    <a href="plats-du-jour.html" class="inline-flex items-center text-secondary font-medium hover:text-primary">
                        Voir les plats <i data-feather="chevron-right" class="ml-1"></i>
                    </a>
                </div>
            </div>

            <!-- Sandwich -->
            <div class="bg-white rounded-xl shadow-md overflow-hidden transition-transform hover:scale-105">
                <div class="bg-primary p-4">
                    <h2 class="text-white text-xl font-bold">Nos Sandwich</h2>
                </div>
                <div class="p-4">
                    <p class="text-gray-600 mb-4">Une variété de sandwichs savoureux pour toutes les envies.</p>
                    <a href="sandwich.html" class="inline-flex items-center text-secondary font-medium hover:text-primary">
                        Voir les options <i data-feather="chevron-right" class="ml-1"></i>
                    </a>
                </div>
            </div>

            <!-- Shawarma -->
            <div class="bg-white rounded-xl shadow-md overflow-hidden transition-transform hover:scale-105">
                <div class="bg-primary p-4">
                    <h2 class="text-white text-xl font-bold">Nos Shawarmas</h2>
                </div>
                <div class="p-4">
                    <p class="text-gray-600 mb-4">Délicieux shawarmas préparés avec des ingrédients frais.</p>
                    <a href="shawarma.html" class="inline-flex items-center text-secondary font-medium hover:text-primary">
                        Voir les options <i data-feather="chevron-right" class="ml-1"></i>
                    </a>
                </div>
            </div>

            <!-- Tacos -->
            <div class="bg-white rounded-xl shadow-md overflow-hidden transition-transform hover:scale-105">
                <div class="bg-primary p-4">
                    <h2 class="text-white text-xl font-bold">Nos Tacos</h2>
                </div>
                <div class="p-4">
                    <p class="text-gray-600 mb-4">Tacos gourmands pour satisfaire vos envies de street food.</p>
                    <a href="tacos.html" class="inline-flex items-center text-secondary font-medium hover:text-primary">
                        Voir les options <i data-feather="chevron-right" class="ml-1"></i>
                    </a>
                </div>
            </div>

            <!-- Burger -->
            <div class="bg-white rounded-xl shadow-md overflow-hidden transition-transform hover:scale-105">
                <div class="bg-primary p-4">
                    <h2 class="text-white text-xl font-bold">Nos Burgers</h2>
                </div>
                <div class="p-4">
                    <p class="text-gray-600 mb-4">Burgers juteux et savoureux pour les amateurs de bonne cuisine.</p>
                    <a
</body>
</html>
