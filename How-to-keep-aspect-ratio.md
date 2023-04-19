## Anatomy of SVG viewBox attribute

```
viewBox="0 0 100 100"
         | |  |   |
         x y width height
```

This is how to keep the original aspect ratio while allowing component consumers to dynamically set size (width and height) in Svelte.
   
```svelte
<script lang="ts">
    export let size = 137;
    const aspectRatio = 137 / 22;
</script>

<svg
    width={size}
    height={size / aspectRatio}
    viewBox="0 0 137 22"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
>
    <path
        d="M1.13775 2.94106H4.85965L10......."
        fill="#312F36"
    />
</svg>

```