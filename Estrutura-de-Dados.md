# Definições e Métodos:



## Métodos da Lista:

1. list.append(x) - Adiciona um item ao fim da lista. Equivalente a a[len(a):] = [x].
2. list.extend(iterable) - Prolonga a lista, adicionando no fim todos os elementos do argumento iterável passado como parâmetro. 
Equivalente a a[len(a):] = iterable.

3. list.insert(i, x) - Insere um item em uma dada posição. O primeiro argumento é o índice do elemento antes do qual será feita a inserção, assim a.insert(0, x) insere um elemento na frente da lista e a.insert(len(a), x) e equivale a a.append(x).

4. list.remove(x) - Remove o primeiro item encontrado na lista cujo valor é igual a x. 
Se não existir valor igual, uma exceção ValueError é levantada.

5. list.pop([i]) - Remove um item em uma dada posição na lista e o retorna. Se nenhum índice é especificado, a.pop() remove e devolve o último item da lista. (Os colchetes ao redor do i na demonstração do método indica que o parâmetro é opcional, e não que é necessário escrever estes colchetes ao chamar o método. Você verá este tipo de notação frequentemente na Biblioteca de Referência Python.)

6. list.clear() - Remove todos os itens de uma lista. Equivalente a del a[:].

7. list.index(x[, start[, end]]) - Devolve o índice base-zero do primeiro item cujo valor é igual a x, levantando ValueError se este valor não existe.

8. list.count(x) - Devolve o número de vezes em que x aparece na lista.

9. list.sort(*, key=None, reverse=False) - Ordena os itens na lista (os argumentos podem ser usados para personalizar a ordenação, 
veja a função sorted() para maiores explicações).

10. list.reverse() - Inverte a ordem dos elementos na lista.

11. list.copy() - Devolve uma cópia rasa da lista. Equivalente a a[:].


***

Fonte: https://docs.python.org/pt-br/3/tutorial/datastructures.html