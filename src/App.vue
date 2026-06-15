<template>
    <main class="min-h-screen bg-slate-50 text-slate-950">
        <header class="sticky top-0 z-50 border-b border-slate-200/80 bg-white/90 shadow-sm backdrop-blur-xl">
            <div class="mx-auto flex h-28 max-w-[1400px] items-center justify-between px-8">
                <a class="group flex cursor-pointer items-center gap-7">
                    <img :src="logo" alt="Dec Móveis"
                        class="h-14 object-contain transition duration-300 group-hover:scale-105" />
                    <div class="hidden h-10 w-px bg-slate-200 lg:block"></div>
                </a>

                <nav
                    class="hidden items-center gap-10 text-sm font-semibold uppercase tracking-[0.12em] text-slate-900 lg:flex">
                    <a class="nav-link nav-active">Início</a>

                    <div class="group relative">
                        <button type="button" class="nav-link flex cursor-pointer items-center gap-2 uppercase">
                            Produtos
                            <i
                                class="pi pi-chevron-down text-[10px] transition duration-300 group-hover:rotate-180"></i>
                        </button>

                        <div
                            class="invisible absolute left-1/2 top-full z-50 mt-7 w-[780px] -translate-x-1/2 translate-y-3 rounded-[2rem] border border-slate-100 bg-white p-5 opacity-0 shadow-2xl shadow-slate-900/10 transition-all duration-300 group-hover:visible group-hover:mt-5 group-hover:translate-y-0 group-hover:opacity-100">
                            <div class="mb-4 flex items-center justify-between border-b border-slate-100 pb-4">
                                <div>
                                    <strong class="block text-base normal-case tracking-normal text-slate-950">Catálogo
                                        de produtos</strong>
                                    <span class="text-sm normal-case tracking-normal text-slate-500">Escolha uma
                                        categoria para navegar</span>
                                </div>

                                <span
                                    class="rounded-full bg-sky-50 px-4 py-2 text-xs font-bold uppercase tracking-[0.12em] text-sky-600">
                                    Dec Móveis
                                </span>
                            </div>

                            <div class="grid grid-cols-3 gap-3">
                                <button v-for="category in menuCategories" :key="category.name" type="button"
                                    class="group/item cursor-pointer rounded-2xl border border-slate-100 p-4 text-left transition duration-300 hover:-translate-y-1 hover:border-sky-200 hover:bg-sky-50 hover:shadow-lg hover:shadow-sky-100">
                                    <div
                                        class="mb-3 grid h-10 w-10 place-items-center rounded-xl bg-slate-50 text-sky-600 transition group-hover/item:bg-sky-600 group-hover/item:text-white">
                                        <i :class="category.icon"></i>
                                    </div>

                                    <strong
                                        class="block text-sm font-semibold normal-case tracking-normal text-slate-900">
                                        {{ category.name }}
                                    </strong>

                                    <span
                                        class="mt-1 block text-xs leading-5 normal-case tracking-normal text-slate-500">
                                        {{ category.description }}
                                    </span>
                                </button>
                            </div>
                        </div>
                    </div>

                    <a class="nav-link">Ambientes</a>
                    <a class="nav-link">Nossa história</a>
                    <a class="nav-link">Contato</a>
                </nav>

                <div class="hidden items-center gap-4 lg:flex">
                    <div
                        class="group flex h-12 w-80 items-center gap-3 rounded-full border border-slate-200 bg-white px-5 shadow-sm transition duration-300 focus-within:border-sky-400 focus-within:shadow-lg focus-within:shadow-sky-100">
                        <i class="pi pi-search text-lg text-slate-400 transition group-focus-within:text-sky-600"></i>
                        <input class="w-full bg-transparent text-sm outline-none placeholder:text-slate-400"
                            placeholder="Pesquisar produtos..." />
                    </div>

                    <button type="button"
                        class="flex cursor-pointer items-center gap-2 rounded-full bg-slate-950 px-6 py-3 text-sm font-semibold text-white shadow-lg transition duration-300 hover:-translate-y-0.5 hover:bg-sky-600 active:scale-95">
                        <i class="pi pi-whatsapp text-lg"></i>
                        WhatsApp
                    </button>
                </div>
            </div>
        </header>

        <section class="mx-auto max-w-[1400px] px-8 pt-8">
            <div
                class="hero-enter relative overflow-hidden rounded-[2.5rem] bg-slate-900 shadow-2xl shadow-slate-900/10">
                <img src="https://static.wixstatic.com/media/489489_d49f8a5aa996420d99db4cd3cc9c5a88~mv2.jpg/v1/fill/w_1920,h_1035,al_c,q_90,enc_avif,quality_auto/489489_d49f8a5aa996420d99db4cd3cc9c5a88~mv2.jpg"
                    class="h-[640px] w-full object-cover opacity-70 transition duration-700 hover:scale-105" />

                <div class="absolute inset-0 bg-gradient-to-r from-slate-950/85 via-slate-950/40 to-transparent"></div>

                <div class="absolute left-8 top-1/2 max-w-2xl -translate-y-1/2 text-white md:left-16">
                    <p class="fade-up mb-5 text-sm font-black uppercase tracking-[0.35em] text-sky-400">Dec Móveis</p>

                    <h1 class="fade-up-delay text-5xl font-black leading-[1.05] md:text-7xl">
                        Móveis para sua casa e sua empresa.
                    </h1>

                    <p class="fade-up-delay-2 mt-6 max-w-xl text-lg leading-8 text-slate-200">
                        Cadeiras, estações de trabalho, armários, linha escolar e móveis corporativos com atendimento especializado.
                    </p>

                    <div class="fade-up-delay-3 mt-8 flex flex-wrap gap-4">
                        <button class="btn-primary">Ver produtos</button>
                        <button class="btn-glass">Falar no WhatsApp</button>
                    </div>
                </div>
            </div>
        </section>

        <section class="mx-auto -mt-8 max-w-6xl px-6">
            <div
                class="relative z-10 grid rounded-3xl border border-slate-100 bg-white p-6 shadow-xl shadow-slate-900/10 md:grid-cols-4">
                <Benefit icon="pi pi-truck" title="Entrega segura" text="Para toda a região" />
                <Benefit icon="pi pi-whatsapp" title="Atendimento online" text="Direto pelo WhatsApp" />
                <Benefit icon="pi pi-shield" title="Compra segura" text="Atendimento confiável" />
                <Benefit icon="pi pi-star" title="Qualidade garantida" text="Produtos selecionados" />
            </div>
        </section>

        <section class="mx-auto max-w-[1400px] px-8 py-20">
            <div class="mb-10 flex items-end justify-between">
                <div>
                    <p class="section-label">Catálogo</p>
                    <h2 class="mt-3 text-4xl font-black">Produtos em destaque</h2>
                </div>

                <button
                    class="hidden text-sm font-black uppercase tracking-[0.18em] text-sky-600 transition hover:translate-x-1 md:block">
                    Ver todos <i class="pi pi-arrow-right ml-2"></i>
                </button>
            </div>

            <div class="grid gap-7 md:grid-cols-4">
                <article v-for="product in products" :key="product.name" class="product-card">
                    <div class="relative overflow-hidden">
                        <img :src="product.image"
                            class="h-72 w-full object-cover transition duration-700 group-hover:scale-110" />
                        <span
                            class="absolute left-4 top-4 rounded-full bg-sky-600 px-3 py-1 text-xs font-black uppercase text-white">
                            {{ product.tag }}
                        </span>
                    </div>

                    <div class="p-5">
                        <p class="text-sm text-slate-500">{{ product.category }}</p>
                        <h3 class="mt-1 text-xl font-bold">{{ product.name }}</h3>
                        <p class="mt-3 text-sm leading-6 text-slate-500">{{ product.description }}</p>

                        <button
                            class="mt-5 w-full rounded-full border border-slate-200 py-3 text-sm font-bold transition duration-300 hover:bg-slate-950 hover:text-white active:scale-95">
                            Consultar
                        </button>
                    </div>
                </article>
            </div>
        </section>

        <section class="bg-white py-20">
            <div class="mx-auto max-w-[1400px] px-8">
                <div class="mb-10">
                    <p class="section-label">Ambientes</p>
                    <h2 class="mt-3 text-4xl font-black">Tudo para cada espaço</h2>
                </div>

                <div class="grid gap-6 md:grid-cols-4">
                    <article v-for="category in categories" :key="category.name"
                        class="group relative h-80 cursor-pointer overflow-hidden rounded-3xl shadow-sm">
                        <img :src="category.image"
                            class="h-full w-full object-cover transition duration-700 group-hover:scale-110" />
                        <div
                            class="absolute inset-0 bg-gradient-to-t from-slate-950/80 via-slate-950/20 to-transparent">
                        </div>

                        <div
                            class="absolute bottom-6 left-6 text-white transition duration-300 group-hover:-translate-y-2">
                            <h3 class="text-2xl font-black">{{ category.name }}</h3>
                            <p class="mt-1 text-sm text-slate-200">{{ category.text }}</p>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <section class="mx-auto max-w-[1400px] px-8 py-20">
            <div class="grid overflow-hidden rounded-[2rem] bg-slate-950 shadow-2xl shadow-slate-900/15 md:grid-cols-2">
                <div class="p-10 text-white md:p-16">
                    <p class="section-label text-sky-400">Atendimento personalizado</p>
                    <h2 class="mt-4 text-4xl font-black">Gostou de algum produto?</h2>

                    <p class="mt-5 max-w-md leading-7 text-slate-300">
                        Fale com a loja pelo WhatsApp e receba ajuda para escolher o móvel ideal
                        para o seu ambiente.
                    </p>

                    <button
                        class="mt-8 rounded-full bg-green-500 px-8 py-4 text-sm font-black uppercase tracking-[0.18em] text-white transition duration-300 hover:-translate-y-1 hover:bg-green-600 active:scale-95">
                        Chamar no WhatsApp
                    </button>
                </div>

                <img src="https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?q=80&w=1200"
                    class="h-full min-h-[380px] w-full object-cover transition duration-700 hover:scale-105" />
            </div>
        </section>

        <footer class="bg-slate-950 text-white">
            <div class="mx-auto max-w-[1400px] px-8 py-16">
                <div class="grid gap-12 md:grid-cols-[1.2fr_0.8fr_0.8fr_1fr]">
                    <div>
                        <img :src="logo" alt="Dec Móveis" class="h-20 rounded-xl bg-white p-3" />

                        <p class="mt-6 max-w-sm leading-7 text-slate-300">
                            Móveis para casa, escritório e ambientes comerciais com atendimento personalizado.
                        </p>

                        <div class="mt-6 flex gap-3">
                            <button class="footer-social">
                                <i class="pi pi-facebook text-xl"></i>
                            </button>

                            <button class="footer-social">
                                <i class="pi pi-instagram text-xl"></i>
                            </button>

                            <button class="footer-social">
                                <i class="pi pi-whatsapp text-xl"></i>
                            </button>
                        </div>
                    </div>

                    <div>
                        <h3 class="footer-title">Menu</h3>

                        <ul class="mt-5 space-y-3">
                            <li><a class="footer-link">Início</a></li>
                            <li><a class="footer-link">Produtos</a></li>
                            <li><a class="footer-link">Ambientes</a></li>
                            <li><a class="footer-link">Nossa história</a></li>
                            <li><a class="footer-link">Contato</a></li>
                        </ul>
                    </div>

                    <div>
                        <h3 class="footer-title">Categorias</h3>

                        <ul class="mt-5 space-y-3">
                            <li><a class="footer-link">Cadeiras</a></li>
                            <li><a class="footer-link">Linha Industrial</a></li>
                            <li><a class="footer-link">Minas Office</a></li>
                            <li><a class="footer-link">Linha de Aço</a></li>
                            <li><a class="footer-link">Linha Escolar</a></li>
                        </ul>
                    </div>

                    <div>
                        <h3 class="footer-title">Atendimento</h3>

                        <div class="mt-5 space-y-4 text-sm text-slate-300">
                            <p class="flex gap-3">
                                <i class="pi pi-map-marker mt-1 text-sky-400"></i>
                                <span>Atendimento para Bicas e região</span>
                            </p>

                            <p class="flex gap-3">
                                <i class="pi pi-clock mt-1 text-sky-400"></i>
                                <span>Segunda a sábado em horário comercial</span>
                            </p>

                            <p class="flex gap-3">
                                <i class="pi pi-whatsapp mt-1 text-sky-400"></i>
                                <span>Orçamentos e dúvidas pelo WhatsApp</span>
                            </p>
                        </div>

                        <button
                            class="mt-6 rounded-full bg-green-500 px-6 py-3 text-sm font-bold text-white transition hover:-translate-y-1 hover:bg-green-600">
                            Chamar no WhatsApp
                        </button>
                    </div>
                </div>

                <div
                    class="mt-14 flex flex-col justify-between gap-4 border-t border-white/10 pt-6 text-sm text-slate-400 md:flex-row">
                    <p>© 2026 Dec Móveis. Todos os direitos reservados.</p>
                    <p>Catálogo digital desenvolvido com foco em experiência e conversão.</p>
                </div>
            </div>
        </footer>

        <a
            class="fixed bottom-7 right-7 z-50 grid h-16 w-16 cursor-pointer place-items-center rounded-full bg-green-500 text-white shadow-2xl transition duration-300 hover:-translate-y-1 hover:scale-105 hover:bg-green-600">
            <i class="pi pi-whatsapp text-4xl"></i>
        </a>
    </main>
