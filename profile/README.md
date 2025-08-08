
# 🩸 BloodLink

**Empowering emergency blood and organ donation with real-time alerts, donor mobilization, and transparent tracking**


## 📌 Project Overview

**BloodLink** is a comprehensive emergency blood and organ donation platform designed to connect donors and recipients instantly using location-based real-time alerts. It provides transparent tracking of blood donations, gamifies donor engagement, and offers tools for hospitals and organizers to manage donation campaigns efficiently.

Developed during **CodeSprintX 2025**, in partnership with **IIT**, **Virtusa**, **IFS**, **Creative Software**, and others, BloodLink aims to save lives by making blood donation faster, smarter, and more accessible.

---

## 🌟 Key Features

- 🔔 Real-Time Donor Alerts via SMS/WhatsApp, filtered by blood group and location  
- 🩸 Live Blood Unit Tracking showing donation journey  
- 🤝 Donor Pledging System for quick emergency response  
- 🏅 Gamification: badges, streaks, leaderboards  
- 📢 Campaign Management for donation events  
- 💰 Financial Donations with transparency  
- 💡 Organ Donation Awareness and registrations  
- 📊 Hospital Dashboard with live stats  
- 📍 Event Locator using GPS  
- 🔐 Secure & GDPR Compliant integrations (Twilio, Google Maps API)

---

## 🏗️ Tech Stack

| Frontend          | Backend           | Database       | APIs & Tools            |
|-------------------|-------------------|----------------|------------------------|
| Next.js, Tailwind | Next.js  | MongoDB, Mongoose | Twilio, Google Maps API, JWT |

---

## 🚀 Getting Started

 1. **Clone the repo**

   ```bash
   git clone https://github.com/TeamSaga/BloodLink.git
   cd BloodLink
````

2. **Install dependencies**

   ```bash
   npm install
   # or
   yarn install
   ```

3. **Configure environment variables**

   Create `.env.local` and add:

   ```
   MONGODB_URI=your_mongodb_connection_string
   TWILIO_ACCOUNT_SID=your_twilio_sid
   TWILIO_AUTH_TOKEN=your_twilio_auth_token
   TWILIO_PHONE_NUMBER=your_twilio_phone_number
   GOOGLE_MAPS_API_KEY=your_google_maps_api_key
   JWT_SECRET=your_jwt_secret
   ```

4. **Run the app**

   ```bash
   npm run dev
   ```

   Visit [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🤝 Contributing

Contributions are welcome! Please:

* Fork the repo
* Create a new branch (`git checkout -b feature-name`)
* Commit your changes (`git commit -m 'Add feature'`)
* Push to the branch (`git push origin feature-name`)
* Open a Pull Request

---


**🩸 BloodLink – One Drop Can Save a Life.**

---

