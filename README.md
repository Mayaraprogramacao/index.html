<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <link rel="stylesheet" herf="style.css">
  <title>Quiz para Programadores</title>
  <meta name="description" content="Um quiz interativo para testar seus conhecimentos">
  <style>
    h1 {
      color: black;
      font size:70px;
    }
  </style>
  
</head>

<body>
<header>
  <h1>Quiz interativo para programadores</h1>
  <p>Teste seus conhecimentos em programação!</p>
</header>

<main>

<section>
  <h2>Sobre esse quiz</h2>
  <p><strong>Este quiz</strong> foi desenvolvido para testar seus conhecimentos em programação.</p>
</section>

<section>
  <h2>1. Qual linguagem é usada para estruturar páginas web?</h2>
  <form>
    <input type="radio" id="p1a" name="pergunta1" value="Python">
    <label for="p1a">Python</label><br>

    <input type="radio" id="p1b" name="pergunta1" value="HTML">
    <label for="p1b">HTML</label><br>

    <input type="radio" id="p1c" name="pergunta1" value="CSS">
    <label for="p1c">CSS</label>
  </form>
</section>

<section>
  <h2>2. Na URL https://www.google.com, "google.com" é o quê?</h2>
  <form>
    <input type="text" name="pergunta2" placeholder="Digite sua resposta...">
  </form>
</section>

<section>
  <h2>3. Escreva um exemplo de senha forte</h2>
  <form>
    <input type="password" name="pergunta3" placeholder="Digite uma senha...">
  </form>
</section>

<section>
  <h2>4. Em que ano o HTML lançou sua primeira versão?</h2>
  <form>
    <input type="date" name="pergunta4">
  </form>
</section>

<section>
  <h2>5. Quais dessas são linguagens de programação?</h2>
  <form>
    <input type="checkbox" id="js" name="pergunta5" value="JavaScript">
    <label for="js">JavaScript</label><br>

    <input type="checkbox" id="java" name="pergunta5" value="Java">
    <label for="java">Java</label><br>

    <input type="checkbox" id="html" name="pergunta5" value="HTML">
    <label for="html">HTML</label><br>

    <input type="checkbox" id="css" name="pergunta5" value="CSS">
    <label for="css">CSS</label>
  </form>
</section>

<section>
  <h2>6. Envie um arquivo HTML</h2>
  <form>
    <input type="file" name="pergunta6" accept=".html">
  </form>
</section>

<section>
  <h2>7. Qual atributo define o tipo do input?</h2>
  <form>
    <select name="pergunta7">
      <option value="id">id</option>
      <option value="type">type</option>
      <option value="placeholder">placeholder</option>
    </select>
  </form>
</section>

<section>
  <h2>Verifique suas respostas</h2>
  <details>
    <summary>Clique aqui para ver as respostas</summary>
    <ol>
      <li>HTML</li>
      <li>Domínio</li>
      <li>Senha forte com letras, números e símbolos</li>
      <li>1991</li>
      <li>JavaScript e Java</li>
      <li>Arquivo .html</li>
      <li>type</li>
    </ol>
  </details>
</section>

<section>
  <h2>Tabela de Pontuação</h2>
  <table border="1">
    <thead>
      <tr>
        <th>Pontuação</th>
        <th>Avaliação</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>0–2</td>
        <td>Continue estudando!</td>
      </tr>
      <tr>
        <td>3–4</td>
        <td>Bom progresso!</td>
      </tr>
      <tr>
        <td>5–7</td>
        <td>Excelente!</td>
      </tr>
    </tbody>
    <tfoot>
      <tr>
        <td colspan="2">Boa sorte na próxima!</td>
      </tr>
    </tfoot>
  </table>
</section>

</main>

<footer>
  <p class="paragrafo-footer">&copy; 2026 - Quiz para Programadores</p>
</footer>

</body>
</html>