# Arquitetura <br> 

O Anali-Z permite que o usuário insira dados quantitativos de uma tabela (entrada). Ao submeter, os dados são validados e o sistema promove cálculos estatísticos (lógica) automaticamente de modo que retorne um relatório (resposta) para dados quantitativos de diferentes origens. <br>

Seu fluxo de funcionamento funciona da seguinte maneira: <br>
> Entrada → Validação dos dados → Cálculo e interpretação dos valores estatísticos → Geração e saída de relatório

### Entrada <br>

O usuário insere a matriz a partir de uma matriz em uma página HTML. Na página é possível adicionar colunas e linhas, aceitando tabelas de diferentes formatos.

### Validação dos dados <br>
A matriz chega no sistema e os dados são validados: retorno de nulo caso não seja um valor numérico ou em branco. Nesses casos, o sistema retorna erro 400 e os dados não são processados.

### Cálculo e interpretação dos valores estatísticos
É feita a estatística básico dos dados recebidos. Após isso também é feita a interpretação ou seja, a identificação de valores atípicos por método configurável, como intervalo interquartil ou desvio em relação à média.

### Geração e saída de relatório
Após isso, os valores computados são repassados para um relatório, um arquivo CSV e gráficos. Esses arquivos são disponibilizados para o usuário que pode fazer download das informações.