</template>
<script setup>
import Benefit from './components/Benefit.vue'
import logo from './assets/logo.png'

const products = [
  {
    name: 'Cadeira Ergonômica Premium',
    category: 'Cadeiras',
    tag: 'Mais vendido',
    description: 'Conforto e ergonomia para longas jornadas de trabalho.',
    image: 'https://images.unsplash.com/photo-1580480055273-228ff5388ef8?q=80&w=900'
  },
  {
    name: 'Estação de Trabalho Corporativa',
    category: 'Escritório',
    tag: 'Novo',
    description: 'Ambiente moderno e funcional para equipes profissionais.',
    image: 'https://images.unsplash.com/photo-1497366754035-f200968a6e72?q=80&w=900'
  },
  {
    name: 'Armário de Aço Industrial',
    category: 'Linha de Aço',
    tag: 'Destaque',
    description: 'Organização e resistência para ambientes corporativos.',
    image: 'https://images.unsplash.com/photo-1517502884422-41eaead166d4?q=80&w=900'
  },
  {
    name: 'Conjunto Escolar Completo',
    category: 'Linha Escolar',
    tag: 'Oferta',
    description: 'Soluções práticas para escolas e instituições.',
    image: 'https://images.unsplash.com/photo-1509062522246-3755977927d7?q=80&w=900'
  }
]

