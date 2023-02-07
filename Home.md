## ## ÁRVORE BINÁRIA DE BUSCA ## ##

A Árvore Binária de Busca (BST, na sigla em inglês) é uma estrutura de dados de árvore que cumpre duas propriedades:

1. Cada nó tem, no máximo, dois filhos, designados como esquerdo e direito.
2. Para todos os nós, o valor de todos os nós na subárvore à esquerda é menor que o valor do nó atual e o valor de todos os nós na subárvore à direita é maior. 

Isso significa que, em uma BST, a busca por um valor específico pode ser realizada rapidamente.

## ## ÁRVORE BINÁRIA DE BUSCA ## ## ## VANTAGENS ## ##

1. Busca eficiente: A busca por valores em uma Árvore Binária de Busca é muito eficiente, com uma complexidade de tempo O(log n), onde n é o número de nós na árvore.

2. Ordenação: A Árvore Binária de Busca mantém a ordenação dos valores dos nós, o que facilita a busca e outras operações.

3. Implementação simples: A Árvore Binária de Busca é fácil de ser implementada e compreendida.

## ## ÁRVORE BINÁRIA DE BUSCA ## ## ## DESVANTAGENS ## ##

1. Desequilíbrio: Sem uma estratégia de balanceamento, a Árvore Binária de Busca pode se tornar desequilibrada, resultando em complexidades de tempo piores, como O(n) em casos extremos.

2. Maior espaço de memória: Uma Árvore Binária de Busca requer mais espaço de memória do que outras estruturas de dados similares, como tabelas de hash, devido às referências para os filhos de cada nó.

3. Operações com complexidade O(n): Algumas operações, como a traversal completa da árvore, têm uma complexidade de tempo O(n), onde n é o número de nós na árvore.

## ## ÁRVORE BINÁRIA DE BUSCA ## ## ## OPERAÇÕES ## ##

Os processos envolvidos na BST incluem:

1. Inserção: Adicionar um novo nó à árvore de acordo com sua propriedade de valor. O tempo de inserção é O(log n), onde n é o número de nós na árvore. Isso é possível porque, a cada passo, a árvore é dividida ao meio, reduzindo o espaço de busca.
2. Busca: Encontrar o nó que contém o valor desejado. O tempo de remoção é também O(log n), pois é semelhante à busca e o número de nós que precisam ser verificados é reduzido a cada passo.
3. Remoção: Remover um nó da árvore. O tempo de busca é O(log n), pois é semelhante à inserção e o número de nós que precisam ser verificados é reduzido a cada passo.
4. Traversal: Percorrer a árvore em ordem (esquerda-raiz-direita), pré-ordem (raiz-esquerda-direita) ou pós-ordem (esquerda-direita-raiz). Assim, o tempo dessas operações são O(n), pois todos os nós da árvore precisam ser visitados.
5. Balanceamento: Mantendo a árvore equilibrada para garantir sua eficiência.

O motivo para essas complexidades é que a Árvore Binária de Busca mantém uma ordenação dos nós, permitindo que a busca se concentre na metade da árvore relevante a cada passo. Além disso, a manutenção da árvore equilibrada garante que a complexidade não seja piorada para O(n) em casos extremos. Em geral, a BST é uma estrutura de dados eficiente para armazenar e buscar valores em ordem, especialmente em situações onde as operações de inserção, busca e remoção são frequentes.

## ## ÁRVORE BINÁRIA DE BUSCA ## ## ## BALANCEAMENTO ## ##

Os processos de balanceamento da Árvore Binária de Busca visam manter a árvore equilibrada, garantindo que as operações de inserção, remoção e busca tenham tempo de execução O(log n). Alguns dos algoritmos de balanceamento mais comuns são:

1. AVL (Árvore de Balanceamento de Altura): É uma árvore de busca binária balanceada que mantém a diferença de altura entre os filhos esquerdo e direito de cada nó em no máximo 1. Se um nó fica desequilibrado, ele é rotacionado para corrigir o desequilíbrio.

2. Árvore Rubro-Negra: É uma árvore de busca binária que mantém a propriedade de que todas as folhas são pretas. Além disso, todas as rotas de um nó até uma folha devem conter o mesmo número de nós pretos. Se um nó fica desequilibrado, ele é recolorido ou rotacionado para corrigir o desequilíbrio.

3. Árvore Splay: É uma árvore de busca binária dinâmica que ajusta a posição de um nó acessado recentemente para a raiz da árvore. Isso permite que as operações subsequentes sejam mais rápidas, já que a busca se concentra na região da árvore onde os nós mais recentemente acessados estão localizados.

Estes são alguns dos algoritmos de balanceamento de árvore Binária de Busca mais comuns, mas existem outros também. É importante escolher o algoritmo de balanceamento adequado de acordo com as necessidades do seu projeto.

## ## ÁRVORE AVL ## ##

AVL é um tipo de árvore de busca binária auto-equilibrada, o que significa que ela mantém o seu equilíbrio dinamicamente para garantir que as operações de inserção, remoção e busca sejam executadas em tempo logarítmico.

O equilíbrio é mantido pelo uso da altura balanceada dos nós, onde cada nó tem uma propriedade chamada de fator de balanceamento, que é o resultado da diferença entre a altura de seu filho esquerdo e direito. Se a diferença for maior do que 1, a árvore é considerada desequilibrada e precisa ser reajustada.

