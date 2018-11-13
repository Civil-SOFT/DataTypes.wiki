## Índice
1. <a href="#numero">Numero</a>
2. <a href="#digito">Dígito</a>
3. <a href="#formatado">Formatado</a>
4. <a href="#estado">Estado</a>
***
1. <a name="numero"></a><code>property Numero: AnsiString;</code><br>
***Acesso***: leitura/gravação.<br>
***Valor***: o número do CPF representado pela estrutura.<br>
***Exceções***: classe ECPF, código(s): ceStringCPFInvalida.<br>
O número representado por esta propriedade não contém o dígito verificador. Caso seu valor seja alterado, o dígito é automaticamente calculado e alterado internamente para refletir o novo número, caso um valor seja atribuído a propriedade.<br><b>IMPORTANTE</b>: TCPF possui operadores de conversão implícita para que possa receber diretamente uma string como valor. Existe uma diferença entre usar esta conversão e a propriedade TCPF.Numero: a string passada diretamente para uma variável do tipo TCPF <b>deverá conter os dígitos verificadores</b>, e uma validação interna deste é realizada, gerando uma exceção caso esta falhe. A propriedade aqui descrita <b>não deve receber o dígito verificador</b>, pois estes serão calculados e atualizados.<br>
Ex.:
```
var
  cpf: TCPF;
  strNumero: AnsiString;
begin
  cpf.Numero := '123456789' // Apenas os 9 dígitos do número, sem considerar os dígitos verificadores.
  Writeln(cpf.Digito);      // Imprime 09, que é o dígito de verificação internamente calculado.
  Writeln(cpf.Formatado)    // Imprime 123.456.789-09.
  cpf := '12345678910'.     // Foi fornecido um número com o dígito incorreto: 10 e não 09.
                            // É lançado ECPF com código de erro ceStringCPFInvalida.
end;
```
***
2. <a name="digito"></a><code>function Digito: AnsiString; inline;</code><br>
***Acesso***: somente leitura.<br>
***Valor***: string contendo apenas os dois dígitos verificadores do CPF.<br>
***Exceções***: nenhuma.<br>
Ex.:<br>
```
var
  cpf: TCPF;
begin
  cpf := '12345678909';
  Writeln(cpf.Digito);  // Imprime 09.
end;
```
***
3. <a name="formatado"></a><code>function Formatado: AnsiString;</code><br>
***Acesso***: somente leitura.<br>
***Valor***: string contendo o CPF devidamente formatado para exibição.<br>
***Exceções***: nenhuma.<br>
Ex.:<br>
```
var
  cpf: TCPF;
begin
  cpf := '12345678909';
  Writeln(cpf.Formatado); // Imprime 123.456.789-09.
end;
```
***
4. <a name="estado"></a><code>function Estado: TEstadoArray;</code><br>
***Acesso***: somente leitura.<br>
***Valor***: lista com o(s) estado(s) onde o CPF foi(pode ter sido) expedido.<br>
***Exceções***: nenhuma.<br>
Ex.:<br>
```
var
  ae: TEstadoArray;
  cpf: TCPF;
  i: Integer;
begin
  cpf := '12345678909';
  ae := cpf.Estado;

  for i := 0 to High(ae) do
    Writeln(AnsiString(ae[i])); // Imprime PR (Paraná) e SC (Santa Catarina).
end;
```