const categories = [
  {
    name: 'Cadeiras',
    text: 'Ergonomia e conforto profissional.',
    image: 'https://images.unsplash.com/photo-1580480055273-228ff5388ef8?q=80&w=1200'
  },
  {
    name: 'Estações de Trabalho',
    text: 'Ambientes corporativos modernos.',
    image: 'https://images.unsplash.com/photo-1497366754035-f200968a6e72?q=80&w=1200'
  },
  {
    name: 'Linha Industrial',
    text: 'Móveis resistentes e funcionais.',
    image: 'https://images.unsplash.com/photo-1517502884422-41eaead166d4?q=80&w=1200'
  },
  {
    name: 'Linha Escolar',
    text: 'Soluções para instituições.',
    image: 'https://images.unsplash.com/photo-1509062522246-3755977927d7?q=80&w=1200'
  }
]

const menuCategories = [
    { name: 'Todos os produtos', description: 'Ver catálogo completo', icon: 'pi pi-th-large' },
    { name: 'Cadeiras', description: 'Cadeiras para escritório e atendimento', icon: 'pi pi-briefcase' },
    { name: 'Linha Industrial', description: 'Móveis resistentes e funcionais', icon: 'pi pi-building' },
    { name: 'Minas Office', description: 'Linha profissional para escritórios', icon: 'pi pi-desktop' },
    { name: 'Linha de Aço', description: 'Armários, estantes e arquivos', icon: 'pi pi-box' },
    { name: 'Linha Escolar', description: 'Produtos para escolas e instituições', icon: 'pi pi-book' },
    { name: 'Móveis', description: 'Móveis para casa e empresa', icon: 'pi pi-home' }
]
</script>
<style scoped>
.nav-link {
    position: relative;
    cursor: pointer;
    transition: color 0.25s ease;
}