A árvore AVL é usada em aplicações que precisam de alta eficiência em busca, inserção e remoção de elementos. Ela é amplamente utilizada em bibliotecas de estrutura de dados, como bibliotecas de índices em banco de dados, sistemas de gerenciamento de arquivos e muito mais.

## ## ÁRVORE AVL ## ## ## VANTAGENS ## ##

As vantagens de uma árvore AVL incluem:

1. Equilíbrio automático: a árvore mantém-se automaticamente equilibrada, o que garante uma alta eficiência na inserção, exclusão e pesquisa de elementos.

2. Tempo de execução O(log n): as operações de inserção, exclusão e pesquisa têm tempo de execução O(log n), o que é uma vantagem significativa em relação a outras estruturas de dados como listas ligadas.

3. Balanceamento de árvore: a altura da árvore é mantida o mais baixa possível, o que garante um desempenho otimizado em relação a outras estruturas de dados.

## ## ÁRVORE AVL ## ## ## DESVANTAGENS ## ##

As desvantagens incluem:

1. Overhead de manutenção: a árvore AVL requer uma manutenção adicional para mantê-la equilibrada, o que pode ser uma desvantagem em algumas situações.

2. Complexidade adicional: a implementação da árvore AVL é mais complexa do que outras estruturas de dados, como árvore binária de pesquisa, devido ao equilíbrio automático.

3. Tempo de implementação mais longo: a implementação da árvore AVL pode ser mais demorada do que outras estruturas de dados, o que pode ser uma desvantagem em situações com prazos apertados.

## ## ÁRVORE AVL ## ## ## OPERAÇÕES ## ## ##

As operações básicas de uma árvore AVL incluem:

1. Inserção: Inserir um novo nó na árvore, mantendo o equilíbrio da árvore. O tempo de inserção na árvore AVL é de O(log n), onde n é o número de nós na árvore. Isso ocorre porque, após a inserção, é necessário realizar rotações para manter a propriedade de balanceamento da árvore, o que pode levar a uma sub-árvore mais profunda com o tempo máximo de O(log n).

2. Remoção: Remover um nó da árvore, mantendo o equilíbrio da árvore. A remoção na árvore AVL também é de O(log n), pois é necessário realizar rotações para manter a propriedade de balanceamento da árvore, o que pode levar a uma sub-árvore mais profunda com o tempo máximo de O(log n).

3. Busca: Encontrar um determinado nó na árvore. A busca na árvore AVL também é de O(log n), pois a árvore está balanceada, o que significa que o caminho para o nó desejado é curto.

4. Altura: Calcular a altura da árvore. Assim, a sua  altura da árvore AVL é logarítmica em relação ao número de nós. Isto é devido ao fato de que a altura da árvore AVL é proporcional ao logaritmo do número de nós na árvore, resultando em uma complexidade logarítmica para calcular a altura da árvore.

5. Pre-ordem, In-ordem e Pós-ordem: Percorrer a árvore em diferentes ordens para imprimir todos os nós da árvore. A complexidade dessa operação em uma árvore AVL é O(n), onde n é o número de nós na árvore. Isso se deve ao fato de que cada nó deve ser visitado uma vez durante a percorrência, e a complexidade é proporcional ao número de nós. Em In-ordem, os nós são visitados em ordem crescente (da esquerda para a direita); em Pré-ordem, o nó raiz é visitado antes de seus filhos, enquanto em Pós-ordem, o nó raiz é visitado depois de seus filhos.

6. Rotação: Rotação é uma operação usada para equilibrar a árvore quando um nó é inserido ou removido. Existem duas rotações diferentes: rotação esquerda e rotação direita. A sua complexidade é O(1), pois a rotação é uma operação básica e local que consiste apenas em modificar as ligações entre os nós da árvore. Ela é realizada de forma rápida e eficiente, sem necessidade de percorrer toda a árvore ou realizar outras operações de processamento de dados intensivas.

7. Balanço: O balanço é o fator de equilíbrio que indica o grau de desequilíbrio da árvore. O balanço é calculado como a diferença entre as alturas dos filhos esquerdo e direito de um nó. Se o balanço for maior que 1 ou menor que -1, a árvore precisa ser reequilibrada. Dessa forma, esta operação é realizada em tempo constante (O(1)), independentemente do tamanho da árvore.

## ## ÁRVORE RUBRO-NEGRA ## ##

Árvore rubro-negra é uma estrutura de dados de árvore binária que mantém a propriedade de balanceamento de árvore. Isso significa que a altura da árvore é mantida o mais curta possível, garantindo assim tempos de acesso rápidos aos dados armazenados na árvore. A cor de cada nó na árvore é marcada como vermelho ou preto, e há regras rigorosas para garantir que a árvore mantenha sua propriedade de balanceamento, mesmo durante inserções e remoções de nós. Estas regras incluem, por exemplo, que um nó vermelho não pode ter filhos vermelhos e que o número de nós pretos em qualquer caminho da raiz até uma folha é sempre o mesmo. A árvore rubro-negra é amplamente utilizada em muitas aplicações, incluindo sistemas de arquivos e bancos de dados, devido a sua eficiência de tempo de acesso e capacidade de manter o balanceamento da árvore.

