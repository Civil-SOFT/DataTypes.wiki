### Índice
1. <a href="#ansistring_cnpj">AnsiString para TCNPJ</a>
2. <a href="#cnpj_ansistring">TCNPJ para AnsiString</a>
3. <a href="#equal">Equal</a>
4. <a href="#notequal">NotEqual</a>
***
1. <a name="ansistring_cnpj"></a><code>class operator Implicit(ACNPJ: TCNPJ): AnsiString;</code><br>
***Valor***: string contendo o CNPJ, sem formatação.<br>
***Exceções***: nenhuma.<br>
Ex.:<br>
```
var
  cnpj: TCNPJ;
begin
  cnpj.Numero := '12345678';
  Writeln(AnsiString(cnpj)); // Imprime 12345678000195
end;
```
***
2. <a name="cnpj_ansistring"></a><code>class operator Implicit(ACNPJ: AnsiString): TCNPJ;</code><br>
***Valor***: estrutura CNPJ com os dados contidos em <code>ACNPJ</code>.<br>
***Exceções***: class: ECNPJ, código(s): ceStringCNPJInvalida.<br>
A string passada deve conter o <b>CNPJ completo, inclusive o dígito verificador</b>.<br>
Os caracteres de formatação podem ou não estar presentes, mas se estiverem, não podem ser incompletos, ou a string é considerada inválida e uma exceção é lançada.<br>
Ex.:<br>
```
var
  cnpj: TCNPJ;
begin
  cnpj := '123456789000195';
  Writeln(cnpj.Formatado);     // Imprime 12.345.678/0001-95
  cnpj := '1234567800195';     // Lança uma exceção, pois o número está incorreto (falta um dígito).
  cnpj := '12.345.6780001-95'; // Lança uma exceção, pois faltam caracteres de formatação.
  cnpj := '123456789X00195';   // Lança uma exceção, pois há uma letra na string.
end;
```
***
3. <a name="equal"></a><code>class operator Equal(ACNPJ1, ACNPJ2: TCNPJ): Boolean;</code><br>
***Valor***: True se o conteúdo dos dois CNPJs forem iguais.<br>
***Exceções***: nenhuma.<br>
***
4. <a name="notequal"></a><code>class operator NotEqual(ACNPJ1, ACNPJ2: TCNPJ): Boolean;</code><br>
***Valor***: True se o conteúdo dos dois CNPJs forem diferentes.<br>
***Exceções***: nenhuma.
