# Criação do Projeto


<p>Primeiramente para criar o projeto, deve-se utilzar a barra superior do Visual Studio Code e digitar a tecla ">" ou o atalho ctrl + shift + p e selecionar a opção Flutter: New Project.</p>

![image](https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/7515f851-f92c-4dab-99c7-c5193e8b39bd)

***

<p>Nesta etapa deve-se selecionar a opção "Empty Application" para se obter a aplicação vazia.</p>

![image](https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/4e39c7f6-bcf8-4e0c-9202-c614c941d3c6)

***

<p> Agora é nescessario inserir o nome da aplicação, apenas em letras minúsculas. </p>

![image](https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/0614219f-3567-4ddf-b205-ccedede7f02f)

***

<p>Com o projeto criado é nescessario referenciar a pasta de imagens do projeto, para isso, deve-se abrir o arquivo: "PUBSPEC.YAML". </p>

![image](https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/b80f61c0-b658-4bcf-8f8d-511dd790dabf)

***

<p>Abrindo o arquivo, tem de se, apos a linha em que se localiza o "uses-material-design: true", inserir: "assets" e logo abaixo, o local da pasta das imagens. </p>

![image](https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/f9a1b6aa-6168-4f89-bbdc-49130541f236)

<p>OBS: Atente-se a identação pois podem ocorrer erros de localização das imagens.</p>

***

# Código e Explicação

### AppBar/Drawer:

![image](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/8572b18e-37a0-4bb3-bac6-55e101291ce3)

Aqui nós temos o "inicio" de nossa aplicação. Para criar e configurar nossa AppBar, utilizamos o widget Appbar e seus "filhos", sendo o Drawer como o mais importante. No Drawer, houve a junção de widgets de texto, atalhos de navegação e imagens para criar nossos itens de navegação. 

### Ex:

![Group 1 (1)](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/801d8f75-7f42-48d1-b475-e74ab17e52b6)


***

### Container:

![Captura de tela 2024-06-14 194439](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/807abcda-1c8b-4333-b290-904369017657)


O container está presente em toda nossa aplicação, o motivo de sua utilização é criar um recipiente para organizar nossos widgets. Muitas vezes contendo somente um Text e sua estilização. O Text, por sua vez, nos trás a possibilidade de comunicar informações através da escrita.

### Ex:
![Group 2 (1)](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/fe0765f2-1b3d-4f57-aeba-e41d3018f9e6)
<br>

**Obs:** As imagens também estão dentro de um container.

***

### Image.asset:

![image](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/d5ff540f-8507-443f-9de8-2afea1abce39)

O Image.asset foi utilizado para adicionar imagens dentro da aplicação, também possui seus parâmetros para configurar o elemento.

### Ex:
![Group 2](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/b4de0a07-9afa-439c-865c-aaa2c977a66e)

***

### SingleChildScrollView
![image](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/992c6f01-9fca-447b-ab1c-ef0b4b757192)

Widget utilizado para criar a rolagem da página quando algum "child" for maior que a tela.

### Ex:
![2024-06-14 20-25-12](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/a30eac2a-cc4a-4bc8-b9a7-931ef593c002)
***
### Column:
![image](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/293b3211-a7e5-426b-bea1-f0155054810b)

O corpo da aplicação possui um Column que engloba todos os elementos, com o objetivo de alinhar todos os itens de forma vertical.

### Ex:

![Group 3](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/71808c34-0e97-4bf4-bfd8-a8219fd2064e)

## Exemplos da Segunda tela:

### AppBar/Drawer:

![Group 6 (1)](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/afef0c33-5bdd-4e10-8833-523ede523517)
*** 
### Container: 
![Group 7](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/b3235e78-9628-4182-8f3b-8e4622036679)

***
### Image.asset: 
![Group 7 (1)](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/5e7e2639-5091-47a4-a5d5-edd41486bf08)

***

### SingleChildScrollView:

![2024-06-14 21-36-20](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/fd53353d-4739-4843-92b1-bdc7a95e53b2)

***

### Column: 
![Group 7 (3)](https://github.com/ArthurQuintino/AmbilitySP/assets/149203326/b8d834c6-3c94-4432-bb72-4f48579a48ca)

***

### Videos de Navegação:

https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/4769e09c-c726-499c-b6b5-36fb55b649d8


https://github.com/ArthurQuintino/AmbilitySP/assets/142698613/dac07e52-f2eb-49a0-b538-d889e7ed6238