Ela é utilizada para organizar dados que possam ser comparáveis. Nas árvores rubro-negras, os nós folhas não são relevantes e não contém dados. Estas folhas não precisam ser mantidas em memória de computador - basta apenas um ponteiro para nulo para identificá-las — mas algumas operações em árvores rubro-negras são simplificadas se os nós folha forem explicitados. Para economizar memória, algumas vezes um nó sentinela interpreta o papel de todos os nós folha; todas as referências dos nós internos para os nós folha apontam para o nó sentinela.

Árvores rubro-negras, como todas as árvores binárias de busca, permitem travessia em-ordem de elementos de maneira eficiente, pois é possível acessar o pai de qualquer nó. O tempo de busca resulta da travessia da raiz a folha, desta forma uma árvore balanceada, tendo a menor altura possível, resulta em tempo de busca O(log n).

A travessia em-ordem é uma técnica de percorrer uma árvore de dados. Ela consiste em visitar primeiro o nó raiz, depois percorrer a subárvore esquerda e por último a subárvore direita. É uma das três maneiras comuns de percorrer uma árvore binária, as outras duas sendo a pré-ordem e a pós-ordem. A travessia em-ordem é útil para realizar tarefas como impressão de valores de nós em ordem crescente ou decrescente.

As árvores rubro-negras tem os seguintes requisitos adicionais:

* Um nó é vermelho ou preto.
* A raiz é preta. (Esta regra é usada em algumas definições. Como a raiz pode sempre ser alterada de vermelho para preto, mas não sendo válido o oposto, esta regra tem pouco efeito na análise.)
* Todas as folhas(nil) são pretas.
* Ambos os filhos de todos os nós vermelhos são pretos.
* Todo caminho de um dado nó para qualquer de seus nós folhas descendentes contem o mesmo número de nós pretos.

Essas regras asseguram uma propriedade crítica das árvores rubro-negras: que o caminho mais longo da raiz a qualquer folha não seja mais do que duas vezes o caminho mais curto da raiz a qualquer outra folha naquela árvore. O resultado é que a árvore é aproximadamente balanceada. Como as operações de inserção, remoção, e busca de valores necessitam de tempo de pior caso proporcional à altura da árvore, este limite proporcional a altura permite que árvores rubro-negras sejam eficientes no pior caso, diferentemente de árvore de busca binária.

Para perceber por que essas propriedades garantem isto, basta observar que nenhum caminho pode ter dois nós vermelhos sucessivos, devido à propriedade 4. O caminho mais curto possível tem todos os nós pretos, e o caminho mais longo possível alterna entre nós vermelhos e pretos. Desde que todos os caminhos máximos têm o mesmo número de nós pretos, pela propriedade 5, isto mostra que nenhum caminho é mais do que duas vezes mais longo que qualquer outro caminho.

Em muitas das representações de estruturas de dados em árvore, é possível para um nó pai ter só um filho, e os nós folha contêm dados. É possível representar árvores rubro-negras neste paradigma, mas ele modifica várias propriedades e deixa os algoritmos mais complexos. Por essa razão, este artigo usa "folhas nulas", que não contêm nenhum dado e simplesmente servem para indicar onde a árvore termina, como mostrado acima. Esses nós muitas vezes são omitidos dos desenhos, resultando em uma árvore que parece contradizer os princípios acima mencionados, mas que de fato não faz. Uma consequência disto é que todo nó interno (não-folha) têm dois filhos, embora um ou ambos filhos possam ser folhas nulas.

Alguns explicam uma árvore rubro-negra como uma árvore de busca binária cujas bordas, em vez de nós, são coloridas em vermelho ou preto, mas isto não faz nenhuma diferença. A cor de um nó na terminologia deste artigo corresponde à cor da borda que une o nó ao seu pai, exceto que o nó de raiz é sempre preto (propriedade 2) ao passo que a borda correspondente não existe.

## ## ÁRVORE RUBRO-NEGRA ## ## ## OPERAÇÕES ## ## ##

As operações somente-leitura em uma árvore rubro-negra não necessitam nenhuma modificação daquelas usadas em uma árvore binária, porque toda árvore rubro-negra é um caso especial de uma árvore de busca binária simples. Contudo, o resultado imediato de uma inserção ou remoção pode violar as propriedades de uma árvore rubro-negra. Restaurar as propriedades rubro-negras requer um pequeno número O(log n) ou O(1) de modificações de cores (que na prática são muito rápidas) e não mais do que três rotações de árvore (duas para a inserção). Embora operações de inserção e remoção sejam complicadas, seus tempos permanecem O(log n).

## ## ÁRVORE RUBRO-NEGRA ## ## ## OPERAÇÕES ## ## ## ## INSERÇÃO ## ##

A cada vez que uma operação é realizada na árvore, testa-se este conjunto de propriedades e são efetuadas rotações e ajuste de cores até que a árvore satisfaça todas estas regras.

Uma rotação é uma operação realizada na árvore para garantir seu balanceamento. A rotação na árvore rubro-negra pode ser feita à direita e à esquerda, onde são alterados os ponteiros dos nós rotacionados.

Ao inserir-se um elemento em uma árvore rubro-negra, esta é comparada com os elementos e alocada em sua posição conforme a regra 2. Ao inserir-se um elemento ele é sempre da cor vermelha (exceto se for o nó raiz). A seguir a árvore analisa o antecessor da folha. Se este for vermelho será necessário alterar as cores para garantir a regra 4.

