<script>
    function getCurrentYear() {
        return new Date().getFullYear();
    }
    const currentYear = getCurrentYear();
</script>

<footer class="flex justify-end items-center px-20 h-16 border-zinc-800">
    <span class="font-thin text-zinc-500">
        Todos os direitos reservados &copy; {getCurrentYear()}</span
    >
</footer>
