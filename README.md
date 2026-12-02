<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CMC VOICE – Your Voice, Our Innovation</title>
  <!-- Tailwind CSS للديزاين -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- FontAwesome للأيقونات -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    body { background-color: #0b132b; color: #ffffff; font-family: sans-serif; }
    .glass-card { background: rgba(255, 255, 255, 0.05); backdrop-filter: blur(10px); border: 1px solid rgba(255, 255, 255, 0.1); }
  </style>
</head>
<body class="min-h-screen flex flex-col justify-between">

  <!-- Header -->
  <header class="p-5 border-b border-gray-800 text-center">
    <h1 class="text-3xl font-bold text-teal-400">CMC VOICE</h1>
    <p class="text-sm text-gray-400">Chaque problème mérite une solution</p>
  </header>

  <!-- Main Content -->
  <main class="max-w-2xl mx-auto p-6 w-full">
    
    <!-- Intro -->
    <div class="text-center mb-8">
      <h2 class="text-2xl font-bold mb-2">Projet d'Innovation Entrepreneuriale (PIE)</h2>
      <p class="text-gray-300 text-sm">Partagez les difficultés que vous rencontrez au sein de la CMC Marrakech pour nous aider à développer des solutions adaptées.</p>
    </div>

    <!-- Formulaire -->
    <form id="pieForm" class="glass-card p-6 rounded-2xl space-y-6">
      
      <!-- Section 1: Info Personnelles -->
      <div>
        <h3 class="text-lg font-semibold text-teal-300 mb-4 border-b border-gray-700 pb-2">1. Informations Personnelles</h3>
        
        <div class="space-y-4">
          <div>
            <label class="block text-sm mb-1">Nom et prénom *</label>
            <input type="text" id="fullname" required class="w-full p-3 rounded-lg bg-gray-900 border border-gray-700 text-white focus:border-teal-400 outline-none" placeholder="Ex: Ahmed Alami">
          </div>
          
          <div>
            <label class="block text-sm mb-1">Filière / Spécialité *</label>
            <select id="specialty" required class="w-full p-3 rounded-lg bg-gray-900 border border-gray-700 text-white focus:border-teal-400 outline-none">
              <option value="">Sélectionnez votre filière</option>
              <option value="Développement Digital">Développement Digital</option>
              <option value="Infrastructure Digitale">Infrastructure Digitale</option>
              <option value="Gestion des Entreprises">Gestion des Entreprises</option>
              <option value="Commerce et Marketing">Commerce et Marketing</option>
              <option value="Gestion Hôtelière">Gestion Hôtelière</option>
              <option value="Restauration">Restauration</option>
              <option value="Arts Culinaires">Arts Culinaires</option>
              <option value="Autre">Autre</option>
            </select>
          </div>
        </div>
      </div>

      <!-- Section 2: Le Problème -->
      <div>
        <h3 class="text-lg font-semibold text-teal-300 mb-4 border-b border-gray-700 pb-2">2. Identification du Problème</h3>
        
        <div class="space-y-4">
          <div>
            <label class="block text-sm mb-1">Titre du problème *</label>
            <input type="text" id="title" required class="w-full p-3 rounded-lg bg-gray-900 border border-gray-700 text-white focus:border-teal-400 outline-none" placeholder="Ex: Problème de connexion Wi-Fi">
          </div>

          <div>
            <label class="block text-sm mb-1">Catégorie *</label>
            <select id="category" required class="w-full p-3 rounded-lg bg-gray-900 border border-gray-700 text-white focus:border-teal-400 outline-none">
              <option value="">Sélectionnez une catégorie</option>
              <option value="Infrastructure et équipement">Infrastructure et équipement</option>
              <option value="Enseignement et apprentissage">Enseignement et apprentissage</option>
              <option value="Administration">Administration</option>
              <option value="Internet et technologie">Internet et technologie</option>
              <option value="Transport">Transport</option>
              <option value="Restauration et cafétéria">Restauration et cafétéria</option>
              <option value="Vie stagiaire">Vie stagiaire</option>
            </select>
          </div>

          <div>
            <label class="block text-sm mb-1">Description détaillée *</label>
            <textarea id="description" rows="4" required class="w-full p-3 rounded-lg bg-gray-900 border border-gray-700 text-white focus:border-teal-400 outline-none" placeholder="Expliquez en détail la difficulté..."></textarea>
          </div>
        </div>
      </div>

      <!-- Submit Button -->
      <button type="submit" class="w-full py-3 bg-teal-500 hover:bg-teal-600 font-bold rounded-lg transition duration-200">
        Envoyer ma réponse <i class="fas fa-paper-plane ml-2"></i>
      </button>
    </form>

    <!-- Success Message -->
    <div id="successMessage" class="hidden glass-card p-6 rounded-2xl text-center space-y-4 border border-teal-500">
      <i class="fas fa-check-circle text-5xl text-teal-400"></i>
      <h3 class="text-2xl font-bold">Merci pour votre contribution !</h3>
      <p class="text-gray-300">Votre problème a bien été enregistré.</p>
    </div>

  </main>

  <!-- Footer -->
  <footer class="p-4 text-center text-xs text-gray-500 border-t border-gray-800">
    CMC VOICE &copy; PIE Initiative - CMC Marrakech
  </footer>

  <!-- JavaScript Script -->
  <script>
    const form = document.getElementById('pieForm');
    const successMsg = document.getElementById('successMessage');

    form.addEventListener('submit', function(e) {
      e.preventDefault();

      // جمع البيانات
      const response = {
        fullname: document.getElementById('fullname').value,
        specialty: document.getElementById('specialty').value,
        title: document.getElementById('title').value,
        category: document.getElementById('category').value,
        description: document.getElementById('description').value,
        date: new Date().toISOString()
      };

      // حفظ الإجابة فـ LocalStorage ديال المتصفح
      let existing = JSON.parse(localStorage.getItem('cmc_responses') || '[]');
      existing.push(response);
      localStorage.setItem('cmc_responses', JSON.stringify(existing));

      // إخفاء الاستمارة وإظهار شاشة النجاح
      form.classList.add('hidden');
      successMsg.classList.remove('hidden');
    });
  </script>
</body>
</html>
