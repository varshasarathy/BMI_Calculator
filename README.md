# EX 06 BMI Calculator
## Name : VARSHA SARATHI
## Reg no: 212223040233
## AIM
To create a BMI calculator using React Router 

## ALGORITHM
### STEP 1 State Initialization
Manage the current page (Home or Calculator) using React Router.

### STEP 2 User Input
Accept weight and height inputs from the user.

### STEP 3 BMI Calculation
Calculate the BMI based on user input.

### STEP 4 Categorization
Classify the BMI result into categories (Underweight, Normal weight, Overweight, Obesity).

### STEP 5 Navigation
Navigate between pages using React Router.

## PROGRAM
### App.jsx
```
import React, { useState } from "react";
import { Routes, Route, Link } from "react-router-dom";

function Home() {
  return (
    <div className="container">
      <h1>BMI Calculator</h1>
      <p>Calculate your Body Mass Index easily.</p>
      <Link className="button" to="/calculator">Open Calculator</Link>
    </div>
  );
}

function Calculator() {
  const [weight, setWeight] = useState("");
  const [height, setHeight] = useState("");
  const [bmi, setBmi] = useState(null);
  const [category, setCategory] = useState("");

  function calculateBMI() {
    const w = Number(weight);
    const h = Number(height) / 100;

    if (w <= 0 || h <= 0 || !weight || !height) {
      setBmi(null);
      setCategory("Please enter valid weight and height.");
      return;
    }

    const value = w / (h * h);
    setBmi(value.toFixed(2));

    if (value < 18.5) setCategory("Underweight");
    else if (value < 25) setCategory("Normal weight");
    else if (value < 30) setCategory("Overweight");
    else setCategory("Obesity");
  }

  return (
    <div className="container">
      <h1>BMI Calculator</h1>
      <div className="calculator">
        <label>Weight (kg)</label>
        <input
          type="number"
          value={weight}
          onChange={(e) => setWeight(e.target.value)}
          placeholder="Enter your weight"
        />

        <label>Height (cm)</label>
        <input
          type="number"
          value={height}
          onChange={(e) => setHeight(e.target.value)}
          placeholder="Enter your height"
        />

        <button onClick={calculateBMI}>Calculate BMI</button>

        {category && (
          <div className="result">
            {bmi !== null && <h2>Your BMI: {bmi}</h2>}
            <p>{category}</p>
          </div>
        )}
      </div>
      <Link to="/" className="back">Back to Home</Link>
    </div>
  );
}

function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/calculator" element={<Calculator />} />
    </Routes>
  );
}

export default App;
```
## Style.css
```
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #eef2f7;
  color: #222;
}

.container {
  max-width: 520px;
  margin: 70px auto;
  padding: 30px;
  text-align: center;
  background: white;
  border-radius: 12px;
  box-shadow: 0 3px 14px rgba(0, 0, 0, 0.12);
}

h1 {
  color: #2457a6;
}

.calculator {
  display: flex;
  flex-direction: column;
  text-align: left;
  gap: 12px;
  margin-top: 25px;
}

label {
  font-weight: bold;
}

input {
  padding: 12px;
  border: 1px solid #bbb;
  border-radius: 6px;
  font-size: 16px;
}

button, .button {
  display: inline-block;
  margin-top: 12px;
  padding: 12px 18px;
  border: none;
  border-radius: 6px;
  background: #2457a6;
  color: white;
  font-size: 16px;
  text-decoration: none;
  cursor: pointer;
  text-align: center;
}

button:hover, .button:hover {
  background: #173d78;
}

.result {
  margin-top: 15px;
  padding: 12px;
  background: #e8f1ff;
  border-radius: 8px;
  text-align: center;
}

.back {
  display: inline-block;
  margin-top: 20px;
  color: #2457a6;
  text-decoration: none;
}
```
### main.jsx
~~~
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import App from "./App";
import "./style.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <BrowserRouter>
    <App />
  </BrowserRouter>
);
~~~
## Output :

<img width="1440" height="900" alt="Screenshot 2026-11-28 at 2 59 51 PM" src="https://github.com/user-attachments/assets/36ce186a-ddfe-41a6-9b4c-6599ed62ab02" />
<img width="1440" height="900" alt="Screenshot 2026-11-28 at 2 59 40 PM" src="https://github.com/user-attachments/assets/0770e83a-8128-4e38-ba91-bd66b0852bd6" />



## Result :
The program for creating BMI Calculator using React Router is executed successfully.
