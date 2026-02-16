# 🍽️ POS Restaurant Management System MADE BY CEO DEK REAN



## ✨ Features

### 📊 Core Features
- **Order Management** - Create and manage customer orders efficiently
- **Product Catalog** - Manage products with categories and pricing
- **Inventory Tracking** - Real-time inventory updates
- **Sales History** - Track all transactions with detailed reports
- **Admin Panel** - User management and system configuration

### 💳 Payment Processing
- **Multiple Payment Methods** - Support for various payment modes
- **QR Code Payments** - KHQR (Khmer QR) integration for digital payments
- **Invoice Generation** - Professional PDF invoices with automatic numbering
- **Receipt Printing** - Quick receipt printing functionality

### 🎨 User Interface
- **Modern Design** - Clean, intuitive user interface
- **Dark/Light Themes** - Customizable styling with QSS
- **Khmer Language Support** - Built-in support for Khmer language
- **Responsive Layout** - Optimized for various screen sizes

### 🔧 System Features
- **Local SQLite Database** - Persistent data storage
- **User Authentication** - Secure admin access
- **Discount Management** - Flexible discount application
- **Reporting & Analytics** - Sales insights and trends

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/pos-restaurant-system.git
cd pos-restaurant-system
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Run the application**
```bash
python main.py
```

---

## 📦 Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| **PyQt6** | ≥6.4.0 | GUI framework |
| **reportlab** | ≥4.0.0 | PDF invoice generation |
| **qrcode** | ≥7.4.0 | QR code generation |

Install all dependencies:
```bash
pip install PyQt6>=6.4.0 reportlab>=4.0.0 qrcode[pil]>=7.4.0
```

---

## 📁 Project Structure

```
pos-restaurant-system/
├── main.py                      # Application entry point
├── database.py                  # Database initialization
├── requirements.txt             # Python dependencies
├── POS_System.spec             # PyInstaller configuration
│
├── controllers/                 # Business logic layer
│   └── pos_controller.py       # Main controller
│
├── models/                      # Data models
│   ├── product.py              # Product data model
│   └── sale.py                 # Sales transaction model
│
├── services/                    # External integrations
│   ├── payment_service.py      # Payment processing
│   └── khqr_service.py         # KHQR QR code service
│
├── ui/                          # User interface components
│   ├── main_window.py          # Main application window
│   ├── admin_panel.py          # Admin controls
│   ├── invoice_panel.py        # Invoice management
│   ├── payment_dialog.py       # Payment interface
│   ├── discount_dialog.py      # Discount application
│   ├── product_dialog.py       # Product management
│   ├── user_dialog.py          # User management
│   ├── sales_history_dialog.py # Transaction history
│   └── [other UI components]
│
├── styles/                      # QSS stylesheets
│   ├── style.qss               # Light theme
│   └── dark.qss                # Dark theme
│
└── assets/                      # Resources
    ├── fonts/                  # Custom fonts
    └── images/                 # Product images
```

---

## 🎯 Usage

### Starting the Application

**Normal Mode:**
```bash
python main.py
```

**Production Build (EXE):**
```bash
python build_exe.py
```

### Main Workflow

1. **Login** - Admin authentication at startup
2. **Create Order** - Add products to cart
3. **Apply Discounts** - Optional discount configuration
4. **Process Payment** - Choose payment method
5. **Generate Invoice** - Automatic PDF creation
6. **View History** - Access sales reports

---

## ⚙️ Configuration

### Database
- **Location:** `pos.db` (SQLite)
- **Auto-initialization:** On first run
- **Schema:** Includes products, sales, users, payments

### Styling
- **Default Theme:** Light mode
- **Switch Theme:** Settings → Appearance

### Fonts
- **Primary Font:** Koulen-Regular.ttf (Khmer support)
- **Location:** `/assets/Koulen-Regular.ttf`

---

## 🔐 Security Features

- ✅ User authentication system
- ✅ Admin-only operations protection
- ✅ Encrypted password storage
- ✅ Transaction audit logs
- ✅ Database integrity checks

---

## 📊 Database Schema

The system uses SQLite with tables for:
- **Users** - User accounts and roles
- **Products** - Product catalog
- **Categories** - Product categories
- **Sales** - Transaction records
- **Payments** - Payment information
- **Discounts** - Applied discounts

---

## 🛠️ Development

### Setting Up Development Environment

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Building Executable

```bash
python build_exe.py
```

Output: `dist/POS_System.exe`

---

## 📝 Scripts Reference

| Script | Purpose |
|--------|---------|
| `main.py` | Run the application |
| `build_exe.py` | Create executable |
| `database.py` | Database setup |
| `add_sample_users.py` | Add test users |
| `fix_discount.py` | Discount fixes |
| `test_totals.py` | Testing utility |

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Style
- Follow PEP 8 guidelines
- Add docstrings to functions
- Write meaningful commit messages

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🆘 Support & Contact

- **Issues:** [GitHub Issues](https://github.com/yourusername/pos-restaurant-system/issues)
- **Email:** your.email@example.com
- **Documentation:** [Wiki](https://github.com/yourusername/pos-restaurant-system/wiki)

---

## 🎓 Learn More

- [PyQt6 Documentation](https://www.riverbankcomputing.com/static/Docs/PyQt6/)
- [SQLite Documentation](https://www.sqlite.org/docs.html)
- [ReportLab Documentation](https://www.reportlab.com/docs/reportlab-userguide.pdf)

---

## ⭐ Acknowledgments

- Built with [PyQt6](https://pypi.org/project/PyQt6/)
- Invoice generation with [ReportLab](https://pypi.org/project/reportlab/)
- QR codes powered by [qrcode](https://pypi.org/project/qrcode/)

## 📈 Future Enhancements

- [ ] Cloud data sync
- [ ] Mobile companion app
- [ ] Advanced analytics dashboard
- [ ] Multi-language support expansion
- [ ] Online ordering integration
- [ ] Kitchen display system (KDS)

---

**Last Updated:** February 2026  
**Version:** 1.0.0

