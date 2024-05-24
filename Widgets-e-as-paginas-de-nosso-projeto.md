
![imgprojeto2](https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/bb26ad19-88d5-45ef-8c5c-eed74f37dfe6)
![imgprojeto0](https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/c499c095-695e-431b-9138-75dca3e13e0e)
![imgprojeto1](https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/ce74b56b-72a2-49d5-bb54-caac5cdc2c41)
![imgprojeto3](https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/0acdfbeb-5490-499c-a07b-e886c350c115)
![imgprojeto4](https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/a37eff02-77a5-4152-bed1-dc3b8f8e2d3b)
![imgprojeto5](https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/b2e72e37-b7d9-4c30-80a2-108fea4d4da6)

<h3>1. Image </h3>
<p>Este Widget ele é basicamente para adicionar imagens a sua aplicação. 

<h2>Principais parâmetros:</h2> 

AssetImage: Consegue mostrar imagens do banco de assets;
NetworkImage: consegue pegar imagens de URLs da internet;

Width: Define a largura da imagem a ser mostrada;
Height: Define a altura da imagem a ser mostrada;
Alignament: Ajusta o alinhamento da imagem;

Fit: encarrega-se de “encaixar” a imagem dentro do espaço disponibilizado, as opções mais usadas são: 
Cover (Cobrir) a imagem cobre todo o espaço até mesmo se precisar ser recortada;
Fill (Preencher) Preenche todo o espaço, porém sem ser recortada, mas podendo ser distorcida; 
contain(contém) é basicamente a imagem aumentada ao máximo, porém sem ser distorcida ou recortada.

BorderRadius:  este define a imagem com uma borda arredondada;
Border: Basicamente define bordas na imagem.
</p>


<h3>2. Column</h3>
<p>Será utilizado para comportar os elementos de forma vertical.

<h2> Principais parâmetros:</h2>

children: outros widgets que são inseridos na column;
mainAxisAlignment: a forma de como os elementos serão alinhados verticalmente;
mainAxisSize: serve para delimitar o tamanho da column.
</p>


<h3>3. ElevatedButton</h3>
<p>Este widget é simplificadamente um botão em que já vem com aparências típicas de um botão, como sombra, animação de apertar dentre outros.

<h2>Principais parâmetros:</h2>

onPressed() Este parâmetro é para quando o botão for pressionado ele executar alguma ação, nesse caso, o botão está sendo utilizado para direcionar para outra página, logo essa funcionalidade devera ser implantada nesse parâmetro.
Text: Define o Texto

Style:  para definir alguns parâmetros como cor de fundo ou cor do texto ou a elevação do botão
              Primary: cor de fundo
	onPrimary: Cor de texto
	Elevation: Elevação do botão ao ser pressionado

Shape: Para definir o arredondamento da figura
BorderRadius: determina o raio da borda
</p>

<h3>4. Scaffold</h3>

<p>O scaffold será a base para colocarmos nossos widgets. Ele será basicamente o esqueleto do aplicativo. 

<h2>Principais parâmetros:</h2>

appBar : barra de navegação do aplicativo;
body : o corpo do aplicativo, ou seja aquilo que irá receber todos os elementos/objetos;
drawer : uma sideBar que irá conter nossos redirecionamentos.
</p>


<h3>5. AppBar</h3>
<p>Este widget por sua vez é basicamente a parte de navegação do nosso site.

<h2>Principais parâmetros:</h2>

Title: Text  Para definir o título que ficara na nossa appBar;
centerTitle: Para definir o título no centro da appBar;
backgroundColor: Define a cor de fundo da appBar;
Drawer: Serve para colocar a barra lateral com as nossas páginas na appBar;
textTheme: Define as propriedades e aparências do título ou texto da appbar.
</p>

<h3>6. Text</h3>

<p>O widget Text estará presente em toda nossa aplicação, até porquê ele será utilizado para nos ajudar a transmitir textos informativos.

<h2>Principais parâmetros:</h2>

Posicionamento do texto:
  .textAling;
  .textDirection;
maxLines : quantidade de linhas que haverá;
style : Define questões de aparência(Tamanho da fonte e cor).
</p>


<h3>7. Row</h3>

<p>O row é usado para alinhar outros objetos horizontalmente em uma linha.

<h2>Principais parâmetros:</h2>

children: widgets que seram inseridos nesta linha horizontal;
mainAxisAlignment: a forma de como os elementos serão alinhados horizontalmente;
mainAxisSize: serve para delimitar o tamanho do row.
</p>


<h3>8. Container</h3>

<p>Basicamente é um widget que é responsável por comportar widgets filhos podendo até mesmo delimitar seu tamanho etc.

<h2>Principais parâmetros:</h2>

Width: Define a largura da imagem a ser mostrada;
Height: Define a altura da imagem a ser mostrada;
Color: Ajusta a cor do container;
Margin: Ajusta A margem do container; 
BorderRadius:  este define o conteiner com uma borda arredondada; 
Border: Basicamente define bordas no container;
transform: para manipular o container seja por espaço, dimensionando ou rotacionando;
padding: cria um “espaço” em volta do elemento dentro das bordas delimitadas;
Alignment: ajusta o alinhamento do conteudo do container;
</p>


<h3>9. Drawer: </h3>
<p>
Drawer é um widget que resumidamente é uma barra lateral que permite adicionar botões para outras paginas dentre outras coisas.

<h2>Principais Parâmetros:</h2>

ListTile: é basicamente as opções de navegação presentes na drawer;
backgroundColor: Para definir a cor de fundo da Drawer;
Text: Para definir o título presente na Drawer;
Column para deixar a ListTile organizada em uma coluna vertical.
</p>


<h3>10. ListTile</h3>

<p>será utilizado para criar os itens presentes em nossa sideBar.

<h2>Principais Parâmetros:</h2>

leading: permite que um widget seja posicionado antes do text, ou seja nossos ícones;
title: é o título principal de nossa "lista" de itens;
onTap: quando o listTile for tocado, o CallBack será chamado.
</p>


<h3>11. Icon</h3>

<p>Tal widget irá representar o elemento dos ícones presentes em nossa aplicação.

<h2>Principais Parâmetros:</h2>

icon: responsavél por exibir nosso ícone;
size: define o tamanho do ícone;
color: define a cor do nosso ícone.
</p>


<h3>12. flutter_map</h3>

<p>Um widget que é capaz de exibir um mapa, utilzaremos para criar o mapa que permitira ver pontos de coletas mais próximos.

<h2>Principais Parâmetros:</h2>

options: configurações do mapa que só é possível ser utilizado através do MapOptions.
MapOptions: possui diversos parâmetros para se utilizar, iremos usar o Center e as variações do zoom.
	.zoom: Nível de zoom inicial do zoom;
	.minZoom: Nível mínimo do zoom;
	.MaxZoom: Nível máximo do zoom.
</p>