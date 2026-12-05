<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'

type MenuCategory =
  | 'قهوه'
  | 'چای'
  | 'دمنوش'
  | 'آیس کافی'
  | 'شیک'
  | 'موکتل'
  | 'شربت'
  | 'بستنی'
  | 'صبحانه'
  | 'نیمرو و املت'
  | 'پیش‌غذا و غذا'

type MenuItem = {
  id: string
  name: string
  price: string
  numericPrice: number | null
  image: string
  category: MenuCategory
}

type CartItem = {
  id: string
  name: string
  image: string
  price: number
  quantity: number
}

type MenuGroup = { category: MenuCategory; items: [string, string][] }
type ImageMap = Record<MenuCategory, string[]>

const activeMenu = ref(false)
const activeCategory = ref('همه')
const search = ref('')
const categoryScroller = ref<HTMLElement | null>(null)
const isCartOpen = ref(false)
const isMenuInView = ref(false)
const showMenuTopButton = ref(false)
const CART_STORAGE_KEY = 'cafe-chi-cart'

const categories = [
  'همه',
  'قهوه',
  'چای',
  'دمنوش',
  'آیس کافی',
  'شیک',
  'موکتل',
  'شربت',
  'بستنی',
  'صبحانه',
  'نیمرو و املت',
  'پیش‌غذا و غذا',
] as const

const images: ImageMap = {
  قهوه: [
    'photo-1442512595331-e89e73853f31',
    'photo-1495474472287-4d71bcdd2085',
    'photo-1509042239860-f550ce710b93',
    'photo-1511920170033-f8396924c348',
    'photo-1461023058943-07fcbe16d735',
  ],
  چای: [
    'photo-1544787219-7f47ccb76574',
    'photo-1576092768241-dec231879fc3',
    'photo-1540555700478-4be289fbecef',
  ],
  دمنوش: [
    'photo-1544787219-7f47ccb76574',
    'photo-1576092768241-dec231879fc3',
    'photo-1515823064-d6e0c04616a7',
  ],
  'آیس کافی': [
    'photo-1517701604599-bb29b565090c',
    'photo-1461023058943-07fcbe16d735',
    'photo-1498804103079-a6351b050096',
    'photo-1511920170033-f8396924c348',
  ],
  شیک: [
    'photo-1572490122747-3968b75cc699',
    'photo-1541658016709-82535e94bc69',
    'photo-1553787499-6f9133860278',
  ],
  موکتل: [
    'photo-1513558161293-cdaf765edfd4',
    'photo-1536935338788-846bb9981813',
    'photo-1544145945-f90425340c7e',
  ],
  شربت: ['photo-1513558161293-cdaf765edfd4', 'photo-1544145945-f90425340c7e'],
  بستنی: [
    'photo-1563805042-7684c019e1cb',
    'photo-1501446529957-6226bd447c46',
    'photo-1497034825429-c343d7c6a68f',
  ],
  صبحانه: [
    'photo-1533089860892-a7c6f0a88666',
    'photo-1525351484163-7529414344d8',
    'photo-1528207776546-365bb710ee93',
  ],
  'نیمرو و املت': [
    'photo-1525351484163-7529414344d8',
    'photo-1528207776546-365bb710ee93',
    'photo-1533089860892-a7c6f0a88666',
  ],
  'پیش‌غذا و غذا': [
    'photo-1513104890138-7c749659a591',
    'photo-1568901346375-23c9450c58cd',
    'photo-1573080496219-bb080dd4f877',
    'photo-1555939594-58d7cb561ad1',
    'photo-1565299624946-b28f40a0ae38',
    'photo-1550547660-d9450f859349',
  ],
}

const menu: MenuGroup[] = [
  {
    category: 'قهوه',
    items: [
      ['اسپرسو روبوستا', '۱۰۰'],
      ['اسپرسو عربیکا', '۱۳۰'],
      ['اسپیرلوکس', '۱۵۰'],
      ['آمریکانو', '۱۳۰'],
      ['لاته', '۱۶۰'],
      ['لاته طعم‌دار', '۲۲۰'],
      ['کاپوچینو', '۲۷۰'],
      ['هات چاکلت', '۲۲۰'],
      ['وایت چاکلت', '۱۷۰'],
      ['نسکافه', '۱۷۰'],
      ['پیچی چاکلت', '۱۹۰'],
      ['استیکر چاکلت', '۲۰۰'],
      ['کورتادو', '۱۵۰'],
      ['داکونا', '۱۷۰'],
      ['ماکیاتو', '۱۸۰'],
      ['موکا', '۱۸۰'],
      ['قهوه ترک', '۱۶۰'],
      ['قهوه یونانی', '۱۷۰'],
      ['آفوگاتو', '۱۷۰'],
      ['قهوه پدری', '۲۲۰'],
    ],
  },
  {
    category: 'چای',
    items: [
      ['چای مراکشی', '۱۷۰'],
      ['چای ترش و زنجبیل', '۱۴۰'],
      ['چای سبز و گل سرخ', '۱۵۰'],
      ['چای ماسالا', '۱۷۰'],
      ['چای کرک', '۱۷۰'],
      ['چای ماچا', '۲۲۰'],
      ['چای اسپیرولینا', '۲۷۰'],
      ['چای تارو', '۲۲۰'],
    ],
  },
  {
    category: 'دمنوش',
    items: [
      ['گل گاوزبان و بابونه', '۱۲۰'],
      ['دانچیبا و نعنا', '۱۳۰'],
      ['بهار نارنج و به لیمو', '۱۴۰'],
      ['آویشن و پونه', '۱۴۰'],
      ['آرمنوش', '۱۷۰'],
      ['سنبل‌الطیب و اسطوخودوس', '۱۴۰'],
    ],
  },
  {
    category: 'آیس کافی',
    items: [
      ['آیس آمریکانو', '۱۴۰'],
      ['آیس لاته', '۱۷۰'],
      ['آیس لاته طعم‌دار', '۱۹۰'],
      ['آیس ماکیاتو', '۱۹۰'],
      ['آیس موکا', '۱۹۰'],
      ['آیس توت فرنگی', '۱۹۰'],
      ['آیس ماچا', '۲۲۰'],
      ['آیس نوتلا', '۲۳۰'],
      ['آیس فرایه', '۲۰۰'],
      ['آیس اسپیرولینا', '۲۸۰'],
      ['آیس تارو', '۲۳۰'],
      ['آیس لوتوس', '۲۳۰'],
      ['کافه گلاسه', '۲۵۰'],
    ],
  },
  {
    category: 'شیک',
    items: [
      ['شیک وانیل', '۲۱۰'],
      ['شیک شکلات', '۲۱۰'],
      ['شیک توت فرنگی', '۲۱۰'],
      ['شیک استوایی', '۲۲۰'],
      ['شیک نسکافه', '۲۲۰'],
      ['شیک نوتلا', '۲۵۰'],
      ['شیک اورئو', '۲۴۰'],
      ['شیک معجون', '۳۰۰'],
      ['شیک موز شکلات', '۲۵۰'],
      ['شیک کارامل', '۲۲۰'],
      ['شیک قهوه', '۲۵۰'],
      ['شیک بادام زمینی', '۲۵۰'],
      ['شیک نوستالژی', '۲۷۰'],
      ['شیک اسمارتیز', '۲۳۰'],
    ],
  },
  {
    category: 'موکتل',
    items: [
      ['اوشن دیپ', '۲۴۰'],
      ['لوکا', '۲۲۰'],
      ['موهیتو', '۱۸۰'],
      ['رد موهیتو', '۲۲۰'],
      ['بلو هاوایی', '۲۰۰'],
      ['سان ست', '۲۰۰'],
      ['روی راجرز', '۳۰۰'],
      ['لوسیفر', '۲۲۰'],
      ['جامائیکایی', '۲۲۰'],
      ['لیما جوی', '۲۷۰'],
    ],
  },
  {
    category: 'شربت',
    items: [
      ['سکنجبین', '۱۳۰'],
      ['بهار نارنج', '۱۳۰'],
      ['زعفران', '۱۵۰'],
      ['میکس', '۱۸۰'],
    ],
  },
  {
    category: 'بستنی',
    items: [
      ['معجون', ''],
      ['هوچ بستنی', ''],
      ['بستنی اسکوپی', '۲۷۰'],
      ['اسموتی', ''],
    ],
  },
  {
    category: 'صبحانه',
    items: [
      ['نیمرو', '۱۵۰'],
      ['نیمرو شکاری', '۲۰۰'],
      ['نیمرو قیساوا', '۲۰۰'],
      ['نیمرو و تن ماهی', '۲۵۰'],
      ['نیمرو قارچ و سوسیس', '۲۲۰'],
      ['صبحانه انگلیسی', '۵۵۰'],
      ['صبحانه ایرانی', '۴۵۰'],
      ['صبحانه آمریکایی', '۴۰۰'],
    ],
  },
  {
    category: 'نیمرو و املت',
    items: [
      ['املت ربی', '۱۷۰'],
      ['املت گوجه', '۲۲۰'],
      ['املت پنیر', '۲۲۰'],
      ['املت تن ماهی', '۲۷۰'],
      ['املت قارچ و سوسیس', '۲۵۰'],
      ['املت شکاری', '۲۲۰'],
      ['املت بیف اسپایسی', '۵۵۰'],
      ['املت قارچ', '۲۰۰'],
      ['املت سیب زمینی', '۲۰۰'],
      ['املت شاپوری', '۲۲۰'],
      ['املت شاهی', '۳۲۰'],
    ],
  },
  {
    category: 'پیش‌غذا و غذا',
    items: [
      ['سیب زمینی ساده', '۲۵۰'],
      ['سیب ویژه', '۴۰۰'],
      ['چیپس و پنیر ویژه', '۴۰۰'],
      ['چیپس و پنیر', '۲۵۰'],
      ['اسنک', '۱۸۰'],
      ['سیب رویال', '۴۵۰'],
      ['سوخاری کیلویی', '۴۵۰'],
      ['سالاد سزار', '۴۵۰'],
      ['پاستا', '۴۸۰'],
      ['ساندویچ کراکف', '۳۵۰'],
      ['رویال برگر', '۴۵۰'],
      ['ساندویچ فیله', '۳۵۰'],
      ['ساندویچ ژامبون', '۳۰۰'],
      ['بندری پرسی', '۲۵۰'],
      ['ساندویچ بمب', '۴۵۰'],
    ],
  },
]

