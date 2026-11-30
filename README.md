# Pet&Style — Loja para Pets

Página inicial de uma loja fictícia para pets, criada para a atividade de Tailwind CSS da EBAC. A identidade combina verde profundo, lima, tons suaves e um catálogo ilustrado.

**Repositório público:** https://github.com/math-giannotti18/petstyle-loja-virtual

## Abrir o projeto

Abra `index.html` no navegador ou utilize o Live Server do VS Code. Não é preciso instalar pacotes ou compilar arquivos. O Tailwind é carregado via Play CDN, conforme o enunciado, e requer conexão com a internet.

```html
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
```

As cores e a fonte da identidade estão definidas com `@theme` no HTML. O layout e os estados de interação são feitos com classes utilitárias, sem folha de estilos externa.

## Seções e requisitos

- **Header:** logotipo fictício e navegação com Flexbox. No celular, o botão abre e fecha o menu; escolher uma seção ou pressionar Escape também fecha o menu.
- **Hero:** chamada principal, botão para o catálogo e fotografia local de um golden retriever.
- **Produtos:** quatro cards com ilustrações locais em SVG, preços fictícios e links para contato.
- **Depoimentos:** três relatos claramente identificados como fictícios.
- **Contato:** e-mail, telefone e formulário com nome, e-mail e mensagem.

## Tailwind e responsividade mobile-first

- `flex`, `flex-col`, `items-center`, `justify-between`, `gap-*` e `flex-wrap` organizam o menu e os componentes.
- O catálogo usa `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4`.
- O Hero e o Contato passam de uma para duas colunas com `lg:grid-cols-2`.
- `sm:`, `md:` e `lg:` adaptam navegação, espaçamentos, tipografia e distribuição dos elementos.
- Utilitários de cor, espaçamento, tipografia, bordas, raios e sombras constroem toda a identidade visual.
- Estados `hover:`, `focus-visible:` e `motion-reduce:` preservam interação, foco acessível e preferência por movimento reduzido.
- Dimensões de imagens, textos alternativos, labels e link para pular a navegação complementam a acessibilidade.

## Formulário e catálogo demonstrativos

O formulário utiliza validação HTML nativa e JavaScript para rejeitar campos de texto preenchidos apenas com espaços. Um preenchimento válido exibe uma confirmação informando que nenhuma mensagem foi enviada. Editar um campo limpa essa confirmação. Não há backend, envio ou armazenamento de dados.

Os botões “Consultar” levam ao contato. Não há carrinho, checkout nem venda real. Produtos, preços, depoimentos, e-mail e telefone são fictícios. O domínio `.example` é reservado para demonstrações.

## Arquivos

```text
index.html                       # HTML, Tailwind via CDN, tema e interações
imagens/
  hero-cachorro.jpg               # Fotografia do Hero
  peitoral.svg                   # Ilustração do peitoral
  comedouro.svg                   # Ilustração do comedouro
  bolinha.svg                     # Ilustração do brinquedo
  caminha.svg                     # Ilustração da caminha
prints/
  celular-375.png
  tablet-768.png
  desktop-1440.png
  home-desktop.png
  menu-celular.png
```

## Testes realizados

Página conferida no Chrome em **375 × 812**, **768 × 1024** e **1440 × 900**:

- Tailwind via CDN carregado e utilitários aplicados.
- Quatro cards em uma, duas e quatro colunas, respectivamente.
- Nenhuma rolagem horizontal; imagens carregadas e destinos das âncoras válidos.
- Menu abre, fecha por link e fecha por Escape, devolvendo o foco ao botão.
- Campos vazios, e-mail inválido e texto composto apenas por espaços rejeitados.
- Preenchimento válido mostra a confirmação demonstrativa; edição limpa a mensagem.
- Nenhum erro de execução JavaScript registrado nos testes.

## Imagens para anexar na EBAC

Cinco prints estão prontos na pasta `prints/`. Anexe os PNGs no campo de upload da plataforma, junto com o link do repositório. Não é necessário enviar dez imagens: esse é apenas o limite máximo.

- [Celular — página inteira](prints/celular-375.png)
- [Tablet — página inteira](prints/tablet-768.png)
- [Desktop — página inteira](prints/desktop-1440.png)
- [Home no desktop](prints/home-desktop.png)
- [Menu aberto no celular](prints/menu-celular.png)

## Referências visuais e técnicas

Fotografia do Hero: [Unsplash](https://images.unsplash.com/photo-1552053831-71594a27632d). As ilustrações vetoriais do catálogo e o símbolo da marca fazem parte dos arquivos do projeto e representam produtos fictícios.

Documentação: [Tailwind Play CDN](https://tailwindcss.com/docs/installation/play-cdn) e [design responsivo](https://tailwindcss.com/docs/responsive-design).
