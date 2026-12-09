# LP Neon

Recriação, para fins de estudo, da landing page do banco digital **Neon**: conta digital gratuita, cartão sem anuidade, Neon Pejota e depoimentos de clientes.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?style=flat&logo=sass&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## Demonstração

🔗 **Site no ar:** https://lp-neon-orpin.vercel.app

> Projeto de estudo, sem vínculo com o banco Neon.

## O que tem na página

- **Hero** — "A conta digital certa para cuidar bem do seu dinheiro", com botões para baixar o app;
- **Produtos** — cartão de crédito sem anuidade, transferências sem taxas e investimentos que rendem mais que a poupança;
- **Neon Pejota** — contas digitais PJ gratuitas;
- **Depoimentos** — carrossel com avaliações de clientes;
- **Conta digital** — cartão Visa internacional, zero mensalidade e investimento.

## Tecnologias

- **HTML5** — estrutura da página (`index.html`);
- **SCSS** — estilos organizados em parciais na pasta `scss/`, compilados em `css/main.css`;
- **Swiper** — carrossel de depoimentos, carregado via CDN.

## Como visualizar

É um site estático, sem build nem dependências para instalar. Basta abrir o arquivo `index.html` no navegador, ou servir a pasta localmente:

```bash
# na raiz do projeto
python3 -m http.server 8000
# depois abra http://localhost:8000
```

> Para alterar os estilos, edite os arquivos em `scss/` e recompile para `css/main.css`.

## Estrutura de pastas

```
├── index.html        # Página da landing page
├── css/
│   └── main.css      # CSS compilado a partir do SCSS
├── scss/             # Estilos-fonte (variáveis, grid, header, home, footer...)
├── img/              # Imagens e ícones da página
└── README.md
```
