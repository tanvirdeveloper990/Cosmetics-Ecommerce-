<script setup>
import { orderNow } from "../storefrontContext";
const props = defineProps({ product: { type: Object, required: true } });
</script>

<template>
    <button type="button" class="order-now-button" @click="orderNow(props.product)">Buy Now</button>
</template>

<style scoped>
.order-now-button{display:flex;align-items:center;justify-content:center;width:100%;min-height:42px;margin-top:14px;padding:11px 14px;box-sizing:border-box;border:1px solid var(--store-product-orange);background:var(--store-product-orange);color:#fff;font-size:14px;font-weight:600;line-height:1.4;text-decoration:none;cursor:pointer;transition:background .2s,border-color .2s}
.order-now-button:hover{background:#a83b00;border-color:#a83b00}.order-now-button:focus-visible{outline:2px solid #a83b00;outline-offset:3px}
@media(max-width:640px){.order-now-button{min-height:40px;padding:10px;font-size:13px;margin-top:12px}}
</style>
