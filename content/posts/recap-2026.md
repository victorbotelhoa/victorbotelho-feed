---
id: recap-2026
title: "Recap 2026"
description: "Minha jornada em 2026"
date: "2026-12-28"
category: recap
banner: "images/posts/recap-2026.png"
featured: true
draft: false
badges:
tags:
authors:
  - "@Victor Botelho A.(https://victorbotelho.com.br)"
buttons:
  - label: "ProtoIndigo"
    link: "https://github.com/victorbotelhoa/protoindigo"
  - label: "Site Victor Botelho A."
    link: "https://victorbotelho.com.br"
  - label: "Site Disfox"
    link: "https://disfox.js.org"
  - label: "Site Victor Botelho A."
    link: "https://victorbotelho.com.br"
---

# Recap 2026

Esse foi um ano de muitas conquistas. Acredito que evoluí muito como programador e que já construí uma boa base para o meu futuro.

Em 2025, eu ainda não sabia muito bem se queria continuar como desenvolvedor.

Certo dia, em fevereiro deste ano, **às 3 horas da manhã**, pensei no seguinte:

> **E se eu criasse a minha própria linguagem de programação?**

Então comecei a imaginar a sintaxe, o funcionamento e os conceitos — tudo em um bloco de notas.

Nessa época, eu nem imaginava como compiladores funcionavam, como era sua arquitetura ou que uma linguagem de programação podia ser criada usando outra linguagem. Eu desenvolvia apenas com Node.js e, às vezes, Lua.

## Disfox: de um wrapper a um framework

Na mesma época, eu estava desenvolvendo constantemente o meu bot no Discord. **Fluxy** era um bot simples e útil para gerenciar servidores e equipes no Discord. Ele também contava com um sistema de jogos, como lutas, Card Rolls, desafios e até mesmo um sistema econômico.

Desenvolvi um wrapper que organizava as funções essenciais de um bot do Discord, tudo centralizado em uma classe. Foi aí que comecei a pensar:

> "Acho que as pessoas também poderiam usar esse mesmo sistema..."

Desde então, pesquisei bastante sobre bibliotecas Node.js e sobre como publicar um pacote para que outras pessoas pudessem usá-lo facilmente.

Desacoplei esse wrapper do meu bot e comecei a trabalhar nele separadamente. Quando vi que a API estava madura o suficiente para publicar a primeira versão, comecei a pensar no nome. Estudei bastante sobre desenvolvimento com TypeScript e adaptei grande parte do wrapper para essa linguagem.

Foi então que pensei em um nome que já havia guardado para um framework de Discord: **Disfox**. Na época, eu estava pensando em reservar esse nome para um framework de desenvolvimento de bots com Lua.

Então publiquei meu wrapper com o nome que havia escolhido.

E assim foi criado o **Disfox**, em 24 de fevereiro de 2026, na sua primeira versão... **0.0.2** ☠️

Pois é. Eu também não sei exatamente por que o pacote foi publicado diretamente na versão 0.0.2, e não na 0.0.1. Acredito que tenha sido porque eu ainda não sabia direito como usar o NPM para distribuir pacotes.

Passei meses desenvolvendo e amadurecendo a API do Disfox. Durante todo esse tempo, continuava inventando a sintaxe e os conceitos da minha linguagem de programação nos blocos de notas, como um passatempo.

Em 26 de fevereiro, dois dias depois do lançamento da primeira versão do Disfox, lancei a versão **0.0.3**, que contava com a adição de um dos módulos essenciais da biblioteca: **SlashService**.

Essa classe oferecia funcionalidades relacionadas a comandos slash. O serviço permitia extrair arquivos por diretório, reduzindo a necessidade de loops para verificar se um módulo exportava uma estrutura válida para registrar comandos, entre outras funcionalidades.

Junto disso, a classe `Application`, que orquestrava o bot, recebeu funcionalidades para ser compatível com o `SlashService`.

O maior salto de amadurecimento chegou na versão **0.0.5**, lançada em 11 de maio de 2026.

Essa versão adicionou muitas funcionalidades à classe `Application`, como conectar um bot, ouvir interações de comandos de forma mais limpa, um novo campo para controlar eventos e um campo específico para ações do cliente.

Parte da API do `SlashService` foi depreciada e substituída por uma API mais limpa e flexível.

Essa versão também trouxe um novo módulo: **EventService**, criado especialmente para manipular eventos do Discord e do bot.

Introduzi também o `DisfoxError`, padronizando erros com mensagens e códigos. Além disso, a biblioteca recebeu um logotipo e ganhou um repositório com o código-fonte no GitHub.

