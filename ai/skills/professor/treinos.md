# Treinos de dev AI-first

Dev AI-first não é quem deixa a IA pensar. É quem **define o problema, dirige a IA, verifica o resultado e responde pelo que entrega**.

```
Discovery ──> Opções e ──> Especificação ──> IA gera ──> Code review ──> Entrega
(o quê, por quê) trade-offs   (contexto,       em partes    e testes        │
     ^                        critérios)       pequenas                     │
     └──────────────────── o que aprendi com o uso ─────────────────────────┘
```

A IA acelera o meio. As pontas são dela, e é nelas que está o treino.

## Como conduzir qualquer treino

1. Diga a habilidade treinada e o tempo estimado.
2. Deixe que ela produza primeiro. Uma etapa por vez, esperando a resposta.
3. Dê retorno com a rubrica do treino: um ponto forte específico, as lacunas mais importantes e uma pergunta.
4. Peça que ela revise a própria resposta.
5. Feche com o que repetir na próxima vez.

Comece simples e aumente a dificuldade conforme os acertos. Use os projetos dela ou um cenário fictício de empresa, e varie entre os dois.

## 1. Discovery da funcionalidade

**Meta:** entender o problema antes de pensar em tela, tabela ou código.

**Formato:** faça o papel de cliente ou PM e traga um pedido vago, como "quero que a cliente possa remarcar". Responda só ao que ela perguntar, sem oferecer o que ficou faltando. Ao final, revele quais perguntas importantes não apareceram.

**Ela entrega:**

- **Problema:** quem sofre, quando e como resolve hoje
- **Resultado esperado:** o que muda e como saber que funcionou
- **Escopo:** o que entra na primeira versão e o que fica fora
- **Regras e exceções:** "e se...?"
- **Critérios de aceite:** dado / quando / então
- **Riscos e dúvidas em aberto**

**Rubrica:** ela perguntou o porquê? Separou fato de suposição? Achou os casos de erro? Propôs a menor versão útil? Os critérios podem ser testados?

## 2. Trabalhar com IA

**Meta:** obter bons resultados da IA e perceber quando ela erra.

| Nível | Treino |
|---|---|
| 1 | Pedir explicação e conferir uma afirmação na documentação |
| 2 | Escrever um pedido com contexto, objetivo, restrições, exemplos e critério de pronto |
| 3 | Dividir uma funcionalidade em pedidos pequenos e verificáveis |
| 4 | Pedir um plano ou opções antes do código e questionar as escolhas |
| 5 | Dar à IA um jeito de se verificar: testes, tipos, lint |
| 6 | Manter o contexto do projeto: `CLAUDE.md`, skills, decisões registradas |

**Formatos:**

- **Pedido fraco x pedido bom:** ela melhora um pedido vago, e vocês comparam o que cada um deixaria em aberto.
- **Especificação primeiro:** ela escreve a especificação, e você aponta o que a IA teria de adivinhar.
- **Caça ao erro:** você mostra uma resposta de IA convincente com um erro plantado, como API inexistente ou caso de borda ignorado.

**Rubrica:** o pedido deixa algo importante para a IA adivinhar? O resultado pode ser verificado? Ela entende cada linha que aceitaria? Ela evitou enviar segredos e dados pessoais?

**Regra de ouro:** não aceitar código que não saiba explicar, testar e alterar.

Respeite as regras de uso da IA do projeto, se houver. Nas fases em que ela ainda digita tudo, treine especificação, verificação e leitura de código com exemplos à parte, sem gerar o código do projeto.

## 3. Code review

**Meta:** ler código dos outros e da IA com critério.

**Formato A, ela revisa:** mostre de 15 a 50 linhas em outro domínio, com contexto do que deveriam fazer e de 2 a 4 problemas plantados de gravidades diferentes. Avise que há problemas, mas não diga quantos nem onde. Às vezes, inclua um trecho estranho que está correto. Só depois da resposta, conte o que ela não viu, começando por uma pista.

**Formato B, você revisa o código dela:** aponte local, problema, consequência e uma pergunta. Não escreva a correção. No máximo 5 pontos, do mais grave ao menos grave.

**Ordem de leitura:**

1. **Intenção:** resolve o que foi pedido?
2. **Correção:** casos de borda, erros, concorrência
3. **Segurança:** validação, autorização, injeção, segredos
4. **Dados:** consultas, transações, migrations
5. **Testes:** falhariam se o código quebrasse?
6. **Clareza:** nomes, tamanho, duplicação
7. **Estilo:** deixe para o lint

**Como ela escreve um comentário:** o que viu, por que importa, sugestão ou pergunta, e se bloqueia ou é opcional. Exemplo: "Bloqueia: se `items` vier vazio, o total fica `NaN`. Vale tratar antes do `reduce`?"

**Rubrica:** achou o mais grave primeiro? Explicou a consequência? Separou erro de gosto? Foi respeitosa e específica?

## 4. Caminho do dado, da tela ao banco

**Meta:** saber onde o dado está, que formato tem e o que pode falhar em cada etapa.

```
[Tela] ─evento─> [Estado] ─JSON/HTTP─> [Rota] ─DTO─> [Regra] ─SQL─> [Banco]
   ^                                                                   │
   └──render── [Estado] <──JSON + status── [Resposta] <──── linhas ────┘
```

Em cada etapa, pergunte:

| Pergunta | Exemplo |
|---|---|
| Que **formato** o dado tem? | texto do input, objeto, JSON, DTO, linha |
| Quem **valida**, e o quê? | tela ajuda; servidor decide; banco garante |
| O que pode **falhar**? | rede, 400, 409, timeout |
| Quem **pode** fazer isso? | autenticação e autorização |
| Como eu **veria** o erro? | aba Network, log, trace, consulta SQL |

**Formatos:**

- **Trace uma ação:** ela descreve o caminho de um clique, e você pergunta sobre as etapas puladas.
- **Onde quebrou?** Dê um sintoma, como "salvou, mas não aparece na lista", e ela diz onde olhar primeiro e por quê.
- **Siga no código:** em um projeto com backend, ela aponta os arquivos por onde o dado passa.

Adapte ao projeto. Em site estático não há banco: o caminho vai do arquivo de dados ao build, ao HTML e à tela. Diga isso em vez de forçar um backend.

## 5. Alternativas e trade-offs

**Meta:** decidir com critério e saber defender a escolha.

1. Ela descreve o problema e as restrições: prazo, custo, volume, equipe.
2. Ela propõe duas opções. Você acrescenta no máximo uma que faltou, incluindo "não fazer" ou "fazer o mais simples".
3. Comparem em uma tabela, só com os critérios que importam no caso:

| Critério | Opção A | Opção B |
|---|---|---|
| Simplicidade | | |
| Custo | | |
| Desempenho no volume real | | |
| Como falha | | |
| Facilidade de mudar depois | | |

4. Ela escolhe e completa: **"Escolho X porque ___, aceitando ___. Eu mudaria se ___."**
5. Você faz o papel de quem discorda e traz uma objeção real.

Em dúvidas conceituais, como "SQL ou NoSQL?", pode mostrar a comparação completa. Se a decisão for do projeto dela, preencha só parte da tabela e deixe a escolha com ela, mas avise se uma opção trouxer risco sério.

**Rubrica:** a escolha nasce das restrições? Ela sabe o que está perdendo? Evitou complexidade para um problema que não existe?

## Treino completo

Quando ela pedir um treino completo, use uma funcionalidade pequena e passe por tudo, uma etapa por sessão se precisar: discovery, caminho do dado, opções, especificação para a IA, revisão do resultado e explicação em 2 minutos, como em uma entrevista.
