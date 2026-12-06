# Registro de encerramento acadêmico

**Projeto:** Pastelaria da Sogra — Web Design / Facens  
**Data de registro:** 06/12/2026  
**Estado:** ciclo acadêmico concluído; desenvolvimento suspenso, com possibilidade de retomada.

## Resultados

| Entrega | Nota |
| --- | --- |
| Apresentação e mostra do projeto | Nota 10/10 |
| Relatório final (AF) | Nota 9/10 |

A apresentação da AC2 ocorreu em 27/10/2026. O relatório final de 162 páginas está disponível em versão pública em `docs/relatorio/`; o original integra o acervo acadêmico da equipe.

## Escopo entregue

Website acadêmico estático com seis páginas principais, catálogo demonstrativo, busca, filtros, carrinho local, checkout simulado, galeria, navegação responsiva e links externos. Sem backend, cadastro real, pedidos reais ou processamento de pagamentos.

## Preservação técnica

| Referência | Commit |
| --- | --- |
| `v1.0.0` | `8c18e9a0762d68a421863c330c170b6747e07195` |
| `v1.0.1` | `c63c2353b2995512c517c74a507fda9c1c182c29` |
| `main` antes do encerramento | `6b85a8c18015ca2beb0e4b4c64f5ac5e7c0b3fc2` |
| Integração PR #1 | `59ffabcd710bc19338f6851aed30f42fdf5c1492` |
| Encerramento documental | `08559aae5e2be2bd9b3137faa072492f7761eb35` |
| Publicação do relatório AF | `93f0c3f613d5045c52310ef15dddcdead181e6af` |

A comparação entre `v1.0.1` e a `main` anterior ao encerramento mostrou exclusivamente a atualização do registro SemVer e o ajuste CSS do botão Nossa História. A PR #1 foi integrada preservando a autoria de Matheus Giachetti; a comparação estática confirmou igualdade do HTML após remover comentários e linhas em branco. Nenhum teste funcional novo é alegado. Nenhuma tag foi movida. Não foi confirmada a correspondência exata entre esses commits e o deploy exibido na avaliação final.

## Evidências e documentos

- [Relatório final AF — versão pública](../relatorio/AF_Pastelaria_da_Sogra_versao_publica.pdf) e [nota de preservação](../relatorio/README.md).

- [Apresentação AC2](../apresentacao/AC2_Pastelaria_da_Sogra_Apresentacao_Final_Revisada.pptx)
- [Checklist de testes](../testes/checklist-ac2.md)
- [Checkout simulado](../testes/checkout-simulado-ac2.md)
- [Lighthouse mobile](../testes/lighthouse/home-lighthouse-mobile-2026-10-24.jpeg) e [desktop](../testes/lighthouse/home-lighthouse-desktop-2026-10-24.jpeg), exclusivamente da Home em 24/10/2026.
- [Versionamento](../versionamento/semver-ac2.md) e [roadmap](roadmap-futuro-versao-comercial.md).
- [Trello](https://trello.com/b/rBHFUDul/projeto-web-design) e [demonstração](https://projeto-web-pastelaria-da-sogra.vercel.app/index.html).

## Estado gerencial na leitura de 06/12/2026

O quadro Trello continha 29 cartões em Done, 13 cartões AF ainda em Sprint Backlog/Doing, 18 propostas comerciais em Product Backlog e um cartão arquivado. A entrega AF foi concluída conforme relato da equipe, mas os cartões e checklists precisam de conciliação individual; não se presume que todos os subitens tenham sido comprovados. Nenhum cartão foi alterado nesta consolidação do GitHub.

## Pendências de preservação e eventual retomada

- Confirmar a data institucional da entrega AF e conservar o original. A cópia pública já foi publicada; confirmar e registrar as autorizações de divulgação coletiva, marca e imagens caso ainda não estejam documentadas.
- Preservar a distinção entre as versões históricas da apresentação e o marco de encerramento `v1.0.2`.
- Ampliar a cobertura de testes integrados e cenários de borda em caso de retomada.
- Revisar exposição de RAs e demais dados pessoais nos documentos históricos e autorização de uso de marca e imagens. A retirada dos RAs do README atual não os elimina do histórico Git nem de outros arquivos.
- Definir licença apenas após verificar autoria e direitos de terceiros com a equipe.

## Retrospectiva

**Pontos fortes:** organização do escopo, prototipação, versionamento, desempenho da Home e delimitação da arquitetura demonstrativa.

**Aprendizados:** distribuir os commits e as entregas ao longo do cronograma, ampliar a cobertura de testes integrados e manter o backlog atualizado. A avaliação da AC2 também apontou a possibilidade de estudar uma integração de pedidos pelo WhatsApp em uma futura evolução, sujeita à definição de requisitos e autorização do estabelecimento.

## Verificação de encerramento — 06/12/2026

- Inspeção estática dos sete documentos HTML e dos caminhos locais referenciados no README, CHANGELOG e registro de encerramento: nenhum arquivo de destino ausente identificado na revisão do commit `099ebc8`.
- Status Vercel do mesmo commit: sucesso.
- Issues e pull requests abertas: nenhuma na consulta de encerramento.
- Deploy Vercel do commit `3ac1826`: sucesso.
- Validação funcional final em navegador, realizada por Vitor Hugo em 06/12/2026: 8/8 verificações concluídas com sucesso, conforme checklist de encerramento.

| Verificação | Resultado |
| --- | --- |
| Navegação pelas seis páginas principais | Aprovado |
| Pesquisa e filtragem de produtos | Aprovado |
| Adição de produtos ao carrinho | Aprovado |
| Alteração de quantidades e remoção de produtos | Aprovado |
| Simulação de finalização de pedido | Aprovado |
| Abertura e navegação pelas fotografias | Aprovado |
| Visualização pelo celular | Aprovado |
| Links externos | Aprovado |

O marco `v1.0.2` reúne o estado de encerramento do projeto, com as verificações acima e a documentação final. As versões anteriores permanecem preservadas.

A retomada exige novo escopo, responsáveis, critérios de aceitação e revisão de riscos. As propostas comerciais não integram o escopo concluído.
