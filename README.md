🛍️ DataVinci Assignment: Product Gallery & Task-2 Integration (React + Vite)

This project is a React application built with Vite, showcasing a product gallery and integrating a static HTML file (task-2.html) directly into the UI using an iframe.


🎯 Objectives

Display a product gallery with images, size options, payment options, recommended bundles, and sponsors.

Integrate a legacy HTML file (task-2.html) into the React app without copy-pasting.

Maintain clean separation between React components and static HTML content.

Ensure responsive design for desktop and mobile screens.


🚀 Tech Stack

⚛️ React – Frontend library

⚡ Vite – Fast build tool and dev server

🎨 Bootstrap – Responsive styling for grids and layouts

📦 pnpm / npm – Package management


📸 Features

📱 Responsive product gallery with multiple variants and images

🏷️ Product details section including description, reviews, size options, and payment plans

🎁 Recommended bundles with images and weights

🖼️ Sponsors section showcasing partner logos

🧩 Task-2 HTML integration via <iframe> without altering original HTML

♿ Accessibility-conscious layout with readable fonts and responsive design


📂 Project Setup
1️⃣ Clone the repository
git clone <your-repo-link>
cd <project-folder>

2️⃣ Install dependencies
npm install

3️⃣ Run development server
npm run dev

4️⃣ Build for production
npm run build


🔧 Implementation Details
Product Gallery

App.jsx defines a products array containing product details.

Components:

ProductGallery – displays product images and variant selection

ProductDetails – shows description, payment options, recommended bundles, and sponsors

Responsive design achieved using Bootstrap grid classes.

Task-2 HTML Integration

task-2.html is placed in the public/ folder.

Rendered using an <iframe> in App.jsx:

<h2>Task 2 (HTML Render)</h2>
<iframe
  src="/task-2.html"
  title="Task 2"
  style={{ width: "100%", height: "600px", border: "1px solid #ccc" }}
></iframe>


Benefits:

No copy-pasting of legacy HTML into React components.

task-2.html updates automatically reflect in the app.

Maintains clean separation between dynamic React UI and static HTML content.


✅ Testing & Verification

Open browser at http://localhost:5173

Verify product gallery images, details, bundles, and sponsors display correctly.

Scroll to the bottom to see Task-2 HTML content rendered inside the iframe.

Test responsive behavior on mobile and desktop screens.


📌 Notes

Mobile-first design ensures smooth scaling to larger screens.

The iframe height is fixed at 600px, can be updated for dynamic content.

Images and assets are located in src/assets.

Supports multiple product additions if needed.


👨‍💻 Author

Developed with ❤️ by Sala Naga Siva Vinay