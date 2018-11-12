1. <code>property Numero: AnsiString;</code><br>
Retorna/altera o número do CPF representado pela estrutura. O número representado por esta propriedade não contém o dígito verificador. Este é automaticamente calculado e alterado internamente para refletir o novo número, caso um valor seja atribuído a propriedade.<br>
<b>IMPORTANTE</b>: TCPF possui operadores de conversão implícita para que possa receber diretamente uma string como valor. Existe uma diferença entre usar esta conversão e a propriedade TCPF.Numero: a string passada diretamente para uma variável do tipo TCPF <b>deverá conter os dígitos verificadores</b>, e uma validação interna deste é realizada, gerando uma exceção caso esta falhe. A propriedade aqui descrita <b>não deve receber o dígito verificador</b>, pois estes serão calculados e atualizados.<br>
Ex.:
```
var
  cpf: TCPF;
  strNumero: AnsiString;
begin
  cpf.Numero := '123456789' // Apenas os 9 dígitos do número, sem considerar os dígitos verificadores.
  Writeln(cpf.Digito); // Imprime 09, que é o dígito de verificação internamente calculado.
end;
```
***
1. <code>function Digito: AnsiString; inline;</code><br>
Retorna string contendo apenas o dígito verificador do CPF.
1. function Formatado: AnsiString;
1. function Estado: TEstadoArray;