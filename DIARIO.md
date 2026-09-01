DIÁRIO DE BORDO – USO DE IA

Disciplina: Teoria dos Grafos – Lista 4 (Localização e CPM)

Dupla: Bruno Alves e Olivier Queiroz

Chat utilizado: Gemini

Entrada – 31/08/2026 às 14:30

Questão: Questão 1 – Localização: mediana, afastamento, centro e raio.

No início, tivemos dúvida sobre a diferença entre centro e mediana e se um vértice que fosse considerado centro também teria que ser necessariamente a mediana do grafo.

Perguntamos ao tutor se centro e mediana eram a mesma coisa e qual era a diferença entre eles na prática.

O tutor explicou que o centro está relacionado à menor distância máxima, ou seja, considera o pior caso. Já a mediana procura minimizar a soma das distâncias até os outros vértices.

Depois disso, aplicamos essa ideia no grafo orientado do item (g). Calculamos a matriz utilizando o algoritmo de Floyd-Warshall e verificamos os valores de afastamento. Nesse caso específico, identificamos que V1 atendia aos dois critérios.

No começo, a IA tentou apresentar alguns valores diretamente, mas pedimos para que ela seguisse uma abordagem mais socrática e nos ajudasse a chegar aos resultados por conta própria.

Com isso, aprendemos que o centro pode ser mais adequado para situações como localização de hospitais ou bombeiros, onde é importante minimizar a maior distância. Já a mediana pode ser mais adequada para situações de logística e localização de depósitos, buscando minimizar a distância total.

Entrada – 31/08/2026 às 15:45

Questões: Questão 2 e Questão 3 – Conceitos de CPM e cálculo de folgas.

Tivemos dúvida sobre o motivo de o CPM considerar o caminho mais longo quando estamos interessados em descobrir o menor tempo possível para concluir um projeto. Também tivemos dificuldade para calcular as folgas das atividades B e D.

Perguntamos ao tutor por que o caminho mais longo era utilizado e como deveríamos encontrar as folgas no Grafo 3.

O tutor explicou que uma atividade que possui dependências só pode começar depois que todas as atividades anteriores necessárias forem concluídas. Por isso, o caminho mais longo acaba determinando o tempo mínimo necessário para terminar o projeto, funcionando como um gargalo.

Depois de analisar os caminhos, percebemos que A → C → E → F possui duração de 15 dias e representa o caminho crítico. O outro caminho, A → B → D → F, possui duração de 14 dias. Portanto, as atividades B e D possuem uma folga total de 1 dia.

Com essa questão, entendemos melhor os conceitos de tempo mais cedo (ES e EF) e tempo mais tarde (LS e LF). Também entendemos que uma atividade com folga igual a zero pertence ao caminho crítico.

Entrada – 31/08/2026 às 16:30

Questão: Questão 4 – Tabela ES, EF, LS, LF e caminho crítico.

Tivemos dificuldade principalmente para preencher os valores de LS e LF e conferir as folgas das atividades.

Perguntamos ao tutor se estava correta a lógica de fazer o cálculo de trás para frente, começando pelo final do projeto e voltando para o início.

Para calcular o LF de uma atividade, o tutor nos fez analisar as atividades que vêm depois dela e considerar o menor valor de LS entre as sucessoras.

No caso da atividade B, as sucessoras eram D e E. O LS de D era 7 e o de E era 6. Portanto, usamos o menor valor, que era 6, para determinar o LF de B. Como o ES de B era 5, sua folga ficou igual a 1 dia.

A IA inicialmente tentou apresentar a tabela completa já preenchida, mas preferimos conferir os valores manualmente. Durante essa conferência, percebemos uma diferença no cálculo da folga da atividade D. Refizemos a conta e verificamos que a folga era de 2 dias, pois LS - ES = 7 - 5 = 2.

Com isso, aprendemos melhor como fazer a varredura regressiva (backward pass) e como escolher corretamente o menor LS entre as atividades sucessoras.

Reflexão final

A IA ajudou principalmente na compreensão dos conceitos de centro e mediana e no entendimento de como funciona o cálculo dos tempos LS e LF no CPM.

Em alguns momentos, a IA tentou apresentar as respostas diretamente, principalmente na Questão 1g e na Questão 4a. Nesses casos, pedimos que ela não desse apenas a resposta final e que nos ajudasse a desenvolver o raciocínio para chegarmos aos resultados.

Também houve uma confusão no cálculo da folga da atividade D na Questão 4. Percebemos isso ao refazer a conta manualmente, chegando ao resultado de 2 dias de folga (7 - 5 = 2). Assim, conseguimos verificar o resultado e corrigir a tabela.

No geral, o uso da IA foi mais útil para esclarecer nossas dúvidas e confirmar o raciocínio do que simplesmente para obter as respostas prontas.
