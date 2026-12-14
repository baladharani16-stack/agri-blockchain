# AgriBlock – Blockchain-Based Agricultural Supply Chain Transparency System

A production-ready, complete web application that records every stage of an agricultural product's journey—from cultivation to harvest, quality inspection, transportation, retail, and consumer purchase—ensuring transparency, traceability, authenticity, and immutable records.

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Smart India Hackathon](https://img.shields.io/badge/SIH-25045-orange.svg)

---

## 🌟 Overview

AgriBlock is a revolutionary blockchain-powered platform developed for Smart India Hackathon (SIH 25045) that addresses the critical issue of trust and visibility in agricultural supply chains. Farmers and consumers lack visibility into the agricultural supply chain. Data manipulation, fake quality claims, and lack of traceability reduce trust. Our solution ensures transparency and trust using blockchain technology and QR code verification.

---

## 🎯 Problem Statement

- **Lack of Transparency**: Farmers and consumers lack visibility into the agricultural supply chain
- **Data Manipulation**: Fake quality claims and data manipulation reduce trust
- **No Traceability**: Consumers cannot verify product origin and history
- **Quality Concerns**: No standardized quality verification system

---

## 💡 Solution

A blockchain-based system where each stage of the agricultural supply chain is recorded securely and cannot be altered. Consumers can scan a QR code to view the complete product journey with immutable verification.

---

## ✨ Key Features

### For Farmers
- Register crops and cultivation details
- Record harvest information
- Upload farm images
- Track product status through supply chain
- Generate reports

### For Quality Inspectors
- View pending products for inspection
- Record quality metrics (moisture, weight, chemical tests)
- Upload inspection images
- Approve/reject products with blockchain recording
- Issue organic certificates

### For Distributors
- View pickup requests
- Accept products with vehicle details
- Record driver information
- GPS location tracking
- Live transport updates
- Delivery history

### For Retailers
- Receive products
- Manage inventory
- Set selling prices
- Generate QR codes
- View blockchain history
- Sales reports and analytics

### For Consumers
- Search products
- Scan QR codes
- Verify product authenticity
- View complete timeline
- Download certificates

### For Admins
- User management
- Farmer verification
- Analytics dashboard
- Blockchain monitoring
- Reports and audit logs

---

## 🛠 Technology Stack

### Frontend
- **React.js (Vite)** - Modern React framework with Vite for fast development
- **TypeScript** - Type-safe development
- **Tailwind CSS** - Utility-first CSS framework
- **Shadcn UI** - Beautiful, accessible UI components
- **React Router** - Client-side routing
- **React Hook Form** - Form management
- **Zod Validation** - Schema validation
- **Axios** - HTTP client
- **React Query** - Data fetching and caching
- **Framer Motion** - Animation library
- **Recharts** - Charting library
- **Lucide Icons** - Beautiful icon set
- **QR Code Generator** - QR code generation

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **TypeScript** - Type-safe development
- **JWT Authentication** - Secure authentication
- **bcrypt** - Password hashing
- **Multer** - File upload handling
- **Cloudinary** - Cloud image storage
- **Express Validator** - Input validation

### Database
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling

### Blockchain
- **Solidity** - Smart contract language
- **Hardhat** - Ethereum development environment
- **Ethereum** - Blockchain platform
- **Ganache** - Local blockchain
- **MetaMask** - Web3 wallet integration
- **Ethers.js** - Ethereum library

### Other
- **QR Code Generator** - QR code generation
- **PDF Report Generation** - PDFKit
- **Excel Export** - XLSX library
- **Nodemailer** - Email service
- **Docker** - Containerization
- **Swagger API Documentation** - API docs

---

## 📁 Project Structure

```
agri-blockchain/
├── backend/
│   ├── src/
│   │   ├── config/          # Configuration files (DB, Blockchain, Multer)
│   │   ├── controllers/     # Request handlers
│   │   ├── middlewares/     # Custom middlewares (Auth, Security)
│   │   ├── models/          # MongoDB schemas
│   │   ├── routes/          # API routes
│   │   ├── services/        # Business logic (Email, PDF, Excel)
│   │   ├── scripts/         # Database seeding
│   │   └── server.ts        # Entry point
│   ├── .env                 # Environment variables
│   ├── package.json
│   └── tsconfig.json
├── blockchain/
│   ├── contracts/           # Solidity smart contracts
│   ├── scripts/             # Deployment scripts
│   ├── hardhat.config.js    # Hardhat configuration
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   ├── pages/           # Page components
│   │   ├── config/          # Configuration
│   │   ├── App.tsx          # Main app component
│   │   └── main.tsx         # Entry point
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.ts
├── Dockerfile               # Docker configuration
├── docker-compose.yml       # Docker Compose configuration
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- MongoDB (v7.0 or higher)
- Ganache (for local blockchain)
- MetaMask (browser extension)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/agri-blockchain.git
cd agri-blockchain
```

2. **Install dependencies**

Backend:
```bash
cd backend
npm install
```

Frontend:
```bash
cd frontend
npm install
```

Blockchain:
```bash
cd blockchain
npm install
```

3. **Configure environment variables**

Create a `.env` file in the `backend` directory:
```env
MONGO_URL=mongodb://127.0.0.1:27017/agri
RPC_URL=http://127.0.0.1:8545
PRIVATE_KEY=your_private_key
CONTRACT_ADDRESS=your_contract_address
SERVER_IP=your_server_ip
JWT_SECRET=your_jwt_secret
JWT_REFRESH_SECRET=your_jwt_refresh_secret
PORT=5000
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
SMTP_HOST=smtp.ethereal.email
SMTP_PORT=585
SMTP_USER=your_smtp_user
SMTP_PASS=your_smtp_pass
```

4. **Deploy smart contract**

```bash
cd blockchain
npx hardhat compile
npx hardhat run scripts/deploy.js --network localhost
```

Update the `CONTRACT_ADDRESS` in your `.env` file with the deployed contract address.

5. **Start MongoDB**

```bash
# Using Docker
docker run -d -p 27017:27017 --name mongodb mongo:7.0

# Or locally
mongod
```

6. **Start Ganache**

Open Ganache and start a local blockchain on port 8545.

7. **Seed the database**

```bash
cd backend
npm run build
npx ts-node dist/scripts/seed.js
```

8. **Start the development servers**

Backend:
```bash
cd backend
npm run dev
```

Frontend:
```bash
cd frontend
npm run dev
```

---

## 🐳 Docker Deployment

### Using Docker Compose

```bash
docker-compose up -d
```

This will start:
- MongoDB (port 27017)
- Backend API (port 5000)
- Frontend (port 3000)
- Ganache blockchain (port 8545)

### Build Docker Images

```bash
docker build -t agriblock-backend .
docker build -t agriblock-frontend .
```

---

## 👥 User Roles & Credentials

After seeding the database, you can use these credentials:

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@agriblock.com | Password123 |
| Farmer | farmer@agriblock.com | Password123 |
| Inspector | inspector@agriblock.com | Password123 |
| Distributor | distributor@agriblock.com | Password123 |
| Retailer | retailer@agriblock.com | Password123 |
| Consumer | consumer@agriblock.com | Password123 |

---

## 📊 Supply Chain Workflow

1. **Farmer** registers crop and harvest details
2. **Inspector** verifies quality and records inspection
3. **Blockchain** transaction is generated for verification
4. **Distributor** collects product with vehicle details
5. **Transport** updates GPS location and status
6. **Retailer** receives product and generates QR code
7. **Consumer** scans QR code to view complete history

---

## 🔐 Security Features

- JWT Authentication with refresh tokens
- Role-based authorization
- Password hashing with bcrypt
- Rate limiting
- Input validation and sanitization
- Helmet security headers
- CORS configuration
- Environment variable protection

---

## 📡 API Documentation

Swagger documentation is available at:
```
http://localhost:5000/api-docs
```

### Main API Endpoints

- **Authentication**: `/api/auth/*`
- **Products**: `/api/products/*`
- **Users**: `/api/users/*`
- **Dashboard**: `/api/dashboard/*`
- **Reports**: `/api/reports/*`

---

## 🧪 Testing

### Run Backend Tests
```bash
cd backend
npm test
```

### Run Blockchain Tests
```bash
cd blockchain
npx hardhat test
```

---

## 📈 Features in Detail

### Blockchain Integration
- Smart contract deployment on Ethereum/Sepolia
- Immutable transaction recording
- Product verification on-chain
- MetaMask wallet integration
- Real-time blockchain monitoring

### QR Code System
- Automatic QR generation at retail stage
- Product verification via QR scan
- Mobile-friendly QR scanning
- Secure QR URLs

### Report Generation
- PDF report generation for all roles
- Excel export for data analysis
- Customizable report templates
- Blockchain transaction reports

### Notifications
- Real-time notifications
- Email notifications
- Role-based notification targeting
- Audit log tracking

---

## 🎨 UI Features

- Premium glassmorphism design
- Dark mode support
- Responsive layouts
- Animated components
- Interactive charts
- Timeline visualization
- Real-time updates

---

## 🌐 Deployment

### Frontend (Vercel)
```bash
cd frontend
npm run build
vercel deploy
```

### Backend (Render)
```bash
cd backend
npm run build
# Deploy to Render with MongoDB Atlas
```

### Smart Contract (Sepolia Testnet)
```bash
cd blockchain
npx hardhat run scripts/deploy.js --network sepolia
```

---

## 📝 License

This project is licensed under the MIT License.

---

## 👨‍💻 Development Team

Developed for Smart India Hackathon (SIH 25045)

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📞 Support

For support, email contact@agriblock.com or open an issue in the repository.

---

## 🙏 Acknowledgments

- Smart India Hackathon (SIH 25045)
- Open source community
- Ethereum Foundation
- MongoDB Atlas

---

**Built with ❤️ for agricultural transparency**
