# Pastelaria da Sogra — Projeto de Web Design

Website acadêmico desenvolvido para a disciplina de **Web Design**, com o objetivo de apresentar a Pastelaria da Sogra, divulgar um cardápio demonstrativo e oferecer uma experiência interativa e responsiva.

> **Aviso importante:** este é um projeto educacional, sem vínculo oficial com a Pastelaria da Sogra. O cardápio, os preços e o carrinho têm finalidade demonstrativa. O site não registra pedidos reais nem processa pagamentos. Para realizar compras, utilize o iFood ou os canais próprios da empresa.

## Situação do projeto

**Ciclo acadêmico concluído — 06/12/2026. Desenvolvimento ativo encerrado; evolução futura possível.**

Projeto coletivo de cinco estudantes da Facens, na disciplina de Web Design. Resultados informados por um integrante da equipe em 06/12/2026:

| Avaliação | Nota |
| --- | ---: |
| Apresentação e mostra do projeto | 10/10 |
| Relatório final (AF) | 9/10 |

As notas são resultados acadêmicos relatados pela equipe, não certificação de homologação técnica ou comercial.

[Site demonstrativo na Vercel](https://projeto-web-pastelaria-da-sogra.vercel.app/index.html) · [Planejamento no Trello](https://trello.com/b/rBHFUDul/projeto-web-design) · [Registro de encerramento](docs/gestao/encerramento-academico.md) · [Relatório final AF (PDF)](docs/relatorio/AF_Pastelaria_da_Sogra_versao_publica.pdf)

## Páginas e funcionalidades

| Página | Arquivo | Recursos |
| --- | --- | --- |
| Início | `index.html` | Apresentação, produtos em destaque, categorias, avaliações, galeria e localização |
| Cardápio | `cardapio.html` | 24 produtos demonstrativos, pesquisa, filtros por categoria e adição ao carrinho |
| Carrinho e checkout | `carrinho.html` | Quantidades, remoção de itens, total, armazenamento local e finalização simulada com validação de dados, modalidade, horário e pagamento fictício |
| Nossa História | `historia.html` | Apresentação institucional, fotografia e diferenciais |
| Galeria | `galeria.html` | 16 fotografias reais, filtros e visualização ampliada |
| Contato | `contato.html` | Endereço, horários, telefone, redes sociais, mapa e rota |

Outros recursos incluem navegação responsiva, menu mobile, indicador de funcionamento, contador e acesso rápido ao carrinho.

**Imagens:** a Galeria contém 16 fotografias reais selecionadas e otimizadas em WebP. O cardápio demonstrativo utiliza imagens ilustrativas; elas não representam necessariamente a apresentação exata dos produtos vendidos pela empresa.

## Tecnologias

- **HTML5:** estrutura das páginas.
- **CSS3:** identidade visual e layouts responsivos.
- **JavaScript:** pesquisa, filtros, galeria, carrinho e checkout demonstrativo com validações.
- **localStorage:** armazenamento temporário do carrinho no navegador, sem banco de dados.
- **Git/GitHub:** versionamento e documentação.
- **Trello:** planejamento e acompanhamento das tarefas.
- **Vercel:** plataforma escolhida para publicação do site estático.

Não há backend, cadastro de clientes, processamento de pagamento nem envio de pedidos reais nesta versão. O checkout é apenas uma simulação local.

## Organização dos arquivos

```text
projeto-web-pastelaria-da-sogra/
├── index.html
├── cardapio.html
├── carrinho.html
├── historia.html
├── galeria.html
├── contato.html
├── css/
│   ├── style.css
│   ├── galeria.css
│   ├── checkout.css
│   └── contato.css
├── js/
│   ├── script.js
│   ├── produtos.js
│   ├── dados-galeria.js
│   ├── galeria.js
│   └── checkout.js
├── assets/img/
├── docs/
└── README.md
```

A pasta `docs/` reúne o [relatório final AF (versão pública)](docs/relatorio/AF_Pastelaria_da_Sogra_versao_publica.pdf), protótipos e respectivas versões, referências visuais, curadoria da Galeria, benchmarking, testes e documentação de versionamento. Os wireframes de baixa fidelidade de Cardápio, Carrinho, Galeria e Contato foram registrados **retrospectivamente** a partir das páginas aprovadas, em versões desktop e mobile (PNG e SVG). Consulte os [protótipos](docs/prototipo/) e a [nota metodológica](docs/prototipo/LEIA-ME-WIREFRAMES-AC2.md).

## Como executar localmente

1. Clone o repositório ou baixe os arquivos da branch `main`.
2. Abra a pasta no **Visual Studio Code**.
3. Inicie `index.html` usando um servidor local, como a extensão **Live Server**.
4. Navegue entre as páginas e teste o cardápio e o carrinho.

Não é necessário executar `npm install`, configurar banco de dados ou executar uma etapa de compilação.

## Carrinho e checkout demonstrativos

Os produtos adicionados ficam salvos no navegador por `localStorage`. É possível aumentar ou diminuir quantidades, remover itens e visualizar o valor total. **Esses dados não são enviados à pastelaria** e não representam uma compra efetivada.

Na própria página `carrinho.html`, o formulário de finalização simula entrega ou retirada, escolha de horário e modalidade de pagamento. Campos são validados antes da confirmação fictícia. A versão atual da `main` valida nome, rua, número e bairro; quando a opção **Dinheiro** é selecionada, exige informar para quanto precisa de troco e apresenta o cálculo na confirmação demonstrativa. Não há recebimento de valores, agendamento ou envio de pedido. Os dados pessoais digitados no formulário não são persistidos pelo código do checkout.

A opção de busca automática de endereços por CEP foi descartada; os campos de endereço são preenchidos manualmente.

O acesso ao **iFood** é independente do carrinho demonstrativo; os itens escolhidos neste site não são transferidos automaticamente para o iFood.

## Equipe

- Vitor Hugo Rosario dos Santos
- Davi de Oliveira Silva
- Matheus Giachetti
- Gabriel Martins Antunes
- Gabriel Martins Antunes (segundo integrante homônimo)

Os dois integrantes chamados Gabriel Martins Antunes são pessoas distintas. Os registros acadêmicos de identificação devem ser mantidos na documentação institucional, não neste resumo público.

## Planejamento e entregas

- **AC2 — apresentação:** 27/10/2026.
- **AF — relatório final:** concluído e avaliado (nota 9/10, informada pela equipe). [Relatório final — versão pública (162 páginas)](docs/relatorio/AF_Pastelaria_da_Sogra_versao_publica.pdf). A data efetiva da entrega deve ser conferida no registro institucional. O original acadêmico permanece preservado separadamente.
- **GitHub:** [repositório do projeto](https://github.com/vitorhugo-santos/projeto-web-pastelaria-da-sogra).
- **Trello:** [quadro de desenvolvimento](https://trello.com/b/rBHFUDul/projeto-web-design).
- **Vercel:** [site publicado](https://projeto-web-pastelaria-da-sogra.vercel.app/index.html), conectado ao repositório GitHub.

**Situação da AC2 (24/10/2026):** seis páginas implementadas e site publicado na Vercel. **A equipe aprovou a versão acadêmica**, após testes manuais de navegação, carrinho/checkout, galeria, teclado, 404 e responsividade a 768 px. As sete tags históricas (`v0.1.0` a `v0.6.0`, incluindo `v0.4.1`) e a versão estável **[`v1.0.0`](https://github.com/vitorhugo-santos/projeto-web-pastelaria-da-sogra/tree/v1.0.0)** foram publicadas e verificadas. A tag fixa o commit aprovado; atualizações documentais posteriores na `main` não alteram essa versão.

**Lighthouse da Home — capturas registradas:**

| Critério | Mobile | Desktop |
| --- | ---: | ---: |
| Performance | **99** | **100** |
| Acessibilidade | **96** | **96** |
| Boas práticas | **96** | **96** |
| SEO | **100** | **100** |

Evidências: [mobile](docs/testes/lighthouse/home-lighthouse-mobile-2026-10-24.jpeg) e [desktop](docs/testes/lighthouse/home-lighthouse-desktop-2026-10-24.jpeg). São medições da **Home**, e as notas podem variar entre execuções; não representam automaticamente as outras páginas. Testes abrangentes de acessibilidade e alguns links externos continuam documentados como verificações complementares. Consulte o [checklist da AC2](docs/testes/checklist-ac2.md) e o [versionamento SemVer](docs/versionamento/semver-ac2.md).

## Versionamento e manutenção

- [`v1.0.0`](https://github.com/vitorhugo-santos/projeto-web-pastelaria-da-sogra/tree/v1.0.0): marco estável da AC2, commit `8c18e9a`.
- [`v1.0.1`](https://github.com/vitorhugo-santos/projeto-web-pastelaria-da-sogra/tree/v1.0.1): marco acadêmico publicado posteriormente, commit `c63c235`, com correções de checkout e apresentação aprovada. A homologação integrada completa pós-correções não está comprovada.
- [`6b85a8c`](https://github.com/vitorhugo-santos/projeto-web-pastelaria-da-sogra/commit/6b85a8c18015ca2beb0e4b4c64f5ac5e7c0b3fc2): estado da `main` anterior ao encerramento documental, com ajuste visual no botão Nossa História após a tag.
- [PR #1](https://github.com/vitorhugo-santos/projeto-web-pastelaria-da-sogra/pull/1): comentários explicativos em `contato.html`, incorporados em 06/12/2026 sem alteração funcional identificada na revisão estática.

As tags anteriores permanecem intactas. Não se presume que uma tag corresponda exatamente ao código exibido na avaliação final sem evidência do deploy utilizado. Consulte o [histórico de versões](CHANGELOG.md), as [orientações de retomada](CONTRIBUTING.md) e o [roadmap futuro](docs/gestao/roadmap-futuro-versao-comercial.md). Não há compromisso de manutenção ativa nem de implantação comercial.

## Uso acadêmico

Projeto elaborado exclusivamente para fins educacionais. Marcas, imagens e referências pertencem aos respectivos titulares. Este repositório não representa um canal oficial de atendimento ou vendas da Pastelaria da Sogra.
