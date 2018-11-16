### Índice
1. <a href="#ddd">DDD</a>
2. <a href="#parte1">Parte1</a>
3. <a href="#parte2">Parte2</a>
4. <a href="#tipo">Tipo</a>
5. <a href="#formatado">Formatado</a>
6. <a href="#dddpadrao">DDDPadrao</a>
***
1. <a name="ddd"></a><code>var DDD: TDDD</code><br>
***Acesso***: leitura e gravação.<br>
***Valor***: tipo DDD com somente a parte referente ao código de Discagem Direta a Distância.<br>
***Exceções***: nenhuma.<br>
Ex.:<br>
```
var
  tel: TTelefone;
begin
  tel := '(11) 1234-5678';
  Writeln(tel.DDD); // Imprime 11.
end;
```
***
2. <a name="parte1"></a><code>property Parte1: AnsiString</code><br>
***Acesso***: leitura e gravação.<br>
***Valor***: string contendo a primeira parte do número do telefone.<br>
***Exceções***: classe: ETelefone, código(s): teStringTelefoneInvalida.<br>
A primeira parte do número pode variar, conforme o tipo da linha: 5 dígitos para linhas móveis e 4 para linhas fixas. Para as linhas móveis, o primeiro dígito deve obrigatoriamente ser 9.<br>
Ex.:<br>
```
var
  tel: TTelefone;
begin
  tel := '(11) 1234-5678';
  tel.Parte1 := '4321';
  Writeln(tel.Formatado); // Imprime (11) 4321-5678.
end;
```
***
3. <a name="parte2"></a><code>property Parte2: AnsiString</code><br>
***Acesso***: leitura e gravação.<br>
***Valor***: string contendo a segunda parte do número do telefone.<br>
***Exceções***: classe ETelefone, código(s): teStringTelefoneInvalida.<br>
Ex.:<br>
```
var
  tel: TTelefone;
begin
  tel := '(11) 1234-5678';
  tel.Parte2 := '8765';
  Writeln(tel.Formatado); // Imprime (11) 1234-8765.
end;
```
***
4. <a name="tipo"></a><code>property Tipo: TTipoTelefoneEnum</code><br>
***Acesso***: somente leitura.<br>
***Valor***: ttFixo ou ttMovel para linhas fixas ou móveis, respectivamente.<br>
***Exceções***: nenhuma.<br>
Ex.:<br>
```
var
  tel: TTelefone;
begin
  tel := '(11) 1234-5678';
  Writeln(GetEnumName(TypeInfo(TTipoTelefoneEnum), Ord(tel.Tipo)); // Imprime ttFixo.
  tel := '(11) 91234-5678';
  Writeln(GetEnumName(TypeInfo(TTipoTelefoneEnum), Ord(tel.Tipo)); // Imprime ttMovel.
end;
```
***
5. <a name="formatado"></a><code>function Formatado: AnsiString</code><br>
***Acesso***: somente leitura.<br>
***Valor***: string contendo o número do telefone, com os caracteres de formatação.<br>
***Exceções***: nenhuma.<br>
Ex.:<br>
```
var
  tel: TTelefone;
begin
  tel := '1112345678';
  Writeln(tel.Formatado); // Imprime (11) 1234-5678.
end;
```
***
6. <a name="dddpadrao"></a><code>static TTelefone.DDDPadrao</code><br>
***Acesso***: leitura e gravação.<br>
***Valor***: O valor inicial é ddd11.<br>
***Exceções***: nenhuma.<br>
Ex.:<br>
```
var
  tel: TTelefone;
begin
  // O valor inicial de TTelefone.DDDPadrao é ddd11.
  tel := '1234-5678';     // Número de telefone sem o DDD.
  Writeln(tel.Formatado); // Imprime (11) 1234-5678.

  tel := NULL_TELEFONE;

  TTelefone.DDDPadrao := ddd21;
  tel := '1234-5678';     // Número de telefone sem o DDD.
  Writeln(tel.Formatado); // Imprime (21) 1234-5678.
end;
```