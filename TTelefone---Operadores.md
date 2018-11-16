### Índice
1. <a href="#string_ttelefone">AnsiString para TTelefone</a>
2. <a href="#ttelefone_string">TTelefone para AnsiString</a>
3. <a href="#equal">Equal</a>
4. <a href="#notequal">NotEqual</a>
***
1. <a name="string_ttelefone"></a><code>class operator Implicit(ATelefone: AnsiString): TTelefone</code><br>
***Valor***: TTelefone.<br>
***Exceções***: classe: ETelefone, código(s): teStringTelefoneInvalida.<br>
A string passada ao método deve conter um número de telefone válido. Este número pode ou não conter os caracteres de formatação, mas caso estes estejam presentes não podem ser parciais. O DDD é opcional e caso não seja fornecido é atribuído para o número o valor padrão armazenado em <code>DDDPadrao</code>.<br>
Ex.:<br>
```
var
  tel: TTelefone;
begin
  tel := '1112345678';
  Writeln(tel.Formatado); // Imprime (11) 1234-5678.
  tel := '(11)1234-5678'; // O espaço em branco entre o DDD e o número é opcional.
  Writeln(tel.Formatado); // Imprime (11) 1234-5678.
  tel := '87654321';
  Writeln(tel.Formatado); // Imprime (11) 8765-4321 (o DDD 11 é o configurado inicialmente como padrão).

  tel := '1234567';       // Lança uma exceção, pois o número de dígitos está incorreto.
  tel := '(11) 12345678'; // Lança uma exceção, pois os caracteres de formatação estão incompletos.
  tel := '1234567X';      // Lança uma exceção, pois há uma letra na string.
  tel := '11123456789';   // Lança uma exceção, pois há dígitos demais.
end;
```
***
2. <a name="ttelefone_string"></a><code> class operator Implicit(ATelefone: TTelefone): AnsiString</code><br>
***Valor***: string contendo o número do telefone, sem formatação.<br>
***Exceções***: nenhuma.<br>
Converte o número contido na estrutura em uma string, sem formatação.
***
3. <a name="equal"></a><code>class operator Equal(ATel1, ATel2: TTelefone): Boolean</code><br>
***Valor***: True se o conteúdo dos dois números forem iguais.<br>
***Exceções***: nenhuma.
***
4. <a name="notequal"></a><code>class operator NotEqual(ATel1, ATel2: TTelefone): Boolean</code><br>
***Valor***: True se o conteúdo dos dois números forem diferentes.<br>
***Exceções***: nenhuma.