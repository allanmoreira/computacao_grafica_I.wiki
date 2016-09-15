### **Descrição**
O projeto de análise visa ler pelo menos 4 vídeos do Dataset disponível no [Google Drive](https://drive.google.com/drive/folders/0BwtI7QtKyhnCNEtNZnN3TDdJWGc). Os arquivos a serem usados são: Paths_D.txt e contém as posições de cada pessoa acompanhada no vídeo no formato (x,y,tempo). A coordenada (0,0) no mundo encontra-se no canto superior-esquerdo. Bem no início do arquivo Paths_D.txt, o dado entre [,] indica o número de pixels que equivale a um metro, quando da conversão de coordenadas de imagens para mundo. O requisito mínimo do projeto é que o protótipo desenvolvido encontre pelo menos TRÊS eventos no vídeo e seja testado em pelos menos 4 vídeos. Um evento é uma ação alto nível capaz de ser identificada como por exemplo aproximação, afastamento, Split, grupo e etc. O protótipo pode ser implementado em qualquer linguagem e deve possuir uma simples visualização.

### **Eventos de Base para a Análise**
Foi usado como base para a análise o estudo de Edward Hall, em 1966, que abordava o tema sobre o “espaço pessoal” ou distância interpessoal, que é o espaço que as pessoas mantém entre si de acordo com as relações que mantém, e que essas distâncias são de certa forma regulares em todas as pessoas, não importando a região do mundo em que vivem. Hall propôs que há quatro tipos de distâncias pessoais na interação humana: íntima, pessoal, social e pública.

A distância íntima (até os cinquenta centímetros) é claramente uma distância de um compromisso. Um casal de namorados, pais e filhos ou grandes amigos costumam conviver a esta distância.

A distância pessoal (entre cinquenta centímetros e um metro e meio) não ocorre tanto em formato de bolha, pois exige mais comprimento para a frente do que para os lados ou para trás, pois é no "face a face" que nos sentimos mais invadidos. É a distância que utilizámos quando estamos no elevador com alguém, quando esperamos pelo metro ou numa sala de espera. Se nos sentirmos ameaçados temos tendência a afastarmo-nos um pouco, nem que discretamente.

A distância social (entre um metro e meio e dois metros) é a mais comum em ambientes profissionais, mas é gerida pela pessoa consoante o estatuto das pessoas com que interage. Com chefias há tendência a aumentar o espaço, porém entre colegas de trabalho há tendência a não ser tão grande.

A distância pública (mais de dois metros) é a que utilizamos para estar com desconhecidos e onde agimos mais formalmente. É também utilizada por oradores, ou personagens públicas ou oficiais. É através desta distância que podemos também perceber se nos sentimos bem em multidões ou não.

### **O Algoritmo**
Tendo isso em mãos, foi utilizado a linguagem Java para leitura dos arquivos e a respectiva análise dos dados. O algoritmo usa de X passos simples para a resolução do problema:

Primeiramente, se define as distâncias do estudo convertendo as mesmas da medida em metros para pixels. Como é informado a quantidade de pixels que equivale a um metro, é feito os cálculos para converter cada medida.

Após, calcula-se a distância entre dois pontos utilizando-se do teorema de Pitágoras e, a partir dessa distância, se avalia qual o tipo de relacionamento que cada pessoa tem entre os demais. De acordo com esse tipo de relacionamento, cada coordenada é pintada de uma cor, sendo vermelho para distância íntima, amarelo para pessoal, azul para social e verde para pública. Cada coordenada possui também um label informando o tipo de distância do ponto mais próximo.

É importante salientar que para cada coordenada de uma pessoa, a mesma é comparada com todas as outras existentes no mesmo tempo. Ou seja, é realizado o cálculo de distância de cada coordenada para as demais, avaliando-se a relação que a mesma tem com todas as demais. Mas a coordenada só recebe a cor da menor distância entre todos as N coordenadas possíveis.

### **Visualização do Funcionamento do Algoritmo**
O resultado da análise, visualmente, ficou como segue:

##### Arquivo France - FR-01
![Imgur](http://i.imgur.com/lnpqHtN.gif)

##### Arquivo Turkey - TR-01
![Imgur](http://i.imgur.com/MlY7tUH.gif)

##### Arquivo Brazil - BR-01
![Imgur](http://i.imgur.com/no1GeeK.gif)

##### Arquivo China - CH-01
![Imgur](http://i.imgur.com/quTqzsR.gif)

### **Relatório de Análise**
Ao analisar os dados de filmagens no Brasil, Turquia, França e China, foi comparado a proporcionalidade do mesmo evento de aproximação em relação aos outros países. E chegou-se aos resultados, conforme os gráfico a seguir:

##### Distância Íntima
![Imgur](http://i.imgur.com/TDRJpcJ.png)

##### Distância Pessoal
![Imgur](http://i.imgur.com/hsKN0Sw.png)

##### Distância Social
![Imgur](http://i.imgur.com/ak0isWk.png)

A atividade tornou-se desafiadora e interessante em vários sentidos, à medida que se tornou necessário procurar conhecer estudos de comportamentos humanos assim como o conhecimento de Java 2D, sem contar os desafios de implementação encontrados ao longo do desenvolvimento.