Uma inserção começa pela adição de um nó de forma semelhante a uma inserção em árvore binária, pintando-se o nó em vermelho. Diferentemente de uma árvore binária onde sempre adicionamos uma folha, na árvore rubro-negra as folhas não contém informação, então inserimos um nó vermelho na parte interna da árvore, com dois nós filhos pretos, no lugar de uma folha preta.

O que acontece a seguir depende da cor dos nós vizinhos. O termo nó tio será usado para referenciar o irmão de um nó pai, como em uma árvore genealógica. Note que a:

* Propriedade 3 (todos as folhas são pretas) sempre se mantém;
* Propriedade 4 (ambos os filhos de um nó vermelho são pretos) é tratada somente pela adição de um nó vermelho, repintura de um nó preto como vermelho ou uma rotação;
* Propriedade 5 (todos os caminhos de um dado nó até suas folhas contém o mesmo número de nós pretos) é tratada apenas pela adição de um nó preto, repintura de um nó vermelho em preto ou uma rotação.

Nota: O rótulo N será usado para denotar no novo nó sendo inserido. P denotará o pai de N', enquanto que G será o avô (grandparent) de N', e U (uncle) será o tio do nó N'. Note-se que entre em alguns casos, os papéis e os rótulos dos nós são trocadas, mas em cada caso, cada etiqueta continua a representar o mesmo nó que representava no início do caso. Qualquer cor exibida no diagrama ou é assumida no seu caso ou implícita por essas hipóteses.

O tio e o avô de um nó podem ser encontrados pela função disponibilizada como tio_avo.java

Caso 1: O novo nó N está na raiz da árvore. Neste caso, este nó é repintado de preto para satisfazer a Propriedade 2. Como esta ação adiciona um nó preto em todos os caminhos da árvore de uma só vez, a Propriedade 5 não é violada.
## O código do caso 1 pode ser visto na função disponibilizada como caso_1.java

Caso 2: O pai do novo nó P é preto. Neste caso a Propriedade 2 claramente não é invalidada. A Propriedade 4 tampouco é ameaçada pois o novo nó N tem como filhos dois nós-folha pretos, e sendo N vermelho, os caminhos passando por cada um dos seus filhos têm o mesmo número de nós pretos - da mesma forma que os caminhos que passavam pelo nó-folha preto que foi substituído por N. Por fim, neste caso, a árvore continua válida após a inserção, não sendo necessária mais alterações.
## O código do caso 2 pode ser visto na função disponibilizada como caso_2.java

Nos 3 casos a seguir pode-se assumir que tem um nó-avô pois o seu pai é vermelho (sendo vermelho não é a raiz da árvore). Tendo um avô, obrigatoriamente também tem um nó-tio, podendo este ser um nó-folha nos casos 4 e 5.

Caso 3: Quando ambos o pai P e o tio U são vermelhos, então ambos podem ser repintados de preto e o avô G torna-se vermelho para manter a Propriedade 5. Agora, o novo nó vermelho N tem um pai na cor preta. Dado que todos os caminhos que passam pelo pai ou tio de N devem passar pelo seu avô, o número de nós pretos nestes caminhos não foi alterado. Porém, o avô G pode estar violando agora a Propriedade 2 ou 4. Para consertar isso, uma "chamada recursiva" do procedimento de insercao_caso1 é iniciada passando G como parâmetro (chamada recursiva aqui está em destaque pois a invocação ao caso 1 apenas PODE levar ao caso 3).

Nota: como a invocação da recursão é sempre no final do algoritmo (tail-recursive call) o mesmo pode ser reescrito facilmente como um loop; sendo este o único loop do algoritmo, e todas as rotações acontecendo após o loop, isso prova que um número constante de rotações é realizado.

