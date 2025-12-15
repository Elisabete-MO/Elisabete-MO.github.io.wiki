
### Conceito Visual

O design é inspirado em elementos **cyberpunk e retrô-futuristas**, com referências a jogos, tecnologia e estética neon dos anos 80.

A escolha desse tema busca transmitir:

-   Tecnologia
-   Futuro
-   Criatividade
-   Identidade gamer
    

----------

### Paleta de Cores (Exemplo)

-   Preto / Cinza escuro (fundo)    
-   Roxo neon
-   Azul ciano
-   Rosa neon
    

As cores neon são utilizadas pontualmente para **destaque e interação**, evitando poluição visual.

----------

### Tipografia

-   Fonte principal: estilo futurista / pixelada
-   Fonte secundária: sem serifa para textos longos
    

Critérios:

-   Boa legibilidade
-   Coerência com o tema
    

----------

### Layout

-   Página única dividida em seções
-   Navegação fixa ou flutuante
-   Hierarquia visual clara
-   Uso de cards para organização de conteúdo
-   CSS Grid para estrutura principal
-   Flexbox para organização interna dos componentes.

----------


# 🗃️ Meu Portfólio Web — HTML, CSS e JavaScript

----------

## 🧑‍💻 Descrição do Projeto

Este repositório contém o código-fonte do meu **portfólio web pessoal**, desenvolvido com **HTML, CSS e JavaScript puro**. O projeto foi criado como parte de uma atividade acadêmica e tem como objetivo demonstrar, de forma prática, conhecimentos fundamentais de desenvolvimento front-end.

O portfólio apresenta uma seleção de projetos e informações profissionais de maneira **visual, interativa e organizada**, priorizando clareza, identidade visual e boa experiência de navegação. A proposta é oferecer uma apresentação menos técnica do que a encontrada diretamente nos repositórios, sem deixar de evidenciar boas práticas de desenvolvimento.

O projeto é evolutivo e pode receber novas funcionalidades e melhorias visuais conforme o aprendizado avança.

----------

## 🎯 Objetivos do Projeto

-   Aplicar conceitos fundamentais de **HTML5, CSS3 e JavaScript**
    
-   Desenvolver uma **página única (single page)** com navegação fluida
    
-   Trabalhar identidade visual e organização de layout
    
-   Demonstrar capacidade de estruturar e documentar um projeto front-end
    
-   Consolidar boas práticas de separação entre estrutura, estilo e comportamento
    

----------

## 💻 Recursos

-   Apresentação pessoal
    
-   Exibição organizada de projetos
    
-   Navegação por scroll entre seções
    
-   Interações e animações implementadas com JavaScript
    
-   Layout responsivo
    
-   Identidade visual temática (cyberpunk / futurista)
    

----------

## 🛠️ Tecnologias Utilizadas

-   **HTML5** — estrutura semântica da página
    
-   **CSS3** — layout, responsividade e animações
    
-   **JavaScript (ES6+)** — interatividade e manipulação do DOM
    

O projeto foi desenvolvido **sem o uso de frameworks**, com foco no domínio das tecnologias base do front-end.

----------

## 📘 Documentação

A documentação detalhada do projeto está disponível na **Wiki do repositório**. Nela são descritos:

-   Conceito visual e decisões de design
    
-   Funcionalidades implementadas e planejadas
    
-   Tecnologias utilizadas
    
-   Estrutura de pastas e organização do código
    
-   Roadmap e possíveis evoluções
    

A Wiki complementa este README, evitando duplicação de informações e concentrando os detalhes técnicos e conceituais.

----------

## ✏️ Orientações

O portfólio pode ser acessado em:

🔗 **[https://elisabete-mo.github.io/](https://elisabete-mo.github.io/)**

----------

## 📌 Considerações Finais

Este projeto foi desenvolvido com foco educacional, priorizando aprendizado prático, organização e clareza. Ele representa uma etapa do processo de formação em desenvolvimento web front-end e serve como base para futuras evoluções técnicas e visuais.

----------

## ⏱️ Relógio no Header (Decisão de UI/UX)

### Visão Geral

O projeto utiliza um relógio dinâmico no header, exibindo **data e hora em tempo real**, como parte da identidade visual e funcional do site. Esse elemento ocupa um espaço que, tradicionalmente, seria apenas decorativo, adicionando **informação útil** sem comprometer a navegação.

### Motivação da Decisão

A inclusão do relógio foi uma escolha **consciente de UI/UX**, alinhada aos seguintes objetivos:

-   Evitar elementos puramente decorativos no header
-   Reforçar a estética **futurista / cyberpunk / HUD**
-   Demonstrar uso prático de JavaScript (Date, DOM, atualização periódica)
-   Manter o header informativo e equilibrado visualmente
    

### Formato de Data e Hora

Optou-se pelo **padrão americano em inglês**, em formato textual, por razões estéticas e de legibilidade em interfaces digitais.

Formato adotado:

```
Dec 25, 2025 · Mon · 9:47 PM

```

Justificativas:

-   O inglês é amplamente utilizado em interfaces técnicas e dashboards
-   Mês e dia em texto tornam a leitura mais rápida
-   O formato reduz poluição visual em comparação a datas numéricas longas
-   Mantém consistência com o tema tecnológico do projeto
    

### Implementação Técnica

-   A data e hora são geradas utilizando `Intl.DateTimeFormat` com locale `en-US`
-   O relógio é atualizado a cada **60 segundos**, evitando processamento desnecessário
-   O código está encapsulado em um módulo dedicado (`clock.js`), separado da lógica de layout
    

Essa abordagem garante:

-   Organização do código
-   Facilidade de manutenção
-   Clareza de responsabilidade entre componentes
    

### Considerações de Acessibilidade

-   O elemento possui `aria-label` descritivo
-   O conteúdo é textual (não depende apenas de cor ou animação)
-   Em resoluções menores, o relógio pode ser ocultado ou simplificado
    

### Possíveis Evoluções

-   Alternância automática de idioma conforme o navegador
-   Modo compacto exibindo apenas a hora em dispositivos móveis
-   Opção futura de personalização pelo usuário
    

Essa funcionalidade reforça o compromisso do projeto com **decisões técnicas justificadas**, mesmo em um contexto educacional e de portfólio.