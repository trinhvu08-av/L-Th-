<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title> Chúc pé Luccy buổi sáng Thứ 7 zui zẻ, hỏng quạo nà:3 💌</title>
<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #ffb6c1, #ffe4e1, #ffc0cb);
    font-family: 'Segoe UI', sans-serif;
    overflow: hidden;
}

.container {
    text-align: center;
    position: relative;
}

h2 {
    color: #d6336c;
    margin-bottom: 35px;
}

.envelope {
    position: relative;
    width: 300px;
    height: 190px;
    background: #ff6b81;
    margin: auto;
    cursor: pointer;
    border-radius: 5px;
    transition: 0.5s;
}

.envelope::before {
    content: "";
    position: absolute;
    top: 0;
    left: 0;
    border-left: 150px solid transparent;
    border-right: 150px solid transparent;
    border-top: 110px solid #ff8fa3;
    transform-origin: top;
    transition: 0.8s;
    z-index: 3;
}

.envelope.open::before {
    transform: rotateX(180deg);
    z-index: 0;
}

.envelope::after {
    content: "💗";
    position: absolute;
    top: 75px;
    left: 135px;
    font-size: 30px;
    z-index: 4;
}

.letter {
    position: absolute;
    width: 270px;
    height: 160px;
    background: white;
    left: 15px;
    top: 10px;
    border-radius: 8px;
    padding: 20px;
    transition: 1s;
    opacity: 0;
    z-index: 2;
    overflow-y: auto;
    color: #d6336c;
    line-height: 1.7;
}

.envelope.open .letter {
    top: -220px;
    height: 260px;
    opacity: 1;
}

button {
    margin-top: 35px;
    border: none;
    background: #e84370;
    color: white;
    padding: 12px 25px;
    border-radius: 25px;
    cursor: pointer;
    font-size: 16px;
    box-shadow: 0 5px 15px #e8437066;
}

button:hover {
    transform: scale(1.08);
}

.heart {
    position: fixed;
    bottom: -30px;
    animation: fly 5s linear forwards;
    pointer-events: none;
}

@keyframes fly {
    0% {
        transform: translateY(0) rotate(0);
        opacity: 1;
    }
    100% {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}
</style>
</head>

<body>
<div class="container">
    <h2>💌 Chúc pé Luccy buổi sáng Thứ 7 zui zẻ, hỏng quạo nà:3 💌</h2>

    <div class="envelope" id="envelope">
        <div class="letter">
            <h3>Gửi emmm ❤️</h3>
            <p>
                Anh Dũ iu chúc bé Luccy có một ngày thứ 7 tràn đầy năng lượng nèk.
                <br><br>
                Mỗi ngày ah đều nhớ đến em, ngay cả khi đi học cũng zạy hicc;-;.
                <br><br>
                Nhưng mà mấy nay em bị tới tháng nên em rất là khó trong việc đi lại và sinh hoạt, và anh cũng không biết em có bận gì hong nhưng mà thấy em ít nhắn hơn, có lẻ là em đang ngủ nên anh cũng khỏn làm phiền giấc của em. .
                <br><br>
                <b>Đây là lá thư nhỏ nhoi để em biết rằng là tuy ở khoảng cách bao nhiu thì a vẫn nghĩ tới emm! 💗</b>
                <b>Tụm biệt emm nhén, nay anh đi chơi với anh họ của anh nên là nếu em có rảnh thì có thể nhắn choo anh, miễn là em không phớ lợt tin nhắn của anh, còn nếu mà cảm thấy bận quá thì em có thể voice hoặc nhắn lại anh để anh biết nhé!</b>
                <b> êu iuu</b>
             </p>
        </div>
    </div>

    <button onclick="toggleLetter()">
        Mở lá thư ❤️
    </button>
</div>

<script>
const envelope = document.getElementById("envelope");

function toggleLetter() {
    envelope.classList.toggle("open");
}

function createHeart() {
    const heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = ["❤️","💗","💕","💖","🌸"][
        Math.floor(Math.random() * 5)
    ];
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = (15 + Math.random() * 25) + "px";
    heart.style.animationDuration = (3 + Math.random() * 4) + "s";

    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 7000);
}

setInterval(createHeart, 400);
</script>
</body>
</html>
