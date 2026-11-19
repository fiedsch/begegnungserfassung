<template>
  <div id="begegnungserfassung">
      <BegegnungsErfassung
          :data="data"
      ></BegegnungsErfassung>
  </div>
</template>

<script>
import BegegnungsErfassung from "./components/BegegnungsErfassung";

export default {
    name: 'app',
    components: {
        BegegnungsErfassung
    },
    data() {
        let begegnungData = document.getElementById('begegnung-data');
        if (begegnungData && begegnungData.textContent) {
            try {
                let data = JSON.parse(begegnungData.textContent);
                return {
                    data: data
                }
            } catch (error) {
                console.error('Failed to parse JSON from script tag:', error)
            }
        }
        return {
            data: { }
        }
    }
}
</script>

<style>
</style>
