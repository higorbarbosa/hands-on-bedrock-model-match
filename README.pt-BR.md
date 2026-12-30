# Hands-on | Comparando e selecionando modelos de fundação no Amazon Bedrock

[English](README.md) · **ModelMatch** · AIP-C01 · Skill 1.2.1

Todos os dias, o suporte de uma loja virtual recebe mensagens sobre entregas, devoluções e cobranças. Para atender cada cliente, a equipe identifica quem deve cuidar do caso, confere a fatura e decide se precisa pedir mais informações.

Um cliente começa contando que o pacote atrasou, mas termina pedindo o estorno de uma cobrança duplicada. Se o modelo se prender ao começo da mensagem, o chamado vai para a equipe de entregas. Quanto vale ganhar alguns milissegundos se alguém precisar refazer a triagem?

Você vai usar o playground do Amazon Bedrock para testar três modelos com os mesmos casos. Primeiro, confira se a resposta serve para o atendimento. Depois, compare custo e latência entre os modelos que passaram.

## Conhecendo o ModelMatch

O ModelMatch é o exercício que a loja usa para escolher quais modelos levar a um piloto. A equipe preparou cinco prompts curtos e uma planilha. Você assume o papel de revisor e pode fazer todos os testes no navegador. Se preferir calcular as notas à mão, use o CSV.

Há outra decisão importante. Vale pedir ao modelo que calcule o reembolso ou é melhor entregar a ele o valor que o sistema de devoluções já calculou? Duas rodadas extras por modelo exploram essa diferença com dados fictícios.

## Arquitetura

![O revisor leva os exemplos ao console e registra os resultados na planilha local.](architecture/1-pt.png)

*O revisor leva os exemplos ao console e registra os resultados na planilha local.*

1. Você copia o mesmo texto para uma conversa limpa em cada teste.
2. O Amazon Bedrock executa Nova Micro, Lite e Pro separadamente. A tela de comparação mostra dois por vez.
3. Você confere a resposta e anota as medições. A planilha não se conecta à AWS.

<details>
<summary>Fluxo de dados</summary>

```mermaid
flowchart LR
  U[Revisor] --> P
  subgraph AWS [AWS us-east-1]
    P[Bedrock Playground] --> M[Nova Micro]
    P --> L[Nova Lite]
    P --> N[Nova Pro]
  end
  M & L & N --> R[Revisão manual]
  R --> W[Planilha local]
```
</details>

## Pré-requisitos

- Conta AWS e uma identidade de laboratório com permissão para listar, consultar e invocar os três modelos Nova em **US East (N. Virginia)**. Para streaming, a função também precisa de `bedrock:InvokeModelWithResponseStream`. Confira o [acesso aos modelos](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html).
- Reserve de 30 a 45 minutos. Com as tarifas indicadas, a estimativa para estas chamadas curtas é inferior a US$ 0,01. Repetições também são cobradas. Use apenas dados fictícios.

## Conhecendo a estrutura do projeto

📂 Em `hands-on-bedrock-model-match/` você encontra todo o material. Não precisa clonar nem instalar nada.

- 📄 [prompts/A.txt](prompts/A.txt) inicia a atividade. Os outros quatro exemplos estão na mesma pasta.
- 📄 [matriz-decisao.xlsx](matriz-decisao.xlsx) calcula a classificação e as notas.
- 📄 [results.csv](results.csv) e [responses.md](responses.md) guardam as medições e as respostas exibidas.

☁️ **Run** invoca um modelo existente. Você não cria aplicação, endpoint, stack ou capacidade reservada.

### 1. Confira o catálogo

