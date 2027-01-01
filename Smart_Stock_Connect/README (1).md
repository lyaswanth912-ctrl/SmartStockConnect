# SmartStock Connect

AI-powered inventory management and city-level shop-to-shop B2B marketplace for small and medium-sized retailers.

## Key Capabilities

1. **Shopkeeper Registration & Verification**: Firebase Auth + Firestore shop profiles with unique generated Shop ID (`SSC-CITY-XXXX`), licence verification, and shop-isolated data.
2. **Smart Inventory Management**: Camera barcode scanning (`html5-qrcode`) + OpenFoodFacts/local catalog lookup, manual entry fallback, real-time stock tracking.
3. **Sales & Profit Tracking**: POS barcode/search checkout with atomic inventory deduction, COGS & expense tracking, and Daily/Weekly/Monthly revenue & profit charts.
4. **AI Demand Prediction**: Python FastAPI service (`ai-backend/`) analyzing historical sales velocity, predicting stockout days, recommending restock quantities with transparent explanations, and reporting insufficient data honestly rather than fabricating predictions.
5. **Expiry Alert System**: Configurable alert thresholds (Critical / Urgent / Upcoming) and strict blocking of expired items from the marketplace.
6. **City-Level Shop-to-Shop Marketplace**: Distance-prioritized (Haversine) B2B offers within the same city, mandatory actual product photograph upload (Firebase Storage), AI-suggested discounts based on shelf life, excess quantity, and sales speed.
7. **AI Offer Matching & Pop-up Alerts**: Matches buyer requirements and predicted stockouts against city offers by product identity, quantity, expiry, discount, and distance.
8. **Trust, Ratings & 7-Step Transaction Lifecycle**: Order Placed → Seller Confirmed → Handed Over → Buyer Confirms Receipt → Atomic Inventory Sync on Both Shops → Verified Seller Rating.

## Project Structure

- `src/firebase/config.js` — Firebase App, Auth, Firestore, Storage, FCM initialization
- `src/services/dataService.js` — Live Firebase + Demonstration Mode data layer
- `src/services/aiClient.js` — Python FastAPI AI client with transparent deterministic fallback
- `src/pages/` — Dashboard, Inventory, Sales & POS, Expiry Alerts, City Marketplace, AI Predictions, Transactions, Auth
- `ai-backend/` — Python FastAPI AI prediction, discount suggestion, and offer matching engine + `pytest` unit tests
- `firestore.rules`, `storage.rules`, `firestore.indexes.json` — Firebase security & index configuration

## Setup & Running Locally

### 1. Frontend (React + Vite)
```bash
npm install
cp .env.example .env   # Add your Firebase project credentials (or run in Demonstration Mode without keys)
npm run dev
```

### 2. Python AI Backend
```bash
cd ai-backend
pip install -r requirements.txt
pytest                 # Run AI engine unit tests
uvicorn main:app --reload --port 8000
```

### 3. Deploy Firebase Rules & Indexes
```bash
firebase deploy --only firestore:rules,firestore:indexes,storage
```
