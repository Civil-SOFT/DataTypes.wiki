### Índice
1. <a href="#numero">Numero</a>
2. <a href="#filial">Filial</a>
3. <a href="#digito">Digito</a>
***
1. <a name="numero"></a><code>property Numero: AnsiString</code><br>
***Acesso***: somente leitura.<br>
***Valor***: string contento apenas a parte que corresponde ao número do CNPJ.<br>
***Exceções***: classe> ECNPJ, código(s): ceStringCNPJInvalida.<br>
O número representado por esta propriedade não contém nem a parte referente a filial nem os dígitos verificadores. Caso seu valor seja alterado, o valor referente ao dígito verificador é automaticamente atualizado para refletir o novo número.<br>
Outra verificação realizada é quanto a parte referente a filial. Se seu valor for igual a zero, ele é automaticamente alterado para 0001.
Ex.:<br>
```
var
  cnpj: TCNPJ;
begin
  cnpj := '12345678910114';
  Writeln(cnpj.Numero); // Imprime 12345678.

  cnpj := NULL_CNPJ;
  cnpj.Numero := '12345678';
  Writeln(cnpj.Filial); // Imprime 1.
  Writeln(cnpj.Digito); // Imprime 14.
end;
```
***
2. <a name="filial"></a><code>property Filial: AnsiString</code><br>
***Acesso***: somente leitura.<br>
***Valor***: string contendo o número sequencial atribuído a cada filial da empresa com mesmo CNPJ.<br>
***Exceções***: nenhuma.
***
3. <a name="digito"></a><code>property Digito: AnsiString</code><br>
***Acesso***: somente leitura.<br>
***Valor***: string contendo os dígitos verificadores do CNPJ.<br>
***Exceções:***: nenhuma.
***