Na versão **0.0.7**, lançada em 19 de abril, o framework trouxe releases que mudaram bastante a API.

O **Disfox Model**, um padrão de API baseado em componentes, foi introduzido para garantir uma organização maior, especialmente para comandos.

Nessa versão, também trouxe o primeiro site de documentação do Disfox: `disfox.netlify.app`. O site contava com uma documentação completa do framework.

A partir desse momento, comecei a dar mais atenção à ideia de criar uma linguagem de programação. Então, as releases do Disfox fizeram uma pausa.

## ProtoIndigo: criando minha própria linguagem

Comecei estudando como as linguagens realmente funcionam por baixo dos panos. Aos poucos, comecei a entender o fluxo do front-end até a execução.

Ao entender componentes como **Analisador Léxico** e **Analisador Sintático**, fiquei muito empolgado com essa descoberta da arquitetura. Então decidi aprender C++ para desenvolver a linguagem que já tinha em mente.

Escolhi criar uma linguagem interpretada porque parecia mais fácil no começo. Nessa época, eu já queria explorar outras áreas da programação, principalmente C++.

Aprendendo conceitos básicos da linguagem, como tipos, declarações, classes e ponteiros, comecei a desenvolver o primeiro protótipo de compilador.

Utilizei o Visual Studio Community e, confesso, foi mais difícil 😅 Principalmente pela interface e pela estrutura diferente do Visual Studio Code.

Criei o primeiro protótipo de Lexer, que já era capaz de transformar identificadores, números e strings em Tokens. Depois, cheguei à AST, após meses tentando entender a análise sintática de Nodes.

Essa já era a versão **0.0.1 do ProtoIndigo**. Desde então, publiquei o repositório no GitHub, ainda com uma estrutura de arquivos simples e pouco organizada.

Depois, implementei o parsing de funções, que chegou na versão **0.0.2**.

No mesmo período, eu estava desenvolvendo uma novidade para o Disfox, que chegaria na versão **0.1.0**.

