# PW — Estudo sobre Criptografia

## O que é criptografia?

A **criptografia** é uma técnica utilizada para proteger informações, transformando dados legíveis em uma forma que não possa ser facilmente compreendida por pessoas não autorizadas.

De maneira simples, podemos dizer que a criptografia pega uma informação original e aplica uma série de operações matemáticas de acordo com um **algoritmo** e, geralmente, uma **chave**, produzindo uma informação codificada.

O objetivo é permitir que apenas pessoas ou sistemas autorizados consigam recuperar ou utilizar corretamente a informação original.

### Exemplo simples

Imagine uma regra de criptografia em que cada letra seja substituída por uma letra que esteja **4 posições à frente** no alfabeto:

```text
A → E
B → F
C → G
D → H
```

Da mesma forma, podemos criar uma regra para números em que cada número seja somado a 5. Como estamos trabalhando apenas com algarismos, quando o resultado ultrapassar 9, voltamos ao início:

```text
1 → 6
5 → 0
```

Seguindo essas regras, a senha:

```text
1ABC5
```

seria transformada em:

```text
6EFG0
```

Esse é apenas um exemplo didático. Sistemas reais de criptografia utilizam algoritmos matemáticos muito mais complexos e seguros.

---

## Qual é a importância da criptografia?

A criptografia é extremamente importante para a **segurança da informação**, pois permite proteger dados contra acesso não autorizado.

Ela é utilizada em diversas situações, como:

* Proteção de sites e aplicativos;
* Comunicação entre computadores;
* Transações bancárias;
* Armazenamento de informações;
* Sistemas militares;
* Aplicativos de mensagens;
* Proteção de arquivos e documentos.

Um exemplo histórico bastante conhecido é a **máquina Enigma**, utilizada pela Alemanha durante a Segunda Guerra Mundial para codificar mensagens militares.

A quebra dos códigos da Enigma contou com a participação de diversos matemáticos e criptanalistas. Entre eles estava **Alan Turing**, que teve papel fundamental no desenvolvimento de métodos e máquinas utilizadas para auxiliar na decifração das mensagens alemãs.

Atualmente, a criptografia está presente em praticamente toda a internet, principalmente na proteção das comunicações e dos dados pessoais.

---

# Criptografia e Hash no PHP

O PHP possui diversas funções relacionadas à segurança e ao processamento de informações. Entre elas estão:

* `md5()`
* `sha1()`
* `hash()`

Entretanto, é importante fazer uma distinção:

> **MD5 e SHA-1 são algoritmos de hash, e não algoritmos de criptografia reversível.**

Essa diferença é importante porque **criptografia** e **hash** possuem objetivos diferentes.

### Criptografia

Na criptografia, uma informação pode ser transformada em um formato protegido e, utilizando a chave correta, pode ser posteriormente recuperada.

Exemplo simplificado:

```text
Informação original
        ↓
    Criptografia
        ↓
Informação criptografada
        ↓
     Descriptografia
        ↓
Informação original
```

### Hash

O hash transforma uma informação em uma sequência de tamanho determinado chamada **hash** ou **resumo criptográfico**.

O processo é normalmente de mão única:

```text
Informação original
        ↓
       Hash
        ↓
Resumo criptográfico
```

Não existe um processo de "descriptografia" que simplesmente transforme o hash novamente no conteúdo original.

Por isso, hashes são muito utilizados para **verificação de integridade** e, com algoritmos apropriados, para **armazenamento seguro de senhas**.

---

## MD5

A função `md5()` do PHP calcula o **hash MD5** de uma determinada string.

Exemplo:

```php
$senha = "123456";
$hash = md5($senha);

echo $hash;
```

O MD5 sempre produz um valor de **128 bits**, normalmente representado por uma sequência hexadecimal de **32 caracteres**.

Uma característica importante dos algoritmos de hash é que diferentes entradas podem, teoricamente, produzir o mesmo resultado. Isso é chamado de **colisão**.

No caso do MD5, já foram encontradas colisões de forma prática. Por isso, o MD5 é considerado **inseguro para aplicações que exigem segurança criptográfica**.

Além disso, como o MD5 é extremamente rápido, ele é inadequado para armazenar senhas. Um atacante pode testar uma quantidade enorme de possíveis senhas rapidamente.

Portanto:

> **Não é recomendado utilizar MD5 para armazenar senhas.**

---

## SHA-1

O `sha1()` funciona de maneira semelhante ao MD5, calculando um hash a partir de uma determinada string.

Exemplo:

```php
$senha = "123456";
$hash = sha1($senha);

echo $hash;
```

O SHA-1 produz um hash de **160 bits**, normalmente representado por **40 caracteres hexadecimais**.

