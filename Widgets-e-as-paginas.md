<h2>Análise do Protótipo<h2>
<p>Iniciando temos nossa tela inicial e principal. A tela inicial consiste em destacar o foco do aplicativo, que são as Praias de SP. Já a tela principal nos trás algumas informações a respeito da poluição presente no litoral e começa a conscientizar o usuário a respeito da reciclagem.</p>

![png1](https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/7d48f4fd-7f82-4961-bed6-307f950b7524) 

***

<p> Adentrando um pouco mais na aplicação, temos a terceira e quarta tela. A terceira tela é uma representação do menu lateral que facilitará para o usuário a navegação do aplicativo. Na quarta tela temos algumas informações de grande importância, os dias de coleta seletiva e um guia sobre como reciclar corretamente o seu próprio lixo.</p>

![png2](https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/461b9ca2-5b28-46cb-936c-b96a66e4f0cd)

***

<p> Por fim temos as ideias finais da nossa aplicação. A quinta tela servirá de incentivo para que os usuários busquem praticar a reciclagem, pois há uma breve explicação sobre a economia circular que trás fortes motivos para por em ação tudo o que foi visto durante a aplicação. Sexta e última tela, ajuda na busca de pontos de coleta de lixo mais próximos e quais lixos tais lugares aceitam como descarte.

![png3](https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/24c33dbe-2e68-476f-9f36-be11d08d80e3)


***


<h3>1. Image </h3>
<p>Este Widget será utilizado para adicionar imagens á aplicação. 

<h4>Principais parâmetros:</h4> 

AssetImage: Consegue mostrar imagens do banco de assets; <br>

Width: Define a largura da imagem a ser mostrada; <br>
Height: Define a altura da imagem a ser mostrada; <br>
Alignment: Ajusta o alinhamento da imagem; <br>

Fit: encarrega-se de “encaixar” a imagem dentro do espaço disponibilizado, as opções mais usadas são: <br>
Cover (Cobrir) a imagem cobre todo o espaço até mesmo se precisar ser recortada; <br>
Fill (Preencher) Preenche todo o espaço, porém sem ser recortada, mas podendo ser distorcida;  <br>
contain(contém) é basicamente a imagem aumentada ao máximo, porém sem ser distorcida ou recortada. <br>

BorderRadius:  este define a imagem com uma borda arredondada; <br>
Border: Basicamente define bordas na imagem. <br>
</p>


<h3>2. Column</h3>
<p>Será utilizado para comportar os elementos de forma vertical.

<h4> Principais parâmetros:</h4>

children: outros widgets que são inseridos na column; <br>
mainAxisAlignment: a forma de como os elementos serão alinhados verticalmente; <br>
mainAxisSize: serve para delimitar o tamanho da column. <br>
</p>


<h3>3. ElevatedButton</h3>
<p>Este widget é simplificadamente um botão em que já vem com aparências típicas de um botão, como sombra, animação de apertar dentre outros.

<h4>Principais parâmetros:</h4>

onPressed() Este parâmetro é para quando o botão for pressionado ele executar alguma ação, nesse caso, o botão está sendo utilizado para direcionar para outra página, logo essa funcionalidade devera ser implantada nesse parâmetro.
Text: Define o Texto
<br>
Style:  para definir alguns parâmetros como cor de fundo ou cor do texto ou a elevação do botão
              Primary: cor de fundo
	onPrimary: Cor de texto
	Elevation: Elevação do botão ao ser pressionado
Shape: Para definir o arredondamento da figura <br>
BorderRadius: determina o raio da borda <br>
</p>

<h3>4. Scaffold</h3>

<p>O scaffold será a base para colocarmos nossos widgets. Ele será basicamente o esqueleto do aplicativo. 

<h4>Principais parâmetros:</h4>

appBar : barra de navegação do aplicativo; <br>
body : o corpo do aplicativo, ou seja aquilo que irá receber todos os elementos/objetos; <br>
drawer : uma sideBar que irá conter nossos redirecionamentos. <br>
</p>


