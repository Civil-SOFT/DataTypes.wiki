## Índice
1. <a href="#string_cpf">AnsiString para TCPF</a>
2. <a href="#cpf_string">TCPF para AnsiString</a>
3. <a href="#cpf_variant">TCPF para Variant</a>
***
1. <a name="string_cpf"></a><code>class operator Implicit(ACPF: AnsiString): TCPF; overload;</code><br>
***Valor***: TCPF.<br>
***Exceções***: classe ECPF, código(s): ceStringCPFInvalida.<br>
A string fornecida para este operador de conversão deve ser o CPF completo, inclusive com os dois dígitos verificadores. Internamente é feito o cálculo dos dígitos que corresponde ao número do CPF, que posteriormente irá ser comparado com os dígitos fornecidos. Se não coincidirem, uma exceção é lançada.
2. <a name="cpf_string"></a><code>class operator Implicit(ACPF: TCPF): AnsiString; overload;</code><br>
***Valor***: AnsiString.<br>
***Exceções***: nenhuma.<br>
3. <a name="cpf_variant"></a><code>class operator Implicit(ACPF: TCPF): Variant; overload;</code><br>
***Valor***: Variant.<br>
***Exceções***: nenhuma.
