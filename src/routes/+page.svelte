<script>
    function calculatePrice(object) {
        const prices = {
            laptop: 500,
            pc: 2000
        };

        const price = prices[object] || 0;

        return price
    }
</script>

<h1>Prijs van een Laptop: {calculatePrice("laptop")}</h1>
<h1>Prijs van een PC: {calculatePrice("pc")}</h1>