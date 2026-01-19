<script lang="ts">
  import { onMount } from "svelte";

  let count: number = $state(0)
 
 
  function increment(){
    count += 1
  }

  onMount(() => {
    console.log("Counter component mounted");
  });
</script>

<button onclick={increment}>
  count is {count}
</button>
