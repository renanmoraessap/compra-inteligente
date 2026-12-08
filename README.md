# Compra Inteligente — Blueprint Funcional

> **Estado:** Em elaboração · **Versão:** 0.17 · **Última atualização:** 08/12/2026

Este documento descreve a solução **Compra Inteligente** do ponto de vista funcional: o que é, a quem se destina, como funciona e como vai ser construída. É atualizado à medida que surgem novas informações.

> **Convenção:** os itens marcados com 💡 **Sugestão** não vieram da definição original do projeto. São propostas para validar, que podem ser confirmadas, ajustadas ou removidas.

---

## Índice

1. [Visão geral](#1-visão-geral)
2. [Problema e oportunidade](#2-problema-e-oportunidade)
3. [Objetivos e indicadores de sucesso](#3-objetivos-e-indicadores-de-sucesso)
4. [Público-alvo e perfis de utilizador](#4-público-alvo-e-perfis-de-utilizador)
5. [Âmbito](#5-âmbito)
6. [Funcionalidades](#6-funcionalidades)
7. [Fluxos e ecrãs principais](#7-fluxos-e-ecrãs-principais)
8. [Regras de negócio](#8-regras-de-negócio)
9. [Requisitos não funcionais](#9-requisitos-não-funcionais)
10. [Integrações e dados](#10-integrações-e-dados)
11. [Arquitetura (visão geral)](#11-arquitetura-visão-geral)
12. [Roadmap e fases](#12-roadmap-e-fases)
13. [Riscos e dependências](#13-riscos-e-dependências)
14. [Questões em aberto](#14-questões-em-aberto)
15. [Glossário](#15-glossário)
16. [Histórico de alterações](#16-histórico-de-alterações)

---

## 1. Visão geral

A **Compra Inteligente** é um sistema que ajuda o utilizador a **gastar menos nas compras mensais de supermercado**.

O utilizador envia a fatura de cada compra, por fotografia ou ficheiro. Uma inteligência artificial (IA) lê a fatura, identifica os produtos comprados e regista os detalhes no histórico do utilizador. Com base nesse histórico, o sistema recomenda **onde, quando e quanto comprar** para obter a maior poupança possível.

**Em resumo, a solução:**

1. **Regista** as compras automaticamente a partir das faturas.
2. **Aprende** os hábitos de consumo do utilizador (o que compra, em que quantidade e com que frequência).
3. **Recomenda** formas de poupar: promoções, mercados mais baratos, quantidades certas e listas de compras otimizadas.

## 2. Problema e oportunidade

**O problema.** As compras de supermercado são uma despesa recorrente e com peso no orçamento das famílias. Comparar preços entre mercados, acompanhar promoções e lembrar quanto se consome de cada produto é trabalhoso. Por isso, a maioria das pessoas compra por hábito e acaba por pagar mais do que precisava.

**A oportunidade.** As faturas que o consumidor já recebe contêm a informação necessária para perceber os seus padrões de consumo. Ao automatizar a leitura dessas faturas e cruzá-las com preços e promoções, é possível dar ao utilizador recomendações de poupança personalizadas sem exigir esforço manual.

## 3. Objetivos e indicadores de sucesso

| Objetivo | Indicador (KPI) | Meta no MVP |
|---|---|---|
| Reduzir o gasto do utilizador em supermercado | Poupança efetiva média (RN-27), em % do custo dos mesmos produtos no mercado de referência | **≥ 10 %** (critério C-02) |
| Criar o hábito de uso | N.º de utilizadores ativos durante 3 meses consecutivos | **≥ 50 utilizadores** (critério C-01) |
| Tornar o registo de compras automático e fiável | % de itens da fatura lidos corretamente pela IA (nome, quantidade e preço) | ≥ 95 % (critério de escolha do modelo, Q-20) |
| Gerar recomendações úteis | % de utilizadores ativos (C-01) que abrem a lista de compras pelo menos uma vez por mês | **≥ 90 %** |

### 3.1 Critérios de validação do MVP

A ideia é considerada **validada** quando os dois critérios seguintes forem cumpridos no mesmo período:

| ID | Critério | Como se mede |
|---|---|---|
| C-01 | **Utilização:** pelo menos **50 utilizadores** usam a aplicação durante **3 meses consecutivos** | Um utilizador conta se, em cada um dos 3 meses, enviou pelo menos uma fatura. Esta é a definição de "utilizador ativo" usada no MVP. |
| C-02 | **Poupança confirmada:** poupança efetiva média de pelo menos **10 %** | Calculada **apenas a partir das faturas de compras feitas depois de consultar a lista** (RN-27). Para cada utilizador: poupança efetiva (RN-27) ÷ custo dos mesmos produtos, nas mesmas quantidades, no seu mercado de referência (RN-17), na data da compra. Faz-se a média entre os utilizadores que contam para o C-01. |

O back-office de monitorização (F-19) mostra o estado dos dois critérios, para acompanhar o progresso da validação.

**Hipótese a validar com o MVP:** ao registar as suas compras na aplicação, o utilizador recebe informação valiosa sobre onde e em que produtos pode poupar. O MVP serve para comprovar esta hipótese antes de investir em funcionalidades adicionais.

**Monetização:** nenhuma no MVP. A aplicação é gratuita. O modelo de negócio será definido depois de validada a ideia (Q-06).

## 4. Público-alvo e perfis de utilizador

| Perfil | Descrição | Necessidades principais |
|---|---|---|
| Consumidor final | Pessoa ou família que faz as compras de supermercado da sua casa de forma regular | Poupar dinheiro, saber onde comprar mais barato, evitar comprar a mais ou a menos |

## 5. Âmbito

### 5.1 Segmento

O foco são as **compras de supermercado para uma casa**: praticamente todos os produtos que uma casa compra regularmente num supermercado. Por exemplo:

- Alimentação e bebidas (incluindo bebidas alcoólicas)
- Produtos de higiene pessoal e beleza
- Produtos de limpeza e casa (detergentes, papel higiénico, rolos de cozinha, sacos do lixo…)
- Produtos para bebé e para animais de estimação
- Qualquer outro produto de compra recorrente vendido em supermercado

Esta lista é exemplificativa. A regra é: **todos os itens de um talão de supermercado são lidos e comparados**, desde que existam no catálogo dos mercados ou nas faturas dos utilizadores. As categorias usadas estão na secção 10.6.

**Fora do segmento no MVP:** compras de empresas e comércios (ver 5.2 e 12).

### 5.2 Âmbito do MVP

**Dentro do MVP**

| Área | O que inclui | Referência |
|---|---|---|
| Conta de utilizador | Registo e login com email e palavra-passe, conta Google ou conta Apple. Recuperação de palavra-passe, perfil e eliminação de conta | F-14, E-01, E-09 |
| Registo de faturas | Envio por fotografia ou ficheiro, leitura por IA, histórico de compras | F-01 a F-04, F-09, E-02, E-07 |
| Identificação de produtos | Pedido de ajuda ao utilizador quando a IA não reconhece o produto, dicionário partilhado | F-10, 7.4, E-03 |
| Incentivos à colaboração | Benefício imediato, pontos e níveis, impacto na comunidade | F-11 a F-13, 7.5 |
| Preços dos mercados | Recolha diária nos sites dos mercados com loja online e preços agregados das faturas | 10.3, 10.4 |
| Dashboard de poupanças | Ecrã inicial com a poupança possível (a partir da primeira fatura) e a poupança efetiva (depois de compras feitas com as listas) | F-15, E-04, 7.7 |
| Relatório de preços de hoje | Produtos habituais do utilizador que hoje estão mais baratos noutro mercado | F-16, E-05 |
| Consolidado do mês | Resumo de gastos e poupança potencial do mês | F-17, E-06 |
| Lista de compras | Lista sempre disponível e atualizada automaticamente, em dois tipos: mais económica (vários mercados) e mais cómoda (um só mercado). Regras de permanência, produtos fixados, quantidade em falta no mês, sugestão opcional de similares e notas de promoções condicionais | F-06 a F-08, F-20, 7.3, E-08 |
| Notificações | Fatura registada e análise pronta | F-18 |
| Back-office | Página interna com: monitorização da recolha diária de preços, lista de revisão das associações sinalizadas (confirmar ou rejeitar) e estado dos critérios de validação (3.1). A tabela de pontos e níveis é gerida diretamente na base de dados no MVP | F-19, E-10 |

**Fora do MVP**

- Leitura de folhetos promocionais (Fase 2) e parcerias ou compra de dados (Fase 3).
- **Alertas proativos de promoções (F-05).** Decisão: ficam fora do MVP. O MVP serve para comprovar que o registo das compras gera informação valiosa sobre onde e em que produtos poupar. O relatório de preços de hoje (E-05) cobre esta necessidade de forma passiva.
- **Localização do utilizador.** Decisão: não é usada no MVP. Os preços vêm dos sites e das faturas dos utilizadores, e só são abrangidas grandes cadeias, com preços iguais ou muito próximos em todo o país.
- Compra direta através da aplicação: a solução recomenda, mas a compra é feita pelo utilizador no mercado.
- Compras fora do contexto de supermercado (ex.: eletrónica, vestuário, farmácia).
- Compras de empresas e comércios (ex.: cafés, restaurantes, pequenas lojas). É uma evolução possível depois da validação (secção 12).

## 6. Funcionalidades

| ID | Funcionalidade | Descrição | Prioridade |
|---|---|---|---|
| F-01 | Envio de fatura por fotografia | O utilizador fotografa o talão com a câmara do telemóvel, dentro da aplicação. Talões longos podem ser enviados em várias fotografias. Formatos aceites em RN-31. | MVP |
| F-02 | Envio de fatura por ficheiro | O utilizador carrega a fatura a partir de um ficheiro: PDF ou imagem nos formatos usados pelo iPhone e pelo Android (RN-31). | MVP |
| F-03 | Leitura da fatura por IA | A IA extrai da fatura todos os dados possíveis: produtos, preços, quantidades, local (mercado/loja) e data da compra. | MVP |
| F-04 | Histórico de compras | Os dados extraídos ficam guardados na base de dados do utilizador, formando o seu histórico de consumo. | MVP |
| F-05 | Alerta de promoções e preços mais baixos | O sistema avisa proativamente quando um produto que o utilizador costuma comprar está em promoção ou mais barato noutro mercado. | Fora do MVP |
| F-06 | Quantidade recomendada | Com base no histórico mensal, o sistema sugere a quantidade adequada de cada produto para o utilizador (RN-20). | MVP |
| F-07 | Lista "mais económica" (vários mercados) | Cada produto da lista aparece no mercado onde está mais barato hoje, para maximizar a poupança total (RN-18). | MVP |
| F-08 | Lista "mais cómoda" (um só mercado) | A lista é mostrada no mercado onde o total é mais baixo, mesmo que alguns produtos estejam mais baratos noutros mercados (RN-19). | MVP |
| F-09 | Correção dos dados lidos | O utilizador pode corrigir os itens de uma fatura já registada (nome, quantidade, preço) no detalhe da fatura (E-07). | MVP |
| F-10 | Identificação de produtos com ajuda do utilizador | Quando o sistema não consegue associar uma linha da fatura (ex.: "LEITE UHT 1L") a um produto do catálogo, pede ajuda ao utilizador para identificar o produto. A associação fica guardada e passa a servir para todos os utilizadores (ver 7.4). | MVP |
| F-11 | Benefício imediato da identificação | Depois de o utilizador identificar um produto, o sistema mostra de imediato o que ele ganha com isso: comparação de preço noutros mercados e/ou consumo desse produto. Mostra também quantos produtos faltam identificar para completar a análise do mês (ver 7.5.1). | MVP |
| F-12 | Pontos e níveis | O utilizador ganha pontos pelas identificações confirmadas e sobe de nível ao atingir determinados totais (ver 7.5.2). | MVP |
| F-13 | Impacto na comunidade | O sistema mostra ao utilizador quantas pessoas beneficiaram dos produtos que identificou e a poupança estimada que isso lhes proporcionou (ver 7.5.3). | MVP |
| F-14 | Conta de utilizador | Registo e login com email e palavra-passe, conta Google ou conta Apple. Recuperação de palavra-passe, edição do perfil e eliminação da conta com todos os dados (RGPD). | MVP |
| F-15 | Dashboard de poupanças | Ecrã inicial com dois estados: poupança possível (a partir da primeira fatura) e poupança efetiva (depois de compras feitas com as listas da aplicação). Ver E-04 e 7.7. | MVP |
| F-16 | Relatório de preços de hoje | Lista detalhada dos produtos habituais do utilizador que hoje estão mais baratos noutro mercado, com a diferença de preço (E-05). | MVP |
| F-17 | Consolidado do mês | Resumo mensal: total gasto, gasto por mercado, poupança potencial e comparação com o mês anterior (E-06). | MVP |
| F-18 | Notificações | Avisos ao utilizador: fatura registada com sucesso e análise de poupanças pronta. | MVP |
| F-19 | Back-office | Área interna, só para a equipa, com três partes: (1) **Monitorização da recolha de preços:** última execução e resultado de cada coletor, número de produtos recolhidos por mercado, falhas e quedas anormais (R-06). (2) **Revisão de associações:** lista das associações sinalizadas (respostas diferentes para o mesmo nome, RN-08), com o nome na fatura, o mercado, as respostas dos utilizadores e botões "confirmar" e "rejeitar"; a equipa pode também procurar e corrigir qualquer associação. (3) **Critérios de validação:** estado dos critérios C-01 e C-02 (3.1). No MVP, a tabela de pontos e níveis é gerida diretamente na base de dados. | MVP |
| F-20 | Sugestão de produtos similares (opcional) | Na lista de compras, o utilizador pode pedir uma versão da lista com alguns produtos trocados por similares mais baratos (ex.: marca própria). Só é mostrada se o utilizador quiser (RN-24). | MVP |

## 7. Fluxos e ecrãs principais

### 7.1 Fluxo principal do MVP: registar uma compra

1. O utilizador faz **login** (E-01).
2. Escolhe **enviar fatura** e tira uma fotografia do talão com a câmara **ou** carrega um ficheiro PDF ou de imagem (E-02, RN-31).
3. Antes de enviar, o sistema verifica a qualidade da imagem (desfocada, cortada, escura) e pede nova fotografia se necessário.
4. A IA lê a fatura e extrai os dados: mercado, data, produtos, quantidades e preços.
5. O sistema verifica se a fatura já foi registada (mesmo mercado, data, número da fatura e total). Se for duplicada, avisa o utilizador e não a regista outra vez.
6. Se houver produtos que a IA não reconhece, o sistema **pede a confirmação de alguns produtos** (fluxo 7.4, E-03), no máximo 5 por fatura no MVP (RN-09).
7. O sistema mostra a notificação: **"Fatura registada com sucesso. Em breve vai ver a análise das suas poupanças."**
8. Em segundo plano, o sistema calcula a análise: compara cada item com os preços dos outros mercados na data da compra e hoje (RN-16).
9. Quando a análise termina, o utilizador recebe a notificação **"A sua análise de poupanças está pronta"**, que abre o dashboard (E-04).

**Casos de erro:**

- **A IA não consegue ler a fatura:** o sistema informa o utilizador e pede uma nova fotografia ou ficheiro.
- **O documento não é uma fatura de supermercado:** o sistema informa que só são aceites faturas de supermercado e não regista o documento.
- **O mercado da fatura não está abrangido:** a fatura é registada no histórico, mas os seus preços não entram nas comparações.

### 7.2 Receber recomendações de poupança

1. O sistema analisa o histórico de compras do utilizador.
2. Cruza esse histórico com os preços e promoções disponíveis nos mercados.
3. Apresenta ao utilizador as oportunidades encontradas:
   - produtos habituais em promoção ou mais baratos noutro mercado;
   - quantidade recomendada para cada produto.

### 7.3 Consultar a lista de compras

1. O utilizador abre a lista de compras (E-08) a qualquer momento. A lista está sempre atualizada: não é preciso pedi-la.
2. O sistema mostra os produtos ativos (RN-28), com a quantidade em falta este mês (RN-30) e os preços do dia.
3. O utilizador alterna entre os dois tipos de lista:
   - **Mais económica:** a lista é repartida pelos mercados onde cada produto está mais barato (maior poupança, mais deslocações);
   - **Mais cómoda:** a lista é feita no mercado com o menor total (mais prático, poupança possivelmente menor).
4. O sistema mostra o total estimado e a poupança prevista de cada tipo.
5. O utilizador pode fixar, retirar, ajustar ou adicionar produtos.

### 7.4 Identificar um produto desconhecido com ajuda do utilizador

**Contexto.** Na fatura, os produtos aparecem com nomes abreviados e sem código de barras. Por exemplo, de "LEITE UHT 1L" o sistema sabe apenas o nome impresso e que foi comprado no Continente, mas não sabe a marca nem o produto exato. Este fluxo resolve esses casos com a ajuda de quem fez a compra.

**Ideia central.** Cada nome impresso só precisa de ser identificado **uma vez por mercado**. Depois de identificado, a associação fica guardada num **dicionário partilhado** (nome na fatura + mercado → produto) e é reutilizada automaticamente para todos os utilizadores. Assim, os pedidos de ajuda são frequentes no início e tornam-se raros à medida que a base de utilizadores cresce.

**Passos:**

1. A IA lê a fatura e tenta associar cada linha a um produto do catálogo, consultando primeiro o dicionário partilhado.
2. Se encontrar a associação com confiança suficiente, regista o item sem pedir nada ao utilizador.
3. Se não encontrar, pede ajuda ao utilizador, do método mais rápido para o mais demorado:
   1. **Escolher numa lista.** O sistema mostra 2 ou 3 produtos prováveis do catálogo daquele mercado (com imagem) e o utilizador toca no correto.
   2. **Ler o código de barras** do produto com a câmara. É a forma mais fiável, porque o código de barras (EAN) identifica o produto exato.
   3. **Tirar uma fotografia ao produto.** A IA identifica o produto pela embalagem (marca, nome, tamanho). Serve como alternativa quando não é possível ler o código de barras.
4. O sistema guarda a associação no dicionário partilhado.
5. Se o utilizador não ajudar, o item fica guardado como "por identificar". Continua a contar no histórico, mas não entra nas comparações de preço até ser identificado.
6. Logo a seguir, o sistema mostra o benefício imediato da identificação (7.5.1) e regista os pontos como pendentes até a associação ser confirmada (7.5.2).

### 7.5 Incentivos à colaboração

O objetivo destes incentivos é levar o utilizador a ajudar na identificação de produtos (fluxo 7.4). O incentivo principal é o benefício direto para o próprio utilizador. Os pontos, os níveis e o impacto na comunidade reforçam esse benefício.

**Princípio de design:** os incentivos são discretos. Não bloqueiam nenhuma funcionalidade, não interrompem o envio de faturas e não ocupam o ecrã principal. Um utilizador que não se interesse por pontos pode usar a aplicação normalmente.

#### 7.5.1 Benefício imediato (F-11)

Assim que o utilizador identifica um produto, o sistema mostra uma mensagem curta com informação útil sobre esse produto. Exemplos:

- **Comparação de preço:** "Este leite está 0,30 € mais barato no Pingo Doce."
- **Consumo:** "Comprou este produto 4 vezes este mês."
- **Progresso da análise:** "Faltam 3 produtos por identificar para calcular a sua poupança completa deste mês."

Regras de apresentação:

1. Se houver uma comparação de preço com poupança, mostra-se essa mensagem.
2. Se não houver, mostra-se a mensagem de consumo.
3. A mensagem de progresso aparece sempre que existam produtos por identificar nas faturas do mês corrente.

#### 7.5.2 Pontos e níveis (F-12)

**Pontos por ação** (valores iniciais, configuráveis pelo administrador do sistema sem alterar o código):

| Ação | Pontos |
|---|---|
| Identificar um produto pela leitura do código de barras | 10 |
| Identificar um produto por fotografia | 8 |
| Identificar um produto escolhendo numa lista de sugestões | 5 |
| Bónus: ser o primeiro utilizador a identificar aquele nome de fatura naquele mercado | +5 |
| Confirmar uma associação já sugerida por outro utilizador | 3 |

**Níveis** (valores iniciais, configuráveis):

| Nível | Nome | Pontos acumulados |
|---|---|---|
| 1 | Cliente | 0 |
| 2 | Poupador | 100 |
| 3 | Caçador de Promoções | 500 |
| 4 | Mestre das Compras | 1500 |

**Apresentação:**

- O nível atual (nome e ícone) e o total de pontos aparecem no perfil do utilizador.
- Uma barra de progresso mostra quantos pontos faltam para o nível seguinte.
- Quando o utilizador sobe de nível, recebe uma notificação simples dentro da aplicação.

#### 7.5.3 Impacto na comunidade (F-13)

O sistema mostra ao utilizador o efeito das suas contribuições noutras pessoas. Exemplo: "Os produtos que identificou ajudaram 230 pessoas a poupar 412 €."

Definição dos indicadores:

- **Pessoas ajudadas:** número de outros utilizadores com pelo menos um item de fatura identificado automaticamente através de uma associação confirmada para a qual este utilizador contribuiu.
- **Poupança proporcionada:** soma das poupanças estimadas das recomendações mostradas a outros utilizadores sobre produtos para os quais este utilizador contribuiu. É apresentada como estimativa.

O resumo de impacto aparece no perfil do utilizador e numa notificação mensal opcional.

### 7.6 Ecrãs do MVP

| ID | Ecrã | Finalidade |
|---|---|---|
| E-01 | Login e registo | Entrar, criar conta, recuperar palavra-passe |
| E-02 | Envio de fatura | Fotografar ou carregar uma fatura |
| E-03 | Confirmação de produtos | Identificar os produtos que a IA não reconheceu (7.4) |
| E-04 | Dashboard (ecrã inicial) | Visão rápida das poupanças possíveis |
| E-05 | Relatório de preços de hoje | Produtos habituais mais baratos hoje noutro mercado |
| E-06 | Consolidado do mês | Resumo dos gastos e da poupança potencial do mês |
| E-07 | Detalhe da fatura | Ver e corrigir os itens de uma fatura registada |
| E-08 | Lista de compras | Lista otimizada em vários mercados ou num só mercado |
| E-09 | Perfil | Dados da conta, mercados preferidos, pontos, nível e impacto na comunidade |
| E-10 | Back-office | Monitorização da recolha de preços, revisão de associações e critérios de validação (só para a equipa) |

#### E-04 · Dashboard

Ecrã inicial depois do login. Deve ser simples e visual, pensado para quem não está habituado a gráficos. Tem dois estados, conforme a fase em que o utilizador está (ver 7.7):

**Estado A · Poupança possível** (a partir da primeira fatura)

- **Destaque principal:** um número grande com o que o utilizador podia ter poupado nas compras registadas. Exemplo: "Nas suas compras podia ter poupado 23,40 €".
- **Top 5 produtos** com maior diferença de preço, com atalho para o relatório completo (E-05).
- **Gasto por categoria** (10.6) e **gasto por mercado**, em barras horizontais.
- **Chamada principal para a ação:** "Ver a minha lista de compras" (E-08).

**Estado B · Poupança efetiva** (depois da primeira compra feita após consultar a lista, RN-27)

- **Destaque principal:** o que o utilizador **poupou de facto** ao seguir as listas (RN-27). Exemplo: "Já poupou 31,80 € com a Compra Inteligente".
- **Gráfico de evolução:** barras por mês (últimos 6 meses) com a poupança efetiva de cada mês.
- **Poupança possível ainda por aproveitar** no mês corrente, com atalho para a lista de compras.
- Gasto por categoria e por mercado, como no estado A.

**Comum aos dois estados:**

- Atalhos para "Enviar fatura" (E-02) e "Ver preços de hoje" (E-05).
- **Estado sem dados:** antes da primeira fatura, o ecrã explica como funciona e convida a enviar a primeira fatura.

#### E-05 · Relatório de preços de hoje

Lista os produtos que o utilizador compra habitualmente e que hoje estão mais baratos num mercado diferente daquele onde os comprou pela última vez.

Para cada produto:

| Campo | Exemplo |
|---|---|
| Produto | Leite meio-gordo UHT 1 L, marca X |
| Último preço pago | 0,95 € · Continente · 02/12/2026 |
| Melhor preço hoje | 0,79 € · Pingo Doce |
| Diferença | −0,16 € (−17 %) |
| Origem do preço | Site do mercado ou fatura de utilizador (com data) |

- Ordenado da maior para a menor poupança em euros.
- Filtro por mercado.
- Mostra a data da última atualização dos preços.

#### E-06 · Consolidado do mês

- Total gasto no mês e número de faturas registadas.
- Gasto por mercado.
- Poupança potencial do mês (RN-16).
- Comparação com o mês anterior (gasto e poupança potencial).
- Lista das faturas do mês, com acesso ao detalhe (E-07).
- Indicação de quantos produtos estão por identificar, com atalho para os identificar (E-03).
- Seletor para consultar meses anteriores.

#### E-08 · Lista de compras

É o ecrã principal da solução. A lista está **sempre disponível**: não é gerada a pedido. É atualizada automaticamente a cada fatura registada e a cada nova recolha de preços, e o utilizador pode abri-la a qualquer momento.

**Conteúdo da lista**

1. **Produtos:** os produtos que o utilizador já comprou e que continuam ativos segundo as regras de permanência (RN-28).
2. **Ordem:** primeiro os produtos fixados, depois os restantes, do mais comprado para o menos comprado (RN-29).
3. **Quantidade em falta este mês:** para cada produto, a quantidade recomendada para o mês (RN-20) menos a quantidade já comprada nas faturas desse mês (RN-30).
4. **Produtos já completos este mês:** aparecem no fim da lista, assinalados como "já comprado este mês".
5. **Preços:** o preço mais baixo do dia em cada mercado, com a data da última atualização.

**Dois tipos de lista** (o utilizador alterna entre eles a qualquer momento, sem ter de "escolher" ou "ativar" uma lista):

| Tipo | Como funciona | Para quem |
|---|---|---|
| **Mais económica** (vários mercados) | Cada produto aparece no mercado onde está mais barato hoje. A lista é apresentada separada por mercado, com o subtotal de cada um (RN-18). | Quem está disposto a ir a vários mercados para poupar o máximo |
| **Mais cómoda** (um só mercado) | O sistema calcula o total da lista em cada mercado e mostra o mais barato no total, mesmo que alguns produtos estejam mais baratos noutros mercados (RN-19). | Quem prefere fazer tudo numa só ida às compras |

6. Para cada tipo, o sistema mostra o **total estimado** e a **poupança** em relação ao mercado de referência do utilizador (RN-17).

**Ações do utilizador**

7. **Fixar** um produto: fica sempre na lista, mesmo que não seja comprado (RN-28).
8. **Retirar** um produto da lista manualmente. Volta a aparecer se for comprado de novo.
9. **Ajustar** a quantidade de um produto e **adicionar** produtos do catálogo.
10. Durante as compras, marcar cada produto como comprado.
11. Partilhar a lista (ex.: por mensagem).

**Poupança extra**

12. **Produtos similares (opcional):** se existirem similares mais baratos, aparece a mensagem "Quer poupar ainda mais? Experimente uma sugestão com produtos similares". Se o utilizador aceitar, a lista mostra as trocas propostas, cada uma assinalada, com a poupança extra. O utilizador pode recusar cada troca individualmente (RN-24).
13. **Notas de promoções condicionais:** promoções que dependem de cartão de cliente, cupões ou quantidades (ex.: "leve 3 pague 2") aparecem como nota junto ao produto, com a poupança extra possível. Não entram no total estimado (RN-25).

**Registo de consulta**

14. O sistema regista a data e a hora de cada abertura da lista. Esta informação serve para calcular a poupança efetiva (RN-27).

### 7.7 Ciclo de poupança: da primeira fatura à poupança efetiva

O ciclo de valor da solução tem três etapas. Cada etapa precisa de mais dados do que a anterior.

| Etapa | Quando acontece | O que o utilizador recebe | Dados necessários |
|---|---|---|---|
| **1. Poupança possível** | Logo após a primeira fatura | Quanto podia ter poupado em cada produto e no total (RN-16). Dashboard no estado A | 1 fatura com produtos identificados |
| **2. Lista de compras** | Logo após a primeira fatura | Lista sempre disponível com os produtos já comprados, nos dois tipos (mais económica / mais cómoda) | 1 fatura. As quantidades melhoram com mais histórico (RN-20) |
| **3. Poupança efetiva** | Quando envia a fatura de uma compra feita depois de consultar a lista | Quanto poupou de facto (RN-27). Dashboard no estado B | Lista consultada nos 7 dias anteriores à compra + a fatura dessa compra |

**Regras do ciclo:**

1. **Uma fatura chega para começar.** A análise de poupança possível e a primeira lista de compras ficam disponíveis logo após a primeira fatura.
2. **Confiança das quantidades.** Enquanto houver menos de 3 meses de histórico, a lista de compras indica a base usada. Exemplo: "Quantidades baseadas em 1 fatura. Ficam mais precisas a cada compra que registar."
3. **Lista sempre disponível.** Não existe o passo de "escolher" ou "ativar" uma lista. A poupança efetiva é calculada automaticamente a partir das faturas, considerando as compras feitas depois de o utilizador ter consultado a lista (RN-27).
4. **Tempo até à análise.** A análise fica pronta no máximo **5 minutos** após o envio da fatura (objetivo: menos de 1 minuto). Se ainda houver produtos por identificar, a análise é publicada na mesma e atualizada quando forem identificados.

## 8. Regras de negócio

| ID | Regra |
|---|---|
| RN-01 | Na fase inicial, só são consideradas compras de supermercado (produtos recorrentes). |
| RN-02 | Os dados de cada utilizador são guardados na sua própria base de dados/histórico e só servem para as suas recomendações. |
| RN-03 | A quantidade recomendada de cada produto baseia-se no histórico mensal de consumo do utilizador. |
| RN-04 | _Fora do MVP:_ aplica-se apenas aos alertas de promoções (F-05), que não fazem parte do MVP. Um produto só gera alerta de preço se fizer parte das compras habituais do utilizador. |
| RN-05 | _Substituída pelo ciclo de poupança (7.7):_ uma fatura chega para começar a dar recomendações. |
| RN-06 | A associação entre o nome impresso na fatura e o produto é feita por mercado: o mesmo nome pode corresponder a produtos diferentes em mercados diferentes. |
| RN-07 | Uma associação confirmada por um utilizador fica disponível para todos os utilizadores. O sistema só pede ajuda quando não encontra uma associação fiável. |
| RN-08 | Uma associação nova só passa a "confirmada" depois de validada por **3 utilizadores diferentes**, ou de ser feita através do código de barras. Enquanto não estiver confirmada: (1) aplica-se de imediato às faturas do utilizador que a fez; (2) não é usada para os outros utilizadores. Se surgirem respostas diferentes para o mesmo nome, prevalece a mais frequente e o caso é sinalizado para validação manual pela equipa. A equipa pode também confirmar ou rejeitar manualmente qualquer associação. |
| RN-09 | **No MVP**, no máximo **5 pedidos de ajuda por fatura**, começando pelos produtos comprados com mais frequência, para não tornar o envio da fatura cansativo. O limite é configurável e pode ser revisto depois do MVP. |
| RN-10 | Os pedidos de ajuda são sempre opcionais. O utilizador pode ignorá-los sem perder o registo da compra. |
| RN-11 | Os pontos de uma identificação ficam **pendentes** até a associação ser confirmada (RN-08). Só depois contam para o total e para o nível. |
| RN-12 | Se uma associação for considerada errada (rejeitada na validação), os pontos pendentes dessa identificação são anulados. |
| RN-13 | O utilizador só ganha pontos uma vez por cada associação (mesmo nome de fatura, mesmo mercado), mesmo que volte a comprar o produto. |
| RN-14 | Os pontos não têm valor monetário nem podem ser trocados por dinheiro. |
| RN-15 | Os indicadores de impacto na comunidade (7.5.3) não revelam a identidade dos outros utilizadores, apenas totais agregados. |
| RN-16 | **Poupança potencial de uma compra:** para cada item identificado, (preço pago − menor preço do mesmo produto nos mercados abrangidos na data da compra) × quantidade, contando só as diferenças positivas. A poupança potencial do mês é a soma das compras do mês. Os itens por identificar não entram no cálculo. |
| RN-17 | O **mercado de referência** do utilizador é aquele onde mais gastou nos últimos 3 meses. A poupança das listas de compras é calculada em relação ao total da mesma lista nesse mercado. |
| RN-18 | **Lista em vários mercados:** cada produto é atribuído ao mercado onde está mais barato. No máximo 3 mercados por lista, e um mercado adicional só é incluído se acrescentar pelo menos 2 € de poupança (valores configuráveis). |
| RN-19 | **Lista num só mercado:** o sistema calcula o total da lista em cada mercado e escolhe o de menor total. Os mercados que não têm todos os produtos da lista ficam atrás dos que têm, e os produtos em falta são sinalizados como "indisponível neste mercado". |
| RN-20 | A **quantidade recomendada** de um produto é a média mensal comprada nos últimos 3 meses (ou nos meses disponíveis, se houver menos), arredondada para a unidade. |
| RN-21 | **Validade dos preços:** um preço recolhido de um site é válido no dia da recolha. Um preço vindo de uma fatura de utilizador só é usado nas comparações durante 7 dias. Em cada comparação mostra-se a origem e a data do preço. |
| RN-22 | Por omissão, só se comparam preços do **mesmo produto** (mesma marca e tamanho). Os produtos similares só são sugeridos quando o utilizador o pede (RN-24). |
| RN-23 | Os produtos vendidos a peso ou em embalagens de tamanhos diferentes são comparados pelo preço por unidade de medida (€/kg ou €/L). |
| RN-24 | **Produtos similares.** (1) Só são mostrados se o utilizador aceitar a sugestão. (2) Um produto é similar quando pertence à mesma categoria (10.6), é do mesmo tipo (ex.: leite meio-gordo UHT) e tem quantidade comparável. A comparação é feita pelo preço por unidade de medida. (3) Dos produtos da lista que têm um similar mais barato, só são sugeridas trocas para **no máximo 50 %**, escolhendo os que geram maior poupança. Esta percentagem é configurável. (4) Cada troca é assinalada e pode ser recusada individualmente. |
| RN-25 | **Promoções condicionais** (cartão de cliente, cupões, "leve X pague Y"): o total estimado usa sempre o preço sem condições. A promoção aparece como nota, com a poupança extra possível. Assim, a poupança real pode ser maior do que a prevista, mas nunca menor por causa destas promoções. |
| RN-26 | No MVP não é usada a localização do utilizador. No perfil (E-09), o utilizador pode escolher as cadeias que quer incluir nas listas (por omissão, todas). |
| RN-27 | **Poupança efetiva:** quando chega uma nova fatura, contam os itens que (1) estavam na lista de compras do utilizador na data da compra, (2) foram comprados no mercado indicado nessa data por um dos dois tipos de lista e (3) foram comprados até 7 dias depois de o utilizador ter aberto a lista (E-08). Para cada item que conta: (preço do mesmo produto no mercado de referência na data da compra − preço pago) × quantidade. A soma inclui diferenças negativas, para mostrar ao utilizador um valor honesto. |
| RN-28 | **Permanência dos produtos na lista:** (1) um produto comprado **uma única vez** sai automaticamente da lista se não voltar a ser comprado em **6 meses**; (2) um produto comprado **mais de uma vez** sai se não for comprado há mais do **dobro do seu intervalo habitual de compra**, com um mínimo de **2 meses** (ex.: leite comprado todas as semanas sai ao fim de 2 meses; azeite comprado a cada 2 meses sai ao fim de 4 meses); (3) um produto **fixado** pelo utilizador nunca sai automaticamente; (4) um produto **retirado** manualmente volta à lista se for comprado de novo. |
| RN-29 | **Ordem da lista:** primeiro os produtos fixados, depois os restantes, por número de compras nos últimos 6 meses (do mais comprado para o menos comprado). |
| RN-30 | **Quantidade em falta no mês:** quantidade recomendada para o mês (RN-20) − quantidade já comprada nas faturas do mês corrente. Se o resultado for zero ou negativo, o produto aparece no fim da lista como "já comprado este mês". |
| RN-31 | **Documentos aceites:** o talão (fatura simplificada) entregue na caixa do supermercado, com o nome do mercado, a data, os produtos, as quantidades, os preços e o total. **Formatos aceites:** (1) fotografia tirada com a câmara do telemóvel dentro da aplicação; (2) ficheiro PDF; (3) ficheiro de imagem nos formatos usados pelo iPhone e pelo Android: JPEG, PNG e HEIC/HEIF. As imagens HEIC/HEIF são convertidas no servidor antes de serem enviadas à IA. |
| RN-32 | **Troca por um produto similar:** se o utilizador comprar um produto similar sugerido (RN-24) até 7 dias depois de ter aberto a lista, (1) essa compra conta para a poupança efetiva, comparando o preço pago com o preço do produto original no mercado de referência, por unidade de medida (RN-23); (2) a partir daí, o produto similar **substitui o original na lista** e passa a ser a base das comparações seguintes. |

## 9. Requisitos não funcionais

- **Desempenho:** _a definir_ (ex.: tempo máximo para ler uma fatura)
- **Segurança e privacidade:** as faturas e o histórico de compras são dados pessoais. Devem ser protegidos e tratados de acordo com o RGPD.
- **Consentimento e direitos RGPD:** consentimento explícito no registo para o tratamento das faturas. O utilizador pode descarregar os seus dados e eliminar a conta com todos os dados (F-14).
- **Anonimização:** os preços das faturas usados para outros utilizadores (10.4) são agregados e não identificam quem fez a compra.
- **Idioma:** português (Portugal) no MVP.
- **Tempo até à análise:** no máximo 5 minutos após o envio da fatura, com objetivo de menos de 1 minuto (ver 7.7).
- **Plataforma:** **Decidido:** aplicação web instalável (PWA), usável em telemóvel e computador. Requisitos: (1) a leitura do código de barras é feita com uma biblioteca JavaScript, porque o Safari não oferece leitura nativa; (2) no iPhone, as notificações só funcionam depois de o utilizador adicionar a aplicação ao ecrã principal, por isso a aplicação deve explicar como o fazer e enviar também as notificações por email; (3) o envio da fatura deve terminar antes de o utilizador sair da aplicação; (4) usar uma tecnologia que permita mais tarde publicar a mesma aplicação nas lojas Apple e Google (ex.: Capacitor), se for necessário (ver secção 12).
- **Disponibilidade:** _a definir_
- **Usabilidade e acessibilidade:** o envio de uma fatura deve ser possível em poucos toques, a partir do telemóvel.

## 10. Integrações e dados

### 10.1 Dados recolhidos a partir da fatura

| Dado | Descrição |
|---|---|
| Mercado / loja | Nome e localização do estabelecimento |
| Data | Data (e hora, se disponível) da compra |
| Produto | Nome/descrição do item |
| Quantidade | Unidades ou peso comprado |
| Preço | Preço unitário e preço total do item |
| Promoções e descontos aplicados | Descontos que já constam na fatura |
| Total da compra | Valor total pago |

### 10.2 Entidades principais (modelo de dados preliminar)

- **Utilizador:** a pessoa que usa o sistema.
- **Fatura / compra:** cada compra registada (mercado, data, total).
- **Item comprado:** cada linha da fatura (produto, quantidade, preço).
- **Produto:** o produto normalizado, para reconhecer o mesmo artigo em faturas e mercados diferentes.
- **Mercado:** o supermercado ou a loja.
- **Preço / promoção:** o preço de um produto num mercado numa determinada data.
- **Associação (dicionário partilhado):** ligação entre um nome impresso na fatura, um mercado e um produto, com o seu estado (pendente, confirmada, rejeitada).
- **Contribuição:** registo de cada identificação feita por um utilizador (associação, método usado, data, pontos e estado dos pontos).
- **Nível:** tabela configurável de níveis (nome, ícone, pontos mínimos).
- **Tabela de pontuação:** valores configuráveis de pontos por tipo de ação.
- **Categoria:** categoria macro do produto (10.6).
- **Lista de compras:** produtos da lista do utilizador, com o estado de cada um (ativo, fixado, retirado), a quantidade recomendada e as trocas por similares aceites. Os preços e o mercado de cada produto são calculados no momento a partir dos preços do dia.
- **Consulta da lista:** registo de cada abertura da lista (utilizador, data e hora), usado na poupança efetiva (RN-27).

### 10.3 Mercados abrangidos

A solução arranca em **Portugal Continental**. Estas são as principais cadeias de supermercados a considerar e a forma como os seus preços podem ser obtidos:

| Mercado | Loja online com preços | Forma principal de obter preços |
|---|---|---|
| Continente | Sim | Recolha diária do site + faturas dos utilizadores |
| Pingo Doce | Sim | Recolha diária do site + faturas dos utilizadores |
| Auchan | Sim | Recolha diária do site + faturas dos utilizadores |
| Intermarché | Sim | Recolha diária do site + faturas dos utilizadores |
| Minipreço | Sim | Recolha diária do site + faturas dos utilizadores |
| El Corte Inglés | Sim | Recolha diária do site + faturas dos utilizadores |
| Lidl | Não (sem catálogo completo online) | Folhetos promocionais + faturas dos utilizadores |
| Aldi | Não (sem catálogo completo online) | Folhetos promocionais + faturas dos utilizadores |
| Mercadona | Não | Faturas dos utilizadores |

> A disponibilidade de cada loja online deve ser confirmada antes do desenvolvimento, porque pode mudar. A Mercadona, o Lidl e o Aldi não têm loja online com o catálogo completo: os seus preços vêm das faturas dos utilizadores (e, na Fase 2, dos folhetos do Lidl e do Aldi).

### 10.4 Estratégia de obtenção de preços

Não existem APIs públicas e oficiais dos supermercados portugueses para consulta de preços. Por isso, a solução combina quatro fontes, introduzidas por fases:

| # | Fonte | O que fornece | Vantagens | Limitações | Fase |
|---|---|---|---|---|---|
| 1 | **Recolha automática dos sites** dos mercados (módulo em background, diário) | Catálogo completo, preço atual e promoções online, muitas vezes com código de barras (EAN) | Cobertura alargada e atualização diária | Preço online pode ser diferente do da loja física. Exige validação legal (ver R-04). Os sites mudam e os coletores precisam de manutenção | MVP |
| 2 | **Faturas dos utilizadores** (dados agregados e anónimos) | Preço real pago numa loja concreta, numa data concreta | Dados próprios, preços de loja física, incluindo Lidl e Aldi. Melhora com o número de utilizadores | Cobertura fraca no início. Os produtos aparecem com nomes abreviados e sem EAN | MVP |
| 3 | **Folhetos promocionais** (lidos pela mesma IA das faturas) | Promoções semanais, sobretudo do Lidl e do Aldi | Cobre mercados sem loja online | Só mostra produtos em promoção, não o catálogo completo | Fase 2 |
| 4 | **Parcerias com mercados ou compra de dados** a fornecedores especializados | Dados oficiais ou já tratados | Mais seguro do ponto de vista legal e mais fiável | Custo e tempo de negociação | Fase 3 |

**Módulo de recolha de preços (background).** É um módulo separado do resto do sistema, que corre diariamente e grava o histórico de preços por produto, mercado e data. Os coletores podem ser desenvolvidos internamente ou contratados a serviços que já os disponibilizam (ex.: Apify, Bright Data).

**Volume de dados e tecnologia.** Estimativa: cerca de 5 a 9 cadeias com aproximadamente 30 mil produtos cada, ou seja, entre 150 mil e 270 mil preços por dia (cerca de 55 a 100 milhões de registos por ano). Uma base de dados relacional (ex.: PostgreSQL) com as tabelas de preços particionadas por mês suporta este volume. **Não é necessária uma infraestrutura de big data** nesta fase.

**Reconhecimento do mesmo produto em todas as fontes.** É o principal desafio técnico. Nos sites, os produtos têm EAN. Nas faturas, aparecem com nomes abreviados (ex.: "LEITE MG UHT 1L") e normalmente sem código de barras. A solução precisa de um **catálogo de produtos normalizado** e de um mecanismo que associe cada linha da fatura ao produto correto. Esse mecanismo combina a IA com a ajuda dos utilizadores e um **dicionário partilhado** de associações (nome na fatura + mercado → produto), descrito no fluxo 7.4.

### 10.5 Implementação do módulo de recolha de preços

**Abordagem proposta para o MVP:**

| Componente | Proposta |
|---|---|
| Tecnologia | Coletores próprios com uma biblioteca de código aberto, como Crawlee (JavaScript/TypeScript ou Python) ou Scrapy (Python), com Playwright para páginas que dependem de JavaScript |
| Fonte dos dados em cada site | Sempre que possível, ler os dados estruturados que o próprio site usa (pedidos internos em JSON) em vez do HTML da página. É mais rápido, mais leve para o site e parte menos vezes quando o aspeto do site muda |
| Frequência | **Diária** para os produtos que aparecem nas faturas dos utilizadores (conjunto pequeno). **Semanal** para o catálogo completo, para descobrir produtos novos e similares |
| Execução | Tarefa agendada num servidor próprio, separada da aplicação principal. Ritmo de pedidos moderado para não sobrecarregar os sites |
| Protótipo | Os coletores prontos de serviços como o Apify podem ser usados na fase de protótipo para validar os dados antes de desenvolver os coletores próprios |
| Monitorização | Alerta quando um coletor falha ou quando o número de produtos recolhidos cai de forma anormal (R-06) |

**Porque não usar só serviços pagos:** com cobrança por produto recolhido, recolher diariamente o catálogo completo de vários mercados pode custar milhares de euros por mês. Coletores próprios num servidor têm custo fixo baixo, mas exigem manutenção.

### 10.6 Categorias de produtos

Categorias macro usadas nos gráficos (E-04) e na sugestão de produtos similares (RN-24). Cada produto do catálogo pertence a uma categoria. A categoria é atribuída a partir da categoria do produto no site do mercado e, quando não existir, pela IA.

| # | Categoria | Exemplos |
|---|---|---|
| 1 | Frutas e legumes | Fruta, legumes, ervas aromáticas |
| 2 | Talho | Carne fresca, aves |
| 3 | Peixaria | Peixe e marisco frescos |
| 4 | Charcutaria e queijos | Fiambre, chouriço, queijos |
| 5 | Laticínios e ovos | Leite, iogurtes, manteiga, natas, ovos |
| 6 | Padaria e pastelaria | Pão, bolos, tostas |
| 7 | Mercearia | Arroz, massa, enlatados, azeite, farinha, cereais, café e chá, bolachas e doces |
| 8 | Congelados | Legumes, peixe, refeições e gelados congelados |
| 9 | Refeições prontas | Pratos preparados e take-away |
| 10 | Bebidas não alcoólicas | Água, sumos, refrigerantes |
| 11 | Bebidas alcoólicas | Vinho, cerveja, bebidas espirituosas |
| 12 | Higiene pessoal e beleza | Champô, gel de banho, pasta de dentes, desodorizante |
| 13 | Limpeza e casa | Detergentes, papel higiénico, rolos de cozinha, sacos do lixo |
| 14 | Bebé | Fraldas, papas, toalhitas |
| 15 | Animais | Ração, areia, acessórios |
| 16 | Outros | Produtos que não encaixam nas categorias anteriores |

### 10.7 Outras integrações

- **Serviço de IA para leitura de faturas e folhetos:** API da Anthropic, através do Claude Console. Modelo a escolher no protótipo entre o Claude Haiku 5.5 e o Claude Sonnet 5.5 (11.5, Q-20).

## 11. Arquitetura (visão geral)

### 11.1 Diagrama

```
                Utilizador (telemóvel ou computador)
                               │
                               ▼
          ┌──────────────────────────────────────────┐
          │ Cloudflare: domínio, HTTPS, Turnstile    │
          └──────────────────────────────────────────┘
                 │                          │
                 ▼                          ▼
   ┌──────────────────────────┐   ┌──────────────────────────┐
   │ PWA (React + TypeScript) │──▶│ API Python (FastAPI)     │
   │ alojada no Cloudflare    │   │ servidor Hetzner (UE)    │
   │ Pages                    │   └──────────────────────────┘
   └──────────────────────────┘          │ cria tarefas
                 │ login                 ▼
                 │              ┌──────────────────────────┐   ┌─────────────────────┐
                 │              │ Processamento (Python)   │──▶│ Serviço de IA       │
                 │              │ leitura de faturas,      │   │ (modelo que lê      │
                 │              │ associação de produtos,  │◀──│ imagens, via API)   │
                 │              │ cálculos e listas        │   └─────────────────────┘
                 │              │ servidor Hetzner (UE)    │
                 │              └──────────────────────────┘
                 ▼                       │
   ┌─────────────────────────────────────────────────────┐
   │ Supabase (região UE)                                │
   │ PostgreSQL · Login (email, Google, Apple)           │
   │ Armazenamento privado das imagens das faturas       │
   └─────────────────────────────────────────────────────┘
                 ▲
                 │ grava preços
   ┌──────────────────────────┐
   │ Coletores de preços      │──▶ Sites dos mercados
   │ (Python, tarefa diária)  │
   │ servidor Hetzner (UE)    │
   └──────────────────────────┘
```

### 11.2 Componentes

| Componente | Tecnologia | Onde corre | Responsabilidade |
|---|---|---|---|
| Aplicação do utilizador | PWA em React + TypeScript | Cloudflare Pages | Todos os ecrãs (E-01 a E-09), câmara, leitura de código de barras (biblioteca JavaScript), notificações web |
| API | Python + FastAPI | Servidor virtual Hetzner (UE), em Docker | Receber faturas, servir os dados aos ecrãs, criar tarefas de processamento, enviar notificações |
| Processamento | Python, com fila de tarefas (ex.: Redis + RQ, ou uma tabela de tarefas no PostgreSQL) | Mesmo servidor Hetzner, em Docker | Leitura das faturas pela IA, associação ao catálogo (7.4), cálculo da poupança e das listas (RN-16 a RN-27) |
| Coletores de preços | Python + Scrapy ou Crawlee, com Playwright quando necessário | Servidor Hetzner (o mesmo ou um segundo, se a carga o exigir), tarefa agendada | Recolha diária e semanal de preços (10.5) |
| Base de dados | PostgreSQL gerido, com a extensão pgvector para pesquisa por semelhança | Supabase, região UE (Frankfurt, Paris ou Irlanda) | Utilizadores, faturas, catálogo, preços, associações, listas, pontos (10.2) |
| Login | Supabase Auth | Supabase, região UE | Email e palavra-passe, conta Google, conta Apple, recuperação de palavra-passe (F-14) |
| Armazenamento de ficheiros | Supabase Storage, espaço privado | Supabase, região UE | Imagens e PDF das faturas e fotografias de produtos |
| IA | Claude Haiku 5.5 ou Claude Sonnet 5.5, por API | Anthropic, através do Claude Console (modelo a escolher no protótipo, Q-20) | Ler faturas e fotografias de produtos, ajudar na associação ao catálogo |
| Notificações | Web Push + email | API | Fatura registada, análise pronta (F-18) |
| Back-office | Página web simples, com acesso restrito à equipa | API | Monitorização da recolha de preços (F-19) |
| Rede e segurança | Cloudflare (plano gratuito) | Cloudflare | Domínio, HTTPS, proteção contra ataques, Turnstile no registo e login |

### 11.3 Percurso de uma fatura

1. A PWA envia a imagem para a API. A API guarda-a no armazenamento privado e cria uma tarefa de processamento.
2. O processamento envia a imagem ao serviço de IA, que devolve os dados da fatura em formato estruturado (JSON).
3. O processamento verifica se a fatura é duplicada e procura cada linha no dicionário partilhado (7.4).
4. As linhas sem associação são comparadas com o catálogo por semelhança de texto. Se continuarem sem associação fiável, é criado um pedido de ajuda ao utilizador (E-03).
5. A fatura é registada e a API envia a notificação "Fatura registada com sucesso".
6. O processamento calcula a poupança possível e atualiza a lista de compras. A API envia a notificação "A sua análise de poupanças está pronta".

### 11.4 Justificação das escolhas

| Decisão | Porquê | Alternativa considerada |
|---|---|---|
| Python no servidor | Melhores bibliotecas para IA, comparação de texto, recolha de dados e cálculos | TypeScript em todo o projeto (uma só linguagem, mas mais fraco na parte mais difícil) |
| Supabase para base de dados, login e ficheiros | PostgreSQL gerido com cópias de segurança, login com Google e Apple já pronto, dados na UE. Poupa semanas de desenvolvimento | Tudo na Hetzner: mais barato e totalmente europeu, mas obriga a gerir a base de dados e a construir o login |
| Hetzner para API, processamento e coletores | Servidores baratos na UE e sem limites de duração dos processos, necessários para a IA e os coletores | Plataformas geridas (ex.: Render, Railway): instalação mais simples, custo mais alto |
| Cloudflare só para rede e alojamento da PWA | Gratuito e resolve HTTPS, proteção e alojamento | Correr o servidor nos Cloudflare Workers: descartado pelas limitações de duração e pela dependência da plataforma |

**RGPD:** a Supabase e a Cloudflare são empresas americanas, embora os dados fiquem guardados na UE. Isto deve ser mencionado na política de privacidade. A Hetzner é uma empresa alemã.

### 11.5 Estimativa de custos de IA

**Pressupostos** (por utilizador e por mês): 5 faturas, com 30 itens cada.

**Consumo estimado por fatura** (em tokens, a unidade em que os serviços de IA cobram):

| Etapa | Entrada | Saída |
|---|---|---|
| Leitura da fatura (imagem + instruções) | ~4 000 | ~1 500 (30 itens em JSON) |
| Ajuda na associação de produtos ao catálogo | ~3 000 | ~500 |
| Identificação por fotografia (até 5 produtos, RN-09) | ~10 000 | ~1 000 |
| Margem para repetições e erros (+50 %) | ~8 500 | ~1 500 |
| **Total por fatura** | **~25 000** | **~4 500** |

**Por utilizador e por mês:** ~125 000 tokens de entrada e ~22 500 de saída. É um cenário prudente: assume que todas as faturas usam os 5 pedidos de ajuda por fotografia.

**Custo por utilizador e por mês, conforme o modelo** (preços de tabela em dezembro de 2026, em USD por milhão de tokens):

| Modelo (exemplo) | Preço entrada / saída | Custo por utilizador/mês | 1 000 utilizadores/mês |
|---|---|---|---|
| Claude Haiku 5.5 | 0,10 / 0,50 | ~0,02 USD | ~25 USD |
| GPT-5.4 mini | 0,75 / 4,50 | ~0,20 USD | ~195 USD |
| Gemini 3.8 Flash (preço a partir de 01/01/2027) | 1,50 / 7,50 | ~0,36 USD | ~355 USD |
| Modelo intermédio (ex.: Claude Sonnet 5.5) | 2,00 / 10,00 | ~0,48 USD | ~475 USD |

**Notas:**

- É uma estimativa de ordem de grandeza. O custo real depende sobretudo de quantos tokens cada modelo conta por imagem, e isso varia entre fornecedores.
- O custo da associação de produtos **diminui com o tempo**: à medida que o dicionário partilhado cresce, menos linhas precisam de IA.
- Os preços dos modelos mudam com frequência. Devem ser confirmados no momento da escolha, tal como a capacidade de cada modelo para ler imagens.
- **O critério principal de escolha é a precisão** na leitura de faturas portuguesas, não o preço: todos os modelos acima custam menos de 0,50 USD por utilizador e por mês. O modelo é escolhido no protótipo entre o Claude Haiku 5.5 e o Claude Sonnet 5.5 (Q-20).

**Outros custos mensais estimados para o MVP** (ordem de grandeza):

| Item | Custo |
|---|---|
| Servidor Hetzner (API, processamento, coletores) | < 20 € |
| Supabase (plano Pro, recomendado no lançamento) | 25 USD |
| Cloudflare (plano gratuito) | 0 € |
| Domínio | ~1 € (cerca de 10–15 € por ano) |

**Forma de pagamento da IA:** os fornecedores de modelos não têm planos mensais fixos para a API. Paga-se o que se consome, normalmente com créditos pré-pagos (no Claude Console e na OpenAI, a compra mínima é de 5 USD). As subscrições de chat (ex.: Claude Pro, ChatGPT Plus) não servem para o processamento automático no servidor. No Gemini existe um nível gratuito, mas o conteúdo enviado pode ser usado pela Google para melhorar os seus produtos. Por isso, **não deve ser usado com faturas reais de utilizadores** (dados pessoais).

**Custo de IA estimado para a validação do MVP** (50 utilizadores durante 3 meses, com os pressupostos acima):

| Modelo | Por mês | 3 meses |
|---|---|---|
| Claude Haiku 5.5 | ~1 USD | ~4 USD |
| GPT-5.4 mini | ~10 USD | ~30 USD |
| Gemini 3.8 Flash (preço a partir de 01/01/2027) | ~18 USD | ~55 USD |
| Claude Sonnet 5.5 | ~24 USD | ~70 USD |

O teste de modelos no protótipo (cerca de 50 faturas por modelo) custa menos de 5 USD por modelo.

## 12. Roadmap e fases

| Fase | Entregas | Prazo |
|---|---|---|
| MVP | Envio e leitura de faturas. Recolha diária de preços nos sites (Continente, Pingo Doce, Auchan e restantes com loja online). Uso agregado dos preços das faturas. Identificação de produtos com ajuda do utilizador (7.4). Incentivos à colaboração: benefício imediato, pontos e níveis, impacto na comunidade (7.5). _Restantes entregas a definir_ | _A definir_ |
| Fase 2 | Leitura automática dos folhetos promocionais (Lidl, Aldi) | _A definir_ |
| Fase 3 | Parcerias com mercados e/ou compra de dados | _A definir_ |
| Futuro (após validação) | Possível extensão a empresas e comércios, que compram produtos de todo o tipo e não só para uma casa | _A definir_ |

### 12.1 Evolução da plataforma

O MVP é desenvolvido como **PWA**: um só código, que funciona em iPhone, Android e computador, sem passar pela aprovação das lojas e com atualizações imediatas.

Se o MVP validar a hipótese e a presença nas lojas (App Store e Google Play) se tornar importante, a evolução prevista é:

1. **Primeiro passo:** usar o **Capacitor** para publicar a mesma aplicação web nas duas lojas, com pouco trabalho adicional. Resolve a descoberta nas lojas e as limitações das notificações no iPhone.
2. **Se for necessário mais desempenho ou integração com o telemóvel:** migrar para uma aplicação multiplataforma (ex.: React Native), reaproveitando a lógica. Para facilitar este caminho, desenvolver a PWA em React.

O servidor (leitura de faturas, recolha de preços, associação de produtos e cálculos) é o mesmo em todos os casos e não muda com esta evolução.

## 13. Riscos e dependências

| Risco / Dependência | Impacto | Mitigação |
|---|---|---|
| R-01 · Dependência de dados de preços e promoções atualizados dos mercados | Sem estes dados, as recomendações de poupança não funcionam | Combinar várias fontes de preços (ver 10.4) |
| R-02 · Erros de leitura da IA (fatura amarrotada, desfocada ou com abreviaturas) | Histórico errado e recomendações pouco fiáveis | Permitir que o utilizador reveja e corrija (F-09) |
| R-03 · O mesmo produto aparece com nomes diferentes em mercados e faturas diferentes | Dificuldade em comparar preços | Catálogo de produtos normalizado, com EAN sempre que possível. Associação por IA complementada pela ajuda dos utilizadores e por um dicionário partilhado (ver 7.4 e RN-06 a RN-10) |
| R-07 · Respostas erradas dos utilizadores na identificação de produtos (por engano ou de propósito) | Associações erradas que afetam as recomendações de todos os utilizadores | Validação por vários utilizadores ou por código de barras antes de confirmar (RN-08) |
| R-08 · Fadiga do utilizador com pedidos de ajuda | Os utilizadores deixam de enviar faturas | Limitar os pedidos por fatura e torná-los opcionais (RN-09, RN-10). Mostrar o benefício imediato de cada identificação (7.5.1) |
| R-09 · Utilizadores a dar respostas ao acaso só para ganhar pontos | Associações erradas no dicionário partilhado | Pontos pendentes até confirmação e anulados em caso de rejeição (RN-11, RN-12) |
| R-04 · Enquadramento legal da recolha automática de dados dos sites | Possível conflito com os termos de utilização dos sites ou com o direito *sui generis* sobre bases de dados (Diretiva 96/9/CE). O Tribunal de Justiça da UE (caso Ryanair) admitiu que os termos de utilização podem limitar a recolha. **Risco aceite no MVP, sem parecer jurídico (Q-09)** | No MVP: (1) recolher só os dados necessários (nome, preço, promoção, EAN, categoria), nunca dados pessoais; (2) ritmo de pedidos moderado, sem sobrecarregar os sites; (3) recolha diária limitada aos produtos das faturas dos utilizadores (10.5); (4) não republicar nem revender o catálogo dos mercados, apenas usá-lo nas comparações; (5) parar a recolha num site se o mercado o pedir. Obter parecer jurídico antes do lançamento comercial ou de escalar a solução |
| R-05 · Diferença entre preço online e preço na loja física | Recomendações com preços que o utilizador não encontra na loja | Dar prioridade aos preços das faturas quando forem recentes e indicar ao utilizador a origem de cada preço |
| R-06 · Alterações nos sites dos mercados | Os coletores deixam de funcionar | Monitorização diária do módulo de recolha, com alertas de falha |

## 14. Questões em aberto

| ID | Questão |
|---|---|
| Q-01 | ~~De onde vêm os preços e as promoções dos outros mercados?~~ **Proposta para validar:** estratégia em quatro fontes (10.4) e implementação com coletores próprios (10.5). |
| Q-02 | ~~Em que país ou região arranca a solução?~~ **Respondida:** Portugal Continental (mercados na secção 10.3). A Mercadona não tem loja online: os seus preços vêm só das faturas dos utilizadores. |
| Q-03 | ~~Aplicação móvel, web ou as duas?~~ **Decidido:** PWA no MVP. Requisitos e limitações na secção 9. Evolução para as lojas descrita na secção 12. |
| Q-04 | ~~Que formatos de fatura são aceites?~~ **Respondida:** talão da caixa, por fotografia com a câmara, PDF ou imagem nos formatos do iPhone e do Android (RN-31). |
| Q-05 | ~~Como se compara o mesmo produto entre mercados?~~ **Respondida:** mesmo produto por omissão (RN-22), comparação por unidade de medida (RN-23), similares opcionais (RN-24) e troca pelo similar quando o utilizador o compra (RN-32). |
| Q-06 | ~~Qual é o modelo de negócio?~~ **Decidido para o MVP:** sem monetização. A aplicação é gratuita e serve para validar a ideia (secção 3). O modelo de negócio será definido depois da validação, numa eventual fase de startup. |
| Q-07 | ~~As recomendações devem considerar a distância até cada mercado?~~ **Respondida:** não no MVP (RN-26). |
| Q-08 | ~~Quantas faturas são necessárias e quanto tempo até à análise?~~ **Proposta para validar:** uma fatura chega para a poupança possível e a primeira lista; análise em até 5 minutos. Ciclo completo em 7.7. |
| Q-09 | ~~Que parecer jurídico é necessário sobre a recolha automática de preços?~~ **Decidido:** não haverá parecer jurídico na fase de MVP. Avança-se com coletores próprios (10.5), aceitando o risco R-04 com as medidas de mitigação aí descritas. |
| Q-10 | ~~Deve haver um incentivo para o utilizador ajudar a identificar produtos?~~ **Respondida:** benefício imediato, pontos e níveis, e impacto na comunidade (secção 7.5). |
| Q-11 | ~~Quantas confirmações são necessárias?~~ **Respondida:** 3 confirmações de utilizadores diferentes, ou leitura do código de barras, com validação manual pela equipa nos casos sinalizados (RN-08). |
| Q-12 | ~~Os alertas proativos de promoções entram no MVP?~~ **Respondida:** não (5.2). |
| Q-13 | ~~Que método de login é usado no MVP?~~ **Respondida:** email e palavra-passe, conta Google ou conta Apple (F-14). |
| Q-14 | ~~Sugerir produtos equivalentes?~~ **Respondida:** sim, de forma opcional e no máximo para 50 % dos produtos substituíveis (F-20, RN-24). |
| Q-15 | ~~Como tratar promoções condicionais?~~ **Respondida:** aparecem como nota e não entram no total estimado (RN-25). |
| Q-16 | ~~Usar a localização do utilizador?~~ **Respondida:** não no MVP (RN-26). |
| Q-17 | ~~Categorias de produtos?~~ **Respondida:** 16 categorias macro (10.6). |
| Q-18 | ~~O back-office entra no MVP?~~ **Respondida:** sim, apenas como página de monitorização da recolha de preços (F-19). |
| Q-19 | ~~Tempo até à análise?~~ Agregada à Q-08 (ver 7.7). |
| Q-20 | Que modelo de IA é usado para ler as faturas? **Decidido para a validação do MVP:** fornecedor **Anthropic, através do Claude Console** (créditos pré-pagos). **Proposta para validar:** testar no protótipo, com cerca de 50 faturas reais, o Claude Haiku 5.5 (custo baixo) e, se não cumprir o critério de precisão, o Claude Sonnet 5.5 (custo intermédio). **Critério:** pelo menos 95 % dos itens com nome, quantidade e preço corretos, e 100 % das faturas com mercado, data e total corretos. |

## 15. Glossário

| Termo | Definição |
|---|---|
| Fatura | Documento da compra emitido pelo supermercado, com os produtos, quantidades e preços. |
| Histórico de compras | Conjunto de todas as compras registadas pelo utilizador. |
| Lista de compras | Lista sempre disponível com os produtos que o utilizador costuma comprar, em dois tipos: mais económica (vários mercados) e mais cómoda (um só mercado). |
| IA (Inteligência Artificial) | Tecnologia usada para ler as faturas automaticamente e gerar recomendações. |
| EAN | Código de barras internacional que identifica um produto de forma única. |
| Recolha automática (web scraping) | Extração automática de dados, como preços, a partir de páginas web. |
| Dicionário partilhado | Registo comum a todos os utilizadores que associa o nome impresso na fatura, num determinado mercado, ao produto correto do catálogo. |
| Poupança possível | O que o utilizador podia ter poupado nas compras já registadas, se tivesse comprado cada produto ao melhor preço (RN-16). |
| Poupança efetiva | O que o utilizador poupou de facto ao comprar seguindo uma lista da aplicação (RN-27). |
| Produto fixado | Produto que o utilizador escolheu manter sempre na lista de compras, mesmo que não o compre. |
| Produto similar | Produto da mesma categoria e tipo, com quantidade comparável, que pode substituir outro (RN-24). |
| PWA | Aplicação web que se pode instalar no telemóvel e funciona de forma parecida com uma aplicação nativa. |
| Pontos | Unidade atribuída ao utilizador por cada identificação de produto confirmada. Não tem valor monetário. |
| Nível | Estatuto do utilizador (ex.: Poupador), atribuído conforme o total de pontos acumulados. |
| Talão | Fatura simplificada em papel entregue na caixa do supermercado, com todos os produtos comprados, o nome do mercado, a data e o total. |
| Folheto promocional | Publicação semanal de um mercado com as promoções em vigor. |
| Direito *sui generis* | Direito europeu que protege o conteúdo de bases de dados que exigiram um investimento substancial. |

## 16. Histórico de alterações

| Versão | Data | Alteração |
|---|---|---|
| 0.1 | 04/12/2026 | Criação da estrutura do blueprint |
| 0.2 | 04/12/2026 | Visão geral, âmbito, funcionalidades, fluxos, dados, riscos e questões em aberto preenchidos com a primeira descrição da solução |
| 0.3 | 04/12/2026 | Mercados abrangidos em Portugal, estratégia de obtenção de preços, novos riscos (legal, preço online vs. loja), roadmap por fases e glossário |
| 0.4 | 04/12/2026 | Identificação de produtos com ajuda do utilizador (F-10, fluxo 7.4), dicionário partilhado, regras RN-06 a RN-10, riscos R-07 e R-08 |
| 0.5 | 08/12/2026 | Incentivos à colaboração no MVP: benefício imediato (F-11), pontos e níveis (F-12), impacto na comunidade (F-13), secção 7.5, regras RN-11 a RN-15, risco R-09 |
| 0.6 | 08/12/2026 | Âmbito do MVP fechado (5.2), prioridades das funcionalidades, novas funcionalidades F-14 a F-19, fluxo principal do MVP (7.1), ecrãs do MVP (7.6), regras de cálculo RN-16 a RN-23, requisitos RGPD e gaps registados como questões Q-12 a Q-19 |
| 0.7 | 08/12/2026 | Decisões sobre os gaps: PWA (proposta), login, produtos similares opcionais (F-20, RN-24), promoções como nota (RN-25), sem localização (RN-26), sem alertas no MVP, ciclo de poupança e dashboard em dois estados (7.7, E-04, RN-27), implementação da recolha de preços (10.5), categorias (10.6), hipótese do MVP (3) |
| 0.8 | 08/12/2026 | Back-office limitado à monitorização da recolha de preços (F-19, E-10). Decisão de avançar sem parecer jurídico no MVP, com o risco R-04 aceite e medidas de mitigação |
| 0.9 | 08/12/2026 | PWA decidida como plataforma do MVP (Q-03). Evolução da plataforma para as lojas (12.1) |
| 0.10 | 08/12/2026 | Arquitetura do MVP (secção 11): Python + FastAPI na Hetzner, Supabase na UE, Cloudflare, PWA em React. Estimativa de custos de IA e de infraestrutura (11.5) |
| 0.11 | 08/12/2026 | MVP sem monetização (Q-06). Associações confirmadas com 3 utilizadores ou código de barras, mais validação manual (RN-08, Q-11). Proposta de teste de modelos de IA e critério de precisão (Q-20) |
| 0.12 | 08/12/2026 | Critérios de validação do MVP (3.1): 50 utilizadores durante 3 meses e poupança efetiva ≥ 10 %. Back-office com revisão de associações e estado dos critérios (F-19). Forma de pagamento da IA e custo estimado da validação (11.5) |
| 0.13 | 08/12/2026 | Fornecedor de IA para a validação: Anthropic, através do Claude Console (Q-20) |
| 0.14 | 08/12/2026 | Lista de compras sempre disponível (E-08, 7.3), tipos "mais económica" e "mais cómoda", regras de permanência, ordem e quantidade em falta (RN-28 a RN-30), poupança efetiva sem lista ativa (RN-27, 7.7, C-02) |
| 0.15 | 08/12/2026 | Mercadona sem loja online (Q-02). Documentos e formatos aceites (RN-31, Q-04). Troca por produto similar (RN-32, Q-05). RN-04 e RN-05 marcadas como fora do MVP / substituída |
| 0.16 | 08/12/2026 | Sugestões S-01 e S-03 a S-30 aprovadas e incorporadas. Meta de 90 % para a abertura da lista (S-03). Até 5 pedidos de ajuda por fatura no MVP (RN-09) e custos de IA recalculados (11.5) |
| 0.17 | 08/12/2026 | Âmbito alargado a praticamente todos os produtos comprados em supermercado para uma casa (5.1, S-02). Empresas e comércios registados como evolução futura (5.2, 12) |
