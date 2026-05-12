<template>

  <v-container>
    <!-- Header -->
    <v-app-bar color="#FF0000"></v-app-bar>
    <!-- cody content -->

    <v-row>
      <v-col>
        <h1>EL Slasher Apparel</h1>
        <p>EL Slasher Apparel is a streetwear brand focused on bold style and fearless self-expression.</p>
      </v-col>
    </v-row>
    <!-- Items -->
    <v-row>
      <v-col cols="12" md="3" v-for="item in products" key="item">
        <v-card elevation="5">
          <v-img height="150" src="https://placehold.co/600x400?text=Product"></v-img>
          <v-card-title>{{ item.name }}</v-card-title>
          <v-card-text>{{ item.price }}</v-card-text>
          <v-card-action>
            <v-btn color="#BBD5DA" variant="flat" block class="mdi mdi-cart-variant">Add to Cart</v-btn>
          </v-card-action>
        </v-card>
      </v-col>
    </v-row>




  </v-container>
</template>

<script lang="ts" setup>
//@ts-nocheck
const config = useRuntimeConfig();
const products = ref([])

//fetch product
async function fetchProducts() {
  try {

    const response = await $fetch("/api/products", {
      baseURL: "http://localhost:1337"
    });
    console.log(response.data)
    products.value = response.data
  } catch (err) {
    console.error("Failed to load products")
  }
}
//add product

//submit order

// delete item

onMounted(() => { fetchProducts() })
</script>

<style></style>