# ShopMall - E-Commerce Shopping Mall

A modern, full-featured e-commerce shopping mall built with Next.js, React, TypeScript, and Tailwind CSS.

## Features

- **Product Listing Page**: Grid layout with search and category filtering
- **Product Detail Page**: Detailed product information with image, reviews, and add to cart functionality
- **Shopping Cart**: Full cart management with add/remove items and quantity updates
- **Checkout Page**: Complete checkout flow with comprehensive form validation
- **Responsive Design**: Mobile-friendly design that works on all devices
- **Local Storage**: Cart data persists across sessions
- **TypeScript**: Fully typed for better development experience
- **Tailwind CSS**: Beautiful, modern UI with utility-first CSS

## Project Structure

```
cocs_page/
├── app/                          # Next.js app directory
│   ├── checkout/                 # Checkout pages
│   │   ├── success/              # Order success page
│   │   │   └── page.tsx
│   │   └── page.tsx              # Checkout form page
│   ├── cart/                     # Shopping cart page
│   │   └── page.tsx
│   ├── product/[id]/             # Dynamic product detail page
│   │   └── page.tsx
│   ├── layout.tsx                # Root layout with cart provider
│   ├── page.tsx                  # Home page with product listing
│   └── globals.css               # Global styles
├── components/                   # Reusable React components
│   ├── Header.tsx                # Navigation header
│   ├── ProductCard.tsx           # Product card component
│   └── CartItem.tsx              # Shopping cart item component
├── context/                      # React Context for state management
│   └── CartContext.tsx           # Shopping cart context
├── data/                         # Mock data
│   └── products.ts               # Product data
├── types/                        # TypeScript type definitions
│   └── index.ts                  # Type interfaces
├── utils/                        # Utility functions
├── public/                       # Static assets
├── tailwind.config.ts            # Tailwind CSS configuration
├── tsconfig.json                 # TypeScript configuration
├── next.config.ts                # Next.js configuration
└── package.json                  # Project dependencies

```

## Getting Started

### Prerequisites

- Node.js 18.x or higher
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd cocs_page
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint

## Key Technologies

- **Next.js 15** - React framework with App Router
- **React 19** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first CSS framework
- **Context API** - State management for shopping cart

## Features in Detail

### Product Listing
- Grid layout with responsive columns
- Search functionality to filter products by name or description
- Category filtering
- Product cards with images, ratings, and prices
- Quick "Add to Cart" from listing page

### Product Detail Page
- Large product images
- Detailed product information
- Star ratings and review counts
- Quantity selector
- "Add to Cart" and "Buy Now" buttons
- Stock availability indicator

### Shopping Cart
- View all cart items
- Adjust quantities
- Remove items
- Calculate subtotal, shipping, and tax
- Persistent cart using localStorage
- "Clear Cart" functionality

### Checkout Process
- Comprehensive form validation
- Personal information section
- Shipping address section
- Payment information section
- Real-time validation with error messages
- Order summary sidebar
- Success page after order completion

### Form Validations
- Email format validation
- Phone number format validation
- Credit card number validation (16 digits)
- Expiry date validation (MM/YY format and not expired)
- CVV validation (3-4 digits)
- ZIP code validation (5 digits)
- Required field validation

## Customization

### Adding Products
Edit `data/products.ts` to add or modify products. Each product should follow the `Product` interface defined in `types/index.ts`.

### Styling
The project uses Tailwind CSS. You can customize colors and themes in `tailwind.config.ts`.

### Payment Integration
The checkout page currently simulates payment processing. To integrate a real payment gateway (Stripe, PayPal, etc.), modify the `handleSubmit` function in `app/checkout/page.tsx`.

## License

MIT

## Author

Created with Next.js and TypeScript
