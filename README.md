# ShopEase - E-Commerce Website

A modern, responsive e-commerce platform built with HTML, CSS, and Bootstrap 5. ShopEase provides a complete shopping experience with product browsing, shopping cart management, and administrative features.

## 🎯 Features

- **User-Friendly Interface**: Clean and intuitive design for easy navigation
- **Product Catalog**: Browse and view detailed product information
- **Shopping Cart**: Add, manage, and checkout items
- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Admin Dashboard**: Manage products, orders, and users
- **Bootstrap 5 Integration**: Modern styling with Bootstrap framework
- **Custom Styling**: Enhanced aesthetics with custom CSS

## 📁 Project Structure

```
ecommerce-website/
├── index.html              # Homepage
├── products.html           # Products listing page
├── product1.html - 6.html  # Individual product detail pages
├── cart.html               # Shopping cart page
├── about.html              # About us page
├── admin.html              # Admin dashboard
├── admin-products.html     # Admin: Manage products
├── admin-orders.html       # Admin: View orders
├── admin-users.html        # Admin: Manage users
├── css/
│   └── style.css           # Custom CSS styling
├── images/                 # Product and site images
└── README.md               # This file
```

## 🚀 Getting Started

### Prerequisites
- Any modern web browser (Chrome, Firefox, Safari, Edge)
- Local server (optional, but recommended)

### Installation

1. **Clone or download the project:**
   ```bash
   git clone <repository-url>
   cd ecommerce-website
   ```

2. **Open in browser:**
   - Double-click `index.html` to open directly, or
   - Use a local server for better compatibility:
     ```bash
     # Python 3
     python -m http.server 8000
     
     # Or Node.js (using http-server)
     npx http-server
     ```

3. **Access the site:**
   - Open `http://localhost:8000` in your browser

## 📄 Pages Overview

| Page | Purpose |
|------|---------|
| `index.html` | Homepage with hero section and featured content |
| `products.html` | Display all available products |
| `product1.html - 6.html` | Individual product detail pages |
| `cart.html` | Shopping cart management |
| `about.html` | Company information and details |
| `admin.html` | Admin dashboard home |
| `admin-products.html` | Product inventory management |
| `admin-orders.html` | Order tracking and management |
| `admin-users.html` | User account management |

## 🎨 Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Custom styling and animations
- **Bootstrap 5.3.2**: Responsive grid system and components
- **JavaScript**: Bootstrap components interactivity

## 📦 Dependencies

- Bootstrap 5.3.2 (via CDN): `https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css`

## 🔧 Customization

### Styling
- Main custom styles are located in `css/style.css`
- Modify colors, fonts, and animations here

### Adding Products
- Create new product pages by duplicating `product1.html` format
- Update product information and images accordingly

### Admin Features
- Admin pages are accessible through `admin.html`
- Manage all products, orders, and users from admin dashboard

## 📱 Responsive Breakpoints

- **Mobile**: < 576px
- **Tablet**: 576px - 992px
- **Desktop**: > 992px

## 🎯 Future Enhancements

- Backend integration with database
- User authentication system
- Payment gateway integration
- Real shopping cart functionality with checkout
- Product search and filtering
- Order tracking system
- User reviews and ratings

## 📝 License

This project is part of an internship program. Feel free to modify and use as needed.

## 👨‍💻 Author

Created as an internship project

## 📞 Support

For questions or issues, please refer to the project documentation or contact the development team.

---

**Happy Shopping with ShopEase! 🛍️**
