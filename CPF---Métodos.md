## Índice
1. <a href="#calculardigito">CalcularDigito</a>
1. <a href="#validarcpf">ValidarCPF</a>
2. <a href="#extrair">Extrair</a>
***
1. <a name="calculardigito"></a><code>class function CalcularDigito(ACPF: AnsiString; out ADigito: AnsiString): Boolean;</code><br>
<code>ACPF</code>: número do CPF <b>sem os dois dígitos verificadores</b>.<br>
<code>ADigito</code>: string com os dois dígitos, resultado da operação (caso o número passado seja válido).<br>
***Resultado***: true se o número do CPF for válido.<br>
***Exceções***: nenhuma.<br>
Calcula os dígitos verificadores para o número de CPF passado ao método, caso o número fornecido seja válido.<br>
Ex.:
```
var
  strDigital: AnsiString;
begin
  TCPF.CalcularDigito('123456789', strDigito);
  Writeln(strDigito); // Imprime 09.
end;
```
***
2. <a name="validarcpf"></a><code>class function ValidarCPF(ACPF: AnsiString): Boolean; static;</code><br>
<code>ACPF</code>: string com conteúdo para validação;<br>
***Resultado***: true o conteúdo é válido.<br>
***Exceções***: nenhuma.<br>
Verifica se a string passada ao método contém um número de CPF válido. Esta validação consistem em determinar se o conteúdo da string contém apenas dígitos válidos, se a quantidade deles está correta (11 ou 14) e se os dois últimos dígitos (dígito verificador) estão corretos.<br>
A string pode ou não conter dígitos de formatação, mas a inclusão destes dígitos não pode ser parcial.<br>
Ex.:<br>
```
var
  blnValido: Boolean;
begin
  blnValido := TCPF.ValidarCPF('12345678900'); // Válido
  blnValido := TCPF.ValidarCPF('123.456.789-00'); // Válido
  blnValido := TCPF.ValidarCPF('123.456789-00'); // Inválido
end;
```
***
3. <a name="extrair"></a>`class function Extrair(ATexto: AnsiString; out AResultado: TDadosExtraidosArray): Integer; static;`<br>
<code>ATexto</code>: string cujo conteúdo deverá ser pesquisado;<br>
<code>AResutado</code>: armazena estruturas do tipo TDadosExtraidosRec, que armazenam dados de um CPF individual que foi encontrado;<br>
***Resultado***: número de CPFs que foram encontrados na string.<br>
***Exceções***: nenhuma.<br>
Realiza busca em uma string e obtém todos os número de CPF nele contidos, preenchendo AResultado com os dados obtidos.<br>
Ex.:<br>
```
var
  adeResultado: TDadosExtraidosArray;
  i: Integer;
begin
  SetLength(adeResultado, 0);
  Writeln('Foram encontrados %.d CPFs', [TCPF.Extrair(ATexto, adeResultado)], ':');

  // Para cada CPF encontrado é obtido o número, sua posição dentro da string e se, apesar de o número em si ser
  // ---- válido, se seu dígito verificador está correto.

  for i := 0 to High(adeResultado) do
  with adeResultado[i] do
  begin
    Writeln('CPF: ', Dados, ' Posição: ', Posicao, ' ');
    if Valido then
      Writeln('Válido')
    else
      Writeln('Inválido');
  end;
end;
```