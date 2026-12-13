<div align="center">

# Memory — Restaurante 

### *Cada prato, uma melodia para lembrar.*

Landing page de um restaurante de alta gastronomia inspirado na música clássica, desenvolvida com **HTML5 e CSS3 puros**, a partir de um design system criado no **Figma**.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Preview](#preview)
- [Conceito e identidade](#conceito-e-identidade)
- [Planejamento no Figma](#planejamento-no-figma)
- [Seções da página](#seções-da-página)
- [Design system](#design-system)
- [Tecnologias](#tecnologias)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Como executar](#como-executar)
- [Boas práticas aplicadas](#boas-práticas-aplicadas)
- [Fluxo de trabalho e commits](#fluxo-de-trabalho-e-commits)
- [Possíveis evoluções](#possíveis-evoluções)
- [Autora](#autora)

---

## Sobre o projeto

O **Memory** é um restaurante fictício de alta gastronomia onde cada noite é regida como um recital particular. A proposta do site é traduzir essa experiência para o digital: uma interface escura, elegante e intimista, em que o **sabor** e a **música** se encontram.

Este projeto foi desenvolvido como atividade acadêmica com o objetivo de **construir uma página web completa do zero**, partindo de um protótipo de alta fidelidade no Figma e chegando a um código semântico, organizado e fiel ao design, usando apenas **HTML e CSS**.

**Objetivos de aprendizagem**

- Transformar um layout do Figma em código com fidelidade visual.
- Estruturar a página com HTML semântico.
- Organizar estilos com variáveis CSS (design tokens) e reset global.
- Trabalhar com tipografia, cores, espaçamentos e componentes reutilizáveis.
- Versionar o projeto com Git e GitHub usando commits padronizados.

---

## Preview

| Hero | Cardápio |
| :---: | :---: |
| ![Hero](./docs/hero.png) | ![Cardápio](./docs/cardapio.png) |

| Reservas | Rodapé |
| :---: | :---: |
| ![Reservas](./docs/reservas.png) | ![Rodapé](./docs/rodape.png) |

**Site publicado:** [nohanaassis-ui.github.io/memory](https://nohanaassis-ui.github.io/memory/)
**Protótipo no Figma:** [Abrir no Figma](https://www.figma.com/design/h3HGNsCYDfGrkHnrNzycEq/Memory---Landing-Page?node-id=2001-2&t=KMkz9q5wgtPXu83G-1)

---

## Conceito e identidade

A identidade do Memory gira em torno de uma ideia: **uma refeição é uma composição musical**. Por isso os pratos têm nomes de termos da música clássica (prelúdio, sonata, concerto, allegro, noturno), e o cardápio é apresentado como uma sequência de movimentos, como em uma sinfonia.

| Prato | Inspiração musical |
| :--- | :--- |
| **Prelúdio de Burrata** | Abertura da refeição |
| **Sonata de Risoto** | Composição clássica em movimentos |
| **Allegro de Salmão** | Andamento vivo e leve |
| **Concerto de Filé** | Prato principal, o solista da noite |
| **Noturno de Chocolate** | Final suave e intimista |
| **Crescendo Vermelho** | Encerramento com frutas vermelhas |

O clima visual foi pensado para lembrar uma casa de concerto: fundo preto, detalhes em dourado, tipografia serifada elegante, bordas finas e muito espaço negativo.

---

## Planejamento no Figma

Antes de escrever o código, o projeto foi planejado em quatro etapas no Figma:

1. **Brainstorm:** pesquisa de referências visuais de restaurantes de alta gastronomia, para definir o clima, as cores e o estilo do projeto.
2. **Style Guide:** cores, tipografia, componentes e espaçamentos, que deram origem às variáveis do `global.css`.
3. **Wireframe:** estrutura da página em baixa fidelidade, montada sobre o grid de 12 colunas.
4. **Protótipo de Alta Fidelidade:** o layout final, usado como referência para a implementação.

### Brainstorm

![Brainstorm](./docs/brainstorm.png)

> Imagens de referência de sites de terceiros, usadas apenas como inspiração visual durante a pesquisa.

### Style Guide

![Style Guide](./docs/style-guide.png)

### Wireframe e Protótipo de Alta Fidelidade

| Wireframe | Protótipo de Alta Fidelidade |
| :---: | :---: |
| ![Wireframe](./docs/wireframe.png) | ![Protótipo de Alta Fidelidade](./docs/prototipo.png) |

---

## Seções da página

1. **Header / Navegação:** logotipo *Memory* em fonte manuscrita e menu com Início, Cardápio, Sobre e Contato.
2. **Hero:** chamada principal *"Cada prato, uma melodia para lembrar."*, texto de apresentação, botão **Ver cardápio** e ilustração de violino sobre fundo de cortina.
3. **Sobre:** *"Onde a música encontra o sabor"*, com foto do salão, texto institucional e três diferenciais: ingredientes frescos, ambiente intimista e menu autoral.
4. **Nossos Destaques:** *"Um menu em três movimentos"*, com **6 cards de pratos** em duas fileiras de três (categoria, nome, descrição e preço).
5. **Reservas:** formulário com nome, e-mail, telefone, data, horário, número de pessoas e observações, ao lado da programação de **noites de música ao vivo**:
   - Quinta · Quarteto de cordas
   - Sexta · Piano e jazz
   - Sábado · Violino solo
6. **Rodapé:** marca, navegação, contato e horários (Ter a Dom, 18h às 23h) e redes sociais (Instagram, Facebook e WhatsApp).

---

## Design system

Todo o visual foi definido no Figma antes de qualquer linha de código e depois traduzido para **variáveis CSS** no arquivo `global.css`.

### Paleta de cores

| Papel | Token | Hex |
| :--- | :--- | :--- |
| Primária (dourado) | `color-gold-500` | `#C9A96E` |
| Secundária | `color-black-900` | `#000000` |
| Secundária | `color-black-800` | `#0A0A0A` |
| Secundária | `color-black-700` | `#111111` |
| Neutra | `color-white-100` | `#FFFFFF` |
| Neutra | `color-gray-300` | `#BDBDBD` |
| Neutra | `color-gray-500` | `#8A8A8A` |

### Tipografia

| Uso | Fonte | Peso / tamanho |
| :--- | :--- | :--- |
| Logotipo | Pinyon Script | Regular · 44px |
| Títulos (h1–h6), botões, preços e títulos de card | Cormorant Garamond | Regular / Medium |
| Corpo, legendas, navegação e *overlines* | Montserrat | Light |

Escala de títulos: **h1 72px · h2 40px · h3 28px · h4 24px**, com hierarquia reduzida nos demais níveis.

### Componentes

- **Botões:** `primary-outline`, `secondary-outline` e `primary-filled` (dourado sólido).
- **Campos de formulário:** estilo *underline*, com rótulo em caixa alta.
- **Card de prato:** imagem, categoria em dourado, título, descrição, divisor e preço.
- **Logo:** *wordmark* em script.

### Grid e espaçamento

- Grid de **12 colunas**, largura de **1440px**, margem de **80px** e *gap* de **32px**.
- Bordas de **1px sólido** `#8A8A8A` e **raio 0** (cantos retos).
- Escala de espaçamento: `8 · 16 · 24 · 32 · 48 · 80`.

---

## Tecnologias

| Tecnologia | Uso |
| :--- | :--- |
| **HTML5** | Estrutura semântica da página |
| **CSS3** | Estilização, variáveis, Flexbox e Grid |
| **Google Fonts** | Cormorant Garamond, Montserrat e Pinyon Script |
| **Figma** | Protótipo e design system |
| **Git e GitHub** | Versionamento e hospedagem do código |
| **VS Code** | Editor de código |

---

## Estrutura do projeto

```text
memory/
├── index.html
├── docs/                         # Prints e wireframe usados no README
└── src/
    ├── assets/
    │   └── imagens/
    │       ├── burrata.jpeg      # Prato: Prelúdio de Burrata
    │       ├── risoto.jpeg       # Prato: Sonata de Risoto
    │       ├── salmao.jpeg       # Prato: Allegro de Salmão
    │       ├── file.jpeg         # Prato: Concerto de Filé
    │       ├── petigato.jpeg     # Prato: Noturno de Chocolate
    │       ├── vermelhas.jpeg    # Prato: Crescendo Vermelho
    │       ├── salao.jpeg        # Foto do salão (seção Sobre)
    │       ├── cortina.jpeg      # Fundo do hero
    │       ├── violino.png       # Ilustração do hero
    │       └── icon.*.png        # Ícones (calendário, menu, nota, folha,
    │                             #         mensagem, Instagram e Facebook)
    └── styles/
        ├── global.css            # Variáveis (design tokens) e reset
        └── style.css             # Layout e estilos dos componentes
```

**Separação de responsabilidades**

- `global.css`: cores, fontes, espaçamentos e reset. É a base de todo o projeto.
- `style.css`: estilos de cada seção e componente, consumindo as variáveis do `global.css`.
- `index.html`: apenas estrutura e conteúdo.

---

## Como executar

Não é necessário instalar nada: o projeto é 100% estático.

```bash
# 1. Clone o repositório
git clone https://github.com/nohanaassis-ui/memory.git

# 2. Entre na pasta do projeto
cd memory

# 3. Abra o index.html no navegador
```

**Opção recomendada:** abra a pasta no **VS Code** e use a extensão **Live Server** (botão direito em `index.html` e *Open with Live Server*) para ver as alterações em tempo real.

---

## Boas práticas aplicadas

- **HTML semântico** (`header`, `nav`, `main`, `section`, `footer`) para melhor acessibilidade e SEO.
- **Design tokens** com variáveis CSS, o que facilita a manutenção e mudanças de tema.
- **Reset global** para padronizar a renderização entre navegadores.
- **Separação de estilos** entre base global e estilos de componentes.
- **Nomes de classes descritivos** e consistentes.
- **Fidelidade ao Figma:** cores, fontes, espaçamentos e componentes seguem o protótipo.
- **Commits semânticos** (Conventional Commits) com histórico limpo e legível.

---

## Fluxo de trabalho e commits

O desenvolvimento foi feito em etapas incrementais, com commits padronizados pelos prefixos `chore`, `feat`, `style` e `fix`:

| Tipo | Commit |
| :--- | :--- |
| `chore` | Add global css variables and reset |
| `feat` | Add semantic HTML structure in index.html |
| `feat` | Add restaurant images and icons |
| `style` | Add full layout styling in style.css |
| `fix` | Save CSS files and fix WhatsApp icon |
| `style` | Update button typography to Cormorant Garamond and fix date icon |
| `style` | Fix button typography, calendar icon and live music text weight |

---

## Possíveis evoluções

- [ ] Validação do formulário de reservas com JavaScript.
- [ ] Integração com um back-end ou serviço de e-mail para confirmar reservas.
- [ ] Animações suaves ao rolar a página.
- [ ] Página completa de cardápio com filtros por categoria.
- [ ] Otimização de imagens (WebP) para carregamento mais rápido.
- [ ] Melhorias adicionais de acessibilidade (contraste, navegação por teclado, ARIA).

---

## Autora

Desenvolvido por **Nohana Assis**.

[![GitHub](https://img.shields.io/badge/GitHub-nohanaassis--ui-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nohanaassis-ui)

---

<div align="center">

© 2026 Memory Restaurante. Projeto fictício desenvolvido para fins educacionais.

</div>
