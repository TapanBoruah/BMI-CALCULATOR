# ⚖️ BMI Calculator

A React web app that calculates your **Body Mass Index** in either US or metric units and shows the matching health category in a colour-coded result.

🔗 **Live demo:** https://tapanboruah.github.io/BMI-CALCULATOR/

---

## 📸 Screenshots

> Screenshots will be added here.

<!-- ![BMI Calculator](docs/screenshot.png) -->

---

## ⚙️ Features

- Switch between **US units** (feet.inches, pounds) and **metric units** (cm, kg)
- Form check: all fields (age, gender, height, weight) are required
- Shows BMI to two decimals in kg/m²
- Classifies the result into 8 WHO-style categories, from *Severe Thinness* to *Obese Class III*, each with its own colour
- One-click **Clear** to reset the form

---

## 🧰 Tech stack

React (Create React App) · JavaScript · CSS · GitHub Pages

---

## 🧠 How it works

```
BMI = weight (kg) / height (m)²
```

In US mode, height entered as `feet.inches` is converted to metres (1 in = 0.0254 m) and pounds to kilograms (× 0.454) before the formula is applied.

---

## ▶️ Run locally

```bash
git clone https://github.com/TapanBoruah/BMI-CALCULATOR.git
cd BMI-CALCULATOR
npm install
npm start          # http://localhost:3000
```

---

## 🚀 Future work

- Healthy weight range suggestion for the entered height
- Dark mode and mobile layout polish

---

## 👤 Author

**Tapan Boruah**, Mechanical Engineering, NIT Arunachal Pradesh · [GitHub](https://github.com/TapanBoruah) · [Portfolio](https://tapanboruah.vercel.app)
