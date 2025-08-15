<script>
    export let link = "/";
    export let texto = "";
</script>

<li>
    <a
        href={link}
        class="flex items-center gap-2 px-4 py-2 hover:underline hover:text-white hover:bg-white/10 text-zinc-300"
    >
        <slot></slot>
        <span>{texto}</span>
    </a>
</li>
