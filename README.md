echo "# Loja-Digital.2.0" >> README.md 
git init 
git add README.md 
git commit -m "primeiro commit" 
git branch -M main 
git remote add origin https://github.com/joaosix0/Loja-Digital.2.0.git
 git push -u origin main<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Loja de E-books</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <h1>Minha Loja de E-books</h1>
    <nav>
      <a href="index.html">Home</a>
      <a href="sobre.html">Sobre</a>
      <a href="produtos.html">Produtos</a>
      <a href="contato.html">Contato</a>
      <a href="admin.html">Painel Admin</a>
    </nav>
  </header>

  <main>
    <h2>Destaques</h2>
    <div id="produtos-destaque" class="produtos-lista"></div>
  </main>

  <footer>
    <p>© 2025 Minha Loja de E-books</p>
  </footer>

  <script src="produtos.js"></script>
  <script>
    // Exibe os produtos em destaque (os 3 primeiros por exemplo)
    const produtosDestaqueDiv = document.getElementById("produtos-destaque");

    function mostrarDestaques() {
      const produtos = JSON.parse(localStorage.getItem("produtos")) || [];
      const destaques = produtos.slice(0, 3);

      if (destaques.length === 0) {
        produtosDestaqueDiv.innerHTML = "<p>Nenhum produto cadastrado ainda.</p>";
        return;
      }

      produtosDestaqueDiv.innerHTML = destaques.map(prod => `
        <div class="produto-card">
          <img src="${prod.imagem}" alt="${prod.titulo}" />
          <h3>${prod.titulo}</h3>
          <p>${prod.descricao}</p>
          <p><strong>R$ ${prod.preco.toFixed(2)}</strong></p>
          <a href="produtos.html">Ver mais</a>
        </div>
      `).join("");
    }

    mostrarDestaques();
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Sobre - Minha Loja de E-books</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <h1>Minha Loja de E-books</h1>
    <nav>
      <a href="index.html">Home</a>
      <a href="sobre.html">Sobre</a>
      <a href="produtos.html">Produtos</a>
      <a href="contato.html">Contato</a>
      <a href="admin.html">Painel Admin</a>
    </nav>
  </header>

  <main>
    <h2>Sobre Nós</h2>
    <p>Este é um site para venda de e-books e produtos digitais variados. Aqui você encontrará conteúdos de alta qualidade para aprimorar seus conhecimentos e habilidades.</p>
    <p>Nosso objetivo é fornecer acesso fácil e seguro aos melhores materiais digitais.</p>
  </main>

  <footer>
    <p>© 2025 Minha Loja de E-books</p>
  </footer>