<h3>5. AppBar</h3>
<p>Este widget por sua vez é basicamente a parte de navegação do nosso site.

<h4>Principais parâmetros:</h4>

Title: Text  Para definir o título que ficara na nossa appBar; <br>
centerTitle: Para definir o título no centro da appBar; <br>
backgroundColor: Define a cor de fundo da appBar; <br>
Drawer: Serve para colocar a barra lateral com as nossas páginas na appBar; <br>
textTheme: Define as propriedades e aparências do título ou texto da appbar. <br>
</p>

<h3>6. Text</h3>

<p>O widget Text estará presente em toda nossa aplicação, até porquê ele será utilizado para nos ajudar a transmitir textos informativos.

<h4>Principais parâmetros:</h4>

Posicionamento do texto:
  .textAling; <br>
  .textDirection; <br>
maxLines : quantidade de linhas que haverá; <br>
style : Define questões de aparência(Tamanho da fonte e cor). <br>
</p>


<h3>7. Row</h3>

<p>O row é usado para alinhar outros objetos horizontalmente em uma linha.

<h4>Principais parâmetros:</h4>

children: widgets que serão inseridos nesta linha horizontal; <br>
mainAxisAlignment: a forma de como os elementos serão alinhados horizontalmente; <br>
mainAxisSize: serve para delimitar o tamanho do row. <br>
</p>


<h3>8. Container</h3>

<p>Basicamente é um widget que é responsável por comportar widgets filhos podendo até mesmo delimitar seu tamanho etc.

<h4>Principais parâmetros:</h4>

children: widgets que serão inseridos no container; <br>
Width: Define a largura da imagem a ser mostrada; <br>
Height: Define a altura da imagem a ser mostrada; <br>
Color: Ajusta a cor do container; <br>
Margin: Ajusta A margem do container;  <br>
BorderRadius:  este define o conteiner com uma borda arredondada;  <br>
Border: Basicamente define bordas no container; <br>
transform: para manipular o container seja por espaço, dimensionando ou rotacionando; <br>
padding: cria um “espaço” em volta do elemento dentro das bordas delimitadas;<br>
Alignment: ajusta o alinhamento do conteudo do container;<br>
</p>


<h3>9. Drawer: </h3>
<p>
Drawer é um widget que resumidamente é uma barra lateral que permite adicionar botões para outras paginas dentre outras coisas.

<h4>Principais Parâmetros:</h4>

ListTile: é basicamente as opções de navegação presentes na drawer;<br>
backgroundColor: Para definir a cor de fundo da Drawer;<br>
Text: Para definir o título presente na Drawer;<br>
Column para deixar a ListTile organizada em uma coluna vertical.<br>
</p>


<h3>10. ListTile</h3>

<p>será utilizado para criar os itens presentes em nossa sideBar.

<h4>Principais Parâmetros:</h4>

leading: permite que um widget seja posicionado antes do text, ou seja nossos ícones;<br>
title: é o título principal de nossa "lista" de itens;<br>
onTap: quando o listTile for tocado, o CallBack será chamado.<br>
</p>


<h3>11. Icon</h3>

<p>Tal widget irá representar o elemento dos ícones presentes em nossa aplicação.

<h4>Principais Parâmetros:</h4>

icon: responsável por exibir nosso ícone;<br>
size: define o tamanho do ícone;<br>
color: define a cor do nosso ícone.<br>
</p>


<h3>12. flutter_map</h3>

<p>Um widget que é capaz de exibir um mapa, utilizaremos para criar o mapa que permitira ver pontos de coletas mais próximos.

<h4>Principais Parâmetros:</h2>

options: configurações do mapa que só é possível ser utilizado através do MapOptions.<br>
MapOptions: possui diversos parâmetros para se utilizar, iremos usar o Center e as variações do zoom.<br>
	.zoom: Nível de zoom inicial do zoom;<br>
	.minZoom: Nível mínimo do zoom;<br>
	.MaxZoom: Nível máximo do zoom.<br>
</p>