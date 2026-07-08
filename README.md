<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zeus Tech | High-Performance Computing Nigeria</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script defer src="https://unpkg.com/alpinejs@3.x.x/dist/cdn.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; background-color: #0A0A0B; color: #EDEDED; }
        .font-display { font-family: 'Montserrat', sans-serif; }
        .electric-glow { box-shadow: 0 0 15px rgba(0, 212, 255, 0.3); }
        .thunder-gradient { background: linear-gradient(135deg, #00D4FF 0%, #0056b3 100%); }
        .glass { background: rgba(22, 22, 24, 0.8); backdrop-filter: blur(10px); }
    </style>
</head>
<body x-data="shopContext()">

    <!-- STICKY NAVBAR -->
    <nav class="sticky top-0 z-50 glass border-b border-gray-800">
        <div class="container mx-auto px-4 py-3 flex justify-between items-center">
            <div class="flex items-center gap-2">
                <div class="w-10 h-10 thunder-gradient rounded-lg flex items-center justify-center">
                    <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                </div>
                <span class="font-display text-2xl tracking-tighter uppercase italic">Zeus<span class="text-[#00D4FF]">Tech</span></span>
            </div>

            <div class="hidden md:flex space-x-8 text-sm font-medium">
                <a href="#" class="hover:text-[#00D4FF] transition">Laptops</a>
                <a href="#" class="hover:text-[#00D4FF] transition">Desktops</a>
                <a href="#" class="hover:text-[#00D4FF] transition">Accessories</a>
                <a href="#" class="hover:text-[#00D4FF] transition">Support</a>
            </div>

            <div class="flex items-center gap-5">
                <button class="hover:text-[#00D4FF]"><svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path></svg></button>
                <div class="relative cursor-pointer" @click="showCart = !showCart">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z"></path></svg>
                    <span class="absolute -top-2 -right-2 bg-[#00D4FF] text-black text-[10px] font-bold px-1.5 rounded-full" x-text="cart.length"></span>
                </div>
            </div>
        </div>
    </nav>

    <!-- HERO SECTION -->
    <header class="relative overflow-hidden pt-16 pb-24">
        <div class="container mx-auto px-4 flex flex-col md:flex-row items-center">
            <div class="md:w-1/2 z-10 text-center md:text-left">
                <span class="text-[#00D4FF] font-bold tracking-widest text-sm uppercase mb-4 block">Engineered for Power</span>
                <h1 class="font-display text-5xl md:text-7xl mb-6 leading-tight">PRECISION <br><span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-cyan-300">COMPUTING</span></h1>
                <p class="text-gray-400 text-lg mb-8 max-w-lg">Experience unrivaled performance. Premium laptops, custom builds, and elite accessories delivered across Nigeria.</p>
                <div class="flex flex-col sm:flex-row gap-4 justify-center md:justify-start">
                    <button class="thunder-gradient text-white px-8 py-4 rounded-md font-bold hover:opacity-90 transition electric-glow">Shop New Arrivals</button>
                    <button class="border border-gray-700 px-8 py-4 rounded-md font-bold hover:bg-gray-800 transition">View Custom Builds</button>
                </div>
            </div>
            <div class="md:w-1/2 mt-12 md:mt-0 relative">
                <div class="absolute inset-0 bg-[#00D4FF] opacity-10 blur-[100px] rounded-full"></div>
                <img src="https://images.unsplash.com/photo-1593642632823-8f785ba67e45?auto=format&fit=crop&q=80&w=800" alt="Premium Laptop" class="relative z-10 rounded-2xl border border-gray-800 shadow-2xl">
            </div>
        </div>
    </header>

    <!-- PROMO BAR -->
    <div class="bg-[#00D4FF] text-black py-2 overflow-hidden whitespace-nowrap">
        <div class="flex animate-pulse justify-center gap-12 font-bold text-sm">
            <span>⚡ BACK TO SCHOOL SALE: 15% OFF LAPTOPS</span>
            <span class="hidden md:inline">⚡ FREE DELIVERY IN LAGOS FOR ORDERS ABOVE ₦500,000</span>
            <span class="hidden md:inline">⚡ ZERO-INTEREST INSTALLMENTS WITH PAYSTACK</span>
        </div>
    </div>

    <!-- CATEGORY GRID -->
    <section class="py-20 container mx-auto px-4">
        <h2 class="font-display text-3xl mb-12 text-center">SHOP BY <span class="text-[#00D4FF]">CATEGORY</span></h2>
        <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-4">
            <template x-for="cat in categories">
                <div class="bg-[#161618] p-6 rounded-xl border border-gray-800 hover:border-[#00D4FF] transition cursor-pointer text-center group">
                    <div class="mb-4 text-gray-500 group-hover:text-[#00D4FF] transition flex justify-center" x-html="cat.icon"></div>
                    <span class="font-bold text-sm uppercase tracking-wider" x-text="cat.name"></span>
                </div>
            </template>
        </div>
    </section>

    <!-- FEATURED PRODUCTS -->
    <section class="py-20 bg-[#0D0D0F]">
        <div class="container mx-auto px-4">
            <div class="flex justify-between items-end mb-12">
                <div>
                    <h2 class="font-display text-3xl">FEATURED <span class="text-[#00D4FF]">GEAR</span></h2>
                    <p class="text-gray-500 mt-2">The most powerful hardware in the Nigerian market.</p>
                </div>
                <div class="hidden md:flex gap-4">
                    <button class="p-2 border border-gray-800 rounded hover:bg-[#00D4FF] hover:text-black transition">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M15 19l-7-7 7-7"></path></svg>
                    </button>
                    <button class="p-2 border border-gray-800 rounded hover:bg-[#00D4FF] hover:text-black transition">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M9 5l7 7-7 7"></path></svg>
                    </button>
                </div>
            </div>

            <!-- Filter Bar -->
            <div class="flex gap-4 mb-8 overflow-x-auto pb-4 no-scrollbar">
                <button class="bg-[#00D4FF] text-black px-6 py-2 rounded-full text-sm font-bold">All Products</button>
                <button class="bg-gray-800 px-6 py-2 rounded-full text-sm font-bold hover:bg-gray-700">High-End Gaming</button>
                <button class="bg-gray-800 px-6 py-2 rounded-full text-sm font-bold hover:bg-gray-700">Workstations</button>
                <button class="bg-gray-800 px-6 py-2 rounded-full text-sm font-bold hover:bg-gray-700">Price: Low to High</button>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                <template x-for="product in products">
                    <div class="bg-[#161618] rounded-2xl border border-gray-800 overflow-hidden group hover:shadow-[0_0_30px_rgba(0,0,0,0.5)] transition duration-500">
                        <div class="relative overflow-hidden">
                            <img :src="product.image" class="w-full h-56 object-cover transform group-hover:scale-110 transition duration-500">
                            <div class="absolute top-4 left-4 bg-black/80 backdrop-blur text-[#00D4FF] text-[10px] font-bold px-3 py-1 rounded-full border border-[#00D4FF]/30" x-text="product.tag"></div>
                        </div>
                        <div class="p-6">
                            <h3 class="font-bold text-lg mb-2" x-text="product.name"></h3>
                            <div class="flex text-[#00D4FF] mb-4">
                                <template x-for="i in 5">
                                    <svg class="w-4 h-4 fill-current" viewBox="0 0 20 20"><path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"></path></svg>
                                </template>
                            </div>
                            <div class="flex justify-between items-center">
                                <span class="text-xl font-display font-bold" x-text="formatNaira(product.price)"></span>
                                <button @click="addToCart(product)" class="bg-gray-800 p-3 rounded-xl hover:bg-[#00D4FF] hover:text-black transition">
                                    <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"></path></svg>
                                </button>
                            </div>
                        </div>
                    </div>
                </template>
            </div>
        </div>
    </section>

    <!-- WHY CHOOSE US -->
    <section class="py-20 border-y border-gray-900">
        <div class="container mx-auto px-4 grid grid-cols-1 md:grid-cols-4 gap-12 text-center">
            <div>
                <div class="text-[#00D4FF] mb-4 flex justify-center">
                    <svg class="w-10 h-10" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"></path></svg>
                </div>
                <h4 class="font-bold mb-2">2-Year Warranty</h4>
                <p class="text-gray-500 text-sm">Full local warranty support on all laptops and desktops.</p>
            </div>
            <div>
                <div class="text-[#00D4FF] mb-4 flex justify-center">
                    <svg class="w-10 h-10" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path><path d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
                </div>
                <h4 class="font-bold mb-2">Nationwide Delivery</h4>
                <p class="text-gray-500 text-sm">Express shipping to Lagos, Abuja, PH, and beyond.</p>
            </div>
            <div>
                <div class="text-[#00D4FF] mb-4 flex justify-center">
                    <svg class="w-10 h-10" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M3 10h18M7 15h1m4 0h1m-7 4h12a3 3 0 003-3V8a3 3 0 00-3-3H6a3 3 0 00-3 3v8a3 3 0 003 3z"></path></svg>
                </div>
                <h4 class="font-bold mb-2">Secure Payment</h4>
                <p class="text-gray-500 text-sm">Pay securely via Paystack, Flutterwave or Transfer.</p>
            </div>
            <div>
                <div class="text-[#00D4FF] mb-4 flex justify-center">
                    <svg class="w-10 h-10" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M18.364 5.636l-3.536 3.536m0 5.656l3.536 3.536M9.172 9.172L5.636 5.636m3.536 9.192l-3.536 3.536M21 12a9 9 0 11-18 0 9 9 0 0118 0zm-5 0a4 4 0 11-8 0 4 4 0 018 0z"></path></svg>
                </div>
                <h4 class="font-bold mb-2">Expert Support</h4>
                <p class="text-gray-500 text-sm">Our engineers are available 24/7 for technical help.</p>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer class="bg-black pt-20 pb-10 border-t border-gray-900">
        <div class="container mx-auto px-4 grid grid-cols-1 md:grid-cols-4 gap-12 mb-20">
            <div class="col-span-1 md:col-span-1">
                <div class="flex items-center gap-2 mb-6">
                    <div class="w-8 h-8 thunder-gradient rounded flex items-center justify-center text-white">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
                    </div>
                    <span class="font-display text-xl tracking-tighter uppercase italic">Zeus<span class="text-[#00D4FF]">Tech</span></span>
                </div>
                <p class="text-gray-500 text-sm leading-relaxed mb-6">
                    Nigeria's premier computer retail destination for power-users, gamers, and professionals. 
                </p>
                <div class="flex gap-4">
                    <a href="#" class="w-10 h-10 bg-gray-900 rounded-full flex items-center justify-center hover:bg-[#00D4FF] hover:text-black transition"><svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.179 0-5.515 2.966-4.797 6.045-4.091-.205-7.719-2.165-10.148-5.144-1.29 2.213-.669 5.108 1.523 6.574-.806-.026-1.566-.247-2.229-.616-.054 2.281 1.581 4.415 3.949 4.89-.693.188-1.452.232-2.224.084.626 1.956 2.444 3.379 4.6 3.419-2.07 1.623-4.678 2.348-7.29 2.04 2.179 1.397 4.768 2.212 7.548 2.212 9.142 0 14.307-7.721 13.995-14.646.962-.695 1.797-1.562 2.457-2.549z"/></svg></a>
                    <a href="#" class="w-10 h-10 bg-gray-900 rounded-full flex items-center justify-center hover:bg-[#00D4FF] hover:text-black transition"><svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg></a>
                </div>
            </div>
            <div>
                <h5 class="font-bold mb-6 uppercase text-sm tracking-widest">Contact Info</h5>
                <ul class="space-y-4 text-gray-500 text-sm">
                    <li class="flex items-start gap-3">
                        <svg class="w-5 h-5 text-[#00D4FF]" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path></svg>
                        <span>12 Computer Village, Ikeja,<br>Lagos, Nigeria</span>
                    </li>
                    <li class="flex items-center gap-3">
                        <svg class="w-5 h-5 text-[#00D4FF]" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"></path></svg>
                        <span>+234 800 ZEUS TECH</span>
                    </li>
                    <li class="flex items-center gap-3">
                        <svg class="w-5 h-5 text-[#00D4FF]" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                        <span>Mon - Sat: 9:00 AM - 6:00 PM WAT</span>
                    </li>
                </ul>
            </div>
            <div>
                <h5 class="font-bold mb-6 uppercase text-sm tracking-widest">Quick Links</h5>
                <ul class="space-y-4 text-gray-500 text-sm">
                    <li><a href="#" class="hover:text-[#00D4FF]">Track Delivery</a></li>
                    <li><a href="#" class="hover:text-[#00D4FF]">Warranty Policy</a></li>
                    <li><a href="#" class="hover:text-[#00D4FF]">Corporate Sales</a></li>
                    <li><a href="#" class="hover:text-[#00D4FF]">Privacy Policy</a></li>
                </ul>
            </div>
            <div>
                <h5 class="font-bold mb-6 uppercase text-sm tracking-widest">Newsletter</h5>
                <p class="text-gray-500 text-sm mb-4">Get the latest tech drops in your inbox.</p>
                <div class="flex">
                    <input type="email" placeholder="Email address" class="bg-gray-900 border border-gray-800 px-4 py-2 rounded-l-md w-full focus:outline-none focus:border-[#00D4FF]">
                    <button class="thunder-gradient text-white px-4 py-2 rounded-r-md font-bold">Join</button>
                </div>
                <div class="mt-8 flex gap-4 opacity-50 grayscale hover:grayscale-0 transition">
                    <img src="https://upload.wikimedia.org/wikipedia/commons/b/b5/Paystack_Logo.png" alt="Paystack" class="h-5">
                    <img src="https://flutterwave.com/images/logo/logo-primary.svg" alt="Flutterwave" class="h-5">
                </div>
            </div>
        </div>
        <div class="container mx-auto px-4 pt-10 border-t border-gray-900 text-center text-gray-600 text-xs">
            © 2024 Zeus Tech Limited. All Rights Reserved. Engineered for Performance.
        </div>
    </footer>

    <!-- CART SIDEBAR (Hidden by default) -->
    <div x-show="showCart" class="fixed inset-0 z-[100] overflow-hidden" x-transition>
        <div class="absolute inset-0 bg-black/60 backdrop-blur-sm" @click="showCart = false"></div>
        <div class="absolute right-0 top-0 h-full w-full max-w-md bg-[#161618] shadow-2xl p-8">
            <div class="flex justify-between items-center mb-8">
                <h2 class="font-display text-2xl">YOUR <span class="text-[#00D4FF]">CART</span></h2>
                <button @click="showCart = false"><svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path d="M6 18L18 6M6 6l18 18"></path></svg></button>
            </div>
            
            <div class="space-y-6 overflow-y-auto max-h-[60vh] mb-8">
                <template x-for="item in cart">
                    <div class="flex gap-4 border-b border-gray-800 pb-4">
                        <img :src="item.image" class="w-20 h-20 rounded object-cover">
                        <div class="flex-1">
                            <h4 class="font-bold text-sm" x-text="item.name"></h4>
                            <p class="text-[#00D4FF] font-bold" x-text="formatNaira(item.price)"></p>
                        </div>
                    </div>
                </template>
                <div x-show="cart.length === 0" class="text-gray-500 text-center py-10">Your cart is empty.</div>
            </div>

            <div cl
