

*<!DOCTYPE html>*

*<html>*

*<head>*

*<title>Christmas Surprise 🎄</title>*



*<style>*

*\* {*

&#x20; *box-sizing: border-box;*

*}*



*body {*

&#x20; *margin: 0;*

&#x20; *font-family: Georgia, serif;*

&#x20; *background: #102d25;*

&#x20; *color: #fff5df;*

&#x20; *text-align: center;*

*}*



*.screen {*

&#x20; *min-height: 100vh;*

&#x20; *display: flex;*

&#x20; *flex-direction: column;*

&#x20; *justify-content: center;*

&#x20; *align-items: center;*

&#x20; *padding: 35px 20px;*

*}*



*.hidden {*

&#x20; *display: none !important;*

*}*



*h1 {*

&#x20; *color: #e8c77e;*

&#x20; *font-size: 38px;*

*}*



*p {*

&#x20; *font-size: 19px;*

&#x20; *line-height: 1.7;*

&#x20; *max-width: 600px;*

*}*



*button {*

&#x20; *background: #a93632;*

&#x20; *color: white;*

&#x20; *border: none;*

&#x20; *padding: 15px 28px;*

&#x20; *border-radius: 30px;*

&#x20; *font-size: 16px;*

&#x20; *cursor: pointer;*

&#x20; *margin-top: 25px;*

*}*



*button:hover {*

&#x20; *background: #c44b43;*

&#x20; *transform: scale(1.05);*

*}*



*.gallery {*

&#x20; *display: grid;*

&#x20; *grid-template-columns: repeat(2, 1fr);*

&#x20; *gap: 15px;*

&#x20; *max-width: 650px;*

&#x20; *width: 100%;*

&#x20; *margin-top: 25px;*

*}*



*.gallery img {*

&#x20; *width: 100%;*

&#x20; *height: 200px;*

&#x20; *object-fit: cover;*

&#x20; *border-radius: 12px;*

&#x20; *border: 2px solid #e8c77e;*

*}*



*@media(max-width: 500px) {*

&#x20; *h1 {*

&#x20;   *font-size: 29px;*

&#x20; *}*



&#x20; *.gallery img {*

&#x20;   *height: 145px;*

&#x20; *}*

*}*

*</style>*

*</head>*



*<body>*



*<!-- SCREEN 1 -->*



*<div id="welcome" class="screen">*



&#x20; *<h1>OPEN YOUR GIFT 🎁</h1>*



&#x20; *<p>*

&#x20;   *Look what one unemployed person created*

&#x20;   *to test your intelligence.*

&#x20; *</p>*



&#x20; *<p>*

&#x20;   *Now open your gift, kiddooooo 😭*

&#x20; *</p>*



&#x20; *<button onclick="openGift()">*

&#x20;   *OPEN IT ALREADY 🙄*

&#x20; *</button>*



*</div>*





*<!-- SCREEN 2 -->*



*<div id="blessing" class="screen hidden">*



&#x20; *<h1>WELL WELL WELL...</h1>*



&#x20; *<p>*

&#x20;   *WOWWW! You've been selected to receive*

&#x20;   *a blessing from ME on the occasion of Christmas.*

&#x20; *</p>*



&#x20; *<p>*

&#x20;   *YEAHHH, YOU'RE SO LUCKY I SEE 😭*

&#x20; *</p>*



&#x20; *<p>*

&#x20;   *Not everyone gets this privilege, you know.*

&#x20; *</p>*



&#x20; *<p>*

&#x20;   *NVM. HAPPY CHRISTMAS, KIDDOOO! 🎄*

&#x20; *</p>*



&#x20; *<button onclick="showPhotos()">*

&#x20;   *NEXT ➜*

&#x20; *</button>*



*</div>*





*<!-- SCREEN 3 -->*



*<div id="photos" class="screen hidden">*



&#x20; *<h1>THE EVIDENCE 📸</h1>*



&#x20; *<p>Some random pictures because why not.</p>*



&#x20; *<div class="gallery">*



&#x20;   *<img src="https://media.makeameme.org/created/give-me-5baab1.jpg?utm\_source=chatgpt.com" alt="Photo 1">*



&#x20;   *<img src="https://memezila.com/wp-content/Merry-christmas-everyone-cat-meme-8488.png?utm\_source=chatgpt.com" alt="Photo 2">*



&#x20;   *<img src="https://veryfunnypics.eu/wp-content/uploads/2016/12/funny-pictures-cat-sings-jingle-bells.jpg?utm\_source=chatgpt.com" alt="Photo 3">*



&#x20;   *<img src="https://crusadernews.com/wp-content/uploads/2018/12/christmas-tree-o-christmas-tree-your-ornaments-are-history-funny-merry-memes.png?utm\_source=chatgpt.com" alt="Photo 4">*



&#x20; *</div>*



&#x20; *<h2>THAT'S IT. YOU CAN LEAVE NOW. 🫡</h2>*



&#x20; *<p>Hope you have a great Christmas!! 🎄</p>*



&#x20; *<p>Made by one unemployed genius. Byeee.</p>*



*</div>*





*<script>*



*function openGift() {*

&#x20; *document.getElementById("welcome").classList.add("hidden");*

&#x20; *document.getElementById("blessing").classList.remove("hidden");*

*}*



*function showPhotos() {*

&#x20; *document.getElementById("blessing").classList.add("hidden");*

&#x20; *document.getElementById("photos").classList.remove("hidden");*

*}*



*</script>*



*</body>*

*</html>*



