<script>
  let message = "Варя, любимая моя! С днём Святого Валентина! Пойдёшь со мной на свидание 17 февраля в 20:30?";

  function accept() {
    alert("Ура! Я так счастлив 💕");
    message = "Варя согласилась! 💖 Жду тебя 17 февраля в 20:30!";
  }

  function reject() {
    alert("Жаль, но всё равно люблю тебя 💌");
    message = "Варя сказала 'нет', но любовь остаётся 💔";
  }
</script>

<style>
  body {
    font-family: 'Arial', sans-serif;
  }

  .card {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    margin-top: 100px;
    background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    padding: 40px;
    border-radius: 20px;
    color: white;
    max-width: 500px;
    margin-left: auto;
    margin-right: auto;
    box-shadow: 0 8px 30px rgba(0,0,0,0.3);
  }

  .buttons {
    margin-top: 30px;
  }

  button {
    padding: 10px 20px;
    font-size: 1.2em;
    border: none;
    border-radius: 10px;
    margin: 0 10px;
    cursor: pointer;
    transition: transform 0.2s, opacity 0.2s;
  }

  button.accept {
    background: #4CAF50;
    color: white;
  }

  button.reject {
    background: #f44336;
    color: white;
  }

  button:hover {
    transform: scale(1.1);
    opacity: 0.9;
  }
</style>

<div class="card">
  <p>{message}</p>
  <div class="buttons">
    <button class="accept" on:click={accept}>Да, конечно! 💖</button>
    <button class="reject" on:click={reject}>Увы, не получится 😢</button>
  </div>
</div>