</body>
</html>
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Produtos - Minha Loja de E-books</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <h1>Minha Loja de E-books</h1>
    <nav>
      <a href="index.html">Home</a>
      <a href="sobre.html">Sobre</a>
      <a href="produtos.html">Produtos</a>
      <a href="contato.html">Contato</a>
      <a href="admin.html">Painel Admin</a>
    </nav>
  </header>

  <main>
    <h2>Produtos</h2>
    <div id="produtos-lista" class="produtos-lista"></div>
  </main>

  <footer>
    <p>© 2025 Minha Loja de E-books</p>
  </footer>

  <script src="produtos.js"></script>
  <script>
    const produtosListaDiv = document.getElementById("produtos-lista");

    function mostrarProdutos() {
      const produtos = JSON.parse(localStorage.getItem("produtos")) || [];
      if (produtos.length === 0) {
        produtosListaDiv.innerHTML = "<p>Nenhum produto cadastrado ainda.</p>";
        return;
      }
      produtosListaDiv.innerHTML = produtos.map(prod => `
        <div class="produto-card">
          <img src="${prod.imagem}" alt="${prod.titulo}" />
          <h3>${prod.titulo}</h3>
          <p>${prod.descricao}</p>
          <p><strong>R$ ${prod.preco.toFixed(2)}</strong></p>
          <a href="${prod.link}" target="_blank" rel="noopener">Comprar</a>
        </div>
      `).join("");
    }

    mostrarProdutos();
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Contato - Minha Loja de E-books</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <h1>Minha Loja de E-books</h1>
    <nav>
      <a href="index.html">Home</a>
      <a href="sobre.html">Sobre</a>
      <a href="produtos.html">Produtos</a>
      <a href="contato.html">Contato</a>
      <a href="admin.html">Painel Admin</a>
    </nav>
  </header>

  <main>
    <h2>Contato</h2>
    <form id="form-contato">
      <label for="nome">Nome:</label><br />
      <input type="text" id="nome" name="nome" required /><br />

      <label for="email">Email:</label><br />
      <input type="email" id="email" name="email" required /><br />

      <label for="mensagem">Mensagem:</label><br />
      <textarea id="mensagem" name="mensagem" rows="5" required></textarea><br />

      <button type="submit">Enviar</button>
    </form>
    <p id="status"></p>
  </main>

  <footer>
    <p>© 2025 Minha Loja de E-books</p>
  </footer>

  <script>
    const form = document.getElementById("form-contato");
    const status = document.getElementById("status");

    form.addEventListener("submit", function(e) {
      e.preventDefault();
      status.textContent = "Obrigado pelo contato! Em breve retornaremos.";
      form.reset();
    });
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Painel Admin - Minha Loja de E-books</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <h1>Minha Loja de E-books</h1>
    <nav>
      <a href="index.html">Home</a>
      <a href="sobre.html">Sobre</a>
      <a href="produtos.html">Produtos</a>
      <a href="contato.html">Contato</a>
      <a href="admin.html">Painel Admin</a>
    </nav>
  </header>

  <main>
    <h2>Painel de Produtos</h2>

    <form id="form-produto">
      <label for="titulo">Título:</label><br />
      <input type="text" id="titulo" name="titulo" required /><br />

      <label for="descricao">Descrição:</label><br />
      <textarea id="descricao" name="descricao" rows="3" required></textarea><br />

      <label for="preco">Preço (R$):</label><br />
      <input type="number" id="preco" name="preco" step="0.01" required /><br />

      <label for="imagem">URL da Imagem:</label><br />
      <input type="url" id="imagem" name="imagem" required /><br />

      <label for="link">Link para compra/download:</label><br />
      <input type="url" id="link" name="link" required /><br />

      <button type="submit">Adicionar Produto</button>
    </form>

    <h3>Produtos cadastrados:</h3>
    <div id="produtos-cadastrados"></div>
  </main>

  <footer>
    <p>© 2025 Minha Loja de E-books</p>
  </footer>

  <script src="produtos.js"></script>
  <script>
    const formProduto = document.getElementById("form-produto");
    const produtosCadastradosDiv = document.getElementById("produtos-cadastrados");

    function mostrarProdutosAdmin() {
      const produtos = JSON.parse(localStorage.getItem("produtos")) || [];
      if (produtos.length === 0) {
        produtosCadastradosDiv.innerHTML = "<p>Nenhum produto cadastrado ainda.</p>";
        return;
      }
      produtosCadastradosDiv.innerHTML = produtos.map((prod, i) => `
        <div class="produto-card admin-card">
          <img src="${prod.imagem}" alt="${prod.titulo}" />
          <h4>${prod.titulo}</h4>
          <p>${prod.descricao}</p>
          <p><strong>R$ ${prod.preco.toFixed(2)}</strong></p>
          <button onclick="removerProduto(${i})">Remover</button>
        </div>
      `).join("");
    }

    function removerProduto(index) {
      const produtos = JSON.parse(localStorage.getItem("produtos")) || [];
      produtos.splice(index, 1);
      localStorage.setItem("produtos", JSON.stringify(produtos));
      mostrarProdutosAdmin();
    }

    formProduto.addEventListener("submit", e => {
      e.preventDefault();

      const novoProduto = {
        titulo: formProduto.titulo.value.trim(),
        descricao: formProduto.descricao.value.trim(),
        preco: parseFloat(formProduto.preco.value),
        imagem: formProduto.imagem.value.trim(),
        link: formProduto.link.value.trim()
      };

      if (!novoProduto.titulo || !novoProduto.descricao || !novoProduto.preco || !novoProduto.imagem || !novoProduto.link) {
        alert("Por favor, preencha todos os campos.");
        return;
      }

      const produtos = JSON.parse(localStorage.getItem("produtos")) || [];
      produtos.push(novoProduto);
      localStorage.setItem("produtos", JSON.stringify(produtos));

      formProduto.reset();
      mostrarProdutosAdmin();
      alert("Produto adicionado com sucesso!");
    });

    mostrarProdutosAdmin();
  </script>
</body>
</html>
body {
  font-family: Arial, sans-serif;
  max-width: 900px;
  margin: 0 auto;
  padding: 10px;
  background: #f5f5f5;
  color: #333;
}

header {
  background: #0057b7;
  color: white;
  padding: 15px;
  text-align: center;
}

nav a {
  color: white;
  margin: 0 12px;
  text-decoration: none;
  font-weight: bold;
}

nav a:hover {
  text-decoration: underline;
}

main {
  background: white;
  padding: 15px;
  margin-top: 15px;
  border-radius: 6px;
}

.produtos-lista {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
}

.produto-card {
  border: 1px solid #ddd;
  border-radius: 6px;
  padding: 10px;
  width: 260px;
  background: #fafafa;
  box-shadow: 1px 1px 4px rgba(0,0,0,0.1);
}

.produto-card img {
  width: 100%;
  height: 160px;
  object-fit: cover;
  border-radius: 4px;
}

.produto-card h3, .produto-card h4 {
  margin: 10px 0 6px 0;
}

.produto-card p {
  margin: 4px 0;
}

.produto-card a, .produto-card button {
  display: inline-block;
  margin-top: 8px;
  padding: 8px 12px;
  background: #0057b7;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  text-decoration: none;
  font-weight: bold;
}

.produto-card button:hover, .produto-card a:hover {
  background: #003d80;
}

.admin-card button {
  background: #c0392b;
}

.admin-card button:hover {
  background: #922b21;
}

form label {
  font-weight: bold;
}

form input[type="text"],
form input[type="number"],
form input[type="url"],
form input[type="email"],
form textarea {
  width: 100%;
  padding: 6px;
  margin-bottom: 10px;
  border-radius: 4px;
  border: 1px solid #ccc;
  box-sizing: border-box;
}
// produtos.js — apenas uma arquivo para ser incluído nas páginas que usam produtos (produtos.html, admin.html e index.html)

console.log("Arquivo produtos.js carregado.");
// Este arquivo está vazio por enquanto, pois o script principal está embutido nas páginas.
// Pode ser usado para funções comuns depois.
