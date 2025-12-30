<script lang="ts">
  // Categories data
  const categories = [
    { name: 'Пицца', id: 'pizza' },
    { name: 'Суши', id: 'sushi' },
    { name: 'Бургеры', id: 'burgers' },
    { name: 'Напитки', id: 'drinks' },
    { name: 'Десерты', id: 'desserts' },
    { name: 'Снеки', id: 'snacks' },
  ];
</script>

<div class="p-4 pt-6">
  <header class="mb-6 flex justify-between items-center">
    <h1 class="text-3xl font-black text-gray-900 tracking-tight">СМАЧНО</h1>
    <button class="bg-gray-100 p-2 rounded-full text-gray-600">
        <!-- Notification icon or similar could go here -->
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9"/><path d="M10.3 21a1.94 1.94 0 0 0 3.4 0"/></svg>
    </button>
  </header>

  <!-- Categories -->
  <div class="mb-8">
    <div class="flex items-center justify-between mb-3">
        <h2 class="text-xl font-bold text-gray-800">Категории</h2>
        <a href="/categories" class="text-sm text-orange-500 font-medium">Все</a>
    </div>
    
    <div class="flex space-x-3 overflow-x-auto pb-4 -mx-4 px-4 scrollbar-hide">
      {#each categories as category, i}
        <button class="flex-shrink-0 flex flex-col items-center space-y-2 group">
            <div class="w-16 h-16 rounded-2xl {i === 0 ? 'bg-orange-500 text-white' : 'bg-white text-gray-500 border border-gray-100'} flex items-center justify-center shadow-sm group-hover:scale-105 transition-transform">
                <!-- Placeholder icon based on name usually, just using text initial here or generic icon -->
                <span class="text-xs font-bold">{category.name[0]}</span>
            </div>
            <span class="text-xs font-medium text-gray-700">{category.name}</span>
        </button>
      {/each}
    </div>
  </div>

  <!-- Banners / Promo -->
  <div class="mb-8 overflow-hidden rounded-2xl bg-gradient-to-r from-orange-400 to-red-500 shadow-lg text-white p-6 relative">
      <div class="relative z-10">
          <h3 class="text-2xl font-bold mb-1">Скидка 20%</h3>
          <p class="text-orange-100 text-sm mb-4">На первый заказ по промокоду</p>
          <button class="bg-white text-orange-600 px-4 py-2 rounded-lg text-sm font-bold shadow-sm">START20</button>
      </div>
      <div class="absolute right-[-20px] bottom-[-40px] opacity-20 transform rotate-12">
          <svg width="150" height="150" viewBox="0 0 24 24" fill="currentColor"><circle cx="12" cy="12" r="10"/></svg>
      </div>
  </div>

  <!-- Featured / Popular -->
  <div>
    <h2 class="text-xl font-bold mb-4 text-gray-800">Популярное</h2>
    <div class="grid grid-cols-2 gap-4">
      <!-- Placeholder items -->
      {#each Array(4) as _, i}
        <div class="bg-white rounded-2xl shadow-sm overflow-hidden border border-gray-100 flex flex-col">
          <div class="h-32 bg-gray-100 relative group">
              <div class="absolute inset-0 flex items-center justify-center text-gray-300">
                  <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1" stroke-linecap="round" stroke-linejoin="round"><rect width="18" height="18" x="3" y="3" rx="2" ry="2"/><circle cx="9" cy="9" r="2"/><path d="m21 15-3.086-3.086a2 2 0 0 0-2.828 0L6 21"/></svg>
              </div>
          </div>
          <div class="p-3 flex-1 flex flex-col">
            <h3 class="font-bold text-gray-800 text-sm leading-tight mb-1">Название блюда {i + 1}</h3>
            <p class="text-xs text-gray-400 mb-3 line-clamp-2">Вкусное описание блюда с ингредиентами...</p>
            
            <div class="mt-auto flex justify-between items-center">
                <span class="font-bold text-lg text-gray-900">{350 + i * 50} ₽</span>
                <button aria-label="Добавить в корзину" class="bg-gray-900 hover:bg-orange-500 text-white w-8 h-8 rounded-full flex items-center justify-center transition-colors">
                    <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14"/><path d="M12 5v14"/></svg>
                </button>
            </div>
          </div>
        </div>
      {/each}
    </div>
  </div>
</div>