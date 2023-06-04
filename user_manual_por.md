A aplicação é um programa GUI simples para gerenciamento de estoque de medicamentos.

Ao abrir a aplicação, a janela principal será exibida:

![](images/main_w.jpg)

Nesta janela, você pode navegar pelos medicamentos disponíveis.

# Pesquisar medicamento
Ao digitar a parte inicial do nome do medicamento na guia de pesquisa, é possível buscar um medicamento específico.

![](images/main_search.jpg)

# Filtrar medicamentos disponíveis/sem estoque/medicamentos vencidos

Existem 3 caixas de seleção que permitem filtrar os medicamentos por disponibilidade, data de validade e estoque.

![](images/main_filter.jpg)

# Definição de medicamento vs movimentação de medicamento

O aplicativo define um medicamento como um tipo específico de medicamento, com um nome, dosagem, data de validade, etc.

Medicamentos com o mesmo nome e dosagem, mas com datas de validade ou lote diferentes, são considerados como medicamentos diferentes.

Essas informações são exibidas na janela principal.

Para cada medicamento, o usuário pode adicionar uma movimentação. Uma movimentação é uma operação específica realizada no medicamento. Essas operações podem ser: 'entrada', 'saída' e 'inventário'.

- 'Entrada' é usada quando uma certa quantidade do medicamento é recebida do fornecedor.
- 'Saída' é usada quando uma certa quantidade do medicamento é fornecida ao hospital.
- 'Inventário' é usada quando o usuário deseja atualizar a quantidade do medicamento no estoque. Isso geralmente é feito após uma verificação do estoque real.

Cada movimentação requer a especificação da quantidade de unidades do medicamento envolvidas na operação.

Por exemplo, se a pediatria precisar de 50 comprimidos de paracetamol, o usuário adicionará uma movimentação do tipo 'saída' com 50 unidades.

# Adicionar novo medicamento
Para adicionar um novo medicamento ao inventário:

- Clique no botão Novo medicamento.
- A aplicação abrirá uma nova janela:

![](images/new_drug.jpg)


- Preencha os campos.

- Clique no botão Salvar.

- Na janela principal, selecione o medicamento que você acabou de adicionar. A linha será destacada em azul.

![](images/main_selected.jpg)


- Clique no botão Nova movimentação.
A aplicação abrirá uma nova página:

![](images/new_mov.jpg)

- Preencha a página, especificando o tipo de movimentação como 'Entrada'.


# Atualizar medicamento
Para atualizar a definição de um medicamento, por exemplo, se houver um erro na data de validade, o usuário pode:

- Na janela principal, selecione o medicamento a ser atualizado.

- Clique no botão Atualizar medicamento.

- A aplicação abrirá uma página idêntica à do novo medicamento, mas com os campos já preenchidos com os valores atuais.

![](imges/update_drug.jpg)

- Atualize os campos e salve o medicamento.


# Adicionar movimento
Para adicionar um novo movimento a um medicamento:

- Selecione o medicamento na janela principal.

- Clique no botão Novo Movimento.

- A aplicação abrirá uma nova página:

![](images/new_mov.jpg)

- Preencha a página, especificando o tipo de movimento, a quantidade de peças envolvidas no movimento e a data do movimento.

- Salve o movimento.

# Gerar relatório
A aplicação pode gerar um relatório no formato .xlsx. Esses relatórios fornecem análises de consumo para um determinado intervalo de tempo selecionado.
Além disso, o relatório fornece a quantidade atualmente disponível no estoque.

Para gerar um relatório:

- Clique no botão Relatório (Report).

- A aplicação abrirá uma nova página:

![](images/report.jpg)


- Selecione a data de início e a data de término do relatório. Por padrão, se não especificado, será considerado o banco de dados completo de movimentações.
- Clique no botão Gerar (Generate).
- A aplicação irá gerar os relatórios e exibir um link para a localização do relatório.
- Clique no link para abrir a pasta contendo os relatórios.