<script lang="ts">
  import '../app.css';
  import { page } from '$app/stores';
  import { Home, Search, ShoppingCart, User } from 'lucide-svelte';
</script>

<div class="min-h-screen bg-gray-50 pb-20">
  <slot />

  <nav class="fixed bottom-0 left-0 right-0 bg-white border-t border-gray-200 py-2 px-4 flex justify-around items-center z-50 shadow-[0_-4px_6px_-1px_rgba(0,0,0,0.05)]">
    <a href="/" class="flex flex-col items-center space-y-1 {$page.url.pathname === '/' ? 'text-orange-500' : 'text-gray-400 hover:text-gray-600'} transition-colors">
      <Home size={24} strokeWidth={2} />
      <span class="text-[10px] font-medium">Главная</span>
    </a>
    <a href="/search" class="flex flex-col items-center space-y-1 {$page.url.pathname === '/search' ? 'text-orange-500' : 'text-gray-400 hover:text-gray-600'} transition-colors">
      <Search size={24} strokeWidth={2} />
      <span class="text-[10px] font-medium">Поиск</span>
    </a>
    <a href="/cart" class="flex flex-col items-center space-y-1 {$page.url.pathname === '/cart' ? 'text-orange-500' : 'text-gray-400 hover:text-gray-600'} transition-colors">
      <ShoppingCart size={24} strokeWidth={2} />
      <span class="text-[10px] font-medium">Корзина</span>
    </a>
    <a href="/profile" class="flex flex-col items-center space-y-1 {$page.url.pathname === '/profile' ? 'text-orange-500' : 'text-gray-400 hover:text-gray-600'} transition-colors">
      <User size={24} strokeWidth={2} />
      <span class="text-[10px] font-medium">Профиль</span>
    </a>
  </nav>
</div>