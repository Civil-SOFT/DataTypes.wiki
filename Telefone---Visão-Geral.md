### Telefone v1.0.0 (Beta)

***Unidade***: Civil.Utils.Types.Telefone.pas.

O número de telefone é representado pela estrutura <code>TTelefone</code>. Nela estão organizadas as partes que formam um número de telefone válido: o DDD e o número em si.<br>
(11) 1234-5678<br>
(11) 91234-5678<br>
1234-5678<br>
91234-5678

<code>TTelefone = record</code>

Nela estão definidas ferramentas para:
1. Validar o número de telefone contido em uma string;
2. Identificação do(s) estado(s) onde o número está registrado, pelo DDD;
3. Obter string com o número formatado para exibição;
4. Verifica se o número é corresponde a uma linha fixa ou móvel.