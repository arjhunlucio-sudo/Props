<script>
import Modal from './Modal.vue';
import addProductmodal from './addProductmodal.vue'
export default {
    props: {
        addingProduct: {
            type: Boolean
        },
        searchBar: {
            type: String
        },
    },
    components: {
        Modal,
        addProductmodal
    },
    data() {
        return {
            showModal: false,
            items: [
                {
                    id: 1,
                    image: 'https://th.bing.com/th/id/OIP.ELKpdtHi4l-BPp829dASoAHaLH?w=115&h=180&c=7&r=0&o=7&dpr=1.3&pid=1.7&rm=3',
                    name: 'Sony',
                },
                {
                    id: 2,
                    image: 'https://cdn.mos.cms.futurecdn.net/qtFErSeY9zgKCUgh9nvj77-1024-80.jpg',
                    name: 'Nokia',
                },
                {
                    id: 3,
                    image: 'https://th.bing.com/th/id/OIP.tM8udqxxOO8roL4vKIyufwHaHa?w=199&h=199&c=7&r=0&o=7&dpr=1.3&pid=1.7&rm=3',
                    name: 'Matorola',
                },
                {
                    id: 4,
                    image: 'https://th.bing.com/th/id/OIP.qoGKxse28XKHyq3C8cMz7gHaHa?w=240&h=180&c=7&r=0&o=7&dpr=1.3&pid=1.7&rm=3',
                    name: 'Apple',
                },
                {
                    id: 5,
                    image: 'https://asia-exstatic-vivofs.vivo.com/PSee2l50xoirPK7y/1724299274550/c3ec6883e368956ed04f64504e860273.png',
                    name: 'Vivo',
                },
                {
                    id: 6,
                    image: 'https://th.bing.com/th/id/OIP.iXg_yZUpcO-Cmc2bWZNIIQHaHa?w=192&h=191&c=7&r=0&o=7&dpr=1.3&pid=1.7&rm=3',
                    name: 'Realme',
                },
                {
                    id: 7,
                    image: 'https://th.bing.com/th?q=Samsung+Phones+S24+Ultra&w=120&h=120&c=1&rs=1&qlt=70&r=0&o=7&cb=1&dpr=1.3&pid=InlineBlock&rm=3&mkt=en-PH&cc=PH&setlang=en&adlt=moderate&t=1&mw=247',
                    name: 'Samsung',
                },
                {
                    id: 8,
                    image: 'https://th.bing.com/th/id/OIP.umMa7afVot9vaPOaxEgT5wAAAA?w=257&h=180&c=7&r=0&o=7&dpr=1.3&pid=1.7&rm=3',
                    name: 'Dell',
                },
                {
                    id: 9,
                    image: 'https://th.bing.com/th/id/OIP.2wGBbYzAIsoFm-wklrijIwAAAA?w=203&h=279&c=7&r=0&o=7&dpr=1.3&pid=1.7&rm=3',
                    name: 'Oppo',
                },
                {
                    id: 10,
                    image: 'https://th.bing.com/th/id/OIP.DPvAWPvU-dnimp86pJzJKQHaHa?w=168&h=180&c=7&r=0&o=7&dpr=1.3&pid=1.7&rm=3',
                    name: 'Xiaomi',
                },
                {
                    id: 11,
                    image: 'https://th.bing.com/th/id/OIP.5qGRDcIBbzeZ1QAmq8oHPwHaHa?w=193&h=193&c=7&r=0&o=7&dpr=1.3&pid=1.7&rm=3',
                    name: 'Redmi',
                },
                {
                    id: 12,
                    image: 'https://www.notebookcheck.net/fileadmin/Notebooks/News/_nc4/Xiaomi_Poco_M7_5G.jpg',
                    name: 'Poco',
                },
                {
                    id: 13,
                    image: 'https://tse1.mm.bing.net/th/id/OIP.Um57FA9z9XXg0rJ3ExJ1HgHaHa?r=0&pid=ImgDet&w=182&h=182&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Huawei',
                },
                {
                    id: 14,
                    image: 'https://th.bing.com/th/id/OIP.GOHM0ixLlI-pjPumQKKwogHaHa?w=159&h=180&c=7&r=0&o=7&dpr=1.3&pid=1.7&rm=3',
                    name: 'Motorola',
                },
            ],
            products: [
                {
                    id: 1,
                    image: 'https://www.apple.com/v/iphone/home/cj/images/overview/select/iphone_17pro__t1j902iw6kya_large_2x.jpg',
                    name: 'iPhone 17 Pro',
                    price: '$5,000'
                },
                {
                    id: 2,
                    image: 'https://www.apple.com/v/iphone/home/cj/images/overview/select/iphone_air__b5qmgl05ojyq_large_2x.jpg',
                    name: 'iPhone Air',
                    price: '$600'
                },
                {
                    id: 3,
                    image: 'https://www.apple.com/ph/iphone/home/images/overview/select/iphone_17__fb1277oq3eaa_large_2x.jpg',
                    name: 'iphone 17',
                    price: '$700'
                },
                {
                    id: 4,
                    image: 'https://www.apple.com/ph/iphone/home/images/overview/select/iphone_17e__cq5ygzct314y_large_2x.jpg',
                    name: 'Iphone 17e',
                    price: '$800'
                },
                {
                    id: 5,
                    image: 'https://www.apple.com/ph/iphone/home/images/overview/select/iphone_16__b6tkv86m2gc2_large_2x.jpg',
                    name: 'iphone 16',
                    price: '$1,200'
                },
                {
                    id: 6,
                    image: 'https://image01.realme.net/general/20250519/174763599538355c57e65656a4f99939db35a2a7caf04.png.webp',
                    name: 'Realme GT7',
                    price: '$300'
                },
                {
                    id: 7,
                    image: 'https://image01.realme.net/general/20240614/1718352238234f433cf42b1964c1683e1b86967985135.png.webp',
                    name: 'Realme GT6',
                    price: '$200'
                },
                {
                    id: 8,
                    image: 'https://image01.realme.net/general/20251111/1762855659571a8ee58ae96614b33bd263b8387f28448.webp',
                    name: 'Realme C85',
                    price: '$120'
                },
                {
                    id: 9,
                    image: 'https://tse1.mm.bing.net/th/id/OIP.dN6aqMkl5yIo3trYBW-0sQHaHa?r=0&pid=ImgDet&w=179&h=179&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Nokia',
                    price: '$200'
                },
                {
                    id: 10,
                    image: 'https://www.cnet.com/a/img/resize/18666dd18f93b0ac2af4f17af009803958427369/hub/2013/07/12/9b6b27ae-6788-11e3-846b-14feb5ca9861/sc009.jpg?auto=webp&width=1200',
                    name: 'Nokia',
                    price: '$900'
                },
                {
                    id: 11,
                    image: 'https://consumer.huawei.com/dam/content/dam/huawei-cbg-site/common/mkt/plp-x/phones-v5/product-shelf-and-pop-up/view-all/all-pura80-ultra.jpg',
                    name: 'HUAWEI Pura 80 Ultra',
                    price: '$800'
                },
                {
                    id: 12,
                    image: 'https://consumer.huawei.com/dam/content/dam/huawei-cbg-site/common/mkt/plp-x/phones-v5/0507-2026-huawei-innovative-product-launch/product-shelf-and-pop-up/view-all/all-nova15-max.jpg',
                    name: 'HUAWEI nova 15 Max',
                    price: '$600'
                },
                {
                    id: 13,
                    image: 'https://consumer.huawei.com/dam/content/dam/huawei-cbg-site/common/mkt/plp-x/phones-v5/0919-2025-huawei-innovative-product-launch/product-shelf-and-pop-up/view-all/all-huawei-nova14-pro.png',
                    name: 'HUAWEI nova Max',
                    price: '$700'
                },
                {
                    id: 14,
                    image: 'https://consumer.huawei.com/dam/content/dam/huawei-cbg-site/common/mkt/plp-x/phones/winter-2024-new-product-launch/phones-new/images/all-phones/all-huawei-nova13-pro.png',
                    name: 'HUAWEI nova Pro Max',
                    price: '$400'
                },
                {
                    id: 15,
                    image: 'https://consumer.huawei.com/dam/content/dam/huawei-cbg-site/common/mkt/plp-x/phones-v5/product-shelf-and-pop-up/view-all/all-nova-y73.jpg',
                    name: 'HUAWEI nova Y73',
                    price: '$700'
                },
                {
                    id: 16,
                    image: 'https://i02.appmifile.com/957_item_ph/14/04/2026/c57c1a026f14a131db4edc3da63b8e36.png?thumb=1&w=1000&f=webp&q=85',
                    name: 'Xiomi 14',
                    price: '$900'
                },
                {
                    id: 17,
                    image: 'https://s.alicdn.com/@sc04/kf/Hd76de0288b5f44719aff2c18d4abfb8dC.jpg',
                    name: 'Xiomi 15',
                    price: '$500'
                },
                {
                    id: 18,
                    image: 'https://mobera.in/cdn/shop/files/Xiaomi_17_Pro_Max.jpg?v=1758863546&width=1206',
                    name: 'Xiomi 16',
                    price: '$700'
                },
                {
                    id: 19,
                    image: 'https://i02.appmifile.com/147_item_ph/14/04/2026/d8a38ab7a4d93ef31c0cf1c1cdfc5fb5.png?thumb=1&w=400&f=webp&q=85',
                    name: 'Xiomi 17T',
                    price: '$600'
                },
                {
                    id: 20,
                    image: 'https://i02.appmifile.com/694_item_ph/15/04/2026/60e33fe864a327327a23f53ddcb48a1d.png?thumb=1&w=1000&f=webp&q=85',
                    name: 'Xiomi 18',
                    price: '$400'
                },
                {
                    id: 21,
                    image: 'https://www.oppo.com/content/dam/oppo/common/mkt/v2-2/a6-series/b4/nvigation/a6s/440-440-white.png',
                    name: 'Oppo A6s 5G',
                    price: '$800'
                },
                {
                    id: 22,
                    image: 'https://www.oppo.com/content/dam/oppo_com/common/mkt/v2-2/find-n6-en/navigation/440-440-orange.png',
                    name: 'Oppo Find N6',
                    price: '$900'
                },
                {
                    id: 23,
                    image: 'https://www.oppo.com/content/dam/oppo/common/mkt/v2-2/a6-series/b4/nvigation/a6/440-440-pink.png',
                    name: 'Oppo A6',
                    price: '$400'
                },
                {
                    id: 24,
                    image: 'https://www.oppo.com/content/dam/oppo_com/common/mkt/v2-2/find-x9-ultra-x9s-en/find-x9-ultra/navigation/440-440-brown.png',
                    name: 'Oppo find X9s Ultra',
                    price: '$600'
                },
                {
                    id: 25,
                    image: 'https://www.oppo.com/content/dam/oppo_com/common/mkt/v2-2/find-x9-ultra-x9s-en/find-x9s/navigation/440-440-orange.png',
                    name: 'Oppo find X9s',
                    price: '$300'
                },
                {
                    id: 26,
                    image: 'https://images.samsung.com/is/image/samsung/p6pim/ph/s2602/gallery/ph-galaxy-s26-s942-578636-sm-s942bzdqphl-thumb-550888813?$Q90_330_330_F_PNG$',
                    name: 'Galaxy Ultra',
                    price: '$500'
                },
                {
                    id: 27,
                    image: 'https://images.samsung.com/is/image/samsung/p6pim/ph/sm-a576bdbsphl/gallery/ph-galaxy-a57-5g-sm-a576-sm-a576bdbsphl-thumb-551744681?$Q90_330_330_F_PNG$',
                    name: 'Galaxy A57',
                    price: '$800'
                },
                {
                    id: 28,
                    image: 'https://images.samsung.com/is/image/samsung/p6pim/ph/s2602/gallery/ph-galaxy-s26-ultra-s948-sm-s948bzvcphl-thumb-550801714?$Q90_330_330_F_PNG$',
                    name: 'Galaxy S27',
                    price: '$400'
                },
                {
                    id: 29,
                    image: 'https://images.samsung.com/is/image/samsung/p6pim/ph/sm-a376bzwtphl/gallery/ph-galaxy-a37-5g-sm-a376-sm-a376bzwtphl-thumb-551717156?$Q90_330_330_F_PNG$',
                    name: 'Galaxy A37 5G',
                    price: '$300'
                },
                {
                    id: 30,
                    image: 'https://images.samsung.com/is/image/samsung/p6pim/ph/sm-s731bdbhphl/gallery/ph-galaxy-s25-fe-sm-s731-sm-s731bdbhphl-thumb-548874752?$Q90_330_330_F_PNG$',
                    name: 'Galaxy A25',
                    price: '$600'
                },
                {
                    id: 31,
                    image: 'https://m.media-amazon.com/images/I/71oXhyGDd+L.jpg',
                    name: 'Galaxy A25',
                    price: '$200'
                },
                {
                    id: 32,
                    image: 'https://tse1.mm.bing.net/th/id/OIP.i3NEz7MRiufKld6Lk5yxJwHaHa?r=0&pid=ImgDet&w=182&h=182&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Galaxy A25',
                    price: '$300'
                },
                {
                    id: 33,
                    image: 'https://tse3.mm.bing.net/th/id/OIP.xoa2ROGE0_Ppo4QuhrlbhAHaHa?r=0&pid=ImgDet&w=179&h=179&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Galaxy A25',
                    price: '$700'
                },
                {
                    id: 34,
                    image: 'https://tse2.mm.bing.net/th/id/OIP.locsK-OzIvcihnsGGVf3ggHaHa?r=0&pid=ImgDet&w=179&h=179&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Galaxy A25',
                    price: '$500'
                },
                {
                    id: 35,
                    image: 'https://helios-i.mashable.com/imagery/articles/00C9BesLj4oPUojT75KxFna/images-1.fill.size_2000x2000.v1611725225.jpg',
                    name: 'Galaxy A25',
                    price: '$1,000'
                },
            ],
            currentIndex: 0,
        }
    },
    computed: {
        filteredProducts() {
            if (!this.searchBar.trim()) {
                return this.products
            }
            const query = this.searchBar.toLocaleLowerCase().trim();
            return this.products.filter(product =>
                product.name.toLocaleLowerCase().includes(query)
            )
        }
    },
    methods: {
        addToCart(index) {
            this.currentIndex = index;
            this.showModal = true;
        },
        closeAddModal() {
            this.showModal = false
        },
        close() {
            this.$emit('closeModal')
        },
        add(newProduct) {
            this.products.push({ ...newProduct })
        },
        addcart(product) {
            this.$emit('addToCart', { ...product })
            this.showModal = false;
        }
    }
}
</script>
<template>
    <div class="w-full h-auto p-4">
        <div class=" w-full h-100 flex mt-1 p-2 px-15 mt-40">
            <div class="flex justify-between gap-3">
                <div class="flex-cols">
                    <img class="w-110 mt-3 rounded-md h-20"
                        src="https://tse1.mm.bing.net/th/id/OIP.AqjEF1TOzkrF4On_LV0qmwHaEK?r=0&pid=ImgDet&w=182&h=102&c=7&dpr=1.3&o=7&rm=3"
                        alt="">
                    <h1 class="absolute top-57 bg-black h-10  text-white font-black px-2 text-2xl">New Arrivals</h1>
                    <img class="w-110 mt-3 rounded-md h-20"
                        src="https://th.bing.com/th/id/OIP.uB47EW1iiS0rsNzIJTnOOgHaE8?w=324&h=180&c=7&r=0&o=7&dpr=1.3&pid=1.7&rm=3"
                        alt="">
                    <h1 class="absolute top-80 bg-black h-10  text-white font-black px-2 text-2xl">Clearane Sale</h1>
                    <img class="w-110 mt-3 rounded-md h-20"
                        src="https://www.androidauthority.com/wp-content/uploads/2024/01/Samsung-Galaxy-S24-Family-5.jpg"
                        alt="">
                    <h1 class="absolute top-102 bg-black h-10  text-white font-black px-2 text-2xl">All under $199</h1>
                </div>
                <div class="border rounded-md w-160 h-65 mt-4">
                    <img class="w-160 h-65 rounded-md"
                        src="https://media.istockphoto.com/id/2214019937/photo/asian-senior-couple-using-and-selecting-smartphone-in-modern-electronics-store.jpg?s=612x612&w=0&k=20&c=AxUDwrjFkC5kZCf2fVW4js5ncGz0eqShPH_hjEDdNMg="
                        alt="">
                </div>
                <div class="flex-cols">
                    <img class="w-110 mt-3 rounded-md h-20"
                        src="https://images.unsplash.com/photo-1616410011236-7a42121dd981?w=600&auto=format&fit=crop&q=60&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8N3x8aXBob25lfGVufDB8fDB8fHww"
                        alt="">
                    <h1 class="absolute top-60  h-10  text-white font-black px-30 text-2xl">Apple <span
                            class="text-xl font-bold">Brand</span></h1>
                    <img class="w-110 mt-3 rounded-md h-20"
                        src="https://images.unsplash.com/photo-1610945265064-0e34e5519bbf?q=80&w=1170&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D"
                        alt="">
                    <h1 class="absolute top-82 px-39 h-10  text-white font-black px-2 text-2xl">Samsung</h1>
                    <img class="w-110 mt-3 rounded-md h-20"
                        src="https://images.unsplash.com/photo-1719945421298-f03d3d80c3e1?w=600&auto=format&fit=crop&q=60&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTV8fHZpdm8lMjBwaG9uZXxlbnwwfHwwfHx8MA%3D%3D"
                        alt="">
                    <h1 class="absolute top-105 px-39 h-10  text-white font-black px-2 text-2xl">Vivo</h1>
                </div>
            </div>
        </div>
        
        <div class="w-full h-auto flex items-center justify-center absolute top-130 ">
            <div class="grid grid-cols-7 grid-rows-3 gap-10">
                <div class=" w-40 h-30" v-for="item in items" :key="item.id">
                    <div class=" flex items-center hover:scale-106 cursor-pointer">
                        <img class="h-30 w-30" :src="item.image" alt="">
                        <div>
                            <h1 class="text-sml">{{ item.name }}</h1>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div class="w-full h-auto flex items-center justify-center ">
            <div class="grid grid-cols-5 grid gap-5 absolute top-210  p-4">
                <div v-for="(product, index) in filteredProducts" :key="product.id">
                    <div
                        class="w-70 h-95 border text-shadow-lg p-1 hover:scale-106 hover:shadow-xl/10 rounded-xl cursor-pointer">
                        <img class="rounded-lg w-69 h-58" :src="product.image" alt="">
                        <div class="mt-1 px-1">
                            <h1 class="text-lg font-semi-bold">{{ product.name }}</h1>
                            <div class="flex justify-between">
                                <h2 class="text-xl">{{ product.price }}</h2>
                            </div>
                            <div class="flex">
                                <svg class="w-6 h-6 text-gray-800 dark:text-yellow-300" aria-hidden="true"
                                    xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="currentColor"
                                    viewBox="0 0 24 24">
                                    <path
                                        d="M13.849 4.22c-.684-1.626-3.014-1.626-3.698 0L8.397 8.387l-4.552.361c-1.775.14-2.495 2.331-1.142 3.477l3.468 2.937-1.06 4.392c-.413 1.713 1.472 3.067 2.992 2.149L12 19.35l3.897 2.354c1.52.918 3.405-.436 2.992-2.15l-1.06-4.39 3.468-2.938c1.353-1.146.633-3.336-1.142-3.477l-4.552-.36-1.754-4.17Z" />
                                </svg>
                                <svg class="w-6 h-6 text-gray-800 dark:text-yellow-300" aria-hidden="true"
                                    xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="currentColor"
                                    viewBox="0 0 24 24">
                                    <path
                                        d="M13.849 4.22c-.684-1.626-3.014-1.626-3.698 0L8.397 8.387l-4.552.361c-1.775.14-2.495 2.331-1.142 3.477l3.468 2.937-1.06 4.392c-.413 1.713 1.472 3.067 2.992 2.149L12 19.35l3.897 2.354c1.52.918 3.405-.436 2.992-2.15l-1.06-4.39 3.468-2.938c1.353-1.146.633-3.336-1.142-3.477l-4.552-.36-1.754-4.17Z" />
                                </svg>
                                <svg class="w-6 h-6 text-gray-800 dark:text-yellow-300" aria-hidden="true"
                                    xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="currentColor"
                                    viewBox="0 0 24 24">
                                    <path
                                        d="M13.849 4.22c-.684-1.626-3.014-1.626-3.698 0L8.397 8.387l-4.552.361c-1.775.14-2.495 2.331-1.142 3.477l3.468 2.937-1.06 4.392c-.413 1.713 1.472 3.067 2.992 2.149L12 19.35l3.897 2.354c1.52.918 3.405-.436 2.992-2.15l-1.06-4.39 3.468-2.938c1.353-1.146.633-3.336-1.142-3.477l-4.552-.36-1.754-4.17Z" />
                                </svg>
                            </div>
                        </div>
                        <div class="flex w-full">
                            <div class="flex w-full gap-2">
                                <svg @click="addToCart(index)"
                                    class="w-50 p-1 cursor-pointer bg-blue-300 hover:bg-sky-400 h-10 border-2 mt-2 rounded-full text-gray-800 dark:text-black"
                                    aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24"
                                    fill="none" viewBox="0 0 24 24">
                                    <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"
                                        stroke-width="2"
                                        d="M4 4h1.5L8 16m0 0h8m-8 0a2 2 0 1 0 0 4 2 2 0 0 0 0-4Zm8 0a2 2 0 1 0 0 4 2 2 0 0 0 0-4Zm.75-3H7.5M11 7H6.312M17 4v6m-3-3h6" />
                                </svg>
                                <svg class="w-50 p-1 cursor-pointer bg-red-500 hover:bg-sky-400 h-10 border-2 mt-2 rounded-full text-gray-800 dark:text-black"
                                    aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24"
                                    fill="none" viewBox="0 0 24 24">
                                    <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"
                                        stroke-width="2" d="M5 11.917 9.724 16.5 19 7.5" />
                                </svg>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <Modal v-if="showModal" :selectedProduct="products[currentIndex]" @cancelModal="closeAddModal"
        @addToCart="addcart" />
    <addProductmodal v-if="addingProduct" @closeAddModal="close" @submitProduct="add" />
</template>