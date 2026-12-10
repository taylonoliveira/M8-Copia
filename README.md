# M8 — Simulador Mini MIPS de 8 bits

![Linguagem C](https://img.shields.io/badge/Linguagem-C-00599C?logo=c&logoColor=white)
![Arquitetura](https://img.shields.io/badge/Arquitetura-Mini%20MIPS%208%20bits-2563eb)
![Interface](https://img.shields.io/badge/Interface-Terminal-333333)
![Status](https://img.shields.io/badge/Multiciclo-Parcial-orange)

Simulador didático de um processador inspirado na arquitetura MIPS, desenvolvido em linguagem C. O projeto permite carregar programas em linguagem de máquina, acompanhar a execução de instruções, inspecionar registradores e memórias e estudar o funcionamento interno de um processador de 8 bits.

A implementação inclui um caminho de execução monociclo e uma implementação parcial de execução multiciclo. O objetivo é facilitar a compreensão de conceitos de organização e arquitetura de computadores, como decodificação de instruções, ULA, contador de programa, acesso à memória e registradores intermediários.

## Sumário

- [Arquitetura](#arquitetura)
- [Conjunto de instruções](#conjunto-de-instruções)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Compilação e execução](#compilação-e-execução)
- [Como utilizar](#como-utilizar)
- [Formato dos arquivos de memória](#formato-dos-arquivos-de-memória)
- [Execução multiciclo](#execução-multiciclo)
- [Exemplos de execução](#exemplos-de-execução)
- [Limitações e próximos passos](#limitações-e-próximos-passos)

## Arquitetura

| Componente | Característica |
| --- | --- |
| Dados | Representação de 8 bits com sinal (−128 a 127) |
| Instruções | 16 bits |
| Banco de registradores | 8 registradores, de `$t0` a `$t7` |
| Memória | 256 posições para os campos de instruções e dados |
| PC | Contador de programa, usado como índice das instruções |
| ULA | Operações aritméticas, lógicas e cálculo de endereços |
| Registradores intermediários | RI, A, B e saída da ULA |
| Interface | Menu interativo em terminal |

Os componentes são representados por estruturas e variáveis em C, não por circuitos físicos. Os registradores utilizam o tipo `int`, com verificações de faixa nas operações do caminho monociclo.

### Fluxo conceitual

```mermaid
flowchart TD
    M["Arquivo .mem"] --> MI["Memória de instruções"]
    M --> MD["Memória de dados"]
    PC["Contador de programa (PC)"] --> MI
    MI --> D["Decodificação"]
    D --> BR["Banco de registradores"]
    D --> U["ULA / controle"]
    BR --> U
    U --> BR
    U --> MD
    MD --> BR
    U --> PC
```

O diagrama representa o fluxo lógico do simulador, não um datapath RTL completo.

## Conjunto de instruções

O simulador utiliza uma codificação reduzida, própria do Mini MIPS, com opcodes de 4 bits.

| Tipo | Instrução | Opcode | Funct | Operação |
| --- | --- | --- | --- | --- |
| R | ADD | 0000 | 000 | Soma entre registradores |
| R | SUB | 0000 | 010 | Subtração entre registradores |
| R | AND | 0000 | 100 | E lógico bit a bit |
| R | OR | 0000 | 101 | OU lógico bit a bit |
| I | ADDI | 0100 | — | Soma com imediato |
| I | LW | 1011 | — | Carrega dado da memória |
| I | SW | 1111 | — | Armazena dado na memória |
| I | BEQ | 1000 | — | Desvio se os registradores forem iguais |
| J | J | 0010 | — | Salto para endereço de instrução |

### Formatos binários

```text
Tipo R:  opcode (4) | rs (3) | rt (3) | rd (3) | funct (3)
Tipo I:  opcode (4) | rs (3) | rt (3) | imm (6)
Tipo J:  opcode (4) | bits não utilizados (5) | addr (7)
```

- `rs` e `rt`: índices de registradores de origem (ou destino em instruções tipo I, conforme a operação).
- `rd`: registrador de destino nas instruções tipo R.
- `imm`: imediato de 6 bits. ADDI e BEQ interpretam complemento de dois (−32 a 31); LW e SW usam o valor sem sinal.
- `addr`: endereço absoluto de 7 bits utilizado por J.

Nesta implementação, BEQ atualiza o PC com `PC + imm` quando a condição é verdadeira; caso contrário, incrementa o PC. LW e SW calculam o endereço como o conteúdo de `rs` somado ao imediato. As operações aritméticas monociclo verificam overflow antes de escrever o resultado.

## Estrutura do repositório

```text
M8-Copia/
├── README.md
├── main.c          # Menu e controle de execução
├── biblioteca.c    # Decodificação, ULA, memória e estados
├── biblioteca.h    # Estruturas e protótipos
├── i.mem           # Programa de exemplo
├── teste.mem       # Exemplo para testar uma instrução ADD
└── main/           # Outra versão do projeto e arquivos do Code::Blocks
    ├── main.c
    ├── biblioteca.c
    ├── biblioteca.h
    ├── main.cbp
    ├── i.mem
    ├── teste.mem
    ├── bin/
    └── obj/
```

As instruções deste README referem-se aos arquivos C da raiz. Não é necessário utilizar o executável previamente compilado em `main/bin/`. A subpasta `main/` contém outra versão dos fontes e configurações antigas do IDE; não misture os arquivos das duas versões.

## Compilação e execução

### Pré-requisitos

- Compilador GCC (por exemplo, GCC no Linux ou MinGW-w64 no Windows).
- Git, caso prefira clonar o repositório em vez de baixar o ZIP.
- Terminal com acesso à pasta do projeto.

### Obter o código

```bash
git clone https://github.com/taylonoliveira/M8-Copia.git
cd M8-Copia
```

### Linux

```bash
gcc -std=c11 -fcommon -Wall -Wextra main.c biblioteca.c -o m8
./m8
```

### Windows (PowerShell com GCC no PATH)

```powershell
gcc -std=c11 -fcommon -Wall -Wextra main.c biblioteca.c -o m8.exe
.\m8.exe
```

A opção `-fcommon` é necessária para compilar a versão atual com versões modernas do GCC, pois o cabeçalho contém definições globais compartilhadas. A compilação ainda pode emitir avisos conhecidos; consulte as limitações abaixo.

Execute o programa a partir da raiz para que os arquivos `.mem` estejam disponíveis pelo nome. Os comandos de compilação foram verificados no Linux com GCC 14.2; o comando para Windows é equivalente, mas não foi testado nesse ambiente.

## Como utilizar

Ao iniciar, o simulador apresenta o seguinte menu:

| Opção | Função |
| --- | --- |
| 1 | Carregar memória de instruções e dados de um arquivo .mem |
| 2 | Imprimir as memórias |
| 3 | Imprimir o banco de registradores |
| 4 | Exibir instrução atual, PC, registradores e memórias |
| 5 | Exportar instruções para arquivo .asm |
| 6 | Solicitar exportação dos dados para arquivo .dat (implementação incompleta) |
| 7 | Executar o programa pelo caminho monociclo |
| 8 | Avançar um estado multiciclo, ou executar diretamente BEQ/J |
| 9 | Restaurar o último estado salvo, quando disponível |
| 10 | Encerrar o programa |

Para começar, selecione **1** e informe `i.mem` ou `teste.mem`. Use a opção **7** para executar o programa ou a opção **8** para observar a implementação multiciclo. Utilize a opção **3** para conferir os resultados nos registradores.

Os valores iniciais definidos no código são `$t1 = 2`, `$t2 = 2` e `$t4 = 5`; os demais começam em zero.

## Formato dos arquivos de memória

Os arquivos `.mem` são arquivos de texto que contêm palavras binárias:

- Linhas de 16 bits representam instruções.
- Linhas de 8 bits representam dados, interpretados em complemento de dois.
- Instruções e dados são indexados separadamente pelo carregador, dentro da estrutura de memória do simulador.

Exemplo simplificado:

```text
0000010001011000
00000000
11110000
00000100
```

A primeira linha codifica `ADD $t3, $t2, $t1`. As três linhas restantes representam os dados 0, −16 e 4. Recomenda-se não inserir espaços, tabulações ou comentários e não ultrapassar 256 instruções ou 256 dados.

O arquivo `.asm` produzido pela opção 5 contém a representação textual das instruções carregadas. Não é um montador: o simulador recebe diretamente a codificação binária.

## Execução multiciclo

A opção 8 permite observar os registradores intermediários e a evolução dos estados da instrução tipo R.

| Estado | Função no código |
| --- | --- |
| 0 | Busca da instrução para RI e avanço do PC |
| 1 | Leitura dos operandos para os registradores A e B |
| 7 | Execução da operação pela ULA |
| 8 | Escrita da saída da ULA no registrador de destino |

```mermaid
flowchart LR
    S0["0 — Busca"] --> S1["1 — Leitura"]
    S1 --> S7["7 — ULA"]
    S7 --> S8["8 — Escrita"]
    S8 --> S0
```

Esse fluxo descreve os estados implementados para instruções tipo R. O caminho multiciclo ainda não implementa todas as instruções do conjunto, e BEQ/J possuem tratamento direto no menu. Não há implementação de pipeline nesta versão da raiz.

## Exemplos de execução

### 1. Executar o programa i.mem (monociclo)

1. Inicie o simulador.
2. Selecione a opção 1 e informe `i.mem`.
3. Selecione a opção 7.
4. Selecione a opção 3 para conferir o resultado.
5. Selecione a opção 10 para sair.

Resultado observado no teste local com os arquivos originais:

| Registrador | Valor final |
| --- | ---: |
| $t0 | 0 |
| $t1 | 10 |
| $t2 | 4 |
| $t3 | 21 |
| $t4 | 4 |
| $t5 | 0 |
| $t6 | 0 |
| $t7 | 0 |

### 2. Acompanhar uma instrução ADD (multiciclo)

Inicie uma nova execução, carregue `teste.mem` e selecione a opção 8 quatro vezes. No teste realizado, a instrução ADD percorreu os estados 0, 1, 7 e 8, somando os valores iniciais 2 e 2 e escrevendo 4 em `$t3`.

## Limitações e próximos passos

O projeto é um simulador acadêmico em desenvolvimento. A análise dos fontes e os testes locais indicam os seguintes pontos para evolução:

- [x] Leitura e decodificação de instruções dos tipos R, I e J.
- [x] Caminho monociclo com operações aritméticas, lógicas, memória e desvios.
- [x] Visualização de registradores e exportação de assembly.
- [x] Estrutura inicial de controle multiciclo e teste de ADD.
- [ ] Completar os estados multiciclo para instruções tipo I e acessos à memória.
- [ ] Corrigir a ausência de `break` em operações SUB e AND da ULA multiciclo e revisar overflow nesse caminho.
- [ ] Corrigir a exportação .dat: a quantidade de dados usada pela opção 6 não é atualizada no menu.
- [ ] Tornar a restauração de estado consistente em todos os modos; atualmente há apenas um snapshot, não um histórico completo.
- [ ] Melhorar o tratamento de arquivos inválidos, limites de memória e entradas do menu.
- [ ] Mover as definições globais para um único arquivo C e usar `extern` no cabeçalho, eliminando a necessidade de `-fcommon`.
- [ ] Corrigir os avisos de compilação, incluindo o retorno ausente de `Ler_Registrador` para índices inválidos.
- [ ] Adicionar testes automatizados para todas as instruções e reorganizar os artefatos de compilação.

## Contexto e autoria

Projeto acadêmico voltado ao estudo de arquitetura e organização de computadores, com foco na simulação de um processador Mini MIPS de 8 bits.

Repositório: [taylonoliveira/M8-Copia](https://github.com/taylonoliveira/M8-Copia).

Não há arquivo de licença identificado no repositório. A disponibilidade pública do código não equivale, por si só, à concessão de uma licença de software.
