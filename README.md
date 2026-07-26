#  Contact Me — Svelte Component

A clean, responsive contact section built with **Svelte** and **Tailwind CSS**. It renders contact methods (phone, email) as interactive cards with subtle hover animations.

##  Features

- 📱 Responsive layout with a soft sky-blue gradient background
- 🔗 Contact list rendered dynamically from a simple `contactInfo` array
- 🎯 Direct-action links — `tel:` for phone, `mailto:` for email
- 🎨 Smooth hover effects: icon bounce, text color shift, card scale-up
- 🧩 Easy to extend — just add a new object to the array, no markup changes needed

##  Tech Stack

- [Svelte](https://svelte.dev/)
- [Tailwind CSS](https://tailwindcss.com/)

##  Usage

Drop the component into any page or route:

```svelte
<ContactMe />
```

##  Customization

Contact entries live in the `contactInfo` array at the top of the component. Add, remove, or edit entries using this shape:

```js
{
    type: "Phone",
    value: "01842554364",
    link: "tel:01842554364",
    icon: "📞"
}
```

| Field   | Description                                |
|---------|---------------------------------------------|
| `type`  | Label for the contact method (not rendered) |
| `value` | Text shown to the user                      |
| `link`  | `tel:`, `mailto:`, or any valid URL          |
| `icon`  | Emoji or icon shown next to the value        |

##  Getting Started

```bash
# clone the repo
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# install dependencies
npm install

# run locally
npm run dev
```

##  License

This project is licensed under the [MIT License](LICENSE).
