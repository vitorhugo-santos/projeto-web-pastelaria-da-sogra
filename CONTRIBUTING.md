# Orientações para futuras contribuições

O ciclo acadêmico está encerrado desde o registro de 06/12/2026. Não há manutenção ativa prometida. Estas orientações constituem uma proposta de procedimento para eventual retomada, não uma política previamente aprovada por todos os integrantes.

1. Definir novo objetivo, escopo, responsáveis e critérios de aceitação com a equipe. Consultar o [roadmap](docs/gestao/roadmap-futuro-versao-comercial.md).
2. Conferir o estado de `main`, tags, deploy e testes existentes. Preservar as tags históricas e não reescrever o histórico.
3. Criar um cartão no Trello para a tarefa; utilizar issue no GitHub quando houver necessidade técnica de rastreio complementar.
4. Criar branch específica a partir da base aprovada (`feat/`, `fix/` ou `docs/`), com commits pequenos e descritivos.
5. Executar localmente via servidor HTTP (por exemplo, Live Server); testar navegação, responsividade, acessibilidade e fluxos afetados. Não usar dados pessoais reais no checkout demonstrativo.
6. Abrir pull request com objetivo, arquivos alterados, testes executados e limitações. Revisar o diff e obter aprovação antes de integrar.
7. Atualizar documentação, changelog e Trello; para uma nova versão, identificar o commit homologado e criar nova tag sem mover as existentes.

## Cuidados

- Não apresentar o site como canal oficial de vendas. Funcionalidades comerciais dependem de autorização, requisitos e revisão de segurança e privacidade.
- Não incluir credenciais, documentos pessoais ou informações acadêmicas desnecessárias.
- Respeitar autoria, direitos de imagem e marca; licença de código e ativos deve ser acordada antes de reutilização fora do escopo autorizado.
- Não publicar métricas ou resultados sem evidências, nem modificar registros históricos para simular práticas passadas.

Referência: [encerramento acadêmico](docs/gestao/encerramento-academico.md).