Por possuir uma saída maior que a do MD5, o SHA-1 possui um espaço de possíveis resultados maior. Porém, isso **não significa que ele seja seguro atualmente**.

Assim como o MD5, o SHA-1 possui vulnerabilidades relacionadas a colisões. Em 2017, pesquisadores demonstraram uma colisão prática no SHA-1.

Por isso:

> **SHA-1 também não deve ser utilizado para armazenar senhas ou para aplicações modernas que dependam de segurança criptográfica.**

---

## A função `hash()` do PHP

Diferentemente de `md5()` e `sha1()`, a função `hash()` permite escolher entre diversos algoritmos de hash disponíveis no PHP.

Exemplo:

```php
$texto = "Olá, mundo!";
$hash = hash("sha256", $texto);

echo $hash;
```

Nesse exemplo, o algoritmo utilizado é o **SHA-256**.

A função `hash()` não representa um único algoritmo. Ela é uma função que permite utilizar diferentes algoritmos de hash.

Alguns exemplos são:

```text
MD5
SHA-1
SHA-256
SHA-512
```

Entre eles, **SHA-256 e SHA-512** são exemplos de algoritmos considerados adequados para diversas aplicações de integridade e segurança, embora a escolha dependa da finalidade.

---

# Hash de senhas

Para armazenar senhas em sistemas PHP, não é recomendado utilizar diretamente:

```php
md5()
sha1()
hash("sha256", ...)
```

Para senhas, o PHP possui funções próprias, como:

```php
password_hash()
```

e

```php
password_verify()
```

Um exemplo:

```php
$senha = "minhaSenha123";

$hash = password_hash($senha, PASSWORD_DEFAULT);
```

Para verificar posteriormente:

```php
if (password_verify($senha, $hash)) {
    echo "Senha correta!";
}
```

Essas funções são mais apropriadas para senhas porque utilizam algoritmos específicos para **password hashing**, que são deliberadamente mais lentos e possuem mecanismos como **salt**, dificultando ataques de força bruta e o uso de tabelas pré-computadas.

---

# Criptografia simétrica e assimétrica

Além dos algoritmos de hash, existem diferentes tipos de criptografia.

## Criptografia simétrica

Na criptografia simétrica, a mesma chave é utilizada para realizar a criptografia e a descriptografia.

```text
          CHAVE
            ↓
Mensagem → Criptografia → Mensagem criptografada
                              ↓
                         Descriptografia
                              ↓
                           Mensagem
```

A principal vantagem é a velocidade. Porém, existe o desafio de compartilhar a chave de maneira segura entre as partes.

Exemplos de algoritmos simétricos incluem **AES** e **ChaCha20**.

---

## Criptografia assimétrica

Na criptografia assimétrica são utilizadas duas chaves relacionadas:

* **Chave pública** — pode ser compartilhada;
* **Chave privada** — deve ser mantida em segredo.

Esse tipo de criptografia permite resolver alguns dos problemas relacionados ao compartilhamento de chaves.

Algoritmos assimétricos incluem, por exemplo, **RSA** e sistemas baseados em **criptografia de curva elíptica (ECC)**.

---

# Resumo

Podemos organizar os conceitos estudados da seguinte maneira:

| Tecnologia                   | Pode ser revertida diretamente?       | Principal utilização                                |
| ---------------------------- | ------------------------------------- | --------------------------------------------------- |
| **Criptografia simétrica**   | Sim, com a chave correta              | Proteção de dados e comunicação                     |
| **Criptografia assimétrica** | Sim, utilizando as chaves apropriadas | Comunicação segura e troca de chaves                |
| **Hash**                     | Não                                   | Integridade e verificação de dados                  |
| **MD5**                      | Não                                   | Aplicações antigas e verificações não críticas      |
| **SHA-1**                    | Não                                   | Aplicações antigas; atualmente considerado inseguro |
| **SHA-256**                  | Não                                   | Integridade e aplicações criptográficas             |
| **password_hash()**          | Não                                   | Armazenamento seguro de senhas                      |

## Conclusão

A criptografia é uma das principais ferramentas utilizadas para garantir a **confidencialidade, integridade e segurança das informações**.

É importante, entretanto, compreender que **criptografia e hash não são a mesma coisa**. A criptografia permite proteger uma informação de forma que ela possa ser recuperada utilizando uma chave, enquanto o hash gera uma representação de tamanho definido que não deve ser revertida diretamente.

No PHP, funções como `md5()`, `sha1()` e `hash()` trabalham com hashes. Para o armazenamento de senhas, o recomendado é utilizar funções específicas como `password_hash()` e `password_verify()`.

Assim, a escolha da tecnologia deve sempre levar em consideração **o objetivo da aplicação e o nível de segurança necessário**.

