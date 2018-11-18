### Índice
1. <a href="#numero">Numero</a>
2. <a href="#filial">Filial</a>
3. <a href="#filialcomostring">FilialComoString</a>
4. <a href="#digito">Digito</a>
5. <a href="#formatado">Formatado</a>
***
1. <a name="numero"></a><code>property Numero: AnsiString</code><br>
***Acesso***: leitura e gravação.<br>
***Valor***: string contento apenas a parte que corresponde ao número do CNPJ.<br>
***Exceções***: classe> ECNPJ, código(s): ceStringCNPJInvalida.<br>
O número representado por esta propriedade não contém nem a parte referente a filial nem os dígitos verificadores. Caso seu valor seja alterado, o valor referente ao dígito verificador é automaticamente atualizado para refletir o novo número.<br>
Outra verificação realizada é quanto a parte referente a filial. Se seu valor for igual a zero, ele é automaticamente alterado para 0001.<br>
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
  Writeln(cnpj.FilialComoString); // Imprime 0001.
  Writeln(cnpj.Digito); // Imprime 95.
end;
```
***
2. <a name="filial"></a><code>property Filial: TNumeroFilialType</code><br>
***Acesso***: leitura e gravação.<br>
***Valor***: número que representa uma filial da empresa, que compartilham o mesmo número de CNPJ.<br>
***Exceções***: nenhuma.<br>
Os valores aceitáveis para esta propriedade são quaisquer números entre 1 e 9999, conforme o formato do CNPJ especifica. Isso é garantido pelo tipo TNumeroFilialType.
Ex.:<br>
```
var
  cnpj: TCNPJ;
begin
  cnpj := '12345678000195';
  Writeln(cnpj.Filial); // Imprime 1
  cnpj.Filial := 4;
  Writeln(cnpj.Formatado); // Imprime 12.345.678/0004-38 (dígito é atualizado)
end;
```
***
3. <a name="filialcomostring"></a><code>property FilialComoString: AnsiString</code><br>
***Acesso***: somente leitura.<br>
***Valor***: string contendo o número da filial no formato 0000.<br>
***Exceções***: nenhuma.<br>
```
var
  cnpj: TCNPJ;
begin
  cnpj := '12345678000195';
  Writeln(cnpj.FilialComoString); // Imprime 0001.
end;
```
***
4. <a name="digito"></a><code>property Digito: AnsiString</code><br>
***Acesso***: somente leitura.<br>
***Valor***: string contendo os dígitos verificadores do CNPJ.<br>
***Exceções***: nenhuma.<br>
```
var
  cnpj: TCNPJ;
begin
  cnpj := '12345678000195';
  Writeln(cnpj.Digito); // Imprime 95
end;
```
***
5. <a name="formatado"></a><code>function Formatado: AnsiString;</code><br>
***Acesso***: somente leitura.<br>
***Valor***: string contendo o número do CNPJ completo no formato 00.000.000/0000-00.<br>
***Exceções***: nenhuma.<br>
```
var
  cnpj: TCNPJ;
begin
  cnpj := '12345678000195';
  Writeln(cnpj.Formatado); // Imprime 12.345.678/0001-95
end;
```