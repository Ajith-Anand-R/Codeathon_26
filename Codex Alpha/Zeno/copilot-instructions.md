# Created a new Next.js application with Tailwind CSS and Shadcn for styling, using local JSON for backend and storage.

# Next.js application setup

## Step 1: Install Next.js and Tailwind CSS

```bash
npx create-next-app@latest my-app
cd my-app
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

## Step 2: Configure Tailwind CSS

Add the following to your `tailwind.config.js`:

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./pages/**/*.{js,ts,jsx,tsx}",
    "./components/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

Add the following to your `globals.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## Step 3: Install Shadcn

```bash
npm install shadcn
```

## Step 4: Setup Local JSON for Backend

Create a `data.json` file in the root directory:

```json
{
  "data": [
    { "id": 1, "name": "Item 1" },
    { "id": 2, "name": "Item 2" }
  ]
}
```

## Step 5: Fetch Data from JSON

In your component, fetch data from the local JSON:

```javascript
import data from '../data.json';

const MyComponent = () => {
  return (
    <div>
      {data.data.map(item => (
        <div key={item.id}>{item.name}</div>
      ))}
    </div>
  );
};
```

## Step 6: Run the Application

```bash
npm run dev
```

Visit `http://localhost:3000` to see your application in action.