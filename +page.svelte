<script>
    const contactInfo = [
        {
            type: "Phone",
            value: "01842554364",
            link: "tel:01842554364",
            icon: "📞"
        },
        {
            type: "Email",
            value: "joyh3499@gmail.com",
            link: "mailto:joyh3499@gmail.com",
            icon: "✉️"
        }
    ];
</script>

<div class="min-h-screen bg-gradient-to-br from-sky-100 to-white flex flex-col items-center px-6 py-12">
    <h1 class="text-4xl font-bold text-sky-700 mb-10">📬 Contact Me</h1>
    <h2 class="flex justify-center-safe px-2 py-2  text-gray-500"> If you want to more information then contact us freely we are always with you.</h2>

    <div class="justify-end max-w-md w-full bg-white rounded-2xl shadow-lg shadow-sky-200 p-8 flex flex-col space-y-6">
        {#each contactInfo as info}
            <a
                    href={info.link}
                    class="flex items-center space-x-4 group transition-all duration-300 hover:scale-105"
            >
                <span class="text-3xl group-hover:animate-bounce">{info.icon}</span>
                <span class="text-gray-700 font-serif text-lg group-hover:text-blue-300 group-hover:font-bold transition-all duration-300">{info.value}</span>
            </a>
        {/each}
    </div>
</div>
