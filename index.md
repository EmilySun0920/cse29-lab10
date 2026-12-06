# Hi, I'm Emily 👋

Welcome to my tiny corner of the internet, built for **CSE 29 Lab 10** using *Markdown* and <u>GitHub Pages</u>.

![a cartoon bowl of noodles with chopsticks](./images/noodles.svg)

## What's here

- 🥢 [My CSE 29 survival notes](./notes.md)
- 🍪 A fortune cookie that only knows C (scroll down)
- 🚫 [Do **not** click this link](./do-not-click.md)

## Fortune cookie

<div style="text-align:center; margin: 1.5em 0;">
  <button id="cookie" style="font-size:1.1em; padding:0.6em 1.2em; border-radius:12px; border:2px solid #c9a227; background:#fff8e1; cursor:pointer;">🥠 Crack open a fortune cookie</button>
  <p id="fortune" style="font-family:monospace; font-size:1.05em; min-height:1.5em; margin-top:1em;"></p>
</div>

<script>
  var fortunes = [
    "Segmentation fault (core dumped). Your future is also undefined.",
    "You will free() what you malloc(). Eventually. Probably.",
    "A pointer to happiness is coming your way. Do not dereference NULL.",
    "Your code compiles on the first try. (This is a fortune, not a promise.)",
    "Off-by-one errors will follow you for the rest of your l",
    "The best way to escape vim is :wq — the best way to escape finals is summer.",
    "git push --force is not a personality.",
    "Lucky numbers: 0x00, 0x1F, 0xFF, 0xDEADBEEF"
  ];
  document.getElementById("cookie").onclick = function () {
    var pick = fortunes[Math.floor(Math.random() * fortunes.length)];
    document.getElementById("fortune").textContent = "🥠 " + pick;
  };
</script>

## A secret

<details>
  <summary>Click to reveal what I learned in this lab</summary>
  <p>A website is just a folder of text files that someone else agreed to show the whole world. Markdown in, website out. ✨</p>
</details>

---

*Made with Markdown, GitHub Pages, and a suspicious amount of instant noodles.*
