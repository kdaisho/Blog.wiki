```js
<script>
export let data;
export let field;

let search = '';

$: regex = search ? new RegExp(search, 'i') : null;
$: matches = (item) => regex ? regex.test(item[field]) : true;
</script>

<input bind:value={search} />

<div class="content">
    {#each data.filter(matches) as item}
        <slot {item} />
    {/each}
</div>
```