const toEnglishDigits = (value: string | number): string =>
  String(value)
    .replace(/[۰-۹]/g, (digit) => String('۰۱۲۳۴۵۶۷۸۹'.indexOf(digit)))
    .replace(/[٠-٩]/g, (digit) => String('٠١٢٣٤٥٦٧٨٩'.indexOf(digit)))

const getNumericPrice = (value: string): number | null => {
  const normalized = toEnglishDigits(value).replace(/[,٬\s]/g, '')
  if (!normalized || !/^\d+(\.\d+)?$/.test(normalized)) return null
  const price = Number(normalized)
  return Number.isFinite(price) && price > 0 ? price : null
}

const formatPrice = (value: number): string =>
  new Intl.NumberFormat('fa-IR').format(Number(value) || 0)

const readCart = (): CartItem[] => {
  if (typeof window === 'undefined') return []
  try {
    const saved = window.localStorage.getItem(CART_STORAGE_KEY)
    const parsed: unknown = saved ? JSON.parse(saved) : []
    if (!Array.isArray(parsed)) return []
    return parsed
      .filter(
        (item): item is CartItem =>
          !!item &&
          typeof item.id === 'string' &&
          typeof item.name === 'string' &&
          typeof item.image === 'string' &&
          Number.isFinite(Number(item.price)) &&
          Number.isInteger(Number(item.quantity)) &&
          Number(item.quantity) > 0,
      )
      .map((item) => ({
        id: item.id,
        name: item.name,
        image: item.image,
        price: Number(item.price),
        quantity: Number(item.quantity),
      }))
  } catch {
    return []
  }
}

const cart = ref<CartItem[]>([])

const updateMenuScrollState = (): void => {
  const menuSection = document.getElementById('menu')

  if (!menuSection) {
    isMenuInView.value = false
    showMenuTopButton.value = false
    return
  }

  const rect = menuSection.getBoundingClientRect()
  const isVisible = rect.top < window.innerHeight && rect.bottom > 0

  isMenuInView.value = isVisible
  showMenuTopButton.value = isVisible && rect.top < -120 && rect.bottom > window.innerHeight * 0.35
}

const scrollToMenuTop = (): void => {
  document.getElementById('menu')?.scrollIntoView({
    behavior: 'smooth',
    block: 'start',
  })
}

onMounted(() => {
  cart.value = readCart()
  updateMenuScrollState()
  window.addEventListener('scroll', updateMenuScrollState, { passive: true })
  window.addEventListener('resize', updateMenuScrollState)
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', updateMenuScrollState)
  window.removeEventListener('resize', updateMenuScrollState)
})

watch(
  cart,
  (newCart) => {
    try {
      if (typeof window !== 'undefined') {
        window.localStorage.setItem(CART_STORAGE_KEY, JSON.stringify(newCart))
      }
    } catch (error) {
      console.error('ذخیره سبد سفارش انجام نشد:', error)
    }
  },
  { deep: true },
)

const cartCount = computed<number>(() =>
  cart.value.reduce((total, item) => total + item.quantity, 0),
)
const cartTotal = computed<number>(() =>
  cart.value.reduce((total, item) => total + item.price * item.quantity, 0),
)

const getImage = (category: MenuCategory, index: number): string => {
  const list = images[category] || images.قهوه
  return `https://images.unsplash.com/${list[index % list.length]}?auto=format&fit=crop&w=600&q=85`
}

const filteredItems = computed(() => {
  const query = search.value.trim()
  return menu
    .filter((group) => activeCategory.value === 'همه' || activeCategory.value === group.category)
    .map((group) => ({
      category: group.category,
      items: group.items
        .map(
          ([name, price], index): MenuItem => ({
            id: `${group.category}-${name}`,
            name,
            price,
            numericPrice: getNumericPrice(price),
            image: getImage(group.category, index),
            category: group.category,
          }),
        )
        .filter((item) => item.name.includes(query)),
    }))
    .filter((group) => group.items.length > 0)
})

const addToCart = (item: MenuItem): void => {
  if (item.numericPrice === null) return
  const existing = cart.value.find((cartItem) => cartItem.id === item.id)
  if (existing) existing.quantity += 1
  else
    cart.value.push({
      id: item.id,
      name: item.name,
      image: item.image,
      price: item.numericPrice,
      quantity: 1,
    })
  isCartOpen.value = true
}

const increaseQuantity = (id: string): void => {
  const item = cart.value.find((cartItem) => cartItem.id === id)
  if (item) item.quantity += 1
}
const decreaseQuantity = (id: string): void => {
  const item = cart.value.find((cartItem) => cartItem.id === id)
  if (!item) return
  if (item.quantity <= 1) removeFromCart(id)
  else item.quantity -= 1
}
const removeFromCart = (id: string): void => {
  cart.value = cart.value.filter((item) => item.id !== id)
}
const clearCart = (): void => {
  cart.value = []
}
const selectCategory = (category: string): void => {
  activeCategory.value = category
}
const scrollCategories = (direction: 'right' | 'left'): void => {
  categoryScroller.value?.scrollBy({
    left: direction === 'right' ? 220 : -220,
    behavior: 'smooth',
  })
}
const clearSearch = (): void => {
  search.value = ''
  activeCategory.value = 'همه'
}

const galleryImages = [
  'photo-1442512595331-e89e73853f31',
  'photo-1495474472287-4d71bcdd2085',
  'photo-1501339847302-ac426a4a7cbb',
  'photo-1511920170033-f8396924c348',
  'photo-1461023058943-07fcbe16d735',
]
const navItems = [
  { label: 'خانه', href: '#home' },
  { label: 'منوی کافه', href: '#menu' },
  { label: 'درباره ما', href: '#about' },
  { label: 'گالری', href: '#gallery' },
  { label: 'تماس با ما', href: '#contact' },
]
</script>