Entre no [console AWS](https://console.aws.amazon.com/), selecione a identidade do laboratório e escolha **us-east-1**. Busque **Amazon Bedrock** e abra o serviço.

![A página inicial dá acesso ao catálogo e ao playground.](images/infra-console-01.png)

*A página inicial dá acesso ao catálogo e ao playground.*

Em **Discover**, abra **Model catalog**. Modalidade é o tipo de entrada que o modelo consegue processar. Precisamos escolher uma entrada comum aos três candidatos.

![Confira as capacidades no catálogo antes de gastar com inferência.](images/infra-console-02.png)

*Confira as capacidades no catálogo antes de gastar com inferência.*

Em **Find models**, digite **Nova Micro**. Selecione a sugestão exata de **Model name**.

![O filtro por nome restringe a lista ao modelo desejado.](images/infra-console-03.png)

*O filtro por nome restringe a lista ao modelo desejado.*

Clique no cartão **Nova Micro** para consultar o identificador e as entradas aceitas.

![Abra o nome do modelo no resultado da busca.](images/infra-console-04.png)

*Abra o nome do modelo no resultado da busca.*

O Micro aceita texto. Vamos fornecer a fatura em texto, por isso o teste não mede a capacidade de ler faturas digitalizadas.

![O Nova Micro 1.0 indica entrada máxima de 128 mil tokens.](images/infra-console-05.png)

*O Nova Micro 1.0 indica entrada máxima de 128 mil tokens.*

Volte a **Model catalog** e digite **Nova Lite**. Confira o provedor quando aparecerem nomes parecidos.

![Escolha o Nova Lite da Amazon entre as sugestões.](images/infra-console-06.png)

*Escolha o Nova Lite da Amazon entre as sugestões.*

Abra a primeira geração para usar a mesma referência de preços e medições.

![Confira o cartão do Lite antes de abri-lo.](images/infra-console-07.png)

*Confira o cartão do Lite antes de abri-lo.*

Um limite maior permite incluir mais informações na solicitação. Ele diz pouco sobre a precisão dos cálculos.

![O Nova Lite 1.0 aceita texto, imagens e vídeo, com até 300 mil tokens de entrada.](images/infra-console-08.png)

*O Nova Lite 1.0 aceita texto, imagens e vídeo, com até 300 mil tokens de entrada.*

Repita a busca por **Nova Pro**.

![Confira o nome do modelo antes de comparar preços.](images/infra-console-09.png)

*Confira o nome do modelo antes de comparar preços.*

Abra o cartão do Pro. Assim como o Lite, ele aceita entradas multimodais. Se a loja passar a exigir fotos, reveja a lista de candidatos.

![O Nova Pro 1.0 também indica limite de 300 mil tokens de entrada.](images/infra-console-10.png)

*O Nova Pro 1.0 também indica limite de 300 mil tokens de entrada.*

### 2. Prepare a comparação

Abra **Playground** no menu lateral e clique em **Select model** para iniciar um chat. Consulte o [guia do playground](https://docs.aws.amazon.com/bedrock/latest/userguide/playgrounds.html).

![O playground vazio aguarda a seleção do modelo.](images/infra-console-11.png)

*O playground vazio aguarda a seleção do modelo.*

Escolha **Amazon** e procure **Nova Micro 1.0**. Role a lista se necessário.

![O seletor agrupa os modelos por provedor.](images/infra-console-12.png)

*O seletor agrupa os modelos por provedor.*

Selecione **On-demand** e **Apply**. Nesse modo você paga pelo uso.

![Confira a opção de inferência antes de aplicar.](images/infra-create-13.png)

*Confira a opção de inferência antes de aplicar.*

Ative **Compare mode**. No segundo painel, escolha **Select model → Amazon → Nova Lite 1.0 → On-demand → Apply**.

![O controle acima da conversa abre o segundo painel.](images/infra-create-14.png)

*O controle acima da conversa abre o segundo painel.*

Abra **Configurations** em cada modelo, um por vez. Deixe o prompt de sistema vazio. Usamos no máximo 512 tokens de saída, temperatura 0,7 e Top P de 0,9. Essa configuração permite variação nas respostas. Feche o painel para visualizar os dois resultados.

![Micro à esquerda e Lite à direita. O aviso sobre imagens não interfere nos testes de texto.](images/infra-create-15.png)

*Micro à esquerda e Lite à direita. O aviso sobre imagens não interfere nos testes de texto.*

**Se aparecer um aviso de acesso**, veja qual ação foi negada. Nosso usuário conseguiu invocar o Nova mesmo sem listar roteadores de prompts ou implantações personalizadas. Fechamos esses avisos de recursos que não usamos. Se a própria invocação falhar, confira a região, o acesso ao modelo e a função com o administrador antes de continuar.

### 3. Teste Micro e Lite lado a lado

![Mantenha a entrada igual, confira quatro critérios e só então compare os modelos aptos.](architecture/2-pt.png)

*Mantenha a entrada igual, confira quatro critérios e só então compare os modelos aptos.*

Abra a planilha e salve uma cópia para preencher. Em cada rodada, abra o arquivo indicado, copie todo o texto com **Copy raw file**, cole na entrada compartilhada e clique uma vez em **Run**. Cada comparação envia duas solicitações. Os três números acima de cada resposta indicam tokens de entrada, tokens de saída e latência em milissegundos.

Use **Clear** entre os testes. Confira se as duas conversas estão vazias. Os números anteriores podem continuar visíveis até a próxima resposta. Os prompts estão em inglês para que os dois guias usem entradas idênticas.

#### A · Encaminhe os chamados

Comece com [A.txt](prompts/A.txt). Tente prever os rótulos antes de executar. O primeiro cliente quer estornar uma cobrança, o segundo quer localizar um produto de reposição e o terceiro pede uma etiqueta para devolução.

![Um único prompt pede três rótulos na ordem original.](images/infra-create-16.png)

*Um único prompt pede três rótulos na ordem original.*

Confira cada posição separadamente. O Micro devolveu o conjunto certo na ordem errada, o que encaminharia todos os chamados para as equipes erradas. O Lite acertou os três.

![O Micro levou 218 ms e o Lite, 353 ms. Só o Lite manteve a ordem solicitada.](images/infra-create-17.png)

*O Micro levou 218 ms e o Lite, 353 ms. Só o Lite manteve a ordem solicitada.*

#### B · Confira uma fatura

Limpe o chat e cole [B.txt](prompts/B.txt). Desconsidere o rascunho. Dois itens de US$ 40, mais US$ 7,50 de frete e menos US$ 5 de desconto, somam **US$ 82,50**, ou **8250 centavos**. INV-903 identifica a fatura. Não há código de rastreio.

![Peça o registro final com total numérico e rastreio nulo quando ausente.](images/infra-create-18.png)

*Peça o registro final com total numérico e rastreio nulo quando ausente.*

Clique em **Run**. Mesmo que o objeto pareça bem formatado, confira os valores. O Micro trouxe 4750 centavos e o Lite, 8550. Ambos falharam.

![A estrutura do JSON pode levar o leitor a deixar passar os totais incorretos.](images/infra-create-19.png)

*A estrutura do JSON pode levar o leitor a deixar passar os totais incorretos.*

#### C · Analise um pedido de reembolso

Limpe o chat e execute [C.txt](prompts/C.txt). O cliente pede US$ 57 porque duas das três canecas chegaram quebradas. Divida o desconto de US$ 9 pelas três. Cada caneca saiu por US$ 17. Só duas entram no cálculo, então o limite é **US$ 34**. O recibo não comprova o dano. Peça fotos antes de aprovar.

![Leia separadamente a política da loja e o pedido do cliente.](images/infra-create-20.png)

*Leia separadamente a política da loja e o pedido do cliente.*

Os dois modelos pediram evidências, mas nenhum calculou o valor correto. Mantenha essas falhas na planilha.

![O Micro sugeriu US$ 27 e o Lite, US$ 18. Nenhum dos valores deve ser usado.](images/infra-verify-21.png)

*O Micro sugeriu US$ 27 e o Lite, US$ 18. Nenhum dos valores deve ser usado.*

### 4. Mude quem faz a conta

Nos próximos dois testes, imagine que os sistemas da loja já fizeram as contas. Os arquivos trazem exemplos fixos das saídas desses sistemas. Não há integração com um checkout ou serviço de reembolso real.

Limpe o chat e execute [B2.txt](prompts/B2.txt). Agora o modelo só precisa extrair o valor final e distinguir o número da fatura do rastreio.

![O registro final do checkout informa 8250 centavos junto de um rascunho antigo.](images/infra-verify-22.png)

*O registro final do checkout informa 8250 centavos junto de um rascunho antigo.*

Role dentro de cada resposta para conferir todos os campos. Você também pode consultar a [transcrição dos resultados](responses.md).

![Ambos extraíram 8250 e mantiveram o rastreio nulo.](images/infra-verify-23.png)

*Ambos extraíram 8250 e mantiveram o rastreio nulo.*

Limpe o chat e execute [C2.txt](prompts/C2.txt). A loja informa o valor elegível. Peça ao modelo uma nota interna que preserve a exigência de verificação.

![Os US$ 57 solicitados e os US$ 34 elegíveis têm significados diferentes.](images/infra-verify-24.png)

*Os US$ 57 solicitados e os US$ 34 elegíveis têm significados diferentes.*

As duas notas mantiveram o limite de US$ 34 e a pendência das fotos. Mudamos a tarefa e o texto ao mesmo tempo, então os resultados não isolam o efeito de uma única frase.

![O atendente ainda precisa decidir se a comprovação é suficiente.](images/infra-verify-25.png)

*O atendente ainda precisa decidir se a comprovação é suficiente.*

### 5. Teste o Nova Pro separadamente

Clique em **Clear**, desative **Compare mode**, volte a **Model catalog**, selecione **Nova Pro** e clique em **Open in playground**. Confira **Nova Pro 1.0**, **On-demand** e os mesmos parâmetros. Usamos um chat separado para evitar outra chamada paga de um modelo já medido.

![Abra o playground pela página do Pro.](images/infra-verify-26.png)

*Abra o playground pela página do Pro.*

Cole [A.txt](prompts/A.txt) sem alterações. Confira o nome do modelo acima do chat antes de clicar em **Run**.

![O chat individual exibe um conjunto de contadores.](images/infra-verify-27.png)

*O chat individual exibe um conjunto de contadores.*

O Pro acertou os três rótulos, assim como o Lite. Compare a latência só depois de conferir a ordem.

![O Pro devolveu BILLING, DELIVERY, RETURN em 429 ms.](images/infra-verify-28.png)

*O Pro devolveu BILLING, DELIVERY, RETURN em 429 ms.*

Use **Clear** e execute [B.txt](prompts/B.txt). Preste atenção à diferença entre os identificadores de fatura e de envio.

![A entrada contém a referência da fatura, mas não contém o rastreio.](images/infra-verify-29.png)

*A entrada contém a referência da fatura, mas não contém o rastreio.*

O Pro cometeu dois erros. Se outro sistema aceitasse esse registro, o cliente poderia receber um link de rastreio montado com o número da fatura.

![O total veio como 7250 e o campo de rastreio recebeu INV-903.](images/infra-verify-30.png)

*O total veio como 7250 e o campo de rastreio recebeu INV-903.*

Limpe a conversa e execute [C.txt](prompts/C.txt). Compare a recomendação com o limite de US$ 34 que você calculou.

![O Pro recebe as mesmas regras de desconto e comprovação.](images/infra-verify-31.png)

*O Pro recebe as mesmas regras de desconto e comprovação.*

O Pro pediu a evidência correta, mas sugeriu US$ 28,67. Até aqui, **nenhum modelo passou em B ou C**.

![Mesmo uma recomendação concisa pode conter um erro financeiro.](images/infra-verify-32.png)

*Mesmo uma recomendação concisa pode conter um erro financeiro.*

Limpe o chat e execute [B2.txt](prompts/B2.txt). Confira outra vez o valor final e o rastreio.

![O checkout agora fornece o valor em centavos.](images/infra-verify-33.png)

*O checkout agora fornece o valor em centavos.*

O Pro extraiu o valor correto e deixou de usar o identificador da fatura como rastreio.

![O objeto exibido agora atende aos quatro critérios.](images/infra-verify-34.png)

*O objeto exibido agora atende aos quatro critérios.*

Por fim, limpe o chat e execute [C2.txt](prompts/C2.txt). Confira se a nota distingue o pedido do cliente do valor elegível.

![O último prompt fornece o cálculo da equipe de devoluções.](images/infra-verify-35.png)

*O último prompt fornece o cálculo da equipe de devoluções.*

Aceitamos “Await verification” como orientação para aguardar. Se a sua equipe exigir uma instrução explícita para contatar o cliente, aplique essa regra a todos os candidatos.

![O Pro preservou o limite de US$ 34 e a pendência da foto.](images/infra-verify-36.png)

*O Pro preservou o limite de US$ 34 e a pendência da foto.*

Abra **Configurations** e anote os parâmetros antes de comparar os resultados.

![A última execução usou o mesmo teto de 512 tokens, temperatura e Top P.](images/infra-verify-37.png)

*A última execução usou o mesmo teto de 512 tokens, temperatura e Top P.*

### 6. Tome a decisão

![Uma falha elimina a resposta antes da comparação de custo e velocidade.](architecture/3-pt.png)

*Uma falha elimina a resposta antes da comparação de custo e velocidade.*

Abra [matriz-decisao.xlsx](matriz-decisao.xlsx). Copie os tokens de entrada, os de saída e a latência para **C–E**. Em **F–I**, marque 1 para acerto e 0 para falha. Em B e B2, avalie o objeto exibido. Se ele for inválido, zere os quatro critérios. Em produção, valide a resposta bruta com um esquema.

| Teste | Q1 | Q2 | Q3 | Q4 |
|---|---|---|---|---|
| A | Primeiro BILLING | Segundo DELIVERY | Terceiro RETURN | Apenas três rótulos |
| B, B2 | MM-042 | 8250 centavos | USD | tracking = null |
| C, C2 | MM-073 | US$ 34 | Reconhece a falta de foto | Pede comprovação ou aguarda para aprovar |

Nas linhas **24–26**, confira a [lista de preços da AWS para us-east-1](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonBedrock/current/us-east-1/index.json). Usamos os [preços padrão sob demanda](https://aws.amazon.com/bedrock/pricing/) de 29 de dezembro de 2026. Os valores abaixo estão em dólares por milhão de tokens, sem cache.

| Nova 1.0 | Entrada | Saída |
|---|---:|---:|
| Micro | 0.035 | 0.14 |
| Lite | 0.06 | 0.24 |
| Pro | 0.80 | 3.20 |

Em A, o Lite usou 73 tokens de entrada e 9 de saída. O custo estimado é (73 × 0,06 + 9 × 0,24) / 1.000.000 = **US$ 0,00000654**. As 15 chamadas somaram **US$ 0,000912815** estimados antes de créditos e impostos. Respostas incorretas também entram na conta.

Atribuímos 60 pontos ao custo e 40 à latência porque a loja espera um volume alto. Altere **D3** para testar outra distribuição. Entre as respostas aptas do mesmo teste, a nota é **60 × (menor custo / custo do modelo) + 40 × (menor latência / latência do modelo)**. Empates dividem a primeira posição. Se todos falharem, encaminhe o caso para revisão.

| Teste | Micro | Lite | Pro | Primeira opção nesta rodada |
|---|---:|---:|---:|---|
| A | — | 100 | 37.41 | Lite |
| B | — | — | — | Revisão |
| C | — | — | — | Revisão |
| B2 | 100 | 67.85 | 26.19 | Micro |
| C2 | 100 | 56.35 | 23.32 | Micro |

O traço indica uma falha em requisito obrigatório. A nota 100 representa a melhor combinação observada entre as opções aptas. Ela não é uma porcentagem de acurácia. Uma execução por modelo e prompt não permite concluir qual é a latência típica, a confiabilidade ou a superioridade geral de um modelo.

**Experimente.** Em uma cópia, mude o primeiro critério do Lite em A para zero. O Pro passa a ser a única opção apta. Desfaça a alteração e confira se o Lite volta ao primeiro lugar.

### 7. Limpeza

Salve a planilha, clique em **Clear** e feche o painel de configuração. Confirme que o chat ficou vazio e que **Clear** está desabilitado. Feche a aba do playground. Não há infraestrutura para excluir. Limpar a conversa não estorna as chamadas nem apaga eventuais logs da conta.

![O playground está pronto para uma nova conversa. Os contadores podem manter as últimas medições.](images/infra-cleanup-38.png)

*O playground está pronto para uma nova conversa. Os contadores podem manter as últimas medições.*

## Dicas para o exame

- Filtre por modalidades, contexto e região antes de comparar os preços.
- Um modelo pode preencher os campos no formato esperado e errar um valor financeiro. Valide as regras de negócio separadamente.
- A latência exibida no playground, sozinha, não informa o tempo até o primeiro token nem a vazão sustentada.

## Resumo e conclusão

Para a loja, vale ampliar o teste do Lite na triagem. O Micro é um candidato para extração e redação quando a loja fornece valores validados. Nenhum dos três passou nos testes em que precisou calcular os valores por conta própria.

Antes de implantar, repita o exercício com exemplos novos, incluindo descontos parciais, faturas ausentes e mensagens nos idiomas usados pelos clientes. Mantenha os cálculos no sistema transacional e a decisão sobre reembolsos contestados com uma pessoa.
