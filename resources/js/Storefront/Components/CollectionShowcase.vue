<script setup>
import { computed } from "vue";
import HomeProductCard from "./HomeProductCard.vue";
import SectionHeading from "./SectionHeading.vue";

const props = defineProps({
    title: { type: String, required: true },
    products: { type: Array, default: () => [] },
    href: { type: String, required: true },
    linkLabel: { type: String, default: "View all products" },
    linkIcon: Object,
    icon: Object,
});

const visible = computed(() => props.products.slice(0, 10));
</script>

<template>
    <section v-if="products.length" class="mx-auto max-w-7xl px-4 pt-10">
        <SectionHeading :title="title" :href="href" :link-label="linkLabel" :link-icon="linkIcon" :icon="icon" />
        <div class="grid grid-cols-2 gap-3 sm:gap-4 md:grid-cols-3 lg:grid-cols-5">
            <HomeProductCard
                v-for="product in visible"
                :key="product.id"
                :product="product"
            />
        </div>
    </section>
</template>
