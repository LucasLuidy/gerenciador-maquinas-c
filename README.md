# Gerenciador de máquinas em C

Programa de console em **C** para cadastrar máquinas, consultar os dados por tipo ou registro e calcular o valor de um aluguel a partir da diária e da quantidade de dias.

### Sobre a atividade

Este projeto foi desenvolvido em **2023** para a disciplina de **Algoritmos e Estruturas de Dados I**, no **IFNMG Campus Salinas**. A atividade propunha um sistema de cadastro e consulta de máquinas, com cálculo do valor de aluguel, para praticar funções, estruturas e vetores em C.

A entrega pedia versões em **C** e **Python**. Em C, cada máquina deveria ser representada por uma estrutura, e as funções de preenchimento, listagem e busca deveriam receber o vetor de máquinas e seu tamanho. [Ver a versão em Python](https://github.com/LucasLuidy/gerenciador-maquinas-python)

### O que dá para fazer

- Informar a quantidade de máquinas e preencher os dados de cada uma.
- Listar máquinas de um tipo específico.
- Buscar uma máquina pelo número de registro.
- Calcular o valor do aluguel de uma máquina encontrada.
- Substituir os cadastros por um novo conjunto de máquinas.

Cada máquina é representada pelo tipo `Maquina`, definido com `typedef struct`.

| Campo | Informação |
| --- | --- |
| `registro` | Número usado para buscar a máquina |
| `tipo` | Categoria da máquina |
| `modelo` | Modelo da máquina |
| `fabricante` | Nome do fabricante |
| `valorPorDia` | Diária de aluguel |

### Como compilar e executar

Com o **GCC** instalado, execute os comandos abaixo no terminal do Linux.

```bash
git clone https://github.com/LucasLuidy/gerenciador-maquinas-c.git
cd gerenciador-maquinas-c
gcc main.c -o gerenciador
./gerenciador
```

No menu principal, escolha a opção `1` para informar a quantidade de máquinas e a opção `2` para preencher os cadastros. Depois, escolha a opção `3` para abrir o submenu de consultas.

No submenu, você pode listar máquinas por tipo ou pesquisar pelo registro. Ao encontrar uma máquina, o programa pede a quantidade de dias e calcula o aluguel.

Use ponto para separar as casas decimais no valor da diária. Os campos tipo, modelo e fabricante são lidos como uma palavra, então use valores sem espaços, como `Modelo-A`. A pesquisa por tipo diferencia letras maiúsculas e minúsculas.

Para cadastrar outro conjunto com uma quantidade diferente, volte ao menu principal, informe a quantidade e preencha os dados novamente. O novo conjunto substitui o anterior. Os cadastros ficam na memória durante a execução e são perdidos ao encerrar o programa.

### Exemplo de uso

Cadastre uma máquina com os dados abaixo.

| Campo | Exemplo |
| --- | --- |
| Registro | `101` |
| Tipo | `Escavadeira` |
| Modelo | `Modelo-A` |
| Fabricante | `Fabricante-A` |
| Valor por dia | `150` |

No submenu, escolha a opção `3`, pesquise pelo registro `101` e informe `3` dias de aluguel. O cálculo multiplica a diária pelo número de dias.

```text
Valor total do contrato de aluguel: 450.00
```

### O que foi praticado

- Estruturas com `struct` e definição de tipos com `typedef`.
- Vetores de estruturas e passagem de vetores para funções.
- Funções com parâmetros e valores de retorno.
- Busca sequencial, retornando o índice encontrado ou `-1`.
- Comparação de textos com `strcmp()`.
- Menus com `switch`, repetição e leitura de dados com `scanf()`.

### Limitações da versão atual

O vetor tem capacidade para **100 máquinas**. O limite é verificado no preenchimento pelo menu principal, mas ainda precisa ser verificado no submenu e nas consultas. Informe uma quantidade entre `1` e `100` e preencha os cadastros antes de consultar.

A listagem precisa retornar a quantidade de máquinas exibidas para atender ao enunciado. O menu também oferece um filtro vazio para listar todas, mas `scanf("%s", ...)` ignora espaços e Enter, impedindo essa entrada pela interface atual.

As entradas numéricas, os registros duplicados e o tamanho dos textos ainda precisam de validação. O fluxo dos menus também foi organizado de forma diferente da sequência solicitada na atividade.

[![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)](https://github.com/LucasLuidy?tab=repositories&language=c)
