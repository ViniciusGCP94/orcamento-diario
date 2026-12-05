# Orçamento Mensal

Aplicativo web para organizar o dinheiro do mês e saber quanto posso gastar por dia. Eu registro o que recebo (salário, adiantamento, décimo terceiro, serviços), as contas que preciso pagar e as compras que faço, e o app calcula o limite diário a partir do saldo real.

> **Status:** em construção. O desenvolvimento é organizado por features, cada uma em uma branch com Pull Request. O checklist da seção "Roadmap" é marcado a cada PR concluído.

## O problema

Quando o dinheiro entra em dois momentos do mês (salário e adiantamento), é difícil saber se posso gastar hoje sem faltar depois. O app divide o saldo de cada recebimento pelos dias que ele precisa durar e mostra o valor diário, recalculado a cada lançamento.

## Como funciona

1. Antes de cada lançamento, escolho o tipo: **Recebimento** (soma), **Conta** ou **Compra** (subtraem).
2. Cada conta ou compra desconta de um recebimento. O app confere o saldo e avisa se ele não cobre o valor.
3. O limite diário mostra quanto posso gastar por dia com o dinheiro que está valendo hoje.
4. Posso navegar entre meses, editar, duplicar lançamentos e exportar um backup.

## Regras de negócio

**Datas de recebimento**
- Dia útil para pagamento: segunda a sexta, exceto feriados.
- Salário previsto: conta-se os dias do mês de segunda a sábado (domingos e feriados não entram); o 5º dia contado é a data base. Se cair no sábado, o pagamento é na sexta anterior.
- Adiantamento previsto: dia 20. Se cair em sábado, domingo ou feriado, vai para o último dia útil anterior.
- Feriados: nacionais fixos, Sexta-feira Santa e uma lista de feriados extras cadastrada por mim.

**Período de um recebimento**
- Vai da data do recebimento até o dia anterior à próxima entrada de dinheiro (o dia final não faz parte do período).
- O fim é calculado pela próxima data prevista de salário ou adiantamento. Se já existir outro recebimento cadastrado com data diferente, o app pergunta qual data usar. O campo "Vale até" também pode ser editado.

**Limite diário**
- Para cada recebimento ativo hoje: saldo dividido pelos dias restantes do período. O limite é a soma desses valores.
- Mês passado não tem limite diário. Em mês futuro, a referência é o dia 1.
- A sobra de um período não passa sozinha para o próximo: eu lanço como um novo recebimento.

**Contas e compras**
- Descontam na hora do cadastro, mesmo com data futura dentro do mês.
- Podem ser divididas entre mais de um recebimento (alocações). Um recebimento com saldo negativo pode ser coberto por outro do mesmo mês.
- O percentual de cada item é o valor dividido pelo total recebido no mês.
- Os cálculos usam centavos inteiros para evitar erros de ponto flutuante.

## Decisões de projeto

| Decisão | Escolha | Motivo |
|---|---|---|
| Protótipo | Google AI Studio (React + TypeScript), dados no localStorage | Validar as regras rápido, sem servidor |
| Linguagem no repositório | JavaScript primeiro, TypeScript depois em uma branch de estudo | Entender a diferença entre as duas versões antes de trocar |
| Persistência | PostgreSQL com API Node/Express desde o início, evoluindo por migrações |
| Sobra entre períodos | Lançada manualmente como recebimento | Mantém o cálculo simples e sob meu controle |
| Datas | Texto no formato AAAA-MM-DD, sem fuso horário | Evita o erro de um dia que acontece com `new Date("AAAA-MM-DD")` |
| Fluxo no Git | Uma branch por feature, Conventional Commits em português, um PR por branch | Histórico fácil de ler |
| Arquitetura | Cálculos no cliente, servidor guarda e valida os dados | Mantém o comportamento validado no protótipo e a API simples |

## Processo de desenvolvimento

O protótipo foi gerado no Google AI Studio a partir de prompts escritos por mim, com as regras de negócio definidas e refinadas em conversa com o Claude. Depois, o código foi convertido para JavaScript e reorganizado em features, uma por branch. As regras foram testadas com dados reais do meu orçamento.

## Tecnologias

React, Vite, Tailwind CSS e lucide-react. Na etapa de persistência: Node.js, Express e PostgreSQL.

## Como rodar

```bash
npm install
npm run dev
```

> Esta seção será atualizada quando a API e o banco entrarem.

## Roadmap

Cada item é marcado quando o PR correspondente é concluído.

**Protótipo (reconstruído em ordem)**
- [ ] Estrutura do projeto (Vite, React, Tailwind)
- [ ] Lançamentos básicos (Recebimento, Conta, Compra)
- [ ] Limite diário
- [ ] Desconto por recebimento, com aviso de saldo
- [ ] Navegação entre meses
- [ ] Backup: exportar e importar
- [ ] Editar lançamentos
- [ ] Rateio entre recebimentos e cobertura de saldo negativo
- [ ] Duplicar lançamentos
- [ ] Datas previstas e feriados
- [ ] Limite diário por período
- [ ] Quadros separados de recebimentos e de contas e compras
- [ ] Tela "Por tipo" com resumo por recebimento
- [ ] Refatorar o formulário de lançamento em componentes menores

**Persistência**
- [ ] API Express e schema PostgreSQL
- [ ] Front-end consumindo a API
- [ ] Importar o backup do protótipo para o banco

**Estudo**
- [ ] Migrar para TypeScript
- [ ] Testes automatizados

**Ideias futuras**
- [ ] Categorias e gráfico de percentual por categoria
- [ ] Contas pagas, com comprovante
- [ ] Gastos indecisos, com dia marcado para decidir
- [ ] Gasto planejado sem valor definido
- [ ] Lembrete de compras a partir da notificação do banco (Android)
- [ ] Dicas e perguntas com IA

## Padrão de commits e branches

- Branches: `feat/nome-da-feature`, `fix/...`, `refactor/...`, `docs/...`, `chore/...`
- Commits em português, no formato Conventional Commits: `feat: adicionar duplicação de lançamentos`
- Todo PR atualiza o checklist deste README quando conclui uma etapa.
