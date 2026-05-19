# Análise de Interface — Razer Brasil

## 1. Introdução

Esta atividade tem como objetivo analisar uma interface web aplicando os cinco planos da Experiência do Usuário propostos por Jesse James Garrett (Estratégia, Escopo, Estrutura, Esqueleto e Superfície) e produzir um wireframe representando a estrutura da tela analisada.

**Site analisado:** Razer Brasil — Loja oficial
**Link:** [https://www.razer.com/br-pt](https://www.razer.com/br-pt)
**Data da análise:** 08/05/2026

A Razer é uma marca global voltada para o público gamer, com forte presença no Brasil através do seu site oficial. A página inicial foi escolhida como objeto de estudo por concentrar uma grande diversidade de elementos típicos de e-commerces especializados — navegação multinível, banners promocionais, grade de produtos em destaque, rodapé denso com múltiplas seções e identidade visual fortemente associada ao universo gamer. Esses elementos tornam a tela um caso rico para analisar como decisões de UX se materializam em uma interface comercial.

---

## 2. Sobre a interface

### 2.1. Screenshot da tela analisada

![Print da página inicial da Razer](./images/razer-página-inicial.png)

> *Imagem capturada em 08/05/2026, com data/hora do computador visível.*

### 2.2. Descrição da interface

A tela analisada é a **página inicial (home)** do site oficial da Razer no Brasil. Ela é estruturada em quatro grandes regiões verticais:

- **Topo (header):** logo da Razer à esquerda e menu de navegação horizontal com os itens *PC*, *Console*, *Móvel*, *Estilo de vida*, *Gold*, *Comunidade*, *Suporte* e *Onde Comprar*. Há também ícones de busca, conta e carrinho.
- **Hero / banners principais:** carrossel ocupando grande parte da dobra inicial, alternando entre lançamentos (no momento da análise: Razer Atlas Pro, Hammerhead V3 Hyperspeed e Pro Type Ergo), cada banner com título do produto, slogan curto e botão *Saber Mais*.
- **Grade de produtos em destaque:** abaixo do hero, uma seção em formato de grade/carrossel com cards de produtos como *Viper V4 Pro*, *Gigantus V2 Pro*, *Blackshark V3 Pro*, *Kiyo V2* e coleções temáticas (*Niko*, *Esports Green*).
- **Rodapé (footer):** dividido em quatro colunas — *Loja*, *Explore*, *Suporte* e *Empresa* — seguidas de uma faixa com ícones de redes sociais (Facebook, Instagram, Twitter, YouTube, TikTok, Twitch, Discord, Threads), o slogan *"For Gamers. By Gamers."* e os links legais (termos, privacidade, cookies).

A hierarquia visual é evidente: o olho é puxado primeiro para o hero (alto contraste, fotos de produto sobre fundo escuro), depois desce pela grade de produtos (cards uniformes) e termina no rodapé denso, com tipografia menor e função utilitária.

---

## 3. Análise da interface (Plano de Garrett)

A análise a seguir percorre os cinco planos do modelo de Garrett, do mais abstrato (Estratégia) ao mais concreto (Superfície).

### 3.1. Plano de Estratégia

> *O que o site quer entregar e o que o usuário quer receber.*

- **Objetivos do produto:** divulgar e vender produtos da marca Razer (periféricos, notebooks, headsets, acessórios), fortalecer a identidade da marca junto à comunidade gamer brasileira, captar usuários para o programa de fidelidade *Razer Gold* e direcionar o tráfego para revendedores autorizados (já que o e-commerce direto opera de forma limitada no Brasil).
- **Necessidades do usuário:** o público-alvo é majoritariamente formado por gamers — entusiastas, jogadores casuais e profissionais de e-sports — que buscam conhecer lançamentos, comparar produtos de alto desempenho, encontrar onde comprar fisicamente e/ou online, acessar suporte técnico e participar da comunidade da marca.

### 3.2. Plano de Escopo

> *Quais funcionalidades e conteúdos o site oferece para atender à estratégia.*

- **Requisitos funcionais:**
  - Navegação por categorias (PC, Console, Móvel, Estilo de vida).
  - Carrossel de banners de lançamentos.
  - Cards clicáveis de produtos em destaque.
  - Localizador de lojas físicas (*Onde Comprar*).
  - Acesso ao programa de fidelidade (*Razer Gold*).
  - Portal de suporte e registro de produto.
  - Links para canais sociais e comunidade.
- **Requisitos de conteúdo:**
  - Fotos de produtos em alta resolução, normalmente sobre fundos escuros.
  - Títulos curtos e slogans de impacto para cada banner.
  - Descrições resumidas em cada card.
  - Logos institucionais e selos (Chroma RGB, esports).
  - Informações legais e institucionais no rodapé.

### 3.3. Plano de Estrutura

> *Como funcionalidades e conteúdos se organizam e como o usuário navega entre eles.*

- **Design de interação:** o site adota fluxos diretos: o usuário clica no card/banner e é levado à página de produto correspondente. Os menus principais usam *mega menus* (ao passar o cursor, abre-se um painel com subcategorias agrupadas). O carrossel rotaciona automaticamente, mas oferece controles de navegação manual.
- **Arquitetura da informação:** a organização por **contexto de uso** (PC, Console, Móvel, Estilo de vida) é a decisão estrutural mais marcante. Em vez de agrupar por tipo de produto (mouse, teclado, headset), a Razer agrupa por *plataforma do usuário*, refletindo como o gamer pensa seu setup. O rodapé, por sua vez, organiza informações **por finalidade** (comprar, explorar, dar suporte, conhecer a empresa).

### 3.4. Plano de Esqueleto

> *Como os elementos estão dispostos espacialmente na tela.*

- **Design de interface:** a página segue um layout em colunas centralizado, com a barra de navegação fixa no topo. Os cards de produto têm dimensões uniformes, com imagem dominando o card e texto curto na parte inferior — o botão *Saber Mais* é o único call-to-action explícito.
- **Design de navegação:** a navegação principal (horizontal, no topo) é complementada por *breadcrumbs* nas páginas internas e por um rodapé extenso que funciona como índice secundário. Em mobile, o menu colapsa em um ícone hambúrguer.
- **Design de informação:** o agrupamento visual é claro — banners ocupam toda a largura, cards seguem uma grade regular, e o rodapé separa colunas com cabeçalhos em maiúsculas. A tipografia hierarquiza bem: nomes de produto em destaque, slogans menores, descrições em corpo discreto.

### 3.5. Plano de Superfície

> *A camada visível: o design final que o usuário vê.*

- **Identidade visual:** paleta dominada por **preto, cinza-escuro e verde neon** (#44D62C, cor-símbolo da marca). Esse contraste reforça a estética *cyberpunk*/gamer e dá às fotos de produto um destaque imediato.
- **Tipografia:** sans-serif geométrica em pesos variados (regular para corpo, bold/uppercase para títulos), reforçando o tom técnico e moderno.
- **Imagens:** fotos de produto em alta definição, frequentemente com efeitos de iluminação RGB para destacar a tecnologia *Chroma*. Quase não há ilustrações — a marca aposta em fotografia de produto.
- **Acessibilidade visual:** o contraste preto/branco/verde garante boa legibilidade na maior parte da página, mas elementos com texto cinza sobre fundo preto (no rodapé, por exemplo) ficam abaixo do contraste recomendado pela WCAG.
- **Consistência:** a identidade é **muito coesa** — cores, tipografia e estilo fotográfico se mantêm uniformes em toda a tela e se estendem para as páginas internas.

---

## 4. Wireframe

A partir da análise dos planos de Estrutura e Esqueleto, foi produzido o wireframe abaixo, representando a disposição dos elementos da home da Razer Brasil.

![Wireframe da tela inicial razer Brasil](./images/wireframe-início.png)

**Legenda dos blocos:**

- **Topo (linha de retângulos pequenos):** barra de navegação horizontal com logo + 8 itens de menu (*PC*, *Console*, *Móvel*, *Estilo de vida*, *Gold*, *Comunidade*, *Suporte*, *Onde Comprar*).
- **Bloco com X superior:** banner principal (hero), ocupando toda a largura — espaço do carrossel de lançamentos.
- **Bloco com X intermediário:** segunda área de destaque, com banner de produto secundário.
- **Bloco com X inferior:** grade/carrossel de produtos em destaque (cards de mouses, teclados, headsets, coleções).
- **Linhas horizontais inferiores:** rodapé multicoluna com as seções *Loja*, *Explore*, *Suporte* e *Empresa*, seguidas pela faixa de ícones de redes sociais e linha de termos legais.

---

## Referências

- GARRETT, Jesse James. *The Elements of User Experience: User-Centered Design for the Web and Beyond*. 2. ed. Berkeley: New Riders, 2011.
- Razer Brasil. Disponível em: <https://www.razer.com/br-pt>. Acesso em: 08 maio 2026.

## 5. Revisão do colega.

### 5.1 Nome do Revisor
Theo Morêda

### 5.2 Feedback recebido
O wireframe elaborado é bem fiel ao website apresentado. A maior parte dos elementos dispostos estão representados corretamente com exceção de um, a imagem que aparece na seção hero. Ela está representada como um componente e não como uma imagem. A adição de um X ao espaço em branco corrige o erro. Além disso, o rodapé da página não foi representado no wireframe.

### 5.3 Demonstração da melhoria

![Wireframe final](./images/wireframe-final.png)