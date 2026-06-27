<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nepali EMI Calculator</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">
    <h2>🇳🇵 EMI Calculator (NPR)</h2>

    <label>Loan Amount (रु)</label>
    <input type="number" id="loanAmount" placeholder="500000">

    <label>Annual Interest Rate (%)</label>
    <input type="number" id="interestRate" placeholder="10">

    <label>Loan Tenure (Years)</label>
    <input type="number" id="loanYears" placeholder="5">

    <button onclick="calculateEMI()">Calculate EMI</button>

    <div class="result">
        <p><strong>Monthly EMI:</strong> <span id="emi">रु 0</span></p>
        <p><strong>Total Interest:</strong> <span id="interest">रु 0</span></p>
        <p><strong>Total Payment:</strong> <span id="total">रु 0</span></p>
    </div>
</div>

<script src="script.js"></script>
</body>
</html>