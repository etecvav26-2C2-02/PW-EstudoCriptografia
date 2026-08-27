# PW - Estudo Criptografia

##Ponto inicial - O que é a criptografia?

  A criptografia nada mais é do que a codificação de uma informação a partir de uma norma padrão, de forma mais simples e direta, é pegar dados e mascarar esses dados usando series de manipulações desses dados.

  ###Rápido exemplo:

  Toda letra numa senha é equivalente a quinta letra após ela mesma, como: 

  A --> E

  Juntamente a que todo número equivale a ele mesmo somado a 5 (para a contagem se usa apenas algarismos):

  1 --> 6

  Portanto usando essa norma padrão a senha: 1ABC5 é na verdade 6EFG0.

##Qual a importância da criptografia?

  Comumente usada para a proteção de informações a criptografia tem vários meios de atuação, desde proteção de sites entre outros, ou até mesmo em contexto militar, tendo como ótimo exemplo um grande caso durante a Segunda guerra mundial, sendo protagonizado pela famosa máquina Enigma, que após ser um auxilio a Alemanha nazista, foi desvendada e destrinchada pelo pai da ciência da computação Alan Turing, atualmente podendo ser usada em jogos ou até transições bancárias.

##Quais os tipos de criptografias do PHP e suas características:

  Cada tipo de criptografia é mais indicado para um tipo de aplicação, as menos complexas normalmente são mais rápidas, no entanto menos seguras.

Mesmo não se tratando de algoritmos de criptografia propriamente dito, é possível que você conheça uma dessas funções, elas são as mais conhecidas no PHP:

md5
sha1
hash
As funções md5 e sha1 são do tipo mão única, que significa que um conteúdo só pode ser codificado e não o contrário.

md5 e sha1 são algoritmos de hash, mas internamente usam tecnologias de criptografia.

md5
A função md5 recebe um parâmetro String e calcula o hash MD5 deste valor. O valor retornado segue as definições do algoritmo RSA Data Security MD5.

Independente do tamanho do valor de entrada, a saída será sempre um hash de 32 caracteres. Ou seja, a letra a e uma página de texto terão o mesmo tamanho de saída. Esse é o ponto de maior crítica da função md5, embora muito improvável dois valores diferentes podem gerar a mesma saída.

Não é possível transformar um hash de volta ao seu valor original, mas por se tratar de um algoritmo tão conhecido, exitem tabelas com valores originais e seus valores hash md5 na internet. Por isso é totalmente desaconselhado usar md5 para tarefas críticas, como armazenar senhas.

A função sha1 é utilizada exatamente como a função md5, ela também recebe uma string como parâmetro e retorna um hash calculado. No entanto desta vez, é retornada uma string com 40 caracteres e o algoritmo usado para calcular o hash é o US Secure Hash Algorithm 1.

Pelo fato da função sha1 retornar um hash com 40 caracteres, torna o fato de dois valores diferentes criarem um mesmo hash menos provável, mas não impossível.

Esses são os principais métodos de criptografia em PHP, mas também criar cifras próprias usando meios de criptografias simples como a criptografia simétrica e assimétrica.
