# Decisões do Projeto 1 (Excel / Northwind)

Registro das decisões tomadas no Projeto 1 da Apostila 1, cada uma com o motivo.
Última atualização: 23/12/2026 (projeto em andamento, no capítulo 1).

**Para quem for escrever a documentação final (README):** este arquivo é a fonte das decisões. A documentação final será gerada pelo Claude ao fim do projeto, a partir daqui. Atualize este arquivo a cada capítulo.

**Legenda de origem:**
- **Usuário**: decisão tomada pelo Giovane.
- **Apostila**: proposta da Apostila 1 (escrita pelo Claude) e seguida pelo Giovane.
- **Prática**: decidida ao testar no Excel, quando a apostila não previa o caso.

---

## Dados e pastas

| # | Decisão | Motivo | Origem | Data |
|---|---|---|---|---|
| 1 | Usar a base **Northwind Traders** no Projeto 1. | É uma base relacional com 7 tabelas (clientes, produtos, categorias, funcionários, pedidos, detalhes do pedido e expedidores). Permite praticar importação, relacionamentos, buscas e tabelas dinâmicas com um caso de vendas. | Usuário | 22/12/2026 |
| 2 | Registrar fonte e **data de download (22/12/2026)** em `FONTE.txt`, na pasta da base. | Dados mudam e podem sair do ar. Quem ler o projeto precisa saber de onde vieram e quando foram baixados. | Usuário | 22/12/2026 |
| 3 | Separar `dados-originais` e `dados-tratados` (e `northwind_painel.xlsx` na raiz de `projeto_01`). | Manter o que veio da fonte separado do que foi transformado, para qualquer pessoa entender o caminho. | Apostila | 22/12/2026 |
| 4 | **Nunca editar** os CSVs de `dados-originais`. | Se algo der errado, dá para refazer tudo a partir do original. Todo tratamento fica no Power Query, que guarda os passos. | Apostila | 22/12/2026 |
| 5 | **Nenhum dado do inventário da Promoção Humana** entra neste projeto, no portfólio, na documentação ou no Git. | Esse inventário tem dados pessoais. | Usuário | 22/12/2026 |

## Importação

| # | Decisão | Motivo | Origem | Data |
|---|---|---|---|---|
| 6 | Importar por **Dados > Obter Dados > De Texto/CSV** e clicar em **Transformar Dados** (não em Carregar). | Permite conferir e definir os tipos no Power Query antes de os dados chegarem à planilha. | Apostila | 23/12/2026 |
| 7 | Usar a codificação **1252: Europeu Ocidental (Windows)** na importação, e não UTF-8. | O UTF-8 é o mais comum e a apostila o indicava, mas os CSVs da Northwind (conferido em `customers.csv`) estão salvos em ANSI/Windows-1252. Com UTF-8, nomes como "Taquería" e "Luleå" aparecem com `�`. Com 1252 aparecem corretos. A apostila foi corrigida para mostrar o erro e a solução. | Prática | 23/12/2026 |
| 8 | Escolher **"Não detectar tipos de dados"** na janela de importação. | Evita conversões automáticas erradas e deixa o analista decidir o tipo de cada coluna. | Apostila | 23/12/2026 |
| 9 | Definir os tipos manualmente: códigos como inteiro (ou texto, se tiverem zeros ou letras), valores decimais como Número Decimal com localidade **Inglês (Estados Unidos)**, datas como Data e nomes como Texto. | Os arquivos usam **ponto decimal**. Sem a localidade certa, `58.90` pode virar `5890`. Códigos e datas também podem ser convertidos errado se o tipo for automático. | Apostila | 23/12/2026 |
| 10 | Dar às consultas e tabelas nomes **em português, sem acento nem espaço** (por exemplo `Produtos`, `Categorias`, `Clientes`, `Funcionarios`, `Pedidos`, `Expedidores`, mais a tabela de detalhes do pedido, conforme a apostila). | Ficam legíveis e funcionam bem em fórmulas e referências estruturadas. | Apostila | 23/12/2026 |
| 11 | Trazer `data_dictionary.csv` para uma aba **Dicionario**. | Documentar o significado de cada coluna dentro do próprio arquivo. A coluna Table usa os mesmos nomes das abas/consultas (ex.: `Pedidos`, `Detalhes_de_pedidos`); foram acrescentadas as colunas **Tipo no Excel** e **Observação** (36 campos). **Status: feita em 23/12/2026.** | Apostila / Usuário | 23/12/2026 |
| 16 | A **primeira conversão** de cada coluna de texto para número deve ser **Usando Localidade (Inglês – Estados Unidos)**; excluir qualquer passo "Alterar Tipo" automático que venha antes. | Um passo automático anterior leu `23.25` com a localidade do Excel (português) e gerou `2325`; o passo seguinte já recebia número e não corrigia. Detectado no Tofu de `Produtos[unitPrice]` e corrigido; vale também para `Detalhes_de_pedidos[unitPrice]` e `Pedidos[freight]`. | Prática | 23/12/2026 |

