# Pastelaria da Sogra

Aplicação web responsiva desenvolvida na disciplina de **Web Design do curso de Engenharia da Computação — Centro Universitário Facens (2026)**.

O projeto reúne a apresentação institucional da Pastelaria da Sogra, um cardápio interativo e um fluxo demonstrativo de pedidos. Da concepção da interface à publicação, aplicamos conhecimentos de desenvolvimento front-end, usabilidade, acessibilidade, gestão de projetos e versionamento de código.

**Status:** projeto acadêmico concluído. Desenvolvimento ativo encerrado, com possibilidade de evolução futura.

**[Acessar o site](https://projeto-web-pastelaria-da-sogra.vercel.app/index.html)** · [Relatório final (PDF)](docs/relatorio/AF_Pastelaria_da_Sogra_versao_publica.pdf) · [Planejamento no Trello](https://trello.com/b/rBHFUDul/projeto-web-design)

> Projeto exclusivamente acadêmico, sem vínculo comercial oficial com o estabelecimento. O catálogo e o checkout são demonstrativos: não há processamento de pagamentos nem envio de pedidos reais.

## Resultados acadêmicos

| Avaliação | Nota |
| --- | ---: |
| Apresentação e mostra do projeto | **10/10** |
| Relatório final (AF) | **9/10** |

Concluímos o ciclo acadêmico com seis páginas principais, uma página de erro personalizada (404), 24 produtos no catálogo demonstrativo, 16 fotografias na galeria e um relatório técnico de 162 páginas.

## Funcionalidades

| Página | Arquivo | Recursos |
| --- | --- | --- |
| Início | `index.html` | Apresentação, produtos em destaque, categorias, avaliações, galeria e localização |
| Cardápio | `cardapio.html` | Catálogo com 24 produtos, pesquisa, filtros por categoria e adição ao carrinho |
| Carrinho | `carrinho.html` | Gerenciamento de itens, cálculo de valores e checkout demonstrativo |
| Nossa História | `historia.html` | Apresentação institucional, fotografia e diferenciais |
| Galeria | `galeria.html` | 16 fotografias, filtros e visualização ampliada |
| Contato | `contato.html` | Endereço, horários, telefone, redes sociais, mapa e rota |
| Página de erro | `404.html` | Tratamento de endereços inexistentes e retorno à página inicial |

A aplicação também oferece navegação responsiva, menu mobile, indicador de funcionamento, contador de itens no carrinho e acesso externo ao iFood. As fotografias da galeria foram selecionadas e otimizadas em WebP; o cardápio utiliza imagens ilustrativas.

### Carrinho e checkout

- Adição, remoção e atualização da quantidade de produtos.
- Cálculo automático dos valores e persistência do carrinho com `localStorage`.
- Simulação de entrega ou retirada, com seleção de horário.
- Validação de nome, telefone e endereço, conforme a modalidade escolhida.
- Simulação de pagamento por Pix, cartão ou dinheiro, com cálculo de troco.
- Mensagens de validação e confirmação demonstrativa.

O endereço é preenchido manualmente. Os dados pessoais inseridos no checkout não são persistidos pelo código da aplicação. O acesso ao iFood é independente do carrinho: os itens selecionados não são transferidos para a plataforma.

## Tecnologias e ferramentas

| Tecnologia | Aplicação no projeto |
| --- | --- |
| HTML5 | Estruturação semântica das páginas |
| CSS3 | Identidade visual, componentes e layouts responsivos |
| JavaScript | Interatividade, catálogo, galeria, carrinho e validação de formulários |
| Web Storage (localStorage) | Persistência local dos itens do carrinho |
| Git e GitHub | Controle de versões e colaboração |
| Trello | Planejamento, organização e acompanhamento das atividades |
| Vercel | Hospedagem e publicação |
| Lighthouse | Avaliação de desempenho, acessibilidade, boas práticas e SEO |

A arquitetura é exclusivamente front-end, sem backend, banco de dados ou autenticação de clientes.

## Qualidade e desempenho

### Lighthouse — página inicial

Resultados das auditorias de 24/10/2026:

| Indicador | Mobile | Desktop |
| --- | ---: | ---: |
| Performance | **99** | **100** |
| Acessibilidade | **96** | **96** |
| Boas práticas | **96** | **96** |
| SEO | **100** | **100** |

[Auditoria mobile](docs/testes/lighthouse/home-lighthouse-mobile-2026-10-24.jpeg) · [Auditoria desktop](docs/testes/lighthouse/home-lighthouse-desktop-2026-10-24.jpeg)

Durante o desenvolvimento, realizamos verificações de navegação, pesquisa e filtragem de produtos, gerenciamento do carrinho, validação de formulários, responsividade, navegação por teclado e página de erro. Os cenários avaliados e as verificações complementares estão organizados na [documentação de testes](docs/testes/checklist-ac2.md) e no [registro do checkout](docs/testes/checkout-simulado-ac2.md).

## Estrutura do projeto

```text
projeto-web-pastelaria-da-sogra/
├── index.html
├── cardapio.html
├── carrinho.html
├── historia.html
├── galeria.html
├── contato.html
├── 404.html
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
├── robots.txt
├── sitemap.xml
├── CHANGELOG.md
├── CONTRIBUTING.md
└── README.md
```

## Executar localmente

1. Clone o repositório:

   ```bash
   git clone https://github.com/vitorhugo-santos/projeto-web-pastelaria-da-sogra.git
   cd projeto-web-pastelaria-da-sogra
   ```

2. Abra a pasta do projeto no Visual Studio Code.
3. Inicie um servidor local, como a extensão Live Server, e abra `index.html`.

Não é necessário instalar dependências, configurar banco de dados ou executar uma etapa de compilação.

## Documentação

A documentação reúne as decisões de projeto, os materiais de design, as entregas acadêmicas e os registros do desenvolvimento.

| Material | Conteúdo |
| --- | --- |
| [Relatório final — AF](docs/relatorio/AF_Pastelaria_da_Sogra_versao_publica.pdf) | Requisitos, fundamentação, arquitetura, desenvolvimento, testes e resultados (162 páginas, versão pública) |
| [Apresentação — AC2](docs/apresentacao/AC2_Pastelaria_da_Sogra_Apresentacao_Final_Revisada.pptx) | Apresentação acadêmica de 27/10/2026 |
| [Protótipos e wireframes](docs/prototipo/) | Evolução das interfaces desktop e mobile, incluindo [wireframes retrospectivos](docs/prototipo/LEIA-ME-WIREFRAMES-AC2.md) |
| [Identidade visual](docs/identidade-visual/design-system.md) | Design system e padronização visual |
| [Benchmarking](docs/benchmarking/) | Referências e análise de interfaces |
| [Curadoria da galeria](docs/galeria/leia-me-curadoria.md) | Seleção e organização das fotografias |
| [Testes e auditorias](docs/testes/) | Cenários de validação e resultados Lighthouse |
| [Versionamento](docs/versionamento/semver-ac2.md) | Histórico de marcos e versionamento semântico |
| [Encerramento acadêmico](docs/gestao/encerramento-academico.md) | Consolidação das entregas, retrospectiva e continuidade |

## Gestão e versionamento

Organizamos as atividades no [Trello](https://trello.com/b/rBHFUDul/projeto-web-design), utilizando backlog, listas de execução e checklists para acompanhar as entregas. O GitHub reúne o código-fonte, a documentação e o histórico de contribuições.

| Versão | Marco |
| --- | --- |
| `v0.1.0` a `v0.6.0` (incluindo `v0.4.1`) | Marcos históricos de desenvolvimento |
| [`v1.0.0`](https://github.com/vitorhugo-santos/projeto-web-pastelaria-da-sogra/tree/v1.0.0) | Versão estável da AC2 |
| [`v1.0.1`](https://github.com/vitorhugo-santos/projeto-web-pastelaria-da-sogra/tree/v1.0.1) | Melhorias nas validações do checkout, cálculo de troco e documentação acadêmica |
| `main` | Ajuste visual, integração dos comentários da página Contato e consolidação da documentação final |

A evolução completa está disponível no [CHANGELOG](CHANGELOG.md) e no [histórico de commits](https://github.com/vitorhugo-santos/projeto-web-pastelaria-da-sogra/commits/main).

## Evolução futura

Com a conclusão da disciplina, encerramos o ciclo atual de desenvolvimento. Mantemos o código e a documentação disponíveis para futuras atividades acadêmicas.

Entre as possibilidades de evolução estão a implementação de backend e banco de dados, autenticação, painel administrativo, sistema de pedidos e integração de pagamentos. Essas funcionalidades fazem parte do [roadmap futuro](docs/gestao/roadmap-futuro-versao-comercial.md), não do escopo atual.

Para retomar o desenvolvimento, consulte as [orientações de contribuição](CONTRIBUTING.md).

## Equipe

- Vitor Hugo Rosario dos Santos
- Davi de Oliveira Silva
- Matheus Giachetti
- Gabriel Martins Antunes
- Gabriel Martins Antunes

*Os dois integrantes homônimos são pessoas distintas.*

**Instituição:** Centro Universitário Facens  
**Curso:** Engenharia da Computação  
**Disciplina:** Web Design  
**Orientador:** Deivison Takatu  
**Ano:** 2026

## Uso acadêmico

O projeto foi desenvolvido para fins educacionais. Marcas, fotografias e referências pertencem aos respectivos titulares. A aplicação não constitui um canal oficial de vendas da Pastelaria da Sogra.
