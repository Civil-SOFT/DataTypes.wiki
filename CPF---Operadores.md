## Índice
1. <a href="#string_cpf">AnsiString para TCPF</a>
2. <a href="#cpf_string">TCPF para AnsiString</a>
3. <a href="#equal">Equal</a>
4. <a href="#notequal">NotEqual</a>
***
1. <a name="string_cpf"></a><code>class operator Implicit(ACPF: AnsiString): TCPF;</code><br>
***Valor***: TCPF.<br>
***Exceções***: classe ECPF, código(s): ceStringCPFInvalida.<br>
A string fornecida para este operador de conversão deve ser o CPF completo, inclusive com os dois dígitos verificadores. Internamente é feito o cálculo dos dígitos que corresponde ao número do CPF, que posteriormente irá ser comparado com os dígitos fornecidos. Se não coincidirem, uma exceção é lançada.<br>
Ex.:<br>
```
var
  cpf: TCPF;
begin
  cpf := '12345678909';
  Writeln(cpf.Formatado); // Imprime 123.456.789-09
  cpf := '12345678908';   // Lança uma exceção, pois o dígito verificador está incorreto.
  cpf := '1234567809';    // Lança uma exceção, pois faltam dígitos do número (10 e não 11).
  cpf := '123456789X9';   // Lança uma exceção, pois há uma letra na string.
end;
```
***
2. <a name="cpf_string"></a><code>class operator Implicit(ACPF: TCPF): AnsiString;</code><br>
***Valor***: AnsiString.<br>
***Exceções***: nenhuma.<br>
Ex.:<br>
```
var
  cpf: TCPF;
begin
  cpf.Numero := '123456789';
  Writeln(AnsiString(cpf)); // Imprime 12345678909.
end;
```
***
3. <a name="equal"></a><code>class operator Equal(ACPF1, ACPF2: TCPF): Boolean;</code><br>
***Valor***: True se o conteúdo dos dois CPFs forem iguais.<br>
***Exceções***: nenhuma.<br>
***
4. <a name="notequal"></a><code>class operator NotEqual(ACPF1, ACPF2: TCPF): Boolean;</code><br>
***Valor***: True se o conteúdo dos dois CPFs forem diferentes.<br>
***Exceções***: nenhuma.