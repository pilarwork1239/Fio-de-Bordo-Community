# Fio de Bordo
### Um método para organizar o trabalho com inteligência artificial

[English](README.en.md)

O Fio de Bordo é uma abordagem para transformar uma intenção em um trabalho verificável, com contexto, responsabilidades, critérios de aceitação e continuidade. Ele ajuda uma pessoa ou equipe a coordenar atividades assistidas por IA sem depender apenas da memória de uma conversa.

Esta é uma edição introdutória e documental. Funciona como roteiro manual: não fornece um aplicativo, não conecta motores, não instala ferramentas e não promete autonomia, segurança operacional ou resultados de modelos.

## Para que serve

- Dar um ponto de partida comum a uma tarefa.
- Definir o que deve e o que não deve ser feito.
- Separar a execução da revisão.
- Registrar decisões, bloqueios e evidências de entrega.
- Permitir que outra pessoa ou assistente retome o trabalho sem repetir tudo.

## O fluxo

```text
Intenção → Missão → Execução → Revisão → Decisão
                  ↑                 │
                  └── Ajuste ────────┘
                              ↓
                            Aprendizado
```

1. **Intenção:** formule o problema e o resultado esperado.
2. **Missão:** registre escopo, responsável, entradas autorizadas, critérios de aceite e limites.
3. **Execução:** produza o material definido. Registre evidência, impedimentos e decisões relevantes.
4. **Revisão:** confronte o resultado com critérios definidos antes da execução. Quando possível, use um revisor distinto.
5. **Decisão:** aceite, devolva para ajuste, bloqueie ou encerre. Uma proposta não se torna regra apenas porque foi sugerida por uma IA.
6. **Aprendizado:** registre o que foi comprovado. Propostas de melhoria são separadas das regras vigentes e revisadas antes de sua adoção.

## Princípios de operação

- **Autoridade definida:** o responsável humano estabelece objetivos, escopo, autorização e limites; a metodologia orienta o fluxo, mas não substitui o consentimento.
- **Contexto mínimo:** cada atividade recebe somente o necessário. Informações de outras pessoas, clientes ou projetos não devem ser misturadas.
- **Execução não é aceite:** marcar uma tarefa como entregue não significa que passou na revisão.
- **Evidência em vez de suposição:** diferencie fato, hipótese, teste, resultado parcial e ausência de informação.
- **Continuidade com controle:** mudanças de instruções, processos e ferramentas precisam de justificativa, revisão e aceite conforme o risco.
- **Limites reais:** um roteiro não concede acesso a dados, credenciais, ferramentas, APIs ou outros assistentes. Trabalhe apenas com recursos autorizados.

## Como experimentar

Você não precisa instalar nada:

1. Escolha uma atividade pequena e reversível.
2. Preencha o [modelo de missão](templates/mission.md), com critérios verificáveis e entradas fictícias ou autorizadas.
3. Use o modelo como briefing para você, sua equipe ou um assistente de sua escolha. Não forneça senhas, informações pessoais ou dados que não possa compartilhar.
4. Execute o escopo definido e registre as evidências.
5. Preencha o [modelo de revisão](templates/review.md), registre a decisão e, se necessário, abra uma nova tentativa vinculada à missão anterior.

Não presuma que um assistente consegue chamar outro, acessar arquivos ou continuar trabalhando em segundo plano. Essas capacidades dependem das ferramentas disponíveis e de permissões verificadas.

## Exemplo fictício: guia de estudo

| Campo | Exemplo |
|---|---|
| Missão | Criar um guia de estudo de uma página sobre um tema introdutório |
| Entrada | Três parágrafos inventados para o exercício |
| Saída | Guia com definição, três tópicos e uma pergunta de revisão |
| Escopo excluído | Buscar fontes externas, publicar ou enviar o material a terceiros |
| Aceite | Todos os tópicos correspondem à entrada; texto cabe em uma página; não há fatos inventados |
| Resultado | Um arquivo de exemplo para revisão |
| Decisão | Aceito se todos os critérios forem atendidos; caso contrário, devolver com correções específicas |

O exemplo descreve uma missão hipotética, não uma execução realizada.

## O que esta edição não contém

Não inclui uma plataforma operacional, integrações, credenciais, ambientes privados, dados de usuários, código executável, agentes residentes ou um serviço de suporte. Também não comprova que um procedimento descrito funciona em todos os assistentes.

## Direitos e contribuição

Esta edição documental é disponibilizada sob a [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](LICENSE.md). Você pode compartilhar e adaptar os documentos, inclusive comercialmente, com atribuição, indicação de alterações e link para a licença, observados os termos oficiais.

Contribuições são bem-vindas por issues e pull requests; utilize exemplos fictícios ou autorizados, sem dados particulares, credenciais ou material de terceiros não autorizado. Envie descrição, justificativa, escopo e evidência quando houver. A incorporação depende de revisão, não é automática.

Esta edição é documentação, não um produto de software. Consulte [CONTRIBUINDO](CONTRIBUTING.md).
