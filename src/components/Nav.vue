<script>
export default {
    data() {
        return {
            searchBar: '',
        }
    },
    methods: {
        addModal() {
            this.$emit('openAddModal')
        },
        navigate(page) {
            this.$emit('goToPage', page)
        },
        search() {
            this.$emit('search', this.searchBar)
        }
    },
}
</script>

<template>
    <div class="fixed z-50">

        <div class="bg-pink-100 w-full h-10">
            <div class="flex items-center justify-between p-2 px-75">
                <div class="flex gap-2 ">
                    <h1><span class="font-bold">Affiliate</span> <span class="text-sm">Earn Up to 20%</span></h1>
                    <svg class="w-6 h-6 text-black dark:text-black" aria-hidden="true"
                        xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24">
                        <path stroke="currentColor" stroke-linecap="round" stroke-width="2"
                            d="m21 21-3.5-3.5M17 10a7 7 0 1 1-14 0 7 7 0 0 1 14 0Z" />
                    </svg>
                </div>
                <div class="flex gap-2">
                    <svg class="w-6 h-6 text-gray-800 dark:text-black" aria-hidden="true"
                        xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="currentColor"
                        viewBox="0 0 24 24">
                        <path fill-rule="evenodd"
                            d="M5 4a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v16a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V4Zm12 12V5H7v11h10Zm-5 1a1 1 0 1 0 0 2h.01a1 1 0 1 0 0-2H12Z"
                            clip-rule="evenodd" />
                    </svg>
                    <h1><span class="font-bold">Download app</span> <span class="text-sm">$200 Off Free Shipping</span>
                    </h1>
                </div>
                <div class="flex gap-2">
                    <h1><span class="font-bold">Exclusive Payment Offers</span> <span class="text-sm">Explore         s
                            More</span>
                    </h1>
                </div>
            </div>
        </div>
        <div class="top-0 z-10 sticky  py-1 lg:py-2 h-31 w-full bg-transparent lg:relative z-50 dark:bg-black">
            <nav class="z-10 sticky top-0 left-0 right-0 max-w-4xl xl:max-w-5xl mx-auto  lg:border-none lg:py-4">
                <div class="flex items-center">
                    <div class="flex justify-between">
                        <div class="flex space-x-2 w-50 ">
                            <img class="w-30 h-13"
                                src="https://tse4.mm.bing.net/th/id/OIP.v8Lo4xkvR542fc006zsJAwHaHa?r=0&cb=thfvnextfalcon&pid=ImgDet&w=182&h=182&c=7&dpr=1.3&o=7&rm=3"
                                alt="">
                        </div>
                        <div class="flex px-50">
                            <input v-model="searchBar" @input="search"
                                class="border border-2 w-90 rounded-md text-white" type="text" placeholder="Search">
                        </div>
                        <div class="flex gap-2">
                            <svg @click="navigate('Home')"
                                class="w-10 h-10 cursor-pointer hover:text-blue-200 text-gray-800 dark:text-white"
                                aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none"
                                viewBox="0 0 24 24">
                                <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"
                                    stroke-width="2"
                                    d="m4 12 8-8 8 8M6 10.5V19a1 1 0 0 0 1 1h3v-3a1 1 0 0 1 1-1h2a1 1 0 0 1 1 1v3h3a1 1 0 0 0 1-1v-8.5" />
                            </svg>

                            <svg class="w-10 h-10 cursor-pointer  hover:text-blue-200 text-gray-800 dark:text-white"
                                aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none"
                                viewBox="0 0 24 24">
                                <path stroke="currentColor" stroke-width="2"
                                    d="M7 17v1a1 1 0 0 0 1 1h8a1 1 0 0 0 1-1v-1a3 3 0 0 0-3-3h-4a3 3 0 0 0-3 3Zm8-9a3 3 0 1 1-6 0 3 3 0 0 1 6 0Z" />
                            </svg>

                            <svg @click="navigate('Cart')"
                                class="w-10 h-10  cursor-pointer hover:text-blue-200 text-gray-800 dark:text-white"
                                aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none"
                                viewBox="0 0 24 24">
                                <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M5 4h1.5L9 16m0 0h8m-8 0a2 2 0 1 0 0 4 2 2 0 0 0 0-4Zm8 0a2 2 0 1 0 0 4 2 2 0 0 0 0-4Zm-8.5-3h9.25L19 7H7.312" />
                            </svg>
                            <svg class="w-10 h-10 cursor-pointer  hover:text-blue-200 text-gray-800 dark:text-white"
                                aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none"
                                viewBox="0 0 24 24">
                                <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M12.01 6.001C6.5 1 1 8 5.782 13.001L12.011 20l6.23-7C23 8 17.5 1 12.01 6.002Z" />
                            </svg>
                            <svg class="w-10 h-10 cursor-pointer  hover:text-blue-200 text-gray-800 dark:text-white"
                                aria-hidden="true" xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none"
                                viewBox="0 0 24 24">
                                <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M14.079 6.839a3 3 0 0 0-4.255.1M13 20h1.083A3.916 3.916 0 0 0 18 16.083V9A6 6 0 1 0 6 9v7m7 4v-1a1 1 0 0 0-1-1h-1a1 1 0 0 0-1 1v1a1 1 0 0 0 1 1h1a1 1 0 0 0 1-1Zm-7-4v-6H5a2 2 0 0 0-2 2v2a2 2 0 0 0 2 2h1Zm12-6h1a2 2 0 0 1 2 2v2a2 2 0 0 1-2 2h-1v-6Z" />
                            </svg>
                            <svg @click="navigate ('History')" class="w-10 h-10 cursor-pointer  hover:text-blue-200 text-gray-800 dark:text-white" aria-hidden="true"
                                xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none"
                                viewBox="0 0 24 24">
                                <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"
                                    stroke-width="2"
                                    d="M9 10V6a3 3 0 0 1 3-3v0a3 3 0 0 1 3 3v4m3-2 .917 11.923A1 1 0 0 1 17.92 21H6.08a1 1 0 0 1-.997-1.077L6 8h12Z" />
                            </svg>
                        </div>
                    </div>
                </div>
            </nav>
            <div class="w-full px-7">
                <div class="flex gap-4">
                    <h1 class="text-white hover:underline hover:text-blue-200 cursor-pointer">Categories</h1>
                    <h1 class="text-white hover:underline hover:text-blue-200 cursor-pointer">Just for you</h1>
                    <h1 class="text-white hover:underline hover:text-blue-200 cursor-pointer">New in</h1>
                    <h1 class="text-white hover:underline hover:text-blue-200 cursor-pointer">Sale</h1>
                    <h1 class="text-white hover:underline hover:text-blue-200 cursor-pointer">Women Clothing</h1>
                    <h1 class="text-white hover:underline hover:text-blue-200 cursor-pointer">Beachwear</h1>
                    <h1 class="text-white hover:underline hover:text-blue-200 cursor-pointer">Kids</h1>
                    <h1 class="text-white hover:underline hover:text-blue-200 cursor-pointer">Curve</h1>
                    <h1 class="text-white hover:underline hover:text-blue-200 cursor-pointer">Men Clothing</h1>
                    <h1 class="text-white hover:underline hover:text-blue-200 cursor-pointer">Shoes</h1>
                    <h1 class="text-white hover:underline hover:text-blue-200 cursor-pointer">Jewelry & Accessories</h1>
                    <h1 class="text-white hover:underline hover:text-blue-200 cursor-pointer">Underwear & Sleepwear</h1>
                    <h1 class="text-white hover:underline hover:text-blue-200 cursor-pointer">Baby & Maternity</h1>
                    <h1 class="text-white hover:underline hover:text-blue-200 cursor-pointer">Bags & Luggage</h1>
                </div>
            </div>
        </div>
    </div>
</template>
