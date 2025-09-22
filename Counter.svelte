<script lang="ts">
  interface Props {
    startCount: number;
  }

  let {
    startCount
  }: Props = $props();

  let count = $state(startCount);
  // let count = $state(0);

  export function increment() {
    count += 1;
  }
</script>

<div class="number">
  <span>My number is {count}!</span>
</div>

<!-- <button onclick={increment} class="number">
  {count}
</button> -->

<style>
  .number {
    color: white;
    /* cursor: pointer; */
  }
</style>