Imagem do caso 3:
![image](https://user-images.githubusercontent.com/115050272/217273990-4dbb9ce2-2e6a-4836-9170-db5673562f14.png)

## O código do caso 3 pode ser visto na função disponibilizada como caso_3.java

Nota: Nos casos restantes (4 e 5), é assumido que o nó-pai P é o filho a esquerda do seu pai. No caso contrário, de ser o filho a direita, faz-se necessário apenas a inversão dos conceitos de esquerda e direita. Os códigos de exemplo já fazem este tratamento.
Nota: O caso 4 é apenas um preparatório para que o caso 5 seja colocado em prática sem demais problemas, pois para chegar no caso 4 é necessário que a propriedade 4 esteja sendo violada e que o nó-tio seja preto. Sua função é única e exclusivamente corrigir possíveis "zig-zags" para que o caso 5 seja implementado com sucesso, fazendo com que seja necessário sua implementação, no entanto, apenas sua implementação não irá garantir que a árvore cumpra todas suas propriedades, fazendo-se necessário sempre seguir para o caso 5 após passar pelo caso 4.

Caso 4: O pai P é vermelho mas o tio U é preto; além disso, o novo nó N é o filho a direita de P, e P o filho a esquerda do seu pai G. Neste caso, uma rotação a esquerda que troca os papéis do novo nó N e de seu pai P deve ser realizada. Quando isso acontecer o antigo nó-pai P precisa ser tratado usando o Caso 5 (renomeando N e P) isso porque a Propriedade 4 ainda está sendo violada. Além disso, a rotação faz com que alguns caminhos (aqueles na sub-árvore denominada "1" na figura abaixo) passem pelo novo nó de forma diferente ao que acontecia antes, mas como os dois nós desta sub-árvore são vermelhos a Propriedade 5 não é violada (pela rotação).

Caso 4: 
![image](https://user-images.githubusercontent.com/115050272/217274466-f6c2866e-a505-403c-abeb-fc87d7ffe0fe.png)

## O código do caso 4 pode ser visto na função disponibilizada como caso_4.java


Caso 5: O pai P é vermelho mas o tio U é preto, o novo nó N é o filho esquerdo de seu pai P, e P é o filho esquerdo de seu pai, G. Neste caso, uma rotação a direita no pai de P é realizada. O resultado é uma árvore onde o antigo pai P é agora pai tanto do novo nó N quanto do avô de N, G. É sabido que G é preto, já que seu antigo filho P não poderia ser vermelho. Então as cores de P e G são trocadas, e a árvore resultante satisfaz a propriedade 4 (ambos os filhos de cada nó vermelho são pretos). A propriedade 5 (Todos os caminhos de um determinado nó até suas folhas contém o mesmo número de nós pretos) também se mantém satisfeita, já que todos os caminhos até as folhas passam pelo nó G antes, e agora todos passam pelo P. Em cada caso, este é o único nó preto da sub-árvore.

Caso 5: 
![image](https://user-images.githubusercontent.com/115050272/217274604-ab8c2dfb-b30e-4f0f-b79c-b0ebcc2a9417.png)


Remoção
A remoção nas árvores rubro-negras se inicia com uma etapa de busca e remoção como nas árvores binárias de busca convencionais. Então se alguma propriedade vermelho-preta for violada, a árvore deve ser rebalanceada. 

Caso a remoção efetiva seja de um nó vermelho, esta é realizada sem problemas, pois todas as propriedades da árvore se manterão intactas. Se o nó a ser removido for preto, a quantidade de nós pretos em pelo menos um dos caminhos da árvore foi alterado, o que implica que algumas operações de rotação e/ou alteração de cor sejam feitas para manter o balanceamento da árvore. 

Para ocorrer a remoção de um nó em arvore preta e vermelha é necessário que esse nó tenha no máximo um filho que não seja folha, a maior preocupação na remoção está em não quebrar as regras básicas que fazem uma arvore ser preta e vermelha e falando principalmente sobre a regra da altura preta. O primeiro caso verifica se o pai do nó não é nulo, se for vai para o segundo caso. No segundo caso, se o nó e seu pai forem pretos e seu irmão for vermelho o pai deve ser pintado de vermelho e o irmão de preto e então se o nó for filho esquerdo, faz a rotação à esquerda de seu pai e vai pro próximo caso, se for filho direito, rotaciona o pai à direita e vai pro próximo caso. Nesse caso, se o pai do nó, o irmão, o filho esquerdo e direito do irmão forem todos pretos, pinta o irmão de vermelho e volte para o primeiro caso com o pai do nó, se não forem vai pro próximo caso. No quarto caso, se o irmão e o filho esquerdo e direito do irmão forem pretos e o pai do nó for vermelho, deve pintar o irmão de vermelho e o pai do nó de preto, se não deve prosseguir para o próximo caso. No quinto caso, se o nó for filho esquerdo e o filho direito do irmão for preto deverá pintar o irmão de vermelho e o filho esquerdo do irmão de preto e aí sim rotacionar à direita o irmão, mas se o nó for filho direito deverá pintar o irmão de vermelho e o filho direito do irmão de preto e então rotacionar para esquerda o irmão, indo para o último caso. Ao chegar no último caso deverá pintar o pai do nó de preto, caso o nó seja filho esquerdo, pinta o filho direito do irmão do nó de preto e rotaciona o pai do nó para a esquerda, se o nó for filho direito, pinta o filho esquerdo do irmão de preto e rotaciona o pai para direita. Ao sair do encadeamento de casos poderá ser feita a remoção do nó naturalmente. O algoritmo de remoção é O(log n).  

Define-se para Árvores Rubro-Negras dois tipos de remoção:  

Remoção Efetiva:  Após as operações de rotação/alteração de cor necessárias, a remoção do nó é efetivamente realizada, restabelecendo-se as propriedades da árvore. 

## ALTURA DE UM NÓ

A altura de um nó nas árvores rubro-negras é calculada através da quantidade de nós pretos que o caminho entre o nó e sua folha descendente possui, como por invariante os caminhos traçados a partir de um nó até suas folhas descendentes devem possuir a mesma quantidade de nós pretos, esses serão sua altura.

Para calcular-se a altura de um nó, existem duas formas possíveis:

Calcular a quantidade de nós pretos a partir do nó escolhido até suas folhas descendentes, incluindo o nó escolhido (caso seja preto) e excluindo os nós NIL.
Calcular a quantidade de nós pretos a partir do nó escolhido até suas folhas descendentes, excluindo o nó escolhido, no entanto, contando o nó NIL.

Altura de uma árvore rubro-negra (à partir da raiz) utilizando o método de contar a raiz e não contar os nós NIL, totalizando 2.: ![image](https://user-images.githubusercontent.com/115050272/217274935-6c24d110-26fa-45c0-9c18-a3e315f17639.png)

Altura de uma árvore rubro-negra (a partir da raiz) utilizando o método de não contar a raiz e contar os nós NIL, totalizando 2.: ![image](https://user-images.githubusercontent.com/115050272/217275010-8efcdd9c-5ea8-4dab-842f-418a6a2d12c6.png)

## ## ## ÁRVORE B ## ## ##

Em ciência da computação, uma árvore B é uma estrutura de dados em árvore, auto-balanceada, que armazena dados classificados e permite pesquisas, acesso sequencial, inserções e remoções em tempo logarítmico. A árvore B é uma generalização de uma árvore de pesquisa binária em que um nó pode ter mais que dois filhos. Diferente das árvores de pesquisa binária auto-balanceadas, a árvore B é bem adaptada para sistemas de armazenamento que leem e escrevem blocos de dados relativamente grandes, como discos.

É normalmente usada em bancos de dados e sistemas de arquivos e foi projetada para funcionar especialmente em memória secundária como um disco magnético ou outros dispositivos de armazenamento secundário. As árvores B são semelhantes as árvores preto e vermelho, mas são melhores para minimizar operações de E/S de disco. Muitos sistemas de bancos de dados usam árvores B ou variações da mesma para armazenar informações. Dentre suas propriedades ela permite a inserção, remoção e busca de chaves numa complexidade temporal logarítmica e, por esse motivo, é muito empregada em aplicações que necessitam manipular grandes quantidades de informação tais como um banco de dados ou um sistemas de arquivos.


Árvores B são uma generalização das árvores binária de busca, pois cada nó de uma árvore binária armazena uma única chave de busca, enquanto as árvores B armazenam um número maior do que um de chaves de busca em cada nó, ou no termo mais usual para essa árvore, em cada página. Como a ideia principal das árvores B é trabalhar com dispositivos de memória secundária, quanto menos acessos a disco a estrutura de dados proporcionar, melhor será o desempenho do sistema na operação de busca sobre os dados manipulados.

![image](https://user-images.githubusercontent.com/115050272/217277684-e66784fb-96ac-47fe-9a33-ba2dc0a422d9.png)

Exemplo de árvore B
![image](https://user-images.githubusercontent.com/115050272/217277718-ab13986d-a52c-4185-9902-2d739c103ccf.png)

Os dispositivos de memória de um computador consistem na memória principal e secundária, sendo cada uma delas com suas características. A memória primária é mais conhecida como memória volátil de endereçamento direto RAM, esta por sua vez apresenta baixo tempo de acesso, porém armazena um volume relativamente pequeno de informação e altos custos. Já a memória secundária, possui um endereçamento indireto, armazena um grande volume de informação e possui um acesso (seek) muito lento quando comparada com a memória primária. A árvore B é uma solução para cenários em que o volume de informação é alto (e este não pode ser armazenado diretamente em memória primária) e, portanto, apenas algumas páginas da árvore podem ser carregadas em memória primária.

As árvores B são organizadas por nós, tais como os das árvores binárias de busca, mas estes apresentam um conjunto de chaves maior do que um e são usualmente chamados de páginas. As chaves em cada página são, no momento da inserção, ordenadas de forma crescente e para cada chave há dois endereços para páginas filhas, sendo que, o endereço à esquerda é para uma página filha com um conjunto de chaves menor e o à direita para uma página filha com um conjunto de chaves maior. A figura acima demonstra essa organização de dados característica. Se um nó interno x contém n[x] chaves, então x tem n[x] + 1 filhos. As chaves do nó x são usadas como pontos de divisão que separam o intervalo de chaves manipuladas por x em x[x] subintervalos, cada qual manipulado por um filho de x.

Vale lembrar que todo este endereçamento está gravado em arquivo (memória secundária) e que um acesso a uma posição do arquivo é uma operação muito lenta. Através da paginação é possível carregar em memória primária uma grande quantidade de registros contidos numa única página e assim decidir qual a próxima página que o algoritmo de busca irá carregar em memória primária caso esta chave buscada não esteja na primeira página carregada. Após carregada uma página em memória primária, a busca de chave pode ser realizada linearmente sobre o conjunto de chaves ou através de busca binária.

## ## DEFINIÇÕES ## ## NÓ OU PÁGINAS

Nó ou página
Um nó ou página, geralmente é representado por um conjunto de elementos apontando para seus filhos. Alguns autores consideram a ordem de uma árvore B como sendo a quantidade de registros que a página pode suportar. Outros consideram a ordem como a quantidade de campos apontadores. Todo nó da árvore tem um mínimo de registros definido pela metade da ordem, arredondando-se para baixo, caso a árvore seja de ordem ímpar, exceto a raiz da árvore, que pode ter o mínimo de um registro. Por exemplo, os nós de uma árvore de ordem 5, podem ter, no mínimo 5/2  registros, ou seja, dois registros. A quantidade de filhos que um nó pode ter é sempre a quantidade de registros do nó mais 1 (V+1). Por exemplo, se um nó tem 4 registros, este nó terá obrigatoriamente 5 apontamentos para os nós filhos.

Para definir uma árvore B devemos esclarecer os conceitos de ordem e página folha de acordo com cada autor Bayer e McCreight, dentre outros, definem a ordem como sendo o número mínimo de chaves que uma página pode conter, ou seja, com exceção da raiz todas devem conter esse número mínimo de chaves, mas essa definição pode causar ambiguidades quando se quer armazenar um número máximo ímpar de chaves. Por exemplo, se uma árvore B é de ordem 3, uma página estará cheia quando tiver 6 ou 7 chaves. Ou ainda, se quisermos armazenar no máximo 7 chaves em cada página qual será a ordem da árvore, uma vez que, o mínimo de chaves é k e o máximo 2k?

Knuth propôs que a ordem de uma árvore B fosse o número máximo de páginas filhas que toda página pode conter. Dessa forma, o número máximo de chaves por página ficou estabelecido como a ordem menos um.

O termo página folha também é inconsistente, pois é referenciado diferentemente por vários autores. Bayer e McCreight referem-se a estas como as páginas mais distantes da raiz, ou aquelas que contém chaves no nível mais baixo da árvore. Já Knuth define o termo como as páginas que estão abaixo do ultimo nível da árvore, ou seja, páginas que não contém nenhuma chave.

De acordo com a definição de Knuth de ordem e página folha de Bayer e McCreight, uma árvore B de ordem d (número máximo de páginas filhas para uma página pai) deve satisfazer as seguintes propriedades:

* Cada página contém no máximo d páginas filhas
* Cada página, exceto a raiz e as folhas, tem pelo menos ⌈d/2⌉ páginas filhas
* A página raiz tem ao menos duas páginas filhas (ao menos que ela seja uma folha)
* Toda página folha possui a mesma profundidade, na qual é equivalente à altura da árvore
* Uma página não folha com k páginas filha contem k-1 chaves
* Uma página folha contém pelo menos ⌈d/2⌉-1 chaves e no máximo d-1 chaves

Página raiz
A página raiz das árvores B possuem o limite superior de d-1 chaves armazenadas, mas não apresentam um número mínimo de chaves, ou seja, elas podem ter um número inferior a ⌈d/2⌉-1 de chaves. Na figura acima, essa página é representada pelo nó que possui o registro 7 e 16.

Páginas internas
As páginas internas são as páginas em que não são folhas e nem raiz, estas devem conter o número mínimo (⌈d/2⌉-1) e máximo (d-1) de chaves.

Páginas folha
Estes são os nós que possuem a mesma restrição de máximo e mínimo de chaves das páginas internas, mas estes não possuem apontadores para páginas filhas. Na figura acima são todos os demais nós exceto a raiz.

## ## OPERAÇÕES BÁSICAS ## ##

* Altura de uma árvore B
O número de acessos ao disco exigidos para a maioria das operações em uma árvore B é proporcional a altura da árvore B.

* Como criar uma árvore vazia
Para construir uma árvore B, primeiro criamos um nó raiz vazio,e depois inserimos novas chaves. Esses procedimentos alocam uma página de disco para ser usada como um novo nó no tempo O(1)

* As operações básicas sobre uma árvore B são a busca, inserção e remoção de chaves.

## Busca
A busca de uma chave k em uma árvore B é muito parecido com uma busca em árvore binária, exceto pelo fato de que, em vez de tomar uma decisão de ramificação binária ou de “duas vias” em cada nó, tomamos uma decisão de ramificação de várias vias, de acordo com o número de filhos do nó. Em cada nó interno x, tomamos uma decisão de ramificação de (n[x] + 1) vias.

Esse método toma como entrada um ponteiro para o nó de raiz de uma subárvore e uma chave k a ser pesquisada.

## Inserção
A operação de inserção, inicialmente com a árvore vazia, deve garantir que o nó raiz será criado. Criado o nó raiz, a inserção das próximas chaves seguem o mesmo procedimento: busca-se a posição correta da chave em um nó folha e insere a chave garantindo a ordenação destas. Após feito isso, considerando a abordagem de inserção de baixo para cima (Bottom-up) na árvore B, podem ocorrer duas situações:

Página folha está com um número menor de chaves do que o máximo permitido (d-1): Nesse caso apenas inserimos a chave de maneira ordenada na página
Página folha completa ou com o número máximo de chaves permitido (d-1): Nesse caso ocorre o overflow da página em questão e é necessário a operação de split para manter o balanceamento da árvore.
* Primeiramente escolhe-se um valor intermediário na sequência ordenada de chaves da página incluindo-se a nova chave que deveria ser inserida. Este valor é exatamente uma chave que ordenada com as chaves da página estará no meio da sequência.
* Cria-se uma nova página e os valores maiores do que a chave intermediária são armazenados nessa nova página e os menores continuam na página anterior (operação de split).
* Esta chave intermediária escolhida deverá ser inserido na página pai, na qual poderá também sofrer overflow ou deverá ser criada caso em que é criada uma nova página raiz. Esta série de overflows pode se propagar para toda a árvore B, o que garante o seu balanceamento na inserção de chaves.

Uma abordagem melhorada para a inserção é a de cima para baixo (Top-down) que utiliza uma estratégia parecida com a inserção de baixo para cima, a lógica para a inserção das próximas chaves (levando em consideração que a raiz já está criada) é a seguinte: busca-se a posição correta da chave em um nó, porém durante a busca da posição correta todo nó que estiver com o número máximo de chaves (d-1) é feita a operação de split, adicionando o elemento intermediário na sequência ordenada de chaves da página no pai e separando os elementos da página em outras duas novas páginas, onde uma vai conter os elementos menores que o elemento intermediário e a outra os elementos maiores que ele, a inserção será feita em um nó folha somente após todo o processo de split e insere a chave garantindo a ordenação destas. Esta abordagem melhorada previne de ter que ficar fazendo chamadas sucessivas ao pai do nó, o que pode ser caro se o pai estiver na memória secundária.

Exemplo de inserção: 
![image](https://user-images.githubusercontent.com/115050272/217283351-d0e26d76-ff8f-4f8e-ad32-f28a5020f98e.png)

## Split
Trecho de uma árvore que tem ordem m = 3, sendo 10 o valor_central no nó que sofre o split.
A função do split é dividir o nó em duas partes e "subir" o valor central do nó para um nó acima ou, caso o nó que sofreu o split seja a raiz, criar uma nova raiz com um novo nó. O que ocorre quando é feito um split:

* Primeiramente calcula-se qual a mediana dos valores do nó, no caso o valor central do nó. Sendo tamanho = quantidade de elementos no nó, mediana = tamanho/2 e usamos a mediana para acessar o elemento que se encontra no centro do nó, no caso valor_central = valores[mediana];
* É testado se o nó que sofreu split tem pai, caso não, cria-se um novo nó apenas com o valor valor_central e o define como a nova raiz. São criados mais dois nós, cada um irá conter os valores do nó que estavam antes da mediana e depois da mediana. Um nó terá os valores menores que o valor_central e ficará na primeira posição dos filhos da nova raiz, e o outro nó terá os valores maiores que o valor_central e ficará na segunda posição dos filhos da nova raiz;
* Caso o nó tenha pai, adicionamos o valor_central ao nó pai. Caso o nó pai já esteja cheio, este também vai sofrer split após a inserção do valor nele. E da mesma forma que criamos dois nós para o caso do nó não ter pai, criaremos dois nós que conterão os valores menores e maiores que o valor_central. O nó com os menores valores ficará posicionado como filho do lado esquerdo do valor_central e o nó com os maiores valores ficará posicionado como filho do lado direito do valor_central. Por exemplo: Caso o valor_central seja inserido na posição 0 do array de valores do nó pai, o nó filho com os menores valores ficará na posição 0 do array de filhos, e o nó com os maiores valores ficará na posição 1 do array de filhos.

## Remoção
A remoção é análoga a inserção, sendo que o algoritmo de remoção de uma árvore B deve garantir que as propriedades da árvore sejam mantidas, pois uma chave pode ser eliminada de qualquer página e não apenas de páginas folha. A remoção de um nó interno exige que os filhos do nó sejam reorganizados. Como na inserção, devemos nos resguardar contra a possibilidade da eliminação produzir uma árvore cuja estrutura viole as propriedades de árvores B. Lembrando que devemos assegurar que um nó não ficará pequeno demais durante a eliminação (a não ser pelo fato da raiz pode ter essa pequena quantidade de filhos).

O método para remover a chave k da subárvore com raiz em x deve estar estruturado para garantir que quando ele for chamado recursivamente em um nó x, o número de chaves em x seja pelo menos o grau mínimo t. Essa condição exige uma chave além do mínimo exigido pelas condições normais da árvore B, de forma que, quando necessário, uma chave seja movida para dentro do nó filho.

Descrição de como a eliminação funciona:

* Se a chave k está no nó x e x é uma folha, elimine a chave k de x.
* Se a chave k está no nó x e x é um nó interno:
   1. 1 .Se o filho y que precede k no nó x tem pelo menos t chaves, então encontre o predecessor k’ de k na subárvore com raiz em y. Elimine recursivamente k’, e substitua k por k’ em x.
   1. 2 . Simetricamente, se o filho z que segue k no nó x tem pelo menos t chaves, então encontre o sucessor k’ de k na subárvore com raiz em z. Elimine recursivamente k’ e substitua k por k’ em x.
   1. 3 . Caso contrário, se tanto y quanto z tem apenas t-1 chaves, faça a intercalação de k e todos os seus itens z em y, de modo que x perca tanto k quanto o ponteiro para z, e y contenha agora 2t-1 chaves.
* Se a chave k não estiver presente no nó interno x, determine a raiz c[x] da subárvore apropriada  que deve conter k, se k estiver absolutamente na árvore. Se c[x] tiver somente t - 1 chaves:
    1. 1 . Se c[x] tiver somente t-1 chaves, mas tiver um irmão com t chaves, forneça a c[x] uma chave extra, movendo uma chave de x  para baixo até c[x], movendo uma chave do irmão esquerdo ou direito imediato de c[x] para dentro de x, e movendo o ponteiro do filho apropriado do irmão para c[x]
    1. 2 . Se c[x] e todos os irmão de c[x] têm t-1 chaves, faça a intercalação de c[x] com um único irmão, o que envolve mover uma chave de x para baixo até o novo nó intercalado, a fim de se tornar a chave mediana para esse nó
Nessas operações podem ocorrer underflows nas páginas, ou seja, quando há um número abaixo do mínimo permitido (⌈d/2⌉-1) de chaves em uma página.