Lançada em 18 de junho, essa versão introduziu uma ferramenta para a biblioteca: [**Disfox BehaviorTables**](https://disfox.js.org/docs/disfox/latest/en/Modules/BehaviorTable).

BehaviorTables são conjuntos de regras que definem como comandos devem se comportar em determinadas condições para um bot. Com elas, o usuário pode controlar permissões, restrições e executar ações quando regras são violadas.

Além disso, adotei um novo ecossistema de documentação, utilizando o **Docusaurus**. O site do Disfox passou a ser hospedado na Vercel, e também adquiri um subdomínio para ele, ficando como **[disfox.js.org](https://disfox.js.org)**.

Essa mudança trouxe mais identidade ao projeto, melhorias na visualização da documentação e, acredito, aproximou o projeto do ecossistema JavaScript.

Finalmente, na versão **1.0.0 do ProtoIndigo**, lançada em 26 de julho, implementei um interpretador para a linguagem e uma CLI para utilizar e testar o ProtoIndigo.

Essa versão ainda não possuía uma VM, mas sim um interpretador que executava cada Node diretamente. A linguagem já era capaz de armazenar variáveis e mostrar valores no terminal.

Depois, escolhi aumentar o escopo do projeto. Trabalhar com um interpretador de Nodes não seria tão eficiente quanto trabalhar com uma máquina virtual, por exemplo. Então decidi mudar toda a arquitetura do projeto.

A versão **1.0.1** trouxe algumas mudanças. Passei a compilar e distribuir executáveis para outras plataformas, como Ubuntu e macOS, além de mudar vários comandos da CLI.

Então, trabalhei e estudei intensamente sobre máquinas virtuais. Entendi as diferenças entre máquinas baseadas em pilha, registradores e bytecode.

Falando assim, parece tão fácil... mas eu sofri muuuito com cada componente da linguagem 😅

Teve muitas vezes em que quase desisti do projeto. Mas alguém lá em cima nunca permitiu.

Decidi mudar para um ambiente mais simples, utilizando **GCC/Clang + VS Code**.

Finalmente, após muitos erros do Clang, consegui desenvolver a máquina virtual que iria executar o código da minha linguagem.

O ProtoIndigo recebeu um compilador para bytecode próprio, que seria executado pela sua VM baseada em pilha.

Esse foi um salto arquitetural enorme, que chegou como **ProtoIndigo 2**, lançado em 28 de julho.

Essa versão trouxe expressões matemáticas, variáveis constantes, novas keywords, melhorias na CLI, uma classe orquestradora e um Embedding inicial.

O Disfox foi recebendo menos atualizações grandes e passou a focar principalmente em otimizações e correções de bugs, até chegar à versão atual, **0.1.6**.

Desde então, com o ProtoIndigo em um ambiente preparado para receber grandes atualizações e funcionalidades, a linguagem recebeu uma novidade na versão **2.0.1**, lançada em 21 de agosto, que introduziu a inclusão de arquivos Bre e correções de bugs.

## Bre e BreVM: uma nova arquitetura

Chegando ao trabalho mais atual, o **ProtoIndigo 2.1** está trazendo uma nova era para a linguagem. Mas, antes disso, eu havia mudado algumas coisas no projeto.

Passei a separar a máquina virtual da linguagem como outro projeto, chamado **BreVM**, com um repositório próprio. Também criei uma especificação do bytecode Wave da BreVM, chamada **BreVMR 1**.

O ProtoIndigo 2.1 se adaptou à separação e às novidades da BreVM. A linguagem, que agora se chama **Bre**, recebeu uma API C++ para expor valores no runtime da BreVM, além de introduzir uma Standard Library como protótipo.

Essa biblioteca é capaz de verificar a versão do compilador e do interpretador, além de obter valores inseridos nos argumentos da CLI.

Inicialmente, na versão **2.1.0-beta**, lançada em 17 de outubro, a linguagem trouxe labels e goto, mudanças na sintaxe e suporte a comentários.

Meu trabalho atual está na versão **2.1.0-beta.2**, que introduz funções na linguagem e suporte a funções nativas. Essas funções são escritas em C++ (ou em outra linguagem compilada), expostas ao ambiente Bre e executadas pela BreVM.

Essa release muda completamente o Embedding do ProtoIndigo, deixando-o mais maduro e modular. A antiga classe chamada `Operation` foi removida e substituída por `Process`, que fornece uma API mais limpa para execução e compilação de código Bre.

Também estão chegando controles de fluxo, como `IF`, Arrays, Declaração de Tipos, um Analisador Semântico e um Analisador de Tipos, como novos componentes da linguagem.

Adotei o **Node Visitor** como arquitetura para geração de código e verificação dos Nodes, que é bem mais flexível.

Estou trazendo um conceito muito importante da linguagem, que planejei desde quando comecei a imaginá-la em um bloco de notas: **Sistema de Capacidade**.

A linguagem terá um sistema de capacidade que define o que um script pode ou não fazer, como inclusão de arquivos, importação de módulos e, futuramente, acesso à rede.

A Standard Library também introduziu funções nativas, incluindo uma função chamada `input`, capaz de receber valores de entrada.

## Outros projetos e aprendizados

E esse foi o meu ano de 2026. Acredito que evoluí bastante como programador e aprendi vários conceitos de engenharia de software. Utilizei principalmente Node.js e C++ como tecnologias, mas também explorei algumas outras linguagens de programação, como Go, Nim, Zig e Python.

Mês passado, construí um protótipo de compilador da linguagem Bre escrito em Go, que compilava Bre para LLVM IR. Acredito que isso pode mudar o futuro do ProtoIndigo.

Gostei muito da experiência com Go. É uma linguagem compilada AOT que, na minha visão, é muito simples de utilizar em comparação com C++.

Ao longo do ano, também mexi com vários outros projetos, como meu simulador de vida no Roblox, EventLoop escrito em Lua e Luau, EventLoop escrito em C++ e até um servidor no Minecraft.

Criei um repositório para a especificação da linguagem Bre, com propostas de sintaxe e API: **[BreSPEC em brelang/spec](https://github.com/brelang/spec)**.

E não foi só programação! Desenvolvi minhas habilidades na língua inglesa em alguns cursos, criei meu portfólio e adquiri meu domínio próprio para meu site: **[victorbotelho.com.br](https://www.victorbotelho.com.br/)**.

## 2027: isso só está começando

Em 2027, planejo evoluir ainda mais como desenvolvedor de software e continuar evoluindo o ProtoIndigo.

Olhando para trás, é incrível perceber o quanto tudo mudou desde aquela ideia que surgiu às 3 horas da manhã, em fevereiro. Um simples passatempo virou um projeto muito importante na minha jornada como desenvolvedor.

Ainda tenho MUITO a aprender, muitos conceitos para explorar e muitas ideias que quero tirar do papel. Mas, se tem algo que esse ano me ensinou, foi que não preciso saber tudo para começar a construir algo. Basta ter curiosidade, vontade de aprender e persistência, mesmo quando as coisas parecem impossíveis.

**2027 será mais um capítulo dessa jornada. E isso só tá começando! 🚀**