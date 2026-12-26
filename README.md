
<!DOCTYPE html>

<html lang="ar" dir="rtl">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>شموخ الملكة</title>

    <link rel="stylesheet" href="style.css">

</head>

<body>

    <div class="container">

        <h1 id="title">👑</h1>

        <p id="message">اضغط هنا واكتشف المفاجأة</p>

        <button onclick="showMessage()">اضغط هنا</button>

    </div>

    <script src="script.js"></script>

</body>

</html>



body {
    background: linear-gradient(135deg, #1a1028, #6b3c75);
    color: white;
    font-family: Arial, sans-serif;
    text-align: center;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
}

.container {
    padding: 40px;
}

h1 {
    font-size: 55px;
    color: gold;
}

p {
    font-size: 25px;
}

button {
    background: gold;
    color: #28152f;
    border: none;
    padding: 15px 30px;
    border-radius: 25px;
    font-size: 18px;
    cursor: pointer;
}



function showMessage() {
    document.getElementById("title").innerHTML = "👑 شموخ الملكة 👑";

    document.getElementById("message").innerHTML =
        "مو أي شموخ.. هذا شموخ الملوك ✨";
}