<template>
  <main dir="rtl" class="min-h-screen overflow-x-clip bg-[#FAF8F2] text-[#243D2D]">
    <!-- Header -->
    <header dir="rtl" class="relative z-50 px-3 pt-4 sm:px-6 lg:px-10 lg:pt-6">
      <div
        class="relative mx-auto flex max-w-[1600px] items-center justify-between gap-3 rounded-[24px] border border-[#E7DDC8] bg-[#FCF8ED]/95 px-4 py-3 shadow-[0_10px_35px_rgba(55,64,42,0.07)] backdrop-blur-md sm:px-6 sm:py-4 lg:gap-6 lg:px-8"
      >
        <!-- تزئین گیاهی گوشه هدر -->
        <div
          aria-hidden="true"
          class="pointer-events-none absolute -left-2 -top-2 hidden h-16 w-16 rounded-full bg-[#DCE1CD]/30 blur-2xl sm:block"
        ></div>

        <!-- لوگو -->
        <a href="#home" class="group relative flex shrink-0 items-center gap-3">
          <span
            class="flex h-12 w-12 items-center justify-center rounded-full border border-[#D7CBAE] bg-[#173D30] text-[#F8F0DB] shadow-[0_4px_12px_rgba(23,61,48,0.15)] transition duration-300 group-hover:rotate-[-6deg] group-hover:scale-105 sm:h-14 sm:w-14"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 64 64"
              fill="none"
              stroke="currentColor"
              stroke-width="2.6"
              stroke-linecap="round"
              stroke-linejoin="round"
              class="h-8 w-8 sm:h-9 sm:w-9"
              aria-hidden="true"
            >
              <path d="M15 28h31v13a12 12 0 0 1-12 12h-7a12 12 0 0 1-12-12V28Z" />
              <path d="M46 32h4a7 7 0 0 1 0 14h-7" />
              <path d="M24 21c-4-5 5-6 1-12M33 21c-4-5 5-6 1-12M41 23c-3-4 3-5 1-9" />
              <path d="M11 57h40" />
            </svg>
          </span>

          <span class="whitespace-nowrap">
            <span
              class="block text-xl font-black tracking-tight text-[#173D30] sm:text-2xl lg:text-[27px]"
            >
              کافه چی
            </span>
            <span
              dir="ltr"
              class="mt-1 block text-[9px] font-medium tracking-[0.42em] text-[#B18451] sm:text-[10px]"
            >
              CAFE CHI
            </span>
          </span>
        </a>

        <!-- منوی دسکتاپ -->
        <nav aria-label="منوی اصلی" class="hidden items-center gap-5 xl:gap-8 lg:flex">
          <a
            v-for="item in navItems"
            :key="item.href"
            :href="item.href"
            class="group relative whitespace-nowrap py-3 text-sm font-medium text-[#45574A] transition-colors duration-300 hover:text-[#B18451] xl:text-[15px]"
          >
            {{ item.label }}
            <span
              class="absolute bottom-1 right-0 h-[2px] w-0 rounded-full bg-[#B18451] transition-all duration-300 group-hover:w-full"
            ></span>
          </a>
        </nav>

        <!-- دکمه‌های سمت چپ -->
        <div class="flex shrink-0 items-center gap-2 sm:gap-3">
          <button
            type="button"
            @click="isCartOpen = true"
            aria-label="مشاهده سبد سفارش"
            class="relative flex h-11 items-center gap-2 rounded-full border border-[#D7CBAE] bg-[#FCF8ED] px-3 text-xs font-bold text-[#173D30] transition hover:border-[#B18451] hover:bg-[#F4EBDD] sm:px-4"
          >
            <svg
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              class="h-5 w-5"
              aria-hidden="true"
            >
              <path d="M3 3h2l2.2 11.2a2 2 0 0 0 2 1.6h7.9a2 2 0 0 0 2-1.6L21 7H6" />
              <circle cx="10" cy="20" r="1" />
              <circle cx="18" cy="20" r="1" />
            </svg>
            <span class="hidden sm:inline">سبد سفارش</span>
            <span
              class="flex min-w-5 h-5 items-center justify-center rounded-full bg-[#A77943] px-1 text-[10px] text-white"
              >{{ cartCount }}</span
            >
          </button>
          <a
            href="#contact"
            class="hidden items-center justify-center gap-2 bg-[#A77943] rounded-full px-5 py-3 text-sm font-bold text-white shadow-[0_5px_15px_rgba(23,61,48,0.13)] transition duration-300 hover:-translate-y-0.5 sm:inline-flex lg:px-6"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              class="h-5 w-5"
              aria-hidden="true"
            >
              <rect x="3" y="5" width="18" height="16" rx="3" />
              <path
                d="M16 3v4M8 3v4M3 10h18M9 15l2 2 4-4"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
            </svg>
            رزرو میز
          </a>

          <!-- دکمه منوی موبایل -->
          <button
            type="button"
            class="flex h-11 w-11 items-center justify-center rounded-xl border border-[#E5DCC8] bg-[#FCF8ED] text-[#173D30] transition hover:border-[#B18451] hover:bg-[#F4EBDD] lg:hidden"
            :aria-expanded="activeMenu"
            aria-controls="mobile-navigation"
            :aria-label="activeMenu ? 'بستن منو' : 'باز کردن منو'"
            @click="activeMenu = !activeMenu"
          >
            <svg
              v-if="!activeMenu"
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              stroke-linecap="round"
              class="h-6 w-6"
              aria-hidden="true"
            >
              <path d="M4 6h16M4 12h16M4 18h16" />
            </svg>

            <svg
              v-else
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              stroke-linecap="round"
              class="h-6 w-6"
              aria-hidden="true"
            >
              <path d="m6 6 12 12M18 6 6 18" />
            </svg>
          </button>
        </div>
      </div>

      <!-- منوی کشویی موبایل -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-y-2 opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-2 opacity-0"
      >
        <nav
          v-if="activeMenu"
          id="mobile-navigation"
          aria-label="منوی موبایل"
          class="absolute left-3 right-3 top-full mx-auto mt-2 max-w-[1600px] rounded-[22px] border border-[#E7DDC8] bg-[#FCF8ED] p-3 shadow-[0_18px_45px_rgba(37,52,36,0.13)] sm:left-6 sm:right-6 lg:hidden"
        >
          <a
            v-for="(item, index) in navItems"
            :key="item.href"
            :href="item.href"
            class="flex items-center justify-between rounded-xl px-4 py-3.5 text-sm text-[#294638] transition duration-200 hover:bg-[#F1EBDD] hover:text-[#A87943]"
            :class="index !== navItems.length - 1 ? 'border-b border-[#E9E0CE]' : ''"
            @click="activeMenu = false"
          >
            <span>{{ item.label }}</span>
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.7"
              stroke-linecap="round"
              stroke-linejoin="round"
              class="h-5 w-5"
              aria-hidden="true"
            >
              <path d="m9 18 6-6-6-6" />
            </svg>
          </a>

          <a
            href="#contact"
            class="mt-3 flex items-center justify-center gap-2 rounded-full bg-[#A77943] px-5 py-3.5 text-sm font-bold text-white transition hover:bg-[#285442]"
            @click="activeMenu = false"
          >
            <svg
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              class="h-5 w-5"
              aria-hidden="true"
            >
              <rect x="3" y="5" width="18" height="16" rx="3" />
              <path d="M16 3v4M8 3v4M3 10h18" />
            </svg>
            رزرو میز
          </a>
        </nav>
      </Transition>
    </header>

    <!-- Hero -->
    <section id="home" class="px-4 pb-16 pt-10 sm:px-8 sm:pt-16 lg:px-14 lg:pb-24 lg:pt-20">
      <div class="mx-auto grid max-w-[1400px] items-center gap-12 lg:grid-cols-2 lg:gap-16">
        <div class="order-2 lg:order-1">
          <span
            class="inline-flex items-center gap-2 rounded-full border border-[#E6DDC8] bg-[#F3EFE2] px-4 py-2 text-xs font-semibold text-[#6E795E] sm:text-sm"
          >
            <span class="h-2 w-2 rounded-full bg-[#B68A52]"></span>
            یه فنجون حال خوب، همین نزدیکی
          </span>

          <h1
            class="mt-7 text-4xl leading-[1.65] font-black tracking-tight sm:text-5xl lg:text-[64px] lg:leading-[1.5]"
          >
            قهوه‌مون
            <span class="relative inline-block text-[#A77943]"> یادمونه... </span>
            <br />
            <span class="text-[#294431]">حالت خوب می‌شه!</span>
          </h1>

          <p class="mt-6 max-w-xl text-sm leading-8 text-[#73776B] sm:text-base sm:leading-9">
            اینجا کافه چیه؛ جایی برای عطر قهوه تازه، گفت‌وگوهای دلچسب و لحظه‌هایی که دوست داری
            طولانی‌تر بشن. یه گوشه دنج برای خودت پیدا کن.
          </p>

          <div class="mt-8 flex flex-wrap gap-3 sm:gap-4">
            <a
              href="#menu"
              class="inline-flex items-center justify-center gap-3 rounded-xl px-6 py-4 text-sm font-bold text-white transition hover:-translate-y-0.5 bg-[#A77943] sm:px-8"
            >
              منوی کافه
              <span aria-hidden="true">←</span>
            </a>
            <a
              href="#about"
              class="inline-flex items-center justify-center rounded-xl border border-[#DCDCCF] bg-[#FFFDF8] px-6 py-4 text-sm font-bold transition hover:border-[#294431] sm:px-8"
            >
              داستان ما
            </a>
          </div>
        </div>

        <div class="relative order-1 mx-auto w-full max-w-[650px] lg:order-2 lg:mr-auto">
          <div class="absolute -inset-3 -rotate-2 rounded-[34px] bg-[#E9E2D0] sm:-inset-5"></div>
          <div class="relative overflow-hidden rounded-[28px] bg-[#E7E0D1]">
            <img
              src="https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?auto=format&fit=crop&w=1200&q=90"
              alt="قهوه تازه و فضای گرم کافه"
              fetchpriority="high"
              class="h-[350px] w-full object-cover sm:h-[480px] lg:h-[570px]"
            />
            <div
              class="absolute inset-x-4 bottom-4 flex items-center justify-between rounded-2xl border border-white/30 bg-[#FFFDF3]/95 p-4 shadow-lg backdrop-blur-md sm:inset-x-6 sm:bottom-6 sm:p-5"
            >
              <div>
                <p class="text-sm font-black sm:text-base">یه مکث کوچیک برای خودت</p>
                <p class="mt-2 text-xs text-[#77796D]">عطر قهوه، طعم زندگی</p>
              </div>
              <span
                class="flex h-12 w-12 items-center justify-center rounded-xl bg-[#E9E6D8] text-2xl"
              >
                ♨
              </span>
            </div>
          </div>
          <div
            class="absolute -right-2 top-8 rounded-2xl border border-[#E8E1D2] bg-[#FFFDF8] px-4 py-3 shadow-lg sm:-right-7 sm:top-12 sm:px-5 sm:py-4"
          >
            <span class="block text-lg font-black">تازه و خوش‌عطر</span>
            <span class="mt-1 block text-xs text-[#8A897A]">از اولین جرعه لذت ببر</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Integrated Menu -->
    <section
      id="menu"
      class="scroll-mt-3 bg-[#F0EEE4] px-4 py-16 pb-32 sm:px-8 sm:py-20 sm:pb-20 lg:px-14 lg:py-24"
    >
      <div class="mx-auto max-w-[1400px]">
        <!-- Header -->
        <div class="mb-9 flex flex-col justify-between gap-5 sm:flex-row sm:items-end">
          <div>
            <span class="text-xs font-bold tracking-widest text-[#A77943]"> TASTE OUR MENU </span>

            <h2 class="mt-3 text-3xl font-black sm:text-4xl">یه چیزی برای هر سلیقه</h2>

            <p class="mt-4 text-sm leading-7 text-[#77796D]">
              از میان نوشیدنی‌ها و خوراکی‌های مورد علاقه‌ات انتخاب کن.
            </p>
          </div>

          <button
            type="button"
            @click="isCartOpen = true"
            class="inline-flex w-fit items-center gap-2 rounded-xl bg-[#76533c] px-5 py-3 text-sm font-bold text-white transition hover:bg-[#60422f]"
          >
            مشاهده سبد سفارش

            <span class="rounded-full bg-white/20 px-2 py-0.5 text-xs">
              {{ cartCount }}
            </span>
          </button>
        </div>

        <!-- Search -->
        <div class="relative mb-8">
          <svg
            class="absolute right-4 top-1/2 h-5 w-5 -translate-y-1/2 text-[#a58e79]"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="1.7"
          >
            <circle cx="11" cy="11" r="7" />
            <path d="m16 16 4 4" />
          </svg>

          <input
            v-model="search"
            type="search"
            placeholder="نام نوشیدنی یا غذای مورد نظرت را جستجو کن..."
            class="[&::-webkit-search-cancel-button]:appearance-none h-14 w-full rounded-2xl border border-[#e8ded2] bg-[#fffdf9] px-12 text-xs text-[#49372b] shadow-sm outline-none transition placeholder:text-[#b3a493] focus:border-[#a47d5d] focus:ring-4 focus:ring-[#76533c]/5 sm:text-sm"
          />

          <button
            v-if="search"
            type="button"
            @click="search = ''"
            aria-label="پاک کردن جستجو"
            class="absolute left-4 top-1/2 -translate-y-1/2 text-sm text-[#9b8169] transition hover:text-[#76533c]"
          >
            ✕
          </button>
        </div>

        <!-- Categories -->
        <div
          class="sticky top-0 z-40 -mx-4 mb-10 bg-[#F0EEE4]/95 px-4 pb-3 pt-3 backdrop-blur-md sm:static sm:mx-0 sm:bg-transparent sm:px-0 sm:pt-0"
        >
          <div class="mb-4 flex items-center justify-between">
            <div>
              <h3 class="text-base font-black text-[#49372b]">دسته‌بندی منو</h3>

              <p class="mt-1 text-[11px] text-[#a18d79]">دسته مورد علاقه‌ات را انتخاب کن</p>
            </div>

            <!-- Scroll Buttons -->
            <div class="flex gap-2 sm:hidden">
              <!-- Scroll Right -->
              <button
                type="button"
                @click="scrollCategories('right')"
                aria-label="اسکرول به راست"
                class="flex h-11 w-11 shrink-0 items-center justify-center rounded-xl border border-[#e4d6c7] bg-[#fffdf9] text-[#76533c] shadow-sm transition-all duration-200 hover:border-[#76533c] hover:bg-[#76533c] hover:text-white active:scale-90"
              >
                <svg
                  class="h-6 w-6"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="m9 18 6-6-6-6" />
                </svg>
              </button>

              <!-- Scroll Left -->
              <button
                type="button"
                @click="scrollCategories('left')"
                aria-label="اسکرول به چپ"
                class="flex h-11 w-11 shrink-0 items-center justify-center rounded-xl border border-[#e4d6c7] bg-[#fffdf9] text-[#76533c] shadow-sm transition-all duration-200 hover:border-[#76533c] hover:bg-[#76533c] hover:text-white active:scale-90"
              >
                <svg
                  class="h-6 w-6"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="m15 18-6-6 6-6" />
                </svg>
              </button>
            </div>
          </div>

          <!-- Category List -->
          <div
            ref="categoryScroller"
            class="scrollbar-hide flex gap-2 overflow-x-auto scroll-smooth pb-3"
          >
            <button
              v-for="category in categories"
              :key="category"
              type="button"
              @click="selectCategory(category)"
              class="shrink-0 rounded-xl border px-5 py-3 text-xs font-bold transition-all sm:text-sm"
              :class="
                activeCategory === category
                  ? 'border-[#76533c] bg-[#76533c] text-white shadow-md'
                  : 'border-[#e7ddd1] bg-[#fffdf9] text-[#796957] hover:border-[#a47d5d] hover:text-[#76533c]'
              "
            >
              {{ category }}
            </button>
          </div>
        </div>

        <!-- Products -->
        <div v-if="filteredItems.length" class="space-y-12">
          <section v-for="group in filteredItems" :key="group.category">
            <div class="mb-5 flex items-center gap-3">
              <div>
                <h3 class="text-xl font-black text-[#49372b]">
                  {{ group.category }}
                </h3>

                <p class="mt-1 text-[11px] text-[#a28d78]">{{ group.items.length }} محصول</p>
              </div>

              <div class="mr-auto h-px flex-1 bg-[#e6dbce]"></div>
            </div>

            <div
              class="grid grid-cols-2 gap-2.5 sm:grid-cols-3 sm:gap-5 lg:grid-cols-4 xl:grid-cols-5"
            >
              <article
                v-for="item in group.items"
                :key="item.id"
                class="group flex min-w-0 flex-col overflow-hidden rounded-2xl border border-[#eae0d4] bg-[#fffdf9] transition-all duration-300 hover:-translate-y-1 hover:border-[#c9b39d] hover:shadow-lg hover:shadow-[#76533c]/10 sm:rounded-[20px]"
              >
                <!-- Image -->
                <div class="relative aspect-[5/4] overflow-hidden bg-[#eee5da] sm:aspect-[4/3]">
                  <img
                    :src="item.image"
                    :alt="item.name"
                    loading="lazy"
                    class="h-full w-full object-cover transition-transform duration-700 group-hover:scale-105"
                  />

                  <div
                    class="absolute inset-0 bg-gradient-to-t from-black/20 via-transparent to-transparent"
                  ></div>

                  <span
                    class="absolute right-2 top-2 rounded-lg border border-white/50 bg-[#fffaf2]/90 px-2 py-1 text-[9px] font-bold text-[#76533c] backdrop-blur-md sm:right-3 sm:top-3 sm:px-3 sm:py-1.5 sm:text-[10px]"
                  >
                    {{ group.category }}
                  </span>
                </div>

                <!-- Product Info -->
                <div class="flex flex-1 flex-col p-2.5 sm:p-4">
                  <div class="min-h-[42px] sm:min-h-[52px]">
                    <h4
                      class="line-clamp-2 text-xs font-extrabold leading-6 text-[#49372b] sm:text-base sm:leading-7"
                    >
                      {{ item.name }}
                    </h4>
                  </div>

                  <!-- Price -->
                  <div
                    class="mt-2 flex min-w-0 items-center justify-between gap-1 rounded-lg border border-[#eee5db] bg-[#faf7f1] px-2 py-2 sm:mt-3 sm:rounded-xl sm:px-3 sm:py-2.5"
                  >
                    <span class="shrink-0 text-[9px] font-medium text-[#a28d78] sm:text-xs">
                      قیمت
                    </span>

                    <div class="flex min-w-0 items-center gap-1">
                      <span
                        v-if="item.price"
                        class="truncate text-[11px] font-black text-[#76533c] sm:text-base"
                      >
                        {{ item.price }}
                      </span>

                      <span v-else class="text-[10px] font-semibold text-[#a28d78] sm:text-[11px]">
                        استعلام
                      </span>

                      <span
                        v-if="item.price"
                        class="shrink-0 text-[8px] text-[#a28d78] sm:text-[10px]"
                      >
                        تومان
                      </span>
                    </div>
                  </div>

                  <!-- Add To Cart -->
                  <button
                    v-if="item.numericPrice !== null"
                    type="button"
                    @click="addToCart(item)"
                    class="mt-2.5 flex min-h-9 w-full items-center justify-center gap-1.5 rounded-lg bg-[#76533c] px-2 py-2 text-[10px] font-bold text-white transition hover:bg-[#60422f] active:scale-[0.97] sm:mt-3 sm:min-h-11 sm:gap-2 sm:rounded-xl sm:px-3 sm:py-3 sm:text-xs"
                  >
                    <span aria-hidden="true">＋</span>
                    <span class="sm:hidden">افزودن</span>
                    <span class="hidden sm:inline">افزودن به سفارش</span>
                  </button>

                  <!-- Unavailable Price -->
                  <div
                    v-else
                    class="mt-2.5 flex min-h-9 items-center justify-center rounded-lg border border-dashed border-[#e5d8c9] bg-[#f7f2eb] px-1.5 py-2 text-center text-[9px] font-medium leading-4 text-[#9b8169] sm:mt-3 sm:min-h-11 sm:rounded-xl sm:px-2 sm:text-xs"
                  >
                    قیمت نیاز به استعلام دارد
                  </div>
                </div>
              </article>
            </div>
          </section>
        </div>

        <!-- Empty Search Result -->
        <div
          v-else
          class="rounded-3xl border border-dashed border-[#dfd2c3] bg-[#fffdf9] px-5 py-16 text-center"
        >
          <div
            class="mx-auto mb-5 flex h-16 w-16 items-center justify-center rounded-2xl bg-[#f1e9df] text-3xl"
          >
            🔎
          </div>

          <h3 class="text-lg font-black text-[#49372b]">محصولی پیدا نشد!</h3>

          <p class="mt-2 text-sm text-[#a28d78]">عبارت دیگری را جستجو کن.</p>

          <button
            type="button"
            @click="clearSearch"
            class="mt-6 rounded-xl bg-[#76533c] px-6 py-3 text-xs font-bold text-white hover:bg-[#60422f]"
          >
            نمایش همه محصولات
          </button>
        </div>
      </div>
    </section>

    <!-- Mobile order summary: visible while the customer is browsing the menu -->
    <Transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="translate-y-4 opacity-0"
      enter-to-class="translate-y-0 opacity-100"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="translate-y-0 opacity-100"
      leave-to-class="translate-y-4 opacity-0"
    >
      <div
        v-if="cart.length && isMenuInView && !isCartOpen"
        class="fixed inset-x-3 bottom-3 z-[60] mx-auto max-w-xl rounded-2xl border border-[#DCCDBA] bg-[#FFFCF6]/95 p-3 shadow-[0_12px_40px_rgba(55,42,28,0.18)] backdrop-blur-xl lg:hidden"
        dir="rtl"
      >
        <div class="flex items-center justify-between gap-3">
          <div class="min-w-0 flex-1">
            <div class="mb-2 flex items-center gap-2">
              <span
                class="flex h-7 w-7 shrink-0 items-center justify-center rounded-lg bg-[#76533c] text-white"
              >
                <svg
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.8"
                  class="h-4 w-4"
                  aria-hidden="true"
                >
                  <path d="M3 3h2l2.2 11.2a2 2 0 0 0 2 1.6h7.9a2 2 0 0 0 2-1.6L21 7H6" />
                  <circle cx="10" cy="20" r="1" />
                  <circle cx="18" cy="20" r="1" />
                </svg>
              </span>
              <div class="min-w-0">
                <p class="text-xs font-black text-[#49372b]">سفارش شما</p>
                <p class="text-[10px] text-[#9b8169]">
                  {{ formatPrice(cartCount) }} عدد انتخاب‌شده
                </p>
              </div>
            </div>

            <div class="scrollbar-hide flex max-w-full gap-1.5 overflow-x-auto">
              <span
                v-for="item in cart"
                :key="item.id"
                class="shrink-0 rounded-lg bg-[#F2EDE4] px-2.5 py-1.5 text-[10px] font-semibold text-[#76533c]"
              >
                {{ item.name }} <span dir="ltr">× {{ formatPrice(item.quantity) }}</span>
              </span>
            </div>
          </div>

          <button
            type="button"
            @click="isCartOpen = true"
            class="flex min-h-[58px] shrink-0 flex-col items-center justify-center rounded-xl bg-[#76533c] px-3.5 text-white transition hover:bg-[#60422f] active:scale-[0.97]"
            aria-label="مشاهده جزئیات سبد سفارش"
          >
            <span class="text-[10px] font-medium text-white/75">جمع کل</span>
            <span class="mt-1 whitespace-nowrap text-xs font-black">
              {{ formatPrice(cartTotal) }}
            </span>
            <span class="mt-0.5 text-[9px]">تومان · مشاهده</span>
          </button>
        </div>
      </div>
    </Transition>

    <!-- Return to the beginning of the menu while browsing on mobile -->
    <Transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="translate-y-2 opacity-0"
      enter-to-class="translate-y-0 opacity-100"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="translate-y-0 opacity-100"
      leave-to-class="translate-y-2 opacity-0"
    >
      <button
        v-if="showMenuTopButton"
        type="button"
        @click="scrollToMenuTop"
        class="fixed bottom-28 left-4 z-[55] flex h-11 items-center gap-2 rounded-full border border-[#DCCDBA] bg-[#FFFCF6]/95 px-4 text-xs font-bold text-[#76533c] shadow-lg backdrop-blur-md transition hover:bg-white active:scale-95 lg:hidden"
        aria-label="بازگشت به ابتدای منو"
      >
        <svg
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
          class="h-4 w-4"
          aria-hidden="true"
        >
          <path d="m18 15-6-6-6 6" />
        </svg>
        ابتدای منو
      </button>
    </Transition>

    <!-- Shared cart drawer -->
    <div
      v-if="isCartOpen"
      class="fixed inset-0 z-[70] flex justify-end bg-[#24180f]/45 backdrop-blur-[2px]"
      @click.self="isCartOpen = false"
    >
      <aside
        class="flex h-full w-full max-w-md flex-col border-r border-[#e7ddd1] bg-[#fffdf9] shadow-2xl"
        aria-label="سبد سفارش"
      >
        <div class="flex items-center justify-between border-b border-[#eee5db] px-5 py-5">
          <div>
            <h3 class="text-lg font-black text-[#49372b]">سبد سفارش</h3>
            <p class="mt-1 text-xs text-[#a28d78]">{{ cartCount }} آیتم انتخاب‌شده</p>
          </div>
          <button
            type="button"
            @click="isCartOpen = false"
            class="flex h-9 w-9 items-center justify-center rounded-xl bg-[#f3eee7] text-lg text-[#76533c]"
            aria-label="بستن سبد سفارش"
          >
            ×
          </button>
        </div>
        <div v-if="cart.length" class="flex-1 space-y-3 overflow-y-auto p-4">
          <article
            v-for="item in cart"
            :key="item.id"
            class="flex gap-3 rounded-2xl border border-[#eee5db] bg-white p-3"
          >
            <img
              :src="item.image"
              :alt="item.name"
              class="h-20 w-20 shrink-0 rounded-xl object-cover"
            />
            <div class="min-w-0 flex-1">
              <h4 class="truncate text-sm font-bold text-[#49372b]">{{ item.name }}</h4>
              <p class="mt-1 text-xs font-semibold text-[#8f7258]">
                {{ formatPrice(item.price) }} تومان
              </p>
              <div class="mt-3 flex items-center justify-between gap-2">
                <div class="flex items-center gap-2 rounded-lg bg-[#f5f0e9] p-1">
                  <button
                    type="button"
                    @click="increaseQuantity(item.id)"
                    class="flex h-7 w-7 items-center justify-center rounded-md bg-white text-base font-bold text-[#76533c] shadow-sm"
                    :aria-label="`افزایش تعداد ${item.name}`"
                  >
                    +
                  </button>
                  <span class="min-w-5 text-center text-xs font-black text-[#49372b]">{{
                    formatPrice(item.quantity)
                  }}</span>
                  <button
                    type="button"
                    @click="decreaseQuantity(item.id)"
                    class="flex h-7 w-7 items-center justify-center rounded-md bg-white text-base font-bold text-[#76533c] shadow-sm"
                    :aria-label="`کاهش تعداد ${item.name}`"
                  >
                    −
                  </button>
                </div>
                <span class="text-xs font-black text-[#49372b]"
                  >{{ formatPrice(item.price * item.quantity) }} تومان</span
                >
              </div>
            </div>
            <button
              type="button"
              @click="removeFromCart(item.id)"
              aria-label="حذف محصول از سبد سفارش"
              title="حذف محصول"
              class="flex h-9 w-9 shrink-0 items-center justify-center rounded-xl border border-[#eadbd0] bg-[#fffaf5] text-[#a56b5b] transition-all duration-200 hover:border-red-200 hover:bg-red-50 hover:text-red-600 active:scale-90"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.8"
                stroke-linecap="round"
                stroke-linejoin="round"
                class="h-5 w-5"
              >
                <path d="M3 6h18" />
                <path d="M8 6V4h8v2" />
                <path d="m19 6-1 14H6L5 6" />
                <path d="M10 11v5" />
                <path d="M14 11v5" />
              </svg>
            </button>
          </article>
        </div>
        <div v-else class="flex flex-1 flex-col items-center justify-center px-6 text-center">
          <div
            class="mb-4 flex h-16 w-16 items-center justify-center rounded-2xl bg-[#f1e9df] text-3xl"
          >
            🛒
          </div>
          <h4 class="text-base font-black text-[#49372b]">سبد سفارش خالی است</h4>
          <p class="mt-2 text-xs leading-6 text-[#a28d78]">
            از منو محصولات مورد علاقه‌ات را انتخاب کن.
          </p>
          <button
            type="button"
            @click="isCartOpen = false"
            class="mt-5 rounded-xl bg-[#76533c] px-5 py-3 text-xs font-bold text-white"
          >
            بازگشت به منو
          </button>
        </div>
        <div v-if="cart.length" class="border-t border-[#eee5db] bg-[#faf6f0] p-5">
          <div class="mb-4 flex items-center justify-between">
            <span class="text-sm font-bold text-[#8f7965]">مبلغ کل سفارش</span
            ><span class="text-lg font-black text-[#76533c]"
              >{{ formatPrice(cartTotal) }} تومان</span
            >
          </div>
          <div class="flex gap-2">
            <button
              type="button"
              @click="clearCart"
              class="rounded-xl border border-[#e4d6c7] px-4 py-3 text-xs font-bold text-[#8f7258] hover:bg-white"
            >
              پاک کردن
            </button>
            <button
              type="button"
              @click="isCartOpen = false"
              class="flex-1 rounded-xl bg-[#76533c] px-4 py-3 text-xs font-bold text-white hover:bg-[#60422f]"
            >
              ادامه انتخاب
            </button>
          </div>
          <p class="mt-3 text-center text-[10px] leading-5 text-[#a28d78]">
            سفارش فعلاً فقط در همین مرورگر ذخیره می‌شود و هنوز برای کافه ارسال نمی‌شود.
          </p>
        </div>
      </aside>
    </div>

    <!-- About -->
    <section id="about" class="px-4 py-16 sm:px-8 sm:py-20 lg:px-14 lg:py-24">
      <div class="mx-auto grid max-w-[1400px] items-center gap-10 lg:grid-cols-2 lg:gap-16">
        <div class="relative">
          <img
            src="https://images.unsplash.com/photo-1445116572660-236099ec97a0?auto=format&fit=crop&w=1200&q=85"
            alt="فضای گرم و دلنشین کافه"
            loading="lazy"
            class="h-[330px] w-full rounded-[28px] object-cover sm:h-[450px]"
          />
          <div
            class="absolute -bottom-5 left-4 rounded-2xl bg-[#294431] px-6 py-5 text-white shadow-xl sm:left-8 sm:px-8"
          >
            <p class="text-2xl font-black">کافه چی</p>
            <p class="mt-2 text-xs text-white/70">برای لحظه‌های دوست‌داشتنی</p>
          </div>
        </div>

        <div class="pt-4 lg:pt-0">
          <span class="text-xs font-bold tracking-widest text-[#A77943]">OUR STORY</span>
          <h2 class="mt-4 text-3xl leading-relaxed font-black sm:text-4xl">
            ما به قهوه فقط
            <br />
            <span class="text-[#A77943]">به چشم یه نوشیدنی</span>
            نگاه نمی‌کنیم.
          </h2>
          <p class="mt-6 text-sm leading-9 text-[#74776A]">
            برای ما کافه جاییه که روزهای شلوغ کمی آروم‌تر می‌شن؛ جایی برای دیدن دوست‌ها، شروع یک
            ایده تازه یا حتی چند دقیقه خلوت با خودت. در کافه چی تلاش می‌کنیم هر فنجون، بخشی از یک
            تجربه دوست‌داشتنی باشه.
          </p>
          <p class="mt-4 text-sm leading-9 text-[#74776A]">
            از انتخاب دانه‌های قهوه تا آماده کردن سفارش، به کیفیت و جزئیات اهمیت می‌دیم؛ چون فکر
            می‌کنیم حال خوب از همین چیزهای کوچیک شروع می‌شه.
          </p>
          <a
            href="#contact"
            class="mt-7 inline-flex items-center gap-3 rounded-xl bg-[#A77943] px-7 py-4 text-sm font-bold text-white transition"
          >
            بیشتر با ما آشنا شو
            <span aria-hidden="true">←</span>
          </a>
        </div>
      </div>
    </section>

    <!-- Gallery -->
    <section id="gallery" class="bg-[#F0EEE4] px-4 py-16 sm:px-8 sm:py-20 lg:px-14 lg:py-24">
      <div class="mx-auto max-w-[1400px]">
        <div class="text-center">
          <span class="text-xs font-bold tracking-widest text-[#A77943]">A LOOK INSIDE</span>
          <h2 class="mt-3 text-3xl font-black sm:text-4xl">چند قاب از حال خوب ما</h2>
          <p class="mt-4 text-sm leading-7 text-[#77796D]">
            عطر قهوه، میزهای دنج و لحظه‌هایی که ارزش ثبت کردن دارن.
          </p>
        </div>

        <div class="mt-10 grid grid-cols-2 gap-3 sm:grid-cols-3 sm:gap-5 lg:grid-cols-5">
          <div
            v-for="(image, index) in galleryImages"
            :key="image"
            class="group overflow-hidden rounded-2xl bg-[#E2DDCF]"
            :class="index === 1 || index === 3 ? 'sm:translate-y-6' : ''"
          >
            <img
              :src="`https://images.unsplash.com/${image}?auto=format&fit=crop&w=600&q=80`"
              :alt="`تصویر شماره ${index + 1} از کافه چی`"
              loading="lazy"
              class="h-48 w-full object-cover transition duration-500 group-hover:scale-110 sm:h-64 lg:h-72"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" dir="rtl" class="bg-[#FAF7ED] px-4 py-8 sm:px-8 lg:px-10">
      <div class="mx-auto max-w-[1400px]">
        <!-- Section title -->
        <div class="mb-5 flex items-center justify-center gap-4">
          <span class="h-px w-12 bg-[#8B9A83]"></span>

          <h2 class="whitespace-nowrap text-lg font-black text-[#174536]">تماس با ما</h2>

          <span class="h-px w-12 bg-[#8B9A83]"></span>
        </div>

        <!-- Contact cards -->
        <div class="grid grid-cols-1 gap-3 sm:grid-cols-2 lg:grid-cols-4">
          <!-- Phone -->
          <a
            href="tel:09303236974"
            class="flex min-h-[82px] items-center gap-3 rounded-xl border border-[#E4DDCB] bg-[#FBF8EF] px-4 py-3 transition-colors hover:border-[#174536]"
          >
            <span
              class="flex h-12 w-12 shrink-0 items-center justify-center rounded-full bg-[#104C3D] text-white"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 24 24"
                fill="currentColor"
                class="h-6 w-6"
                aria-hidden="true"
              >
                <path
                  d="M6.62 10.79a15.05 15.05 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24c1.12.37 2.33.56 3.58.56a1 1 0 011 1V20a1 1 0 01-1 1C10.61 21 3 13.39 3 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.25.19 2.46.56 3.58a1 1 0 01-.25 1.01l-2.19 2.2z"
                />
              </svg>
            </span>

            <span class="min-w-0">
              <span class="block text-xs font-bold text-[#264536]"> تلفن </span>
              <span
                dir="ltr"
                class="mt-1 block whitespace-nowrap text-sm font-black text-[#183D2F] sm:text-base"
              >
                0930 32 36 974
              </span>
            </span>
          </a>

          <!-- Instagram -->
          <a
            href="https://instagram.com/Cafechii__"
            target="_blank"
            rel="noopener noreferrer"
            class="flex min-h-[82px] items-center gap-3 rounded-xl border border-[#E4DDCB] bg-[#FBF8EF] px-4 py-3 transition-colors hover:border-[#174536]"
          >
            <span
              class="flex h-12 w-12 shrink-0 items-center justify-center rounded-full bg-[#104C3D] text-white"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.8"
                class="h-6 w-6"
                aria-hidden="true"
              >
                <rect x="3" y="3" width="18" height="18" rx="5" />
                <circle cx="12" cy="12" r="4" />
                <circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none" />
              </svg>
            </span>

            <span class="min-w-0">
              <span class="block text-xs font-bold text-[#264536]"> اینستاگرام </span>
              <span dir="ltr" class="mt-1 block text-sm font-black text-[#183D2F] sm:text-base">
                @Cafechii__
              </span>
            </span>
          </a>

          <!-- Address -->
          <a
            href="https://neshan.org/maps/places/2f1a8f2af8e44e94923646c23bcc4c5e#c35.713-51.362-20z-0p"
            target="_blank"
            rel="noopener noreferrer"
            class="flex min-h-[82px] items-center gap-3 rounded-xl border border-[#E4DDCB] bg-[#FBF8EF] px-4 py-3 transition-colors hover:border-[#174536]"
          >
            <span
              class="flex h-12 w-12 shrink-0 items-center justify-center rounded-full bg-[#104C3D] text-white"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 24 24"
                fill="currentColor"
                class="h-6 w-6"
                aria-hidden="true"
              >
                <path
                  fill-rule="evenodd"
                  d="M12 2a7 7 0 00-7 7c0 5.25 7 13 7 13s7-7.75 7-13a7 7 0 00-7-7zm0 10a3 3 0 110-6 3 3 0 010 6z"
                  clip-rule="evenodd"
                />
              </svg>
            </span>

            <span class="min-w-0">
              <span class="block text-xs font-bold text-[#264536]"> آدرس کافه </span>
              <span class="mt-1 block text-xs leading-5 text-[#62685A] sm:text-sm">
                روی نقشه ببینید
              </span>
            </span>
          </a>

          <!-- Working hours -->
          <div
            class="flex min-h-[82px] items-center gap-3 rounded-xl border border-[#E4DDCB] bg-[#FBF8EF] px-4 py-3"
          >
            <span
              class="flex h-12 w-12 shrink-0 items-center justify-center rounded-full bg-[#104C3D] text-white"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.7"
                class="h-6 w-6"
                aria-hidden="true"
              >
                <circle cx="12" cy="12" r="9" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 7v5l3 2" />
              </svg>
            </span>

            <span class="min-w-0">
              <span class="block text-xs font-bold text-[#264536]"> ساعات کاری </span>
              <span class="mt-1 block text-sm font-black text-[#183D2F]"> همه روزه </span>
              <span class="mt-1 block text-xs text-[#62685A]"> منتظر شما هستیم </span>
            </span>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer dir="rtl" class="px-3 pb-4 pt-6 sm:px-6 lg:px-10">
      <div
        class="relative mx-auto max-w-[1600px] overflow-hidden rounded-[24px] border border-[#496858] bg-[#0D3328] text-[#F8F2DF] shadow-[0_16px_45px_rgba(24,49,35,0.12)]"
      >
        <div
          aria-hidden="true"
          class="pointer-events-none absolute -left-10 -top-10 h-48 w-48 rounded-full bg-[#C4A76A]/[0.06] blur-3xl"
        ></div>

        <div
          class="relative grid gap-8 px-6 py-8 sm:px-9 sm:py-10 lg:grid-cols-[1fr_1.6fr_1fr] lg:items-center lg:gap-8 lg:px-12"
        >
          <a href="#home" class="group flex flex-col items-start">
            <div class="flex items-center gap-4">
              <span
                class="flex h-[76px] w-[76px] shrink-0 items-center justify-center rounded-full border border-[#A7B49A]/40 bg-[#F4EEDB]/[0.06] text-[#F4EEDB] transition duration-300 group-hover:border-[#D6BC83]"
              >
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  viewBox="0 0 64 64"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2.5"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  class="h-12 w-12"
                  aria-hidden="true"
                >
                  <path d="M17 27h29v14a12 12 0 0 1-12 12h-5a12 12 0 0 1-12-12V27Z" />
                  <path d="M46 31h4a7 7 0 0 1 0 14h-7" />
                  <path d="M24 20c-4-5 5-6 1-12M33 20c-4-5 5-6 1-12M42 22c-3-4 3-5 1-9" />
                  <path d="M13 57h39" />
                  <path d="M25 35c3 4 8 4 12 0" />
                </svg>
              </span>

              <span>
                <span class="block text-4xl font-black tracking-tight sm:text-5xl"> کافه چی </span>
                <span
                  dir="ltr"
                  class="mt-2 block text-xs font-medium tracking-[0.65em] text-[#D8BD80]"
                >
                  CAFE CHI
                </span>
              </span>
            </div>

            <p class="mt-5 text-sm leading-8 text-[#F1EBDC]/85 sm:text-base">
              جایی برای لحظه‌های خوب،
              <br />
              با طعم قهوه و آرامش...
            </p>
          </a>

          <nav
            aria-label="ناوبری فوتر"
            class="flex flex-wrap items-center justify-start gap-x-6 gap-y-5 border-y border-[#B7C0A9]/20 py-6 text-sm sm:gap-x-8 lg:justify-center lg:border-x lg:border-y-0 lg:px-6 lg:py-10"
          >
            <a
              v-for="item in navItems"
              :key="item.href"
              :href="item.href"
              class="group relative whitespace-nowrap text-[#F1EBDC]/80 transition-colors duration-200 hover:text-[#E5CD91]"
            >
              {{
                item.label === 'خانه'
                  ? 'خانه'
                  : item.label === 'منوی کافه'
                    ? 'منوی کافه'
                    : item.label === 'درباره ما'
                      ? 'درباره ما'
                      : item.label === 'گالری'
                        ? 'گالری'
                        : 'تماس با ما'
              }}
              <span
                class="absolute -bottom-3 right-0 h-0.5 w-0 bg-[#D9BE81] transition-all duration-300 group-hover:w-full"
              ></span>
            </a>
          </nav>

          <div class="flex flex-col items-start lg:items-center">
            <h3 class="text-base font-bold">ما را دنبال کنید</h3>

            <div class="mt-5 flex items-center gap-3">
              <a
                href="https://instagram.com/Cafechii__"
                target="_blank"
                rel="noopener noreferrer"
                aria-label="اینستاگرام کافه چی"
                class="flex h-12 w-12 items-center justify-center rounded-full border border-white/10 bg-white/[0.07] transition duration-300 hover:-translate-y-1 hover:bg-[#D6BC83] hover:text-[#15372B]"
              >
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.8"
                  class="h-6 w-6"
                  aria-hidden="true"
                >
                  <rect x="3" y="3" width="18" height="18" rx="5" />
                  <circle cx="12" cy="12" r="4" />
                  <circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none" />
                </svg>
              </a>

              <a
                href="https://t.me/"
                target="_blank"
                rel="noopener noreferrer"
                aria-label="تلگرام"
                class="flex h-12 w-12 items-center justify-center rounded-full border border-white/10 bg-white/[0.07] transition duration-300 hover:-translate-y-1 hover:bg-[#D6BC83] hover:text-[#15372B]"
              >
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  viewBox="0 0 24 24"
                  fill="currentColor"
                  class="h-6 w-6"
                  aria-hidden="true"
                >
                  <path
                    d="M21.8 3.2a1 1 0 0 0-1.04-.15L2.4 10.3a1.5 1.5 0 0 0 .13 2.82l4.6 1.56 1.72 5.14a1.5 1.5 0 0 0 2.66.36l2.6-3.43 4.3 3.16a1.5 1.5 0 0 0 2.36-.91l2.1-14.5a1.5 1.5 0 0 0-1.07-1.3ZM9 14.25l8.94-7.12-6.98 8.66-.35 2.56L9 14.25Z"
                  />
                </svg>
              </a>

              <a
                href="#contact"
                aria-label="راه‌های ارتباط با کافه"
                class="flex h-12 w-12 items-center justify-center rounded-full border border-white/10 bg-white/[0.07] transition duration-300 hover:-translate-y-1 hover:bg-[#D6BC83] hover:text-[#15372B]"
              >
                <svg
                  xmlns="http://www.w3.org/2000/svg"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.8"
                  class="h-6 w-6"
                  aria-hidden="true"
                >
                  <rect x="3" y="3" width="18" height="18" rx="4" />
                  <circle cx="8" cy="8" r="2" />
                  <circle cx="16" cy="8" r="2" />
                  <path d="M5 17c0-3 2-5 4-5s4 2 4 5M13 17c0-3 2-5 4-5" />
                </svg>
              </a>
            </div>

            <p class="mt-5 text-sm italic text-[#D9BE81]">کافه چی، همیشه با شما ♡</p>
            <span class="mt-2 h-px w-24 rotate-[-5deg] bg-[#D9BE81]"></span>
          </div>
        </div>

        <div class="mx-6 h-px bg-[#B7C0A9]/25 sm:mx-9 lg:mx-12"></div>

        <div class="grid gap-3 px-6 py-6 sm:grid-cols-2 sm:px-9 lg:grid-cols-4 lg:px-12">
          <a
            href="tel:09303236974"
            class="group flex min-h-[100px] items-center gap-4 rounded-xl border border-[#A8B6A3]/40 bg-white/[0.025] px-4 py-4 transition duration-300 hover:border-[#D9BE81]/70 hover:bg-white/[0.05]"
          >
            <span
              class="flex h-14 w-14 shrink-0 items-center justify-center rounded-full bg-[#F4EEDB] text-[#173C2E] transition group-hover:bg-[#D9BE81]"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 24 24"
                fill="currentColor"
                class="h-7 w-7"
                aria-hidden="true"
              >
                <path
                  d="M6.62 10.79a15.05 15.05 0 0 0 6.59 6.59l2.2-2.2a1 1 0 0 1 1.01-.24c1.12.37 2.33.56 3.58.56a1 1 0 0 1 1 1V20a1 1 0 0 1-1 1C10.61 21 3 13.39 3 4a1 1 0 0 1 1-1h3.5a1 1 0 0 1 1 1c0 1.25.19 2.46.56 3.58a1 1 0 0 1-.25 1.01l-2.19 2.2z"
                />
              </svg>
            </span>
            <span class="min-w-0">
              <span class="block text-sm text-[#D5DDCF]/80">تلفن</span>
              <span dir="ltr" class="mt-2 block whitespace-nowrap text-lg font-bold text-[#FFF8E8]">
                0930 32 36 974
              </span>
            </span>
          </a>

          <a
            href="https://instagram.com/Cafechii__"
            target="_blank"
            rel="noopener noreferrer"
            class="group flex min-h-[100px] items-center gap-4 rounded-xl border border-[#A8B6A3]/40 bg-white/[0.025] px-4 py-4 transition duration-300 hover:border-[#D9BE81]/70 hover:bg-white/[0.05]"
          >
            <span
              class="flex h-14 w-14 shrink-0 items-center justify-center rounded-full bg-[#F4EEDB] text-[#173C2E] transition group-hover:bg-[#D9BE81]"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.8"
                class="h-7 w-7"
                aria-hidden="true"
              >
                <rect x="3" y="3" width="18" height="18" rx="5" />
                <circle cx="12" cy="12" r="4" />
                <circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none" />
              </svg>
            </span>
            <span class="min-w-0">
              <span class="block text-sm text-[#D5DDCF]/80">اینستاگرام</span>
              <span dir="ltr" class="mt-2 block whitespace-nowrap text-lg font-bold text-[#FFF8E8]">
                @Cafechii__
              </span>
            </span>
          </a>

          <a
            href="https://neshan.org/maps/places/2f1a8f2af8e44e94923646c23bcc4c5e#c35.713-51.362-20z-0p"
            target="_blank"
            rel="noopener noreferrer"
            class="group flex min-h-[100px] items-center gap-4 rounded-xl border border-[#A8B6A3]/40 bg-white/[0.025] px-4 py-4 transition duration-300 hover:border-[#D9BE81]/70 hover:bg-white/[0.05]"
          >
            <span
              class="flex h-14 w-14 shrink-0 items-center justify-center rounded-full bg-[#F4EEDB] text-[#173C2E] transition group-hover:bg-[#D9BE81]"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 24 24"
                fill="currentColor"
                class="h-7 w-7"
                aria-hidden="true"
              >
                <path
                  fill-rule="evenodd"
                  d="M12 2a7 7 0 0 0-7 7c0 5.25 7 13 7 13s7-7.75 7-13a7 7 0 0 0-7-7Zm0 10a3 3 0 1 1 0-6 3 3 0 0 1 0 6Z"
                  clip-rule="evenodd"
                />
              </svg>
            </span>
            <span class="min-w-0">
              <span class="block text-sm text-[#D5DDCF]/80">آدرس کافه</span>
              <span class="mt-2 flex items-center gap-2 text-base font-bold text-[#FFF8E8]">
                روی نقشه ببینید
                <span aria-hidden="true">←</span>
              </span>
            </span>
          </a>

          <div
            class="flex min-h-[100px] items-center gap-4 rounded-xl border border-[#A8B6A3]/40 bg-white/[0.025] px-4 py-4"
          >
            <span
              class="flex h-14 w-14 shrink-0 items-center justify-center rounded-full bg-[#F4EEDB] text-[#173C2E]"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.8"
                class="h-7 w-7"
                aria-hidden="true"
              >
                <circle cx="12" cy="12" r="9" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 7v5l3 2" />
              </svg>
            </span>
            <span class="min-w-0">
              <span class="block text-sm text-[#D5DDCF]/80">ساعات کاری</span>
              <span class="mt-2 block text-lg font-bold text-[#FFF8E8]">همه روزه</span>
              <span class="mt-1 block text-sm text-[#D5DDCF]/70">منتظر شما هستیم</span>
            </span>
          </div>
        </div>

        <div class="border-t border-[#B7C0A9]/25 px-6 py-5 sm:px-9 lg:px-12">
          <div
            class="flex flex-col justify-between gap-4 text-xs sm:flex-row sm:items-center sm:gap-6 sm:text-sm"
          >
            <div class="flex items-center gap-3 text-[#D9BE81]">
              <svg
                xmlns="http://www.w3.org/2000/svg"
                viewBox="0 0 32 32"
                fill="none"
                stroke="currentColor"
                stroke-width="1.5"
                class="h-7 w-7 shrink-0"
                aria-hidden="true"
              >
                <path d="M5 25C6 13 14 5 27 4c-1 13-8 21-20 22" />
                <path d="M4 28 21 11M11 22c4 0 7 1 9 4" />
              </svg>
              <span class="h-px w-12 bg-[#D9BE81]/70"></span>
              <span class="text-[#F1EBDC]/75">
                ساخته شده وب‌سایت توسط
                <span class="font-bold text-[#FFF5DA]">تیم وندو</span>
              </span>
            </div>

            <p class="text-[#F1EBDC]/75">© 2026 کافه چی. تمامی حقوق محفوظ است.</p>
          </div>
        </div>
      </div>
    </footer>
  </main>
</template>

<style scoped>
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
.scrollbar-hide::-webkit-scrollbar {
  display: none;
}
</style>