.nav-link::after {
    content: "";
    position: absolute;
    left: 0;
    bottom: -14px;
    height: 2px;
    width: 0;
    border-radius: 999px;
    background: #0284c7;
    transition: width 0.25s ease;
}

.nav-link:hover {
    color: #0284c7;
}

.nav-link:hover::after,
.nav-active::after {
    width: 100%;
}

.nav-active {
    color: #0284c7;
}

.btn-primary {
    border-radius: 999px;
    background: #0284c7;
    padding: 1rem 2rem;
    font-size: 0.875rem;
    font-weight: 900;
    text-transform: uppercase;
    letter-spacing: 0.18em;
    color: white;
    transition: all 0.3s ease;
}

.btn-primary:hover {
    transform: translateY(-4px);
    background: #0369a1;
}

.btn-glass {
    border-radius: 999px;
    border: 1px solid rgb(255 255 255 / 0.4);
    background: rgb(255 255 255 / 0.1);
    padding: 1rem 2rem;
    font-size: 0.875rem;
    font-weight: 900;
    text-transform: uppercase;
    letter-spacing: 0.18em;
    color: white;
    backdrop-filter: blur(12px);
    transition: all 0.3s ease;
}

.btn-glass:hover {
    transform: translateY(-4px);
    background: rgb(255 255 255 / 0.18);
}

