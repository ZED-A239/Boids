# FlockingBoid

## Integrantes 

João Minami Leomil

## Instruções para abrir a cena

1 - Abra o projeto
2 - Abra a pasta "Scenes"
3 - Clique em "Flock"

## Tabela com os parâmetros finais: Pesos das 3 regras: Max Speed, Max Force e Perception

![Parâmetros Finais](./FlockManager.png).
![Parâmetros Finais](./Boid Prefab.png).

## Respostas e registros dos testes da Parte B.

### Teste 1 - Peso da separação = 0

Quando o peso da separação se iguala a 0, o bando começa separado e vai se juntando aos longo do tempo.

### Teste 2 - Peso do alinhamento = 0

Se observa que o bando não se alinha, fazendo com que eles se concentrem em um mesmo ponto.

### Teste 3 - Raio de percepção 0,5 versus 5,0

Com o raio de percepção igual a 0,5 o bando perde sincronia, se separando, indo em direções diferentes, alguns até mesmo ficando presos nos obstáculos. Por outro lado quando a percepção é colocada como 5,0 o oposto acontece, o bando segue uma mesma direção, voltam a ficar juntos, mais que antes.

OBS: Alguns ainda travaram em obstáculos e se separaram do resto, talvez isso tenha ligação com o raio de percepção assim como talvez seja só por conta do passaro travar no obstáculo.

### Teste 4 - Predador
 
O bando faz o máximo possível para se manter longe do alcance do Predador, mesmo com ele se arpoximando o bando prefere manter se afastar.