## Qualidade dos dados (vazios)

| # | Decisão | Motivo | Origem | Data |
|---|---|---|---|---|
| 12 | Perfilar os dados (**Qualidade da coluna** e **Distribuição da coluna**) antes de seguir; coluna com erro é investigada antes de avançar. | Problemas de dados devem ser descobertos antes dos cálculos, não depois. | Apostila | 23/12/2026 |
| 13 | **`Funcionarios[reportsTo]`: manter os vazios como `null`.** | 1 funcionário em 9 (11%) está vazio: é o Andrew Fuller (`employeeID` 2), Vice-Presidente de Vendas, que não tem chefe. É um vazio legítimo (topo da hierarquia). Trocar por `0` inventaria um chefe que não existe e atrapalharia as buscas por chefe. | Prática | 23/12/2026 |
| 14 | **`Pedidos[shippedDate]`: manter os vazios como `null`.** | 21 de 830 pedidos (2,5%, mostrado como 3%) estão sem data de envio. São os pedidos mais recentes (08/04/2015 a 06/05/2015) e a base termina em 06/05/2015, então "vazio" significa "ainda não enviado". Preencher com uma data diria que foram enviados. Conferido no `orders.csv`: nenhum pedido tem envio antes da data do pedido. | Prática | 23/12/2026 |
| 15 | Os **21 pedidos em aberto ficam fora** de qualquer média de tempo de entrega (data de envio menos data do pedido); o vazio de `shippedDate` serve para contar pedidos pendentes. | Sem data de envio, o cálculo de prazo quebra ou distorce a média. **Status: regra a aplicar nos capítulos de datas e de somas condicionais.** | Prática | 23/12/2026 |

## Versionamento (GitHub)

| # | Decisão | Motivo | Origem | Data |
|---|---|---|---|---|
| 17 | **Um repositório no GitHub por projeto**, com nome em inglês, minúsculas e hífen (Projeto 1: `northwind-excel-analysis`). | Cada repositório aparece separado no perfil, pode ser fixado e abre direto no README do projeto, o que facilita a leitura por recrutadores. Nomes em inglês atendem também a vagas fora do Brasil. Nenhum dado pessoal (inventário da Promoção Humana) vai para o Git. | Usuário / Prática | 23/12/2026 |
| 18 | Criar o `.gitignore` (`~$*` e `*.tmp`) **antes do primeiro commit** e publicar o repositório no GitHub já ao fim da parte 1, com um commit ao fim de cada capítulo. | O Excel cria um arquivo temporário `~$...xlsx` enquanto a planilha está aberta, que não deve ir para o repositório. Publicar cedo guarda o histórico do projeto e serve de backup. Na prática, o primeiro commit saiu sem o `.gitignore` e a correção é remover o arquivo do índice com `git rm --cached` e fazer um novo commit. | Prática | 23/12/2026 |

---

## Pendências e regra de manutenção

- Acrescentar aqui, a cada capítulo, as novas decisões (formato: decisão, motivo, origem, data). Não apagar decisões antigas; se uma mudar, registrar a nova e dizer o que ela substitui.
- Ao final do projeto, o Claude gera o README e o texto de LinkedIn a partir deste arquivo.
