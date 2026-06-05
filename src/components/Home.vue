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
                    image: 'https://img.ltwebstatic.com/images3_ccc/2024/09/24/7c/1727143741fa3016d368686a9d300643bab3a3500b_thumbnail_240x.webp',
                    name: 'Womens',
                },
                {
                    id: 2,
                    image: 'https://img.ltwebstatic.com/images3_ccc/2024/09/24/36/17271439393da86968c0022fe410b1123f8a4e01fc_thumbnail_240x.webp',
                    name: 'Curve',
                },
                {
                    id: 3,
                    image: 'https://img.ltwebstatic.com/v4/p/abccv/2026/04/17/af/1776428065ec94e5d0e8ab7b4ead1d198efce6b266_thumbnail_240x.webp',
                    name: 'Kids',
                },
                {
                    id: 4,
                    image: 'https://img.ltwebstatic.com/v4/p/abccv/2026/04/16/e4/177634559311e4543404c0ef9820d172081aee8ddd_thumbnail_240x.webp',
                    name: 'Men',
                },
                {
                    id: 5,
                    image: 'https://img.ltwebstatic.com/v4/p/abccv/2026/04/16/59/1776343339eec4b1b9cae5c69bc0be6a5ecde33246_thumbnail_240x.webp',
                    name: 'Sports',
                },
                {
                    id: 6,
                    image: 'https://img.ltwebstatic.com/images3_ccc/2024/09/24/b5/1727144603913866589eec5507ae8c5890638c9ff8_thumbnail_240x.webp',
                    name: 'Health',
                },
                {
                    id: 7,
                    image: 'https://img.ltwebstatic.com/v4/p/abccv/2026/04/21/e0/17767701646568e0a18ac3ec0d6dcbdbdf0a280e37_thumbnail_240x.webp',
                    name: ' School',
                },
                {
                    id: 8,
                    image: 'https://img.ltwebstatic.com/v4/p/abccv/2026/04/22/9d/17768528024f3d91f80370a3b4d7a5cdccbdd23a0f_thumbnail_240x.webp',
                    name: 'Denim',
                },
                {
                    id: 9,
                    image: 'https://img.ltwebstatic.com/v4/p/abccv/2026/04/17/02/17764124297fa1fa32d6c7eb72d39177a272f2c9fa_thumbnail_240x.webp',
                    name: 'Jewelry ',
                },
                {
                    id: 10,
                    image: 'https://img.ltwebstatic.com/images3_ccc/2024/09/24/19/1727146149b1c6502230ce98a864b2f69f433421b9_thumbnail_240x.webp',
                    name: 'Tops',
                },
                {
                    id: 11,
                    image: 'https://img.ltwebstatic.com/v4/p/abccv/2026/04/09/9e/1775727969922b630be486dee48f2073369927247a_thumbnail_240x.webp',
                    name: ' Maternity',
                },
                {
                    id: 12,
                    image: 'https://img.ltwebstatic.com/v4/p/abccv/2026/04/22/c5/1776852852a8c460238bf0da618f2b30a8bd543cff_thumbnail_240x.webp',
                    name: 'Beachwear',
                },
                {
                    id: 13,
                    image: 'https://img.ltwebstatic.com/v4/p/abccv/2026/04/17/bd/1776416013b0d32a0ead916524ce00b554de52cad3_thumbnail_240x.webp',
                    name: 'Shoes',
                },
                {
                    id: 14,
                    image: 'https://img.ltwebstatic.com/v4/p/pics1/2026/04/17/6f/1776407810149250d7d1b1846236e85e93522e04f2_thumbnail_240x.webp',
                    name: ' Accessories',
                },
                {
                    id: 15,
                    image: 'https://img.ltwebstatic.com/v4/p/abccv/2026/04/17/ec/177641454163a28d2f3b99fedad906f57fb649ecb0_thumbnail_240x.webp',
                    name: 'Customization',
                },
                {
                    id: 16,
                    image: 'https://img.ltwebstatic.com/images3_ccc/2024/09/24/73/172714283861b3b372c8fd432590cd8c831221cc1f_thumbnail_240x.webp',
                    name: 'Dressess',
                },
                {
                    id: 17,
                    image: 'https://img.ltwebstatic.com/v4/p/abccv/2026/04/16/29/1776343747e796e46a67953920a0804ee6be38dafb_thumbnail_240x.webp',
                    name: 'Sleepware',
                },
                {
                    id: 18,
                    image: 'https://img.ltwebstatic.com/v4/p/abccv/2026/04/21/e2/1776773276299a0a4b6de40b15a96e217931d4edf3_thumbnail_240x.webp',
                    name: 'Living',
                },
                {
                    id: 19,
                    image: 'https://img.ltwebstatic.com/v4/p/abccv/2026/04/22/ef/1776852428883579bd0671aa12e8d42ca18dbc2f03_thumbnail_240x.webp',
                    name: 'buttoms',
                },
                {
                    id: 20,
                    image: 'https://img.ltwebstatic.com/images3_ccc/2024/09/30/27/17276801731c9ab9b2809b616acdf3429007b25ad9_thumbnail_240x.webp',
                    name: 'Co-ords',
                },
                {
                    id: 21,
                    image: 'https://img.ltwebstatic.com/v4/p/abc/2026/04/17/6c/1776427832b1665d2e8f6fedd8a4e43a3a9951e9d3_thumbnail_240x.webp',
                    name: 'pets'
                }
            ],
            products: [
                {
                    id: 1,
                    image: 'https://img.ltwebstatic.com/v4/p/abccv/2026/04/16/e4/177634559311e4543404c0ef9820d172081aee8ddd_thumbnail_240x.webp',
                    name: 'Men',
                    price: '$200'
                },
                {
                    id: 2,
                    image: 'https://tse2.mm.bing.net/th/id/OIP.55zMtv4FyAVmql-aem7jvQHaJ3?r=0&cb=thfvnextfalcon&pid=ImgDet&w=179&h=238&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Summer New ',
                    price: '$1000'
                },
                {
                    id: 3,
                    image: 'https://tse1.mm.bing.net/th/id/OIP.WaKfKRMslfOkPzbfAJLAeQAAAA?r=0&cb=thfvnextfalcon&pid=ImgDet&w=179&h=237&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Top Strapless ',
                    price: '$300'
                },
                {
                    id: 4,
                    image: 'https://www.bing.com/th/id/OIP.ANCw6DfH_VD5LUNm3sEgZQHaJ2?w=188&h=250&c=8&rs=1&qlt=90&o=6&dpr=1.3&pid=3.1&rm=2',
                    name: 'BizChic Burgundy',
                    price: '$400'
                },
                {
                    id: 5,
                    image: 'https://www.bing.com/th/id/OIP.dby2phE3VaeQ7mUskDaxxgAAAA?w=188&h=188&c=8&rs=1&qlt=90&o=6&dpr=1.3&pid=3.1&rm=2',
                    name: 'Womens Casual',
                    price: '$100'
                },
                {
                    id: 6,
                    image: 'https://www.bing.com/th/id/OIP.xz8kHSthXxKMvQH5LwOjYQHaHa?w=188&h=188&c=8&rs=1&qlt=90&o=6&dpr=1.3&pid=3.1&rm=2',
                    name: 'New Casual ',
                    price: '$700'
                },
                {
                    id: 7,
                    image: 'https://tse2.mm.bing.net/th/id/OIP.oj0pDvoIh2MTTEzgSzuSMQHaJ3?r=0&cb=thfvnextfalcon&pid=ImgDet&w=174&h=231&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Firerie Womens',
                    price: '$200'
                },
                {
                    id: 8,
                    image: 'https://th.bing.com/th/id/R.bf77f41a1cd24de0b6413fe9d9883095?rik=MG%2f3hLu%2fnIz3ug&riu=http%3a%2f%2fimg.ltwebstatic.com%2fimages3_pi%2f2022%2f02%2f28%2f164603194691f8a46fc92b1a9d58d2b0b77fcb1578.jpg&ehk=dPTkVXHp%2bh2as6LN6ztJidz5DSaWaDVuLa9TGGbG%2brg%3d&risl=&pid=ImgRaw&r=0',
                    name: 'Womens Fitted ',
                    price: '$120'
                },
                {
                    id: 9,
                    image: 'https://tse1.mm.bing.net/th/id/OIP.kwOZIyhPKisbQVSXg-RKkAHaJ2?r=0&cb=thfvnextfalcon&pid=ImgDet&w=174&h=230&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Woven Summer ',
                    price: '$100'
                },
                {
                    id: 10,
                    image: 'https://tse3.mm.bing.net/th/id/OIP.lWEFXRuC07n6Pu8PoLSyQgHaJv?r=0&cb=thfvnextfalcon&pid=ImgDet&w=174&h=229&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Button Cardigan',
                    price: '$300'
                },
                {
                    id: 11,
                    image: 'https://tse4.mm.bing.net/th/id/OIP.7qu2kfggwfwGGHYLA9_ZxgAAAA?r=0&cb=thfvnextfalcon&pid=ImgDet&w=182&h=241&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Simple Style ',
                    price: '$300'
                },
                {
                    id: 12,
                    image: 'https://tse4.mm.bing.net/th/id/OIP.I7F012_o0s4VEtHg06mtIAAAAA?r=0&cb=thfvnextfalcon&pid=ImgDet&w=182&h=241&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Women Minimalist',
                    price: '$300'
                },
                {
                    id: 13,
                    image: 'https://tse1.mm.bing.net/th/id/OIP.OvzWcDN_6-dLjbAW8s4Q4wHaJ3?r=0&cb=thfvnextfalcon&pid=ImgDet&w=182&h=242&c=7&dpr=1.3&o=7&rm=3',
                    name: 'DAZY Casual  ',
                    price: '$300'
                },
                {
                    id: 14,
                    image: 'https://tse2.mm.bing.net/th/id/OIP.HxCjaho2mfydt_Mv88HnWwAAAA?r=0&cb=thfvnextfalcon&pid=ImgDet&w=182&h=182&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Casual Pleated',
                    price: '$300'
                },
                {
                    id: 15,
                    image: 'https://tse1.mm.bing.net/th/id/OIP.Cry0089O4tsB0Rr6pkQSWgHaJ3?r=0&cb=thfvnextfalcon&pid=ImgDet&w=182&h=241&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Elegant Casual',
                    price: '$300'
                },
                {
                    id: 16,
                    image: 'https://i.pinimg.com/originals/13/75/72/13757206e946c088e1de7a9975313e84.jpg',
                    name: 'Elegant Casual',
                    price: '$300'
                },
                {
                    id: 17,
                    image: 'https://ae01.alicdn.com/kf/S04809b3629c44054a3dda8b60cdff25eH.jpg',
                    name: 'Elegant Casual',
                    price: '$300'
                },
                {
                    id: 18,
                    image: 'https://tse3.mm.bing.net/th/id/OIP.6l92QAwOxgnvQyfvUch7pwAAAA?r=0&cb=thfvnextfalcon&pid=ImgDet&w=179&h=237&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Elegant Casual',
                    price: '$300'
                },
                {
                    id: 19,
                    image: 'https://tse1.mm.bing.net/th/id/OIP.OzppAbnu8upGOeAes2hs8AHaHa?r=0&cb=thfvnextfalcon&pid=ImgDet&w=179&h=179&c=7&dpr=1.3&o=7&rm=3',
                    name: 'Elegant Casual',
                    price: '$300'
                },
                {
                    id: 20,
                    image: 'https://thfvnext.bing.com/th/id/OIP.WBl5L-WqneuENFKrmJJxdQHaJo?w=145&h=150&c=6&r=0&o=7&cb=thfvnextfalcon&dpr=1.3&pid=1.7&rm=3',
                    name: 'Elegant Casual',
                    price: '$300'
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
    <div class="w-full h-auto p-6">
        <div class=" w-full h-100 flex mt-1 p-4 px-15 mt-40  ">
            <div class="flex justify-between gap-3">
                <div class="flex-cols">
                    <img class="w-110 mt-3 rounded-md h-20"
                        src="https://img.ltwebstatic.com/v4/j/ccc/2025/10/17/5e/1760708413a42eb96259480787c867827ad00e5e23_thumbnail_624x.webp"
                        alt="">
                    <h1 class="absolute top-60 bg-black h-10  text-white font-black px-2 text-2xl">New Arrivals</h1>
                    <img class="w-110 mt-3 rounded-md h-20"
                        src="https://img.ltwebstatic.com/v4/j/ccc/2025/10/17/53/17607084876d376433a983b2d6b7bbb6b60eccf21a_thumbnail_624x.webp"
                        alt="">
                    <h1 class="absolute top-83 bg-black h-10  text-white font-black px-2 text-2xl">Clearane Sale</h1>
                    <img class="w-110 mt-3 rounded-md h-20"
                        src="https://img.ltwebstatic.com/v4/j/ccc/2025/10/17/fc/176070846252da046587fd082cc53509b5f3403197_thumbnail_624x.webp"
                        alt="">
                    <h1 class="absolute top-105 bg-black h-10  text-white font-black px-2 text-2xl">All under $199</h1>
                </div>
                <div class="border rounded-md w-160 h-65 mt-4">
                    <img class="w-160 h-65 rounded-md"
                        src="https://www.creativefabrica.com/wp-content/uploads/2022/11/15/Gold-Decorative-a-to-Z-Alphabets-Designs-Graphics-46763708-1.jpg"
                        alt="">
                </div>
                <div class="flex-cols">
                    <img class="w-110 mt-3 rounded-md h-20"
                        src="https://img.ltwebstatic.com/v4/j/ccc/2025/09/17/29/1758095074fdd26c63e5a8200e399ad8c0562e4027_thumbnail_624x.webp"
                        alt="">
                    <h1 class="absolute top-60  h-10  text-white font-black px-30 text-2xl">Shein <span
                            class="text-xl font-bold">Brands</span></h1>
                    <img class="w-110 mt-3 rounded-md h-20"
                        src="https://img.ltwebstatic.com/v4/j/ccc/2025/09/17/b9/1758095086617214a200c1621e5e34cbc5a13a96e2_thumbnail_624x.webp"
                        alt="">
                    <h1 class="absolute top-82 px-39 h-10  text-white font-black px-2 text-2xl">Aloruh</h1>
                    <img class="w-110 mt-3 rounded-md h-20"
                        src="https://img.ltwebstatic.com/v4/j/ccc/2025/09/17/45/1758095095bf236c08bca26278e0dc28c141e33a30_thumbnail_624x.webp"
                        alt="">
                    <h1 class="absolute top-105 px-39 h-10  text-white font-black px-2 text-2xl">Elenzga</h1>
                </div>
            </div>
        </div>
        <div class="w-full h-auto flex items-center ">
            <div class="grid grid-cols-7 grid-rows-3 gap-10">
                <div class=" w-40 h-30" v-for="item in items" :key="item.id">
                    <div class=" flex items-center hover:scale-106 hover:shadow-xl/10 rounded-xl cursor-pointer">
                        <img class="h-30 w-30" :src="item.image" alt="">
                        <div>
                            <h1 class="text-sml">{{ item.name }}</h1>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <div class="grid grid-cols-5 grid gap-5 absolute top-270">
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
                            <div class="w-full">
                                <svg @click="addToCart(index)"
                                    class="w-50 cursor-pointer bg-blue-300 hover:bg-blue-200 h-10 border-2 mt-6 rounded-full text-gray-800 dark:text-black"
                                    aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24"
                                    fill="none" viewBox="0 0 24 24">
                                    <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"
                                        stroke-width="2"
                                        d="M4 4h1.5L8 16m0 0h8m-8 0a2 2 0 1 0 0 4 2 2 0 0 0 0-4Zm8 0a2 2 0 1 0 0 4 2 2 0 0 0 0-4Zm.75-3H7.5M11 7H6.312M17 4v6m-3-3h6" />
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