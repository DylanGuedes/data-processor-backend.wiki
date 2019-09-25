# Parameters

Here, we list a minor description (in portuguese) of every parameter used by DataProcessor components.

## JobScript
**Title**
> O título do script a ser criado.

**Language**
> Linguagem de programação do script a ser criado. O Spark
disponibiliza APIs em mais de uma linguagem, então esse atributo pode vir a
ser útil para controlar a forma com que os jobs do Spark serão lançados
conforme a linguagem que o script utilize.

**Path**
> O caminho no sistema de arquivos onde o script Spark
materializado será armazenado.

**DefinedAtRunTime**
> Define se o script deve gerar o código Spark
utilizando alguma estratégia de geração ou se basta ele utilizar o atributo
code definido na requisição.

**CodeStrategy**
> Define qual módulo contém a implementação do método
gen\_code, responsável por gerar o código Spark. Se o atributo
definedAtRunTime é falso, esse atributo é ignorado. Caso contrário, o
DataProcessor busca pelo módulo que tem o mesmo nome que o valor desse
atributo, faz uma chamada ao método gen\_code do módulo encontrado e
armazena na variável code o resultado da função gen\_code.

**Code**
> O código (em texto) que será posteriormente materializado em um
arquivo para ser submetido ao Spark para ser executado.

## JobTemplate

**Title**
> O título do template a ser criado.

**UserParams**
> Um mapa que armazena um subconjunto de três parâmetros
customizáveis: o schema dos dados (que não precisa ser definido pelo
usuário, pois o DataProcessor pode inferi-lo); parâmetros internos do
InterSCity (pode precisar ser definido, como qual capacidade de recursos da
cidade processar); e parâmetros funcionais, como quantas iterações executar
em um RandomForest.

**DefineSchemaAtRunTime**
> Determina se o schema dos dados (presente no
UserParams) deve ser inferido quando um job for escalonado ou não. Caso seu
valor seja verdadeiro, o userParams será atualizado sempre que um novo job
for escalonado.

**PublishStrategy**
> Define qual estratégia será utilizada para publicar os
resultados do processamento. Um exemplo é definir que será publicado como
um arquivo JSON, ou um arquivo CSV.

**JobScript**
> Qual o JobScript relacionado a este template.

## ProcessingJob
**JobState**
> Qual o estado desta tarefa de processamento. Alguns exemplos
são: desconhecido, finalizado, erro.

**Log**
> O log de processamento desta tarefa.

**JobTemplate**
> Qual template está relacionado a este job de
processamento.