.section-label {
    font-size: 0.875rem;
    font-weight: 900;
    text-transform: uppercase;
    letter-spacing: 0.3em;
    color: #0284c7;
}

.product-card {
    overflow: hidden;
    border-radius: 1.5rem;
    border: 1px solid #e2e8f0;
    background: white;
    box-shadow: 0 1px 2px rgb(15 23 42 / 0.06);
    transition: all 0.35s ease;
}

.product-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 24px 50px rgb(15 23 42 / 0.12);
}

.social-btn {
    display: grid;
    height: 2.75rem;
    width: 2.75rem;
    place-items: center;
    border-radius: 999px;
    background: white;
    color: #0284c7;
    transition: all 0.3s ease;
}

.social-btn:hover {
    transform: translateY(-4px) scale(1.05);
}

.hero-enter {
    animation: heroEnter 0.8s ease both;
}

.fade-up {
    animation: fadeUp 0.7s ease both;
}

.fade-up-delay {
    animation: fadeUp 0.7s ease 0.12s both;
}

.fade-up-delay-2 {
    animation: fadeUp 0.7s ease 0.24s both;
}

.fade-up-delay-3 {
    animation: fadeUp 0.7s ease 0.36s both;
}

@keyframes heroEnter {
    from {
        opacity: 0;
        transform: translateY(24px) scale(0.98);
    }

    to {
        opacity: 1;
        transform: translateY(0) scale(1);
    }
}

@keyframes fadeUp {
    from {
        opacity: 0;
        transform: translateY(18px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.footer-title {
  font-size: 0.875rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  color: white;
}

.footer-link {
  cursor: pointer;
  font-size: 0.9rem;
  color: #cbd5e1;
  transition: all 0.25s ease;
}

.footer-link:hover {
  color: #38bdf8;
  padding-left: 6px;
}

.footer-social {
  display: grid;
  height: 2.75rem;
  width: 2.75rem;
  place-items: center;
  border-radius: 999px;
  background: rgb(255 255 255 / 0.08);
  color: white;
  transition: all 0.3s ease;
}

.footer-social:hover {
  transform: translateY(-4px);
  background: #0284c7;
}
</style>