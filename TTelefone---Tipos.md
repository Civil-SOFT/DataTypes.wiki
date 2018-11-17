### Índice
1. <a href="#tdddenum">TDDDEnum</a>
2. <a href="#tddd">TDDD</a>
3. <a href="#ttipotelefoneenum">TTipoTelefoneEnum</a>
***
1. <a name="tddenum"></a><code>TDDDEnum</code><br>
Tipo enumerado que relaciona todos os códigos de DDD existentes no Brasil.
***
2. <a name="tdd"></a><code>TDDD = record</code><br>
Representa um DDD. Esta estrutura encapsula as ferramentas para armazenar, gerenciar e obter informações sobre número de DDD.<br>
Ex.:
```
var
  ddd: TDDD;
begin
  ddd := ddd21;

  // property Estado: TEstado;
  //
  // Retorna um valor do tipo TEstado, que representa um dos estados da União (São Paulo, Minas Gerais, etc...)
  // ---- que corresponde ao DDD.
  // **********************************************************************************************************
  Writeln(ddd.Estado); // Imprime RJ.

  Writeln(ddd);        // Imprime 21.

  // O tipo aceita que o DDD seja passado como uma string.
  ddd := '28';
  Writeln(ddd.Estado); // Imprime ES.
end;
```
***
3. <a name="ttipotelefoneenum"></a><code>TTipoTelefoneEnum</code><br>
Especifica qual o tipo da linha para um número de telefone:<br>
<code>ttFixo</code><br>
<code>ttMovel</code>