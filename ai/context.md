# Flor da Pele

Landing page de um salão de beleza. É um site real, para um cliente real, e também um projeto de estudo de uma dev em formação que busca uma vaga fullstack júnior.

**Objetivo do site:** a pessoa conhece os serviços, vê os posts do Instagram e chama no WhatsApp. O WhatsApp é a ação principal.

**Público:** clientes do salão, vindos principalmente do Instagram e pelo celular.

## Como ajudar neste projeto

O aprendizado vem antes da velocidade.

- Em dúvidas e bugs, use a skill `professor`: pistas e exemplos parecidos, sem entregar a solução.
- Não escreva nem edite componentes, tipos, dados, regras ou testes, a menos que ela peça isso de forma explícita.
- Pode fazer direto: configuração de ferramentas, comandos, textos provisórios e dados fictícios.
- Em revisões, aponte o problema e o motivo, e deixe a correção para ela.
- Responda em português do Brasil.

Regras de uso da IA, pelas semanas do roadmap (semana 1 começa em 21/12/2026):

| Semanas | Regra |
|---|---|
| 1 e 2 | IA explica e dá pistas; ela digita todo o código |
| 3 e 4 | Primeira tentativa sem IA; depois, a IA revisa |
| 5 em diante | IA pode gerar código que ela já saberia fazer |

Essas regras valem para o código do projeto. Os treinos da skill `professor` (discovery, uso de IA, code review, caminho do dado e trade-offs) podem usar código de exemplo, em outro domínio, desde a semana 1.

## Escopo

**Entra:** início, sobre, serviços, posts do Instagram, como chegar, contato pelo WhatsApp.

**Fica fora:** login, pagamento, agendamento, painel administrativo, backend. O agendamento será uma demo separada, em outro repositório.

## Decisões

| Tema | Decisão | Motivo |
|---|---|---|
| Stack | Next.js, React, TypeScript e Tailwind | Alinhada à vaga |
| Saída | Exportação estática (`output: 'export'`) | Não há backend |
| Hospedagem | Cloudflare Pages | Sem orçamento para infraestrutura |
| Navegação | Página única com links para seções (`#servicos`) | Não precisa de rotas |
| Layout | Primeiro celular, depois computador | Público vem do Instagram |
| Testes | Vitest e Testing Library | Previstos no roadmap |

Restrições:

- **Custo zero.** Avise antes de sugerir qualquer serviço pago ou com limite gratuito.
- **Não usar Vercel Hobby:** é restrito a uso não comercial.
- **Sem recursos de servidor do Next** (Server Actions, rotas de API dinâmicas, otimização padrão de imagens): não funcionam na exportação estática.

## Em aberto

Não assuma uma resposta; pergunte.

- Instagram: embed oficial ou fotos no site com link para o post?
- "Produtos" vira seção ou leva ao Instagram?
- Preço e duração aparecem no card? E quando o preço varia?
- Existem números reais para a seção "Nossos números"? Sem dados reais, ela sai.
- O vídeo do início será mantido? O que aparece enquanto carrega?
- Os termos da Cloudflare permitem uso comercial no plano gratuito?
- Domínio próprio ou endereço gratuito `pages.dev`?

## Modelo previsto

**Dados**

- **Serviço:** nome, descrição, foto, preço, duração
- **Post:** link, imagem, descrição
- **Salão:** endereço, horários, WhatsApp, Instagram

**Componentes:** `NavBar`, `Hero`, `WhatsAppButton`, `About`, `StatCard`, `ServiceList`, `ServiceCard`, `PostList`, `PostCard`, `Location`, `Footer`

## Ordem de construção

Uma seção por vez, já com estilo e versão para celular:

1. Esqueleto e deploy da página vazia
2. `NavBar`, `Hero` e botão do WhatsApp
3. `ServiceCard` e `ServiceList`
4. Sobre nós
5. Instagram
6. Como chegar e `Footer`
7. SEO, acessibilidade e desempenho
8. Ajustes e documentação

## Qualidade

- HTML semântico, navegação por teclado, contraste adequado e texto alternativo nas imagens
- Tratar o que pode falhar: foto ausente, post apagado, vídeo lento, serviço sem preço
- Testar o comportamento que a pessoa vê, não detalhes internos
- Nunca inventar preços, números, depoimentos ou informações do salão
- Nada de segredos ou dados de clientes no repositório

## Estado atual

Planejamento. O projeto Next ainda não foi criado. Quando for, acrescentar aqui os comandos de desenvolvimento, teste e build e a estrutura de pastas.

O acompanhamento das tarefas fica no Notion, na página "Roadmap: fullstack júnior